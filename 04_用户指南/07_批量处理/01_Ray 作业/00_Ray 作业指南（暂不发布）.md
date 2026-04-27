在离线场景下进行超大批量的转码或推理是常见的业务需求。MIPP 批处理能力通过支持 Ray 作业，为这类大规模数据处理提供了高效的解决方案。您可以通过 MIPP SDK 将海量数据（如 Parquet 表格）的每一行映射为一个独立的任务，并通过 Ray 框架进行分布式并行处理。

---


## 🔴待确认事项

1. 关于任务配置项：
   1. TaskList 是什么？可选项从哪里来？需要前置配置吗？
   2. BaseImage 同上
   3. SCM Load Path 部署路径怎么理解？具体指什么的路径
2. 关于评审：
   1. 重点审核：”使用流程“、“SDK说明”、“通过 Hive 标查看任务执行结果”（适用于 Ray 作业吗）
   2. 描述确认：
      1. MIPP 传统的普通批量任务（基于 Prodia 引擎直接调度）
      2. 新创建的任务会显示在列表中，状态为 Running。列表中的 BatchId 是任务的唯一标识符，后续所有管理操作都将基于此 ID。（适用于 Ray 作业吗？BatchId 和 UserBatchId 区别是什么）


---


## 什么是 Ray 任务
Ray 任务是一种基于分布式计算框架 Ray 实现的批量处理作业。与 MIPP 传统的普通批量任务（基于 Prodia 引擎直接调度）相比，Ray 任务在设计理念和适用场景上有以下差异：

* 执行环境与资源控制：普通任务直接在 MIPP 托管的算子节点运行；Ray 任务运行在动态拉起的 Ray 集群上。您可以精确配置 Head 和 Worker 节点的资源，实现细粒度的分布式逻辑控制。
* 高吞吐与解耦设计：Ray 任务专为海量并发（十万级 QPS）设计。它引入了“提交”与“订阅”分离的架构，通过 Ray Actor 异步处理任务，避免了传统同步模式下的队首阻塞问题。
* 开发模式：您利用 Ray SDK 编写原生分布式代码，通过 Ray Dataset 自动完成大规模数据的读取、切片与并行分发，开发体验与原生 Ray 保持一致。

## 工作原理
### 运行模式：Local vs Remote
MIPP 的 Ray 作业支持两种运行模式，分别服务于开发周期中的不同阶段：

* **Local 模式**（本地模式）
   * 定位：用于逻辑调试与小样本测试。
   * 机制：任务在您的开发机（Devbox）或自建 Ray 集群上运行。MIPP 的核心执行组件（Workhorse）以进程形式在本地启动，模拟云端计算流程。
   * 工作流：本地数据读取 -> 本地函数执行 -> 单机/私有集群处理 -> 获取结果。
* **Remote 模式**（远端模式）
   * 定位：用于大规模生产环境处理。
   * 机制：任务通过 Ray 集群批量提交至 MIPP 平台，利用平台庞大的算子资源池异步进行调度和运行。任务提交后立即返回 `runID`，用于查询任务状态和结果。
   * 集群：支持 MIPP 内建 Ray 集群（自动拉起）或您自建集群。

### 任务状态与结果订阅
MIPP SDK 会将任务结果以 Ray 原生的方式写入到您注册的 Ray Dataset。您可以选择以下事件订阅方式：

* **实时订阅任务结果：​**先异步提交一个 Batch 中的每一个任务，然后在该 Batch Job 内同步依次等待每一个任务的结果，结果全部返回后才算任务执行完成，上述整个流程是一个 Ray Actor Task。
* **批式订阅任务结果：​**先通过 StartTask Actor 异步提交所有 Batch 中的所有任务，期间可能会被 MIPP 平台反压，同时存储所有任务的 runID 到新的 Dataset 中。等所有任务提交完毕后，执行 SubscribeTask Actor，读取 RunID Dataset，分批同步订阅每一个任务的运行结果，使用方式和 Ray 原生 Dataset 相同。

