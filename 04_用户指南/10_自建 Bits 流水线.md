MIPP 平台提供了一系列流水线原子（Bits 原子服务），供您自行搭建符合业务流程的 Bits 流水线，实现构建、升级算子或代码工作流等。本文提供各类原子的使用文档以及如何基于模板创建流水线。
确保线上发布满足各业务线的发布合规性，避免触发低级事故。

## 使用场景

* 在一条流水线中，升级多个区域的算子或代码工作流。
* 为复杂的业务流程定制流水线，例如增加回归测试、质检、多阶段审批卡点，或实现 PPE 环境发布、快速回滚等功能。

## 原子
MIPP 平台提供以下流水线原子，供您在流水线中按需编排。
* 原子在 Bits 的 RoW、EU-TTP 和 US-TTP 站点均可用。
* 原子已公布到原子市场中，无需申请，可直接使用。

### Workflow 构建原子
该原子用于创建代码工作流版本。参数配置等具体参考[使用文档](https://bytedance.sg.larkoffice.com/docx/Hsl0dErkKoS8FGxhMXkcEjkwnjd)。
### Operator 构建原子
该原子用于创建算子版本。参数配置等具体参考[使用文档](https://bytedance.sg.larkoffice.com/docx/O5Q9dZbyPoUhUmxZUVlcDgLwnPb)。
### Deployment 升级原子
该原子用于代码工作流、算子的业务版本升级。参数配置等具体参考[使用文档](https://bytedance.sg.larkoffice.com/docx/V6F7dBMyzog0hJxmwIscfJtgnse)。
### 非 prod Deployment 删除原子
该原子用于删除 env != prod 的业务版本。参数配置等具体参考[使用文档](https://bytedance.sg.larkoffice.com/docx/CY0vdZApqoBRK3xl9OEcjbbDnnf)。
## 基于模板自建流水线
MIPP 在 Bits 平台 `MIPP Demo` 空间内提供了以下使用场景的流水线模板。您可以联系 Oncall，将模板复制到您的Bits 空间下，并直接创建流水线或按需修改模板后再创建流水线。
| 模板 | 说明 |
| --- | --- |
| * Workflow 单区域构建+发布模板 <br> * Workflow EU-TTP 构建+发布模板 <br> * Workflow US-TTP 构建+发布模板 | 用于在单个区域内构建代码工作流的新版本，并完成业务版本升级 |
| * Operator 单区域构建+发布模板 <br> * Operator EU-TTP 构建+发布模板 <br> * Operator US-TTP 构建+发布模板 | 用于在单个区域内构建算子的新版本，并完成业务版本升级 |
| * Workflow Deployment 单区域发布模板 <br> * Workflow Deployment EU-TTP 发布模板 <br> * Workflow Deployment US-TTP 发布模板 | 用于在单个区域内升级指定代码工作流的业务版本 |
| * Operator Deployment 单区域发布模板 <br> * Operator Deployment EU-TTP 发布模板 <br> * Operator Deployment US-TTP 发布模板 | 用于在单个区域内升级指定算子的业务版本 |
| * 非 prod Deployment 删除模板 <br> * EU-TTP 非 prod Deployment 删除模板 <br> * US-TTP 非 prod Deployment 删除模板 | 用于删除指定的且 env != prod 的业务版本（ppe 业务版本） <br>  |
### **示例1：创建流水线**
此处以 Workflow 单区域构建+发布模板 为例，介绍如何创建并编辑流水线，从而在单个区域内构建、发布代码工作流。

1. 联系 Oncall，将模板复制到您的 Bits 空间下。
2. 在模板详情页，单击**创建流水线**。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/520d1ae0025d494a8443f666af1c4643~tplv-goo7wpa0wc-image.image)
3. 按需填入 **custom.template.workflow_name**，即代码工作流名称，并单击**确定**。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/5592f3121f554d2b84d235f7505ca97a~tplv-goo7wpa0wc-image.image)


流水线创建成功后，可按需对流水线做额外更新，例如配置自动化回归测试计划等。
### 示例 2：对业务版本的升级做回滚
此处以 Operator Deployment 单区域发布模板 为例，介绍在生成的流水线中，如何在业务版本升级期间，回滚业务版本绑定的算子或工作流版本。
* 目前仅支持对 **流水线中只有一个业务版本升级** 的流水线做回滚，多个业务版本同时升级的流水线暂不支持回滚。
* 目前**不支持**将业务版本升级过程放在子流水线中使用然后从父流水线触发回滚（子流水线的回滚会失败）。
* 回滚有效的时间窗口是 48h，原子执行超过 48h 后，回滚操作会失败，这种情况下，可至 MIPP 平台对应的变更工单详情页，手动点击回滚。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/96245bc290cd43ceb1bf4cf22f962828~tplv-goo7wpa0wc-image.image)


1. 在流水线的第一个 Deployment 升级节点的高级设置中，打开**是否监听流水线回滚**开关。
   由于回滚操作是为了重置业务版本的 Rolling 状态，而状态重置只需要执行一次即可，因此只需打开第一个 Deployment 升级节点的**是否监听流水线回滚**开关。

   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/21a21ad7c72b4ec1884621c62bd6a901~tplv-goo7wpa0wc-image.image)
2. 在流量调整期间，即业务版本状态为 Rolling 时，可单击**回滚**，进入回滚流水线。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/4eeab93d4d4a4e6dbb35bec1ce5ead40~tplv-goo7wpa0wc-image.image)
3. 回滚流水线仅包括一个原子节点。等待回滚完成。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/13731296616641878f4c87fd7fe4ae15~tplv-goo7wpa0wc-image.image)
4. 回滚至原版本后，会显示完成提示。单击右侧的 **Got it, continue**，完成此次回滚。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/7db5b15334b94c02b52ae747aed0b4ae~tplv-goo7wpa0wc-image.image)


如果在完成流量调整后，即业务状版本不再为 Rolling 状态时，单击**回滚**，则会展示相关提示，表示无法通过该方式直接回滚，必须重新发起业务版本升级流水线。
![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/92b432ea09d143d9a12e9b29e48dd570~tplv-goo7wpa0wc-image.image)
## 常见问题
[自建 Bits 流水线相关问题](/fgy8hcby/fopdazkk)
### 
