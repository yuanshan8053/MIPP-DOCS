当您使用 MIPP 平台提供的流水线原子搭建自定义流水线时，如果遇到问题，建议先根据[自建 Bits 流水线](/fgy8hcby/zqnl7zag)检查您的使用方法是否正确。
## 工作流或算子业务版本升级失败，提示 “releaseId not match”
### 现象
原子执行失败，错误信息中包含`releaseId not match`。
### 可能原因
`release_id` 参数配置错误。
### 解决方案
确保传入正确的 `release_id` 取值。详见 [Deployment 升级原子](/fgy8hcby/zqnl7zag)。
![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/86ee8e669446442c8bfb547c9568f739~tplv-goo7wpa0wc-image.image)
## 工作流或算子回滚失败
### 现象
流水线级回滚操作执行失败并报错。
### 可能原因
回滚操作在某些场景下可能会失败。
### 解决方案

1. 单击流水线上的**回滚**，重试回滚操作。
2. 如果重试后仍失败，可直接跳至下一步快速解决问题，或判断是否属于以下不支持在流水线回滚的场景。
   * 如果业务版本升级过程在子流水线中，但在父流水线触发回滚，则子流水线的回滚会失败。
   * 同一流水线中，如果存在多个非嵌套的业务版本升级节点，则无法回滚全部升级节点。
   如果属于以上场景，可选择以下任一方式：
   * 进行手动回滚，详见下一步。
   * 自定义回滚流水线，基于 `rolling_rollback` 参数，在需要回滚时由用户主动触发该回滚流水线。有关 `rolling_rollback` 参数，详见 [Deployment 升级原子](/fgy8hcby/zqnl7zag)。
3. 对于不支持在流水线回滚的场景，可以完成以下操作：
   1. 登录 [MIPP 平台](https://cloud.bytedance.net/mipp/domains?_clu=default&_idc=lf&x-resource-account=public&x-bc-region-id=bytedance&x-bc-vregion=China-North&x-bc-vdc=http&domainId=prodia_test)。
   2. 进入指定空间。详见[进入空间](/fgy8hcby/zjyno4wn)。
   3. 在以下页面 **ROLLING** 状态业务版本的右侧，单击**详情**，进入**工单详情**页面。
      * 代码编排工作流：工作流 > 代码编排 > 版本管理 > 业务版本升级工单
      * 可视化编排工作流：工作流 > 可视化编排 > Deployments > Tickets
      * 算子：算子管理 > 版本管理 > 业务版本升级工单
   4. 单击**回滚**。
      ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/0e6e9c5f2e6740388edb4d23c932d393~tplv-goo7wpa0wc-image.image)





