MIPP 平台支持通过业务版本（Deployment）对工作流进行滚动升级、回滚等操作，从而保障业务的稳定性和灵活性。您可以使用 `name` 和 `env` 来区分不同环境（如 PPE 测试、生产环境）的业务版本。创建工作流后，MIPP 平台会自动为该工作流创建一个版本为 1 的默认业务版本，该版本对应生产环境（`name=default` 且 `env=prod`）。本文介绍如何创建、升级业务版本等相关操作。
## 前提条件

* 已创建工作流。详见[创建工作流](/fgy8hcby/nz59q15h)。
* 对空间具有空间开发或空间所有者权限。详见[权限管理](/fgy8hcby/osasvn2u)。

## 操作步骤

1. 登录 [MIPP 平台](https://cloud.bytedance.net/mipp/domains?_clu=default&_idc=lf&x-resource-account=public&x-bc-region-id=bytedance&x-bc-vregion=China-North&x-bc-vdc=http&domainId=prodia_test)。
2. 进入指定空间。详见[空间管理](/fgy8hcby/zjyno4wn)。
3. 在**工作流管理** > **代码编排**页面，单击工作流右侧的**查看**。
4. 单击**版本管理** > **业务版本管理**页签。
5. 您可以完成以下操作。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/20766415cf4e4e07b90806f5ed8c7649~tplv-goo7wpa0wc-image.image)
   * 创建业务版本：单击**创建**，在弹出的对话框中完成以下配置，并单击**确定**。
      ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/e00e4ec79a3645868e667373045a7007~tplv-goo7wpa0wc-image.image)
      | 配置项 | 说明 |
      | --- | --- |
      | Name | 业务版本名称。 |
      | Env | 业务版本环境标识。 |
      | Description | 业务版本相关说明。 |
      | VRegion | 业务版本区域。 |
      | WorkflowTypeId | 待绑定业务版本的工作流版本。 |
   * 升级业务版本：升级业务版本绑定指定工作流版本，实现工作流的滚动升级。详见[步骤三：升级工作流业务版本](/fgy8hcby/ysh4kn5g)。
   * 删除业务版本：如果不再使用某个业务版本，单击**删除**并完成以下操作。
      ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/c3a92be6986c482a8a22bdd3c6c0d742~tplv-goo7wpa0wc-image.image)
      1. 在弹出的二次确认对话框中，单击**确定**。
      2. 在弹出的**工单详情**页面，查看变更内容。
         ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/de1df6b2b67f4fa19b653b79674c9911~tplv-goo7wpa0wc-image.image)
      3. 根据变更情况，单击**工单流程**页签下的**通过**或**不通过**。
         ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/0c939801c128488297699edbdcc1de7b~tplv-goo7wpa0wc-image.image)
         仅具有空间开发或空间所有者权限的用户支持审批该变更工单。如果当前变更的工作流所在的服务树节点上存在正在生效的强制“二次审批”策略，则变更发起人不可自行审批该变更工单，必须由其他用户审批，或申请逃逸或白名单。

      4. 审批完成后，单击 **Confirm** 再次确认，即可成功删除工作流业务版本。
         ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/a80a56447ab6481183c5c142b382fccd~tplv-goo7wpa0wc-image.image)
         在单击 **Confirm** 之前，您可以随时单击右上方的**取消**，撤销本次删除。

   * 更新 Replicas：单击**更多** > **更新 Replicas**，实现动态扩缩容。详见[通过配置 Replicas 实现动态扩缩容](/fgy8hcby/ftjk2qv9)。
6. （可选）在升级或删除业务版本时，您可以在**版本管理** > **业务版本升级工单**页签下，查看指定业务版本的变更历史。支持根据操作和状态进行筛选。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/2f925489128242e5998df3f67ef47a0d~tplv-goo7wpa0wc-image.image)
   单击**详情**，即可进入**工单详情**页面，查看变更详情等。


