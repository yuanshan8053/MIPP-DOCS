批量处理任务的结果会写入 Hive 表 [mediaapps_default.pbatch_results_new](https://data.bytedance.net/coral/datamap/detail?groupName=default&qualifiedName=HiveTable%3A%2F%2F%2Fmediaapps_default%2Fpbatch_results_new%400#group=default)，您可以使用 Hive SQL 进行数据查询。
#### 权限申请
可以申请行级读取权限。请根据业务所在的 MIPP 空间 ID（例如 `prodia_test`）申请对应数据的读取权限。
#### 查询示例
结果表使用 `date` 作为分区键。一个批量任务的所有结果都存储在任务提交日期对应的分区中。例如，一个 `batch_id` 为 `20250306:7478250214122557747` 的任务于 `2025-03-06` 提交，即使该任务持续运行多日，其所有结果数据都位于 `date='20250306'` 分区。
```SQL
SELECT  *
FROM    mediaapps_default.pbatch_results_new
WHERE   batch_id = '20250306:7478250214122557747' and date = '20250306'
AND     domain_id = 'prodia_test'
```

#### 结果字段说明

* **state**: 
   * `JOB_ITEM_STATE_SUBMITTED`: 已提交至 MIPP，MIPP 正在处理中。该状态对应 MIPP 中的 `Pending` 或 `Running` 状态。
   * `JOB_ITEM_STATE_CLOSED`: 执行完成。
* **status**: 工作流或算子 handler 的执行错误反馈。如果 handler 无报错（返回 nil error）时 ，`status` 字段的值通常为 `{"code":0,"message":"OK","details":[]}`。
* **output**: 输出的 JSON 对象。
