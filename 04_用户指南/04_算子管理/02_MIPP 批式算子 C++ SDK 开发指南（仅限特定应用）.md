C++ SDK **不是** MIPP 算子开发的首选 SDK。它只提供最基础的任务生命周期管理，**不包含** Python/Go SDK 中丰富的高级封装（如一键上传/下载云存储文件）。

* **如果您是首次接入 MIPP 或开发常规算子**：请务必返回阅读主教程 [MIPP 批式算子开发指南 (Python / Golang)](/fgy8hcby/qzecgd0q)，并优先使用 Python 或 Golang SDK。
* **如果您确实需要使用 C++ SDK**：请确保您已与 MIPP 团队充分沟通了您的特殊业务需求，并了解底层 Lambda 运行时的文件管理机制。

本指南专为已确认需要使用 C++ SDK 的开发者编写。 重点内容包括：

* 如何编写任务处理程序（task handler）
* 如何使用 `TaskContext` 管理底层目录
* 如何使用 `ctx.logger` 正确记录日志
* 常见错误

本指南不解释运行时（runtime）的内部机制。
## 快速开始
在此处查看示例算子：[test-cpp-mipp-operator](https://code.byted.org/videoarch/test-cpp-mipp-operator) 这是稳定的 blade 依赖分支：
```Plain Text
'videoarch/mipp-sdk-cpp:v1.1@//mipp-sdk-cpp:mipp-sdk-cpp'
```

SDK 的入口点是任务处理程序（task handler）：
```Plain Text
#include "mipp/runtime.h"

mipp::TaskResponse HandleTask(const mipp::TaskContext& ctx, const mipp::Json& input) {
  MIPP_CTX_INFO(ctx, "starting task_id={}", ctx.task_id);

  mipp::Json out;
  out["ok"] = true;
  out["task_id"] = ctx.task_id;
  out["input"] = input;

  return mipp::TaskResponse::Success(std::move(out));
}

int main(int argc, char** argv) {
  return mipp::RunHandler(argc, argv, HandleTask);
}
```

## 任务处理程序（Task handler）
你的任务处理程序具有以下形式：
```Plain Text
mipp::TaskResponse HandleTask(const mipp::TaskContext& ctx, const mipp::Json& input)
```

参数：

* `ctx`：当前任务的元数据
* `input`：解码后的任务输入，格式为 JSON

返回值：

* 成功时返回 `mipp::TaskResponse::Success(payload)`
   * Payload 也是 JSON。
* 失败时返回 `mipp::TaskResponse::Failure(code, message)`

### 成功响应
使用方法：
```Plain Text
return mipp::TaskResponse::Success(std::move(out));
```

注意：

* payload 应该是一个 JSON 值
* 运行时会将其序列化，用于 HTTP 响应和 `task_output.json`

### 任务输入约定

* **对于 SDK 用户：** 目前仅支持 JSON 输入，请勿在 MIPP 平台中选择 protobuf 或 json2 输入。 如果 `encoding != 1`（即非 JSON），运行时将返回明确的错误。
* **对于 MIPP 团队（与 SDK 用户无关）：** 运行时期望任务输入是一个 Prodia 信封 JSON 对象。 在调用你的 `TaskHandler` 之前，`blobs[0]` 会被 base64 解码并解析为 JSON。 运行时目前强制要求：
   * `encoding` 必须为 `1`
   * `blobs` 必须是长度为 `1` 的数组
   * `invoke_type` 必须为 `0` 或 `1`
   * 在异步/Prodia 模式下，必须存在 `task_token`
   * 在异步/Prodia 模式下，必须存在 `prodia_server.psm` 和 `prodia_server.idc`

### 失败响应
使用方法：
```Plain Text
return mipp::TaskResponse::Failure(4123, "invalid input");
```

注意：

* 使用非零的错误码
* 运行时会将该任务视为失败

## TaskContext
在你的任务中，只能使用 `ctx.work_dir`、`ctx.temp_dir` 或 `ctx.share_dir` 来存储文件。 原因在于这些路径会被回收。 如果你不使用这些目录，可能会导致底层 LAMBDA 机器上的磁盘存储泄漏。 
最佳实践：

* 如果文件仅在当前任务中使用，请将其写入 `temp_dir`
* 如果文件用作缓存，或者你希望此任务写入且下一个任务有机会读取和写入 `share_dir`，函数开发者需要自行设计任务间的并发读写、文件清理等逻辑。
* 其他情况请写入 `temp_dir`

不能假设写入的文件不会丢失。如果有类似需求，建议将它们写入 TOS 等远程存储中。 有关更多信息，请阅读关于 Lambda 运行时的文档：[容器化改造（for 函数开发者）](https://bytedance.larkoffice.com/docx/RM89dVu6Vo7gXkxbFjpcHeMjnTc#doxcnymxhvoiGbiN5qojLD5l8bd)。

`TaskContext` 包含当前任务的元数据。 你会用到的常见字段：

* `ctx.task_id`
* `ctx.log_id`
* `ctx.lane`
* `ctx.temp_dir`
* `ctx.share_dir`
* `ctx.work_dir`
* `ctx.devices`
* `ctx.resource`
* `ctx.logger`

关于目录的说明：

* `ctx.temp_dir`
   * 每个任务都会有一个独立的 `temp_dir`
   * 这个临时目录的生命周期在任务完成时结束，任务结束后该目录会被清空
   * 如果写入的文件仅在任务生命周期内使用，例如一些中间结果，可以将文件写入 `temp_dir`
* `ctx.share_dir`
   * 此目录对同名函数的所有任务可见
   * 函数开发者应自行管理此目录，包括清理和避免并发读写的冲突
   * 由于运维原因，此目录可能会在某个任务完成后被清理，因此函数不能假设该目录会持久存在
   * 如果写入的文件旨在跨任务生命周期使用，例如作为任务间的缓存，可以将其写入 `share_dir`
* `ctx.work_dir`
   * 类似于 `ctx.temp_dir`，但它会在任务完成 72 小时后被清除

不应直接使用 `ctx.logger`。请利用宏。如果直接使用它，你的日志中将丢失代码行信息。
由于任务可以在同一进程上执行（在 pool 模式下），如果你有任何第三方依赖项将日志记录到 `stdout` 或 `stderr`，那么跨任务的日志行为可能会出现异常。

典型用途：

* 在业务逻辑或输出中包含 `task_id`
* 读取资源/设备提示（hints）
* 将数据写入 `temp_dir` 或 `work_dir` 等
* 通过 SDK 宏经由 `ctx` 记录日志

## 日志记录
### 使用 SDK 日志宏
推荐做法：
```Plain Text
MIPP_CTX_INFO(ctx, "task started task_id={}", ctx.task_id);
MIPP_CTX_DEBUG(ctx, "input={}", input.dump());
MIPP_CTX_WARN(ctx, "slow path enabled");
MIPP_CTX_ERROR(ctx, "failed code={} reason={}", code, reason);
```

原因：

* 日志会自动路由到当前任务
* 会为你捕获文件和行号
* 日志还包含任务元数据，例如 `log_id`

这些宏同时支持：

* 纯文本消息
* 带有 `{}` 占位符的 fmt 风格格式化

示例：
```Plain Text
MIPP_CTX_INFO(ctx, "hello");
MIPP_CTX_INFO(ctx, "task_id={} lane={}", ctx.task_id, ctx.lane);
```

### 不要使用 std::cout / std::cerr 构建日志
避免这样做：
```Plain Text
std::cout << "hello\n";
std::cerr << "error\n";
```

原因：

* 它们是进程级别的流
* 日志可能会与运行时日志或其他任务的日志混合在一起
* 你会丢失任务元数据和源码位置信息

### 除非你确实需要，否则不要直接调用 ctx.logger.info(...)
优先使用宏，而不是直接调用 logger。
推荐做法：
```Plain Text
MIPP_CTX_INFO(ctx, "task_id={}", ctx.task_id);
```

不太推荐的做法：
```Plain Text
ctx.logger.info("task_id=" + ctx.task_id);
```

原因：

* 宏会捕获用户调用处的文件和行号
* 直接调用不会自动捕获该调用处的信息

### 任务日志去向
任务日志会被写入当前任务目录：

* `<work_dir>/stdout`
* `<work_dir>/stderr`

严重性（Severity）行为：

* `info` / `debug` / `trace` 输出到 `stdout`
* `warn` / `error` / `critical` 也会输出到 `stderr`

任务日志还会发送到可搜索的 streamlog 中。
### 日志级别
最低输出级别由以下环境变量控制：
```Plain Text
LAMBDA_ENV_LOG_LEVEL
```

取值：
| 取值 | 日志级别 |
| --- | --- |
| 0 | trace |
| 1 | debug |
| 2 | info (默认) |
| 3 | notice |
| 4 | warn |
| 5 | error |
| 6 | fatal |
## 查询处理程序（Query handlers）
如果你的算子支持在任务运行时进行查询，请注册一个查询处理程序：
```Plain Text
mipp::QueryResponse HandleStatus(const mipp::TaskContext& ctx, const mipp::Json& arg) {
  MIPP_CTX_INFO(ctx, "status query received task_id={}", ctx.task_id);

  mipp::Json out;
  out["task_id"] = ctx.task_id;
  out["status"] = "running";
  out["arg"] = arg;
  return mipp::QueryResponse::Success(std::move(out));
}
```

在运行时（runtime）上注册它：
```Plain Text
mipp::Runtime rt;
rt.SetTaskHandler(HandleTask);
rt.SetQueryHandler("status", HandleStatus);
return rt.Run(argc, argv);
```

注意：

* 查询处理程序接收相同结构的 `TaskContext`
* 在那里也请使用相同的日志宏
* 查询支持是可选的
* 同步模式仍然可以使用查询处理程序；Prodia 不是必需的

## 避免问题的关键信息
### ctx 是任务作用域的
`TaskContext` 属于一次任务调用。 这意味着：

* 请使用提供给你的 `ctx`
* 不要复用其他任务的上下文

### 传递 ctx 或 ctx.logger 是可以的
传递以下内容是安全的：

* `ctx`
* `ctx.logger`

如果你需要，可以将它们传递给同一任务中的辅助函数（helpers）或工作线程。 示例：
```Plain Text
auto logger = ctx.logger;
std::thread t([logger]() {
  logger.info("background work");
});
```

尽管如此，在普通的处理程序代码中，推荐的风格仍然是：
```Plain Text
MIPP_CTX_INFO(ctx, "...");
```

源码位置来自宏的调用处 如果你希望日志行指向你的代码，请在用户调用处使用宏：
```Plain Text
MIPP_CTX_INFO(ctx, "hello");
```

如果你通过另一个包装函数记录日志，源码位置可能会指向该包装函数。
### TaskContext 不应被修改，或变成全局状态
* 将 `ctx` 中的字段视为任务元数据和路径。它不应被修改，因为它是由 Lambda 运行时专门为当前任务生成的。
* **不要将 ctx 存储为某种类型的全局状态。**
   * `ctx` 是特定于当前任务的。
   * 在某些 Lambda 运行时模式下，多个任务将在单个进程中作为独立线程运行，这意味着如果你将 ctx 存储为全局状态，可能会遇到棘手的 bug，或者跨任务的状态泄漏。

## 建议的风格
良好的模式：
```Plain Text
mipp::TaskResponse HandleTask(const mipp::TaskContext& ctx, const mipp::Json& input) {
  MIPP_CTX_INFO(ctx, "task started task_id={}", ctx.task_id);

  if (!input.is_object()) {
    MIPP_CTX_ERROR(ctx, "input must be a json object");
    return mipp::TaskResponse::Failure(4001, "input must be a json object");
  }

  mipp::Json out;
  out["task_id"] = ctx.task_id;
  out["lane"] = ctx.lane;
  out["ok"] = true;

  MIPP_CTX_INFO(ctx, "task completed task_id={}", ctx.task_id);
  return mipp::TaskResponse::Success(std::move(out));
}
```

## 发布算子
需要注意的是，C++ 运行时是一个较新且专用的功能，因此前端界面尚未完全支持。目前暂无 `C++` 运行时选项。作为替代方案，我们复用了 `Golang` 选项，请在配置时选择 `Golang`。 您可以参考已创建的示例算子：
https://cloud-boe.bytedance.net/mipp/operators/operator_details?name=prodia_test%2Fcpp_runtime_test&domainId=prodia_test&type=Type_BATCH&x-resource-account=boe&x-bc-region-id=bytedance&x-bc-vregion=China-BOE&x-bc-vdc=http
**操作步骤**

1. 前往 MIPP 平台的 **算子管理** 页面，并选择 **创建算子**。
2. 在 **基本信息** 标签页中：
   1. 选择 **批式算子**。
   2. 填写您的业务特定信息。 
      注意：`psm` 字段尚未完全支持，因此 PSM 可能会默认使用 `toutiao.videoarch.order`。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/10141e589fc747768baf88c25fc424c9~tplv-goo7wpa0wc-image.image)
2. 在 **初始化版本** 标签页中：
   * Scm 主仓库：选择您的代码仓库/版本。
   * **Runtime**：（运行时）**必须选择** **golang**。
   * EntryPath：您的 C++ 二进制文件路径。
   * Handler：可以填入任意值，C++ 运行时不会使用该字段。
   * FuncBaseImage：您应该根据需求以及二进制文件是否使用操作系统库来选择正确的镜像。
   * FuncLoadPath：部署路径。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/b6066dc319454e5ea2a5dcb487e3c31c~tplv-goo7wpa0wc-image.image)
3. 您可以忽略 **输入输出** 标签页，并根据需要配置其他标签页。
   完成后，您可以使用以下标签页构建新版本并调试您的算子：
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/bdc2d9713e694f9ea96f3f5a1b305113~tplv-goo7wpa0wc-image.image)


## 总结
如果你只需记住几件事：

* 在任务处理程序（task handler）中编写你的逻辑
* 使用 `TaskContext` 获取任务元数据和路径
* 你可能需要使用 `TaskContext.temp_dir`
* 使用 `MIPP_CTX_*` 宏记录日志，而不是 `std::cout`
* 返回 `TaskResponse::Success(...)` 或 `TaskResponse::Failure(...)`
* 仅当你的算子需要时才使用查询处理程序（query handlers）
* 必须使用 Golang 运行时。


