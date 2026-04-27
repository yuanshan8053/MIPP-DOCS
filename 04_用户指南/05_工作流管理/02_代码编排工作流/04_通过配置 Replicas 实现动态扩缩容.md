MIPP 平台基于容器环境运行您的工作流代码，并根据工作流版本的实时流量动态调整 Replicas（即 Pod/Container 副本数），实现资源的弹性分配和动态扩缩容，从而提高资源利用率。本文介绍如何配置工作流版本的最小和最大 Replicas 数量。
在 MIPP 平台代码编排工作流运行环境中，Pod/Container 是最小运行单元，Replicas 表示同时运行的副本数量。MIPP 平台通过调整最小和最大 Replicas 解决特殊场景下冷启动延迟损耗等问题。

## 使用场景
MIPP 平台根据工作流版本的实时流量，动态调整其 Replicas 的数量。此过程在流量突增时会产生一定的冷启动延迟。

* 持续无流量时，平台将工作流版本的 Replicas 数量缩减至零，节省资源。
* 有流量时，平台将以秒级速度动态扩容 Pod，以处理请求。

虽然上述默认逻辑能够有效节省资源，但冷启动延迟可能不满足某些业务场景的需求。如果您遇到以下情况，可以为工作流业务版本手动配置 Replicas 数量：

* 工作流版本没有持续流量，但业务上无法接受流量突增时、扩缩容带来的秒级冷启动延迟。
* 对于高优先级或需要重点保障（如春节活动期间）的场景，需要长期预留固定的 Pod 数量，以防在极端情况下因与其他工作流争抢资源而无法正常启动。

## 前提条件

* 已创建工作流。详见[创建工作流](/fgy8hcby/nz59q15h)。
* 对空间具有空间开发或空间所有者权限。详见[权限管理](/fgy8hcby/osasvn2u)。

## 操作步骤

1. 登录 [MIPP 平台](https://cloud.bytedance.net/mipp/domains?_clu=default&_idc=lf&x-resource-account=public&x-bc-region-id=bytedance&x-bc-vregion=China-North&x-bc-vdc=http&domainId=prodia_test)。
2. 进入指定空间。详见[空间管理](/fgy8hcby/zjyno4wn)。
3. 在**工作流管理** > **代码编排**页面，单击工作流右侧的**查看**。
4. 在**版本管理** > **业务版本管理**页签下指定业务版本的右侧，单击**更多** > **更新Replicas**。 
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/83f54008b3604a998ac1578b0680c61a~tplv-goo7wpa0wc-image.image)
5. 在弹窗中，完成以下配置，并单击**确定**。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/dfa7e9c486634425b257222c5c638ecc~tplv-goo7wpa0wc-image.image)
   * **Description**：本次业务版本变更的说明。
   * **Min** **Replicas**：为当前业务版本对应的工作流版本预留的最小 Replicas 数量。您可参考**监控**页签下当前区域的实例数量，或联系 Oncall 进行评估。
   * **Max** **Replicas**：为当前业务版本对应的工作流版本预留的最大 Replicas 数量。若设置为 `0`，表示使用系统默认的最大数量限制。
6. 提交表单后，联系对应的审批人进行审批，并提供充分的业务背景。


此配置在业务版本升级时仍然有效，会自动应用于新的工作流版本。例如，**Min** **Replicas** 设置为 1，滚动升级版本 2 至版本 3（比例 2:3 = 10%：90%），MIPP 会为版本 2 和 3 分别预留 1 个实例（replicas 数量向上取整）。当业务版本升级到版本 3 结束后，**Min Replicas 配置**对版本 2 失效，MIPP 会根据流量状况进行扩缩容（比如版本 2 没有流量后会将实例缩至 0）。


