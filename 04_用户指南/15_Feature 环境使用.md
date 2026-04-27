## 概述
Feature 环境是 MIPP 平台提供的测试隔离机制。该机制允许您在不影响线上生产链路的情况下，通过触发链路中携带的环境标识来测试工作流和算子的新版本。
环境标识会被透传至工作流或算子 Handler 中，即也会透传至 Lambda 函数的运行时。回调消息也会携带环境标识，从而发送到对应环境。
### 使用限制

* 环境标识一旦设置，在工作流或算子 Handler 中**无法动态修改**。
* 由于尚未接入 Service Mesh，工作流 Handler 调用下游服务时**无法自动发现** PPE 实例。

## 使用说明
您可以参考以下内容使用 Feature 环境。
### 创建业务版本

1. 登录 [MIPP 平台](https://cloud.bytedance.net/mipp/domains?_clu=default&_idc=lf&x-resource-account=public&x-bc-region-id=bytedance&x-bc-vregion=China-North&x-bc-vdc=http&domainId=prodia_test)。
2. 进入指定空间。详见[空间管理](/fgy8hcby/zjyno4wn)。
3. 为需要测试的工作流或算子创建新的业务版本。相关操作，请参考[管理算子业务版本（Deployment）](/fgy8hcby/aaz3vv9h)、[管理工作流业务版本（Deployment）](/fgy8hcby/tmn9u6sx)（可视化编排）、[管理工作流业务版本（Deployment）](/fgy8hcby/390pwgg0)（代码编排）。
4. 在业务版本配置中，设置环境参数（`Env`）为目标环境名称，例如 ppe_123。
5. 指定工作流或算子版本（`WorkflowTypeID` 或 `OperatorTypeId`）。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/6a1ed86815ef4bdd950fad30c442e26f~tplv-goo7wpa0wc-image.image)

### 理解服务端路由规则
服务端根据业务版本名称（`DeploymentName`）和环境标识（`Env`）来确定最终使用的工作流或算子版本。
路由规则如下：

1. 系统判断`DeploymentName`中是否包含 `@{version}` 。
   * 若包含`@{version}`，则忽略 `Env` 参数，直接将请求路由到该版本的工作流或算子版本。
   * 若不包含`@{version}`，则进入后续判断流程。
2. 系统判请求中是否传递`DeploymentName`。
   * 若请求传递 `DeploymentName`，则使用该业务版本的名称。
   * 若请求未传递 `DeploymentName`，则使用默认值 `default`。
3. 系统判请求中是否传递`Env`。
   * 若请求传递 `Env`，则使用该环境标识。
   * 若请求未传递 `Env`，则使用默认值 `prod`。
4. 系统按照 `{DeploymentName}.{Env}` 查找业务版本记录。
   * 若存在匹配的业务版本，则将请求路由到对应的工作流或算子版本。
   * 若不存在匹配的业务版本：
      * `env` 的值不是 `prod`，则按照`{DeploymentName}.prod`再次查找业务版本。
         * 若查找成功，则将请求路由到对应的工作流或算子版本。
         * 若查找失败，则返回错误消息。
      * 否则，返回错误消息。

### 使用环境标识（Env）
#### 在工作流 Handler 中使用环境标识
`workflow.Context` 里会携带环境标识，可通过 `workflow.EnvFromContext(ctx)` 取出。
工作流 Handler 调用下游服务时，环境标识的传递规则如下：

* 调用 RunOperator()
   环境标识会被自动透传到 Lambda 网关和算子 Handler。
* 调用 RunLocalOperator()
   * 需要使用 Go SDK 提供的 `NewSTDContext(ctx workflow.Context)` 获取标准 `context.Context` ，然后通过`context.Context`将环境标识透传到下游服务。
   * 如果您希望请求被发送到下游（第一跳） PPE 实例，需要注意调用方式的差异。
      * 对于 TLB 形式的 HTTP 调用：在构造 HTTP 请求时，您需要添加以下两个Header：`x-use-ppe:1`和`x-tt-env:<env>`。请将`<env>`替换为实际的值。
      * 对于其他形式的调用：由于尚未接入 Service Mesh，工作流 Handler  **无法自动发现**下游 PPE 实例。

#### 在算子 Handler 中使用环境标识
对于不同语言运行时，环境标识的获取方式不同：

* Python： `operator.Context.lambda_ctx.lane` 中携带环境标识。
* Go： `context.Context` 中携带环境标识。

关于算子内部调用下游服务的更多信息，请参考 [计算平台函数 PPE 测试使用指南](https://bytedance.feishu.cn/wiki/wikcnFaCWFpniU7RqbW9wc12ALb)。
### 触发测试
您可以通过以下两种方式进行测试。

* HTTP 方式
   在请求头中添加 `x-tt-env`，值为步骤一中配置的环境标识。
* Go SDK 方式
   在 context 中添加 `K_ENV`，值为步骤一种配置的环境标识。