## 使用流程（Remote 模式）
本节引导您完成从数据准备到任务运行的完整闭环，实现在 MIPP 平台远程运行一个 Ray 批处理作业。
### 前置条件与准备工作

1. **数据准备**：
   * 将待处理的海量数据（如视频 URL、图片路径等）整理成 **Parquet 格式**。
   * 确保数据已上传至 **HDFS** 或 **TOS**，并且您具备数据读取权限。
2. **环境与权限**：
   * 准备好代码仓库（SCM），用来托管 Ray 处理脚本。
   * 确保您在 MIPP 目标空间拥有 `Job Executor` 权限。
3. **镜像准备**：
   使用平台提供的默认 Python 3.11 镜像，或根据业务需求准备包含特定依赖的自定义镜像。

### 执行步骤

1. **编写 Ray 处理脚本 (SDK)**：
   * 在 Python 脚本中导入 `mipp` 和 `ray`。
   * 使用 `ray.data.read_parquet()` 加载数据。
   * 定义处理函数，通过 `mipp.workflow()` 或 `start_task()` 提交流式工作流或算子任务。
   更多参考，请参见[SDK 开发指南](/fgy8hcby/gwaerxou)。
2. **控制台配置**：
   登录 MIPP 控制台，进入**批量处理**页面，新建 **Ray 作业**，配置集群资源（Head/Worker）、代码 SCM 信息及启动脚本等。具体操作，请参见[创建 Ray 作业](/fgy8hcby/gwaerxou)。
   提交作业后，MIPP 平台会自动拉起指定的 Ray 集群并运行您的脚本。
3. **结果订阅与产出**：
   SDK 自动处理子任务的状态订阅，并将结果汇总写回指定的存储介质（如 Hive 表或 Parquet 文件）。更多信息，请参见[查看任务详情](/fgy8hcby/gwaerxou)、[通过 Hive 表查看任务执行结果](/fgy8hcby/vm4mc5q2)。

## 控制台操作指南
### 创建 Ray 作业

1. 登录 MIPP 平台。
2. 在 **批量处理** 页面，点击 **新建**。
3. 在作业类型中选择 **Ray 作业**。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/a48e85dde7e347018f6a1db0164ac662~tplv-goo7wpa0wc-image.image)
4. 在 **Create Batch Job** 页面，参考下表完成配置。
   快速复用任务配置：
   如果需要创建一个与已有任务配置相同的作业，可以在任务列表中找到该任务，点击 **Actions** 列的 **Copy** 复制其 JSON 配置。然后在 **Create Batch Job** 页面点击 **导入数据/Import Data**，粘贴配置信息并确认。系统将自动填充所有参数。

   | 类别 | 配置项 | 说明 |
   | --- | --- | --- |
   | 队列与集群 | **Task List** | 执行任务所用的队列。 <br> 该参数与资源和调度策略相关，如有疑问请咨询 MIPP 团队。 |
   |  | **Cluster ID** | 输入个人集群 ID。示例：`user_sample_cluster`。  <br> 如果不填，则使用平台默认资源。 |
   |  | **Megatron Queue Name** | 输入个人 Megatron 队列名称。示例：`user_sample_queue`。  <br> 如果不填，则使用平台默认资源。 |
   | 代码配置 | **Scm 仓库** | 选择包含 Ray 处理脚本的 SCM 仓库。 |
   |  | **Scm 版本** | 选择 SCM 仓库的版本。 |
   |  | **SCM Load Path** | 输入部署路径。示例：`/opt/tiger/xxx`。 |
   | 运行环境 | **Runtime** | 选择运行时环境。可选项：**python3.5**、**python3.7**、**python3**。 <br> **python3** 兼容 3.x 版本（如 python3.11）。选择 **python3** 时，需要填写解释器路径。 <br>  |
   |  | **Runtime Binary Path** | （仅在运行时环境选择 **python3** 时必填）输入基础镜像的 Python 解释器路径。示例：`/usr/bin/python3`。 |
   |  | **Base Image** | 选择或输入基础镜像的名称。支持使用自定义镜像。 |
   |  | **Architecture** | 配置任务运行的架构。 可选项：**x86_64** 或 **aarch64**。 |
   |  | **Ray Boot Script** | 输入 Ray 作业的启动脚本。示例：`python /opt/tiger/my_scm_folder/main.py`。 |
   | Ray 集群配置 | **Ray Head Resource** | 设置 Ray Head 节点的资源。 <br>  <br> * **CPU**：设置 CPU 核数。 <br> * **Memory**：设置内存大小，单位为 GB。 |
   |  | **Ray Worker Resource** | 设置 Ray Worker 节点的资源。 <br>  <br> * **CPU**：设置 CPU 核数。 <br> * **Memory**：设置内存大小，单位为 GB。 |
   |  | **Number of Ray Workers** | 输入需要启动的 Ray Worker 节点的数量。 |
   |  | **Ray Parameters** | 以键值对的形式添加 Ray 相关参数。 |
   | 高级配置 | **Envs** | 以键值对的形式添加环境变量。 |
   |  | **Image Dependencies** | 配置镜像依赖。 <br>  <br> * **添加 scm 依赖**：需指定仓库名称、部署路径、仓库版本。 <br> * **添加 apt/pip 依赖**：需指定待安装的依赖包。 <br> * **添加 bmf 模块依赖**：需指定 bmf 模块名和版本。 <br> * **添加 bmf 文件依赖**：需指定 bmf 文件名、版本和部署路径。 |
   |  | **Container Resource** | 配置容器资源配置。选择容器的资源类型然后配置资源规格。 <br> 支持的资源包括：**CPU**、**GPU**、**GPU_V100**、**GPU_A10**、**GPU_L4**、**GPU_L20**、**GPU_L40S**、**GPU_H20**、**ARM**、**ARM_V2**、**ARM_V3**、**ARM_NATIVE**、**COMET_TRANSCODE**、**NPU_910B2**。 |
