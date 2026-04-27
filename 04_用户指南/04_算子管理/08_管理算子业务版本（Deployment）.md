MIPP 平台支持通过业务版本（Deployment）对算子进行滚动升级、回滚等操作，从而保障业务的稳定性和灵活性。您可以使用 `name` 和 `env` 来区分不同环境（如 PPE 测试、生产环境）的业务版本。创建算子后，MIPP 平台会自动为该算子创建一个版本为 1 的默认业务版本，该版本对应生产环境（`name=default` 且 `env=prod`）。本文介绍如何创建、升级业务版本等相关操作。
## 前提条件

* 已创建算子。详见[创建算子](/fgy8hcby/5c7cxw9r)。
* 对空间具有空间开发或空间所有者权限。详见[权限管理](/fgy8hcby/osasvn2u)。

## 操作步骤

1. 登录 [MIPP 平台](https://cloud.bytedance.net/mipp/domains?_clu=default&_idc=lf&x-resource-account=public&x-bc-region-id=bytedance&x-bc-vregion=China-North&x-bc-vdc=http&domainId=prodia_test)。
2. 进入指定空间。详见[空间管理](/fgy8hcby/zjyno4wn)。
3. 在**算子管理**页面，单击算子右侧的**查看**。
4. 单击**版本管理** > **业务版本管理**页签。
5. 您可以完成以下操作。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/535ba93179e84be8b8c4c57fb63b64ef~tplv-goo7wpa0wc-image.image)
   * 创建业务版本：单击**创建**，完成以下配置，将算子版本应用于开发、测试、生产等不同环境。
      ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/4ad62e09b296414095f47fbc7b6f3355~tplv-goo7wpa0wc-image.image)
      | 配置项 | 说明 |
      | --- | --- |
      | Name | 业务版本名称。 |
      | Env | 业务版本环境标识。 |
      | Description | 业务版本相关说明。 |
      | VRegion | 选择业务版本区域。 |
      | OperatorTypeId | 待绑定业务版本的算子版本。 |
   * 升级业务版本：升级业务版本并绑定指定算子版本，实现算子的滚动升级。详见步骤三：[升级算子业务版本](https://arcosite.bytedance.net/sites/1757909194945/68c790dd25484e051d36a3b2/editor/68f4fb7bc70c8d04db26f5c4/?docLang=zh&bv=68c790dd25484e051d36a3ba#793ac5a0)。
   * 删除业务版本：如果不再使用某个业务版本，单击**删除**并完成以下操作。
      **请谨慎操作**，务必确保当前业务版本已无业务使用。

      ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/682d27c93f6c49ebaf892da419d519ed~tplv-goo7wpa0wc-image.image)
      1. 在弹出的二次确认对话框中，单击**确定**。
      2. 在弹出的**工单详情**页面，查看变更内容。
         ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/763c36a293e64848a3bd70198a928fcc~tplv-goo7wpa0wc-image.image)
      3. 根据变更情况，单击**工单流程**页签下的**通过**或**不通过**。
         ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/5ec500b1244441a2b051cb121397d565~tplv-goo7wpa0wc-image.image)
         仅具有空间开发或空间所有者权限的用户支持审批该变更工单。如果当前变更的算子所在的服务树节点上存在正在生效的强制“二次审批”策略，则变更发起人不可自行审批该变更工单，必须由其他用户审批，或申请逃逸或白名单。

      4. 审批通过后，单击 **Confirm** 再次确认，即可成功删除业务版本。
         ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/872553e4707849c0bdcb18bd5c7041c5~tplv-goo7wpa0wc-image.image)
         在单击 **Confirm** 之前，您可以随时单击右上方的**取消**，撤销本次删除。

   * 更新业务版本配置：单击**更新** > **更多配置**。在弹出的**更多配置**对话框中，您可以**更新业务版本描述，或新增同步配置、镜像预热或异步预留**，以缓解算子任务的冷启动问题等。在**新增同步配置、镜像预热或异步预留前，请联系 Oncall 进行咨询**。
      仅创建算子后默认生成的 `default` 业务版本支持更新配置。

6. （可选）在升级或删除业务版本时，您可以在**版本管理** > **业务版本升级工单**页签下，查看指定业务版本的变更历史。支持根据操作和状态进行筛选。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/65042ac013e841b8b7d2ac1bcaadaebb~tplv-goo7wpa0wc-image.image)
   单击**详情**，即可进入**工单详情**页面，查看变更详情等。