5. 点击 **确认** 提交作业配置。

新创建的任务会显示在列表中，状态为 **Running**。列表中的 BatchId 是任务的唯一标识符，后续所有管理操作都将基于此 ID。
### 查看任务详情
在任务列表中找到您的任务，点击 **Details** 即可查看任务详情。详情页分为 **Job Info** 和 **Progress** 两个页签。
#### Job Info（作业信息）
**Job Info** 页签展示了作业的基础元数据及完整的 Ray 配置信息：

* **基础信息**：包括 BatchId（全局唯一标识）、UserBatchId、ProcessType（固定为 RAY）、所属 Tasklist、作业状态、创建/更新时间以及操作人。
* **Ray 作业配置**：以 JSON 格式展示了该作业运行时的详细配置参数，包括：
   * **SCM 信息**：代码仓库地址及版本。
   * **环境配置**：运行时（Runtime）、解释器路径（Binary Path）、基础镜像、运行架构及环境变量（Envs）den。
   * **资源分配**：Ray Head 和 Worker 节点的资源规格（CPU、Memory）以及启动的 Worker 数量（nWorkers）。
   * **启动指令**：Ray Boot Script 启动脚本路径。
* **复制配置**：点击页面底部的 **Copy**，可以快速复制该作业的所有配置 JSON，方便在创建新任务时直接导入。

![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/5c8aa94d270b4867bb5435192f03ea94~tplv-goo7wpa0wc-image.image)
#### Progress（任务进度）
**Progress** 页签通过可视化的方式展示了 Ray 作业执行的四个阶段：

1. **PREPARE_DATA**（数据准备）：系统解析输入数据，并根据配置准备计算环境。
2. **TRIGGER_TASK**（触发任务）：Ray 集群被拉起，脚本开始运行并向平台高频提交子任务。
3. **WAIT_TO_FINISH**（等待完成）：系统持续追踪所有已提交子任务的状态，直至全部执行结束。
4. **POST_PROCESS**（后处理）：汇总所有子任务结果，并执行结果写回等清理工作。

点击左侧进度条中的任意阶段，右侧 **Step Info** 区域将展示该阶段的详细运行信息，例如状态、错误码、错误信息、时间戳等。
![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/ecf800c5b5764ed1950dfebee4013d43~tplv-goo7wpa0wc-image.image)
## SDK 开发指南
MIPP SDK 的使用分为两个逻辑层级：

* 调度层：利用 Ray 原生的 Dataset 能力进行海量数据的读取与分发。
* 执行层：在 Ray 的分布式节点中，通过 MIPP API 提交具体的计算任务（如算子、图任务或 Python 代码）。

### 使用方式（Ray + MIPP 组合使用）
以下示例展示了如何在 Ray 的分布式数据处理流中，通过 `mipp.workflow` 封装 MIPP 的计算能力。这是开发 Ray 批处理作业的标准模板。
```Python
import ray
from bytedance import mipp

def custom_transcode_fn(row: Dict[str, Any]) -> Dict[str, Any]:
    input = str(row.get("input", ""))
    output = str(row.get("output", ""))
    
    # Initialize mipp
    mipp.init()
    
    # Create a graph using the new API
    graph = mipp.Graph()

    # Add operator nodes using operator registry with configuration
    # Decoder with input path
    decoder_node = graph.add_operator('bmf-decoder', input_path=input)
    # Encoder with output path
    encoder_node = graph.add_operator('bmf-encoder',
                                      inputs=[decoder_node['video'], 
                                      decoder_node['audio']],
                                      output_path=output)
                                      
    return {}

ray.init()
ds = ray.data.read_parquet("input.parquet")
out_ds = mipp.workflow(ds, custom_transcode_fn, batch_size=100)
df = out_ds.to_pandas()
print(df.head())
```

### 初始化环境
在开始提交任务前，请先配置基础环境信息并初始化 SDK。
```Python
import os
import logging
from bytedance import mipp

# 1. 配置基础环境信息 (根据实际环境填写)
os.environ["MIPP_RUNNING_MODE"] = "remote"    # 必须是remote 才能走线上模式
os.environ["MIPP_IDC"] = "boe"
os.environ["MIPP_CLUSTER"] = "default"
os.environ["MIPP_SECRET"] = "your_secret_key" # 替换为真实service secret

# 2. 初始化 SDK
logging.basicConfig(level=logging.INFO)
mipp.init()
```

### 核心执行能力（单任务提交）
在分布式处理函数内部，您可以根据业务需求选择以下四种方式之一来提交具体的计算任务。
#### 1. 提交图任务（Graph Task）
通过 `mipp.Graph` 构建并提交复杂的流式算子拓扑。
```Python
# 设置任务队列
os.environ["TASKLIST"] = "prodia_test/default"

# 1. 创建图对象
graph = mipp.Graph()

# 2. 添加算子节点 (Node)
# 示例：添加一个 Decoder 节点
decoder_node = graph.add_operator(
    operator_name_or_class="prodia_test/download_decoder_test",
    outputs=["seed_video_source_1_0"],
    option={
        "debug_mode": True,
        "input_file": {"authorization": "xxx", "uri": "xxx"}
    }
)

# 3. 添加下游节点并连接数据
# 示例：将 decoder_node 的输出作为 filter_node 的输入
filter_node = graph.add_operator(
    operator_name_or_class="prodia_test/seed_resolution_filter_test",
    inputs=[decoder_node['seed_video_source_1_0']], # 流式算子 数据流依赖连接
    option={"params": {}}
)

# 4. 提交并运行
print("Submitting Graph Task...")
result = graph.run()
print(f"Task Result: {result}")
```

#### 2. 提交常规算子（OperatorSpec）
直接提交一个已定义的算子并获取其执行结果。
```Python
from bytedance.mipp import OperatorSpec, start_task

os.environ["TASKLIST"] = "prodia_test/default"

# 1. 定义算子
op_spec = OperatorSpec(
    name="mipp_test/test", # 算子名称
    version="default"      # deployment, 默认为default
)

# 2. 准备输入数据 (通常为 bytes，例如 Protobuf 序列化数据)
input_data = b'...' # 这里填入实际的二进制数据

# 3. 提交任务
future = start_task(op_spec, input_data)
print(f"Task Submitted, Run ID: {future.run_id}")

# 4. 等待结果
result = future.get()
print(f"Result: {result}")
```

#### 3. 提交 Python 代码任务（使用默认镜像）
在平台提供的默认 Python 3.11 环境中运行自定义函数。
```Python
from bytedance.mipp import PythonCodeSpec, start_task

# 定义要在远程执行的函数
def hello_remote_world(msg):
    print(f"Executing in remote worker: {msg}")
    return f"Processed: {msg}"

os.environ["TASKLIST"] = "prodia_internal/default"

# 1. 定义代码任务配置
py_spec = PythonCodeSpec(
    code=hello_remote_world,
    pip_deps=[              # 指定远程环境需要安装的依赖
        "fastapi",
        "uvicorn",
        "cloudpickle"
    ]
)

# 2. 提交任务 (传入函数参数)
# 任务将被调度到MIPP平台默认镜像的容器中运行
future = start_task(py_spec, "Hello from Local!")
print(f"Function Task Run ID: {future.run_id}")

# 3. 获取返回值
print(future.get())
```

#### 4. 提交 Python 代码任务（使用自定义镜像）
在指定的自定义镜像或 Lambda 函数环境中运行代码。
```Python
from bytedance.mipp import PythonCodeSpec, start_task

# 定义要在远程执行的函数
def hello_remote_world(msg):
    print(f"Executing in remote worker: {msg}")
    return f"Processed: {msg}"
    
os.environ["TASKLIST"] = "prodia_internal/default"

# 1. 指定目标镜像 (关键步骤)
#   a. 支持直接运行lambda函数，格式为 {{lambda_func_name}}@{{func_version}}
#   b. 直接运行镜像 (目前还没支持)
os.environ["IMAGE"] = "mipp_test_lambda_func@1"

# 2. 定义代码任务配置
py_spec = PythonCodeSpec(
    code=hello_remote_world,
    pip_deps=[              # 指定远程环境需要安装的依赖
        "fastapi",
        "uvicorn",
        "cloudpickle"
    ]
)

# 3. 提交任务 (传入函数参数)
# 任务将被调度到指定镜像的容器中运行
future = start_task(py_spec, "Hello from Custom Image!")
print(f"Custom Image Task Run ID: {future.run_id}")

# 4. 获取返回值
print(future.get())
```

### 灵活编排示例（多级 Python 代码调用）
演示如何在本地调用远端 Python 算子，并由该算子继续触发另一个远端算子的链式调用。
```Python
from bytedance.mipp import PythonCodeSpec, start_task

def hello_remote_world(msg):
    print(f"Executing in remote worker: {msg}")
    return f"Processed: {msg}"
    
def test_another_remote_another_python(msg):
    mipp.init()
    os.environ["TASKLIST"] = "prodia_test/default_2"
    os.environ["IMAGE"] = "mipp_test_lambda_func_2@1"
    py_spec = PythonCodeSpec(
        code=hello_remote_world,
        pip_deps=[
            "fastapi",
            "uvicorn",
            "pycapnp",
            "cloudpickle"
        ]
    )
    future = start_task(py_spec, msg)
    result = future.get()
    return result

os.environ["TASKLIST"] = "prodia_internal/default_1"
os.environ["IMAGE"] = "mipp_test_lambda_func_1@1"
py_spec = PythonCodeSpec(
    code=hello_remote_world,
    pip_deps=[              
        "fastapi",
        "uvicorn",
        "cloudpickle"
    ]
)
future = start_task(py_spec, "Hello from Custom Image!")
print(f"Custom Image Task Run ID: {future.run_id}")
print(future.get())
```

### 清理资源
在脚本结束时，务必调用清理接口释放 SDK 占用的资源。
```Python
mipp.shutdown()
```


