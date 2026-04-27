## 1. 背景与动机
[MIPP 平台](https%3A%2F%2Fcloud.bytedance.net%2Fmipp%3Fx-resource-account%3Dpublic%26x-bc-region-id%3Dbytedance%26x-bc-vregion%3DChina-North%26x-bc-vdc%3Dhttp%26domainId%3Dvarch_transcoder)是一个面向媒体处理的算子与工作流一站式平台，提供 Dynamic DAG 编排与执行、细粒度容错恢复、异构资源调度、基于 PBatch X Ray 的海量离线任务处理，以及下游 Lambda 平台的 Serverless 计算能力。这套架构天然适合 Serverless Inference 场景。
在此基础上，平台还提供了三项关键的高级功能——算子容器复用、资源独占、单任务多并发——为 GPU 推理算子的性能优化打开了更大空间。
目前，媒体处理团队和媒体框架团队已在平台上部署了多个多模态推理算子，承接来自抖音、TT、Seed 的流量。这些算子有较高的工程质量要求，也是平台能力市场未来的优质候选。
但现实中，在 MIPP 上开发大模型推理算子的开发者普遍会遇到两个问题：**GPU 利用率上不去，推理吞吐和端到端延迟不理想。**
根源在于，很多人习惯把模型推理写成一个同步调用——请求来了，调一次 `generate()`，等结果，返回。可 GPU 并不是这么工作的。大模型推理的计算密集阶段和显存密集阶段交替出现，如果 Handler 一次只处理一个请求，GPU 在 I/O 等待和生成间隙基本是闲着的，遇到突发流量更是束手无策。
这篇文档要解决的就是这个问题。具体来说，我们会介绍：

1. MIPP 平台算子**资源独占复用**和**单任务多并发**的工作原理
2. 如何利用上述平台能力，配合业界先进的推理引擎 vLLM / SGLang，实现单实例内的最优 Batch 处理，从而最大化 GPU 利用率并降低推理延迟
3. 媒体处理 GPU 推理场景下 MIPP 流式算子和批式算子的代码开发指南
4. MIPP 分布式多卡推理算子的最佳实践

**本文旨在优化以下指标：**

1. GPU 显存利用率
2. GPU 计算核心利用率低
3. 推理吞吐和端到端延迟

## 2. 核心组件介绍
### 2.1 传统框架：PyTorch & TensorFlow
PyTorch 和 TensorFlow 是通用的深度学习框架，训练能力很强，但在推理场景下有明显短板。默认的动态图执行模式缺少针对大模型生成过程的显存管理，直接用 `model.generate()` 只能跑静态 Batch——请求长度不一时显存碎片严重，队尾阻塞明显，KV Cache 的显存开销也很容易把卡打爆。
### 2.2 专用推理框架：vLLM & SGLang
正因为原生框架在 Serving 阶段的这些瓶颈，业界催生了专门的推理引擎。
**vLLM** 是目前最主流的选择。它的核心技术是 PagedAttention——用类似操作系统管理内存的方式来管理 KV Cache，几乎消除了显存碎片，吞吐量有质的提升。
**SGLang** 走的是另一条路，基于 RadixAttention 机制…在结构化输出和多轮对话这类需要大量前缀复用的场景下，SGLang 的表现尤其亮眼。
横向对比来看，vLLM 和 SGLang 在相同硬件上通常能提供 2–10 倍于 PyTorch 的吞吐。vLLM 生态更成熟、社区更活跃，SGLang 在长上下文自动复用等特定场景下更快。两者都是很好的选择，本文以 vLLM 为主线展开。
## 3. 为什么使用 vLLM
要写好 GPU 推理算子，首先得理解 vLLM 到底做了什么。下面拆解它的几个关键机制。
关于示例的通用性与前提

* 本文以业界主流的 vLLM 为例进行原理解析。实际上，下文介绍的“迭代级调度”、“动态批处理”等核心优化机制，在 SGLang 等其他优秀的开源或闭源引擎中同样适用。
* 需要注意的是，并非所有模型架构都能直接使用 vLLM 运行。在实际业务选型时，必须确保你的模型在目标推理引擎的支持列表中。


* **迭代级调度**
   传统 Batch 推理有个经典的木桶效应：一个 Batch 里最慢的那条请求没跑完，其他早就结束的请求也只能干等着。vLLM 把调度粒度细化到了每一次 Token 生成——某个请求生成完毕，立刻退出 Batch，等待中的新请求马上补位，GPU 一刻不闲。
* **动态批处理**
   请求无需等待凑满一个 Batch 再出发。只要 GPU 显存有空余，新请求就会被立即插入到正在运行的推理过程中。
* **分页注意力机制**
   原生 PyTorch 的 KV Cache 存储在连续的显存空间中，跟早期操作系统管理内存的方式如出一辙——请求输出长度不可预知，系统只好预分配最大长度的空间，结果大量显存被占着却没用上；做并行采样或束搜索时，相同的 Prompt 前缀也没法共享 KV Cache，白白浪费。
   分页注意力机制借鉴了操作系统虚拟内存的思路，把 KV Cache 切成固定大小的块，打散存储在显存各处：
   * 不需要连续空间，按需分配新块，显存碎片几乎为零
   * 不同请求的相同前缀可以指向同一物理块，长文本和复杂任务场景下空间利用极高
* **多卡分布式推理**
   vLLM 通过原生支持张量并行和流水线并行，能够将超大规模模型（如 Llama-3-405B）的计算负载和显存需求均匀分布在多张显卡上。其核心优势在于深度集成了 Ray 框架进行多节点编排，并利用自定义的 CUDA 内核优化 All-Reduce 通信，极大地降低了多卡间的同步延迟。同时，PagedAttention 机制在分布式场景下依然有效，支持跨卡的 KV Cache 统一管理与前缀缓存共享，确保在处理高并发、长文本任务时，多卡集群仍能保持极高的显存利用率和吞吐量。
* **显存卸载**
   突发流量把 GPU 显存打满了怎么办？vLLM 不会直接 OOM 崩掉，而是把部分暂停请求的 KV Cache 临时交换到 CPU 内存，等 GPU 腾出空间后再搬回来继续跑。
   被交换到 CPU 的请求会引入明显的延迟，后续章节会介绍如何正确配置来尽量避免此情况。


一句话总结：现代推理引擎（如 vLLM 或 SGLang）用分页注意力机制干掉了显存碎片，用迭代级调度干掉了队尾阻塞，把传统的"凑够一批再跑"变成了"来一个跑一个、跑完一个补一个"。只要支持上述特性的推理引擎，都能在同样的硬件上把吞吐拉高几倍。
## 4. 核心优化：从"单请求串行"到"多请求并发"
在讲具体的代码改造之前，先把两个平台侧的关键概念说清楚。
> **算子资源独占复用**
> MIPP 算子底层跑在 Lambda 上。传统 Serverless 模型里，算子退出后容器就释放了，下次请求来了重新拉起——对 GPU 推理来说，这意味着每次都要重新加载几十 GB 的模型权重，冷启动开销根本不可接受。
> 开启独占复用后，容器变成了常驻服务：启动时全局加载 Python 模块和模型权重，后续请求通过线程或 fork 进程执行 Handler，执行完容器也不退出，全局状态一直保留。
> **算子 Handler Runtime 模式**
> 独占复用开启后，单个宿主机内只运行同一种算子，以避免显存泄漏问题。算子运行时通过线程或 fork 进程的方式执行 Handler。其中线程模式允许在 Handler 内创建和修改全局 Python 模块；进程模式则只能通过 Copy-on-Write 加载全局模块，无法修改。


![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/ec8d33d0dc1c48baa9002724dec625a0~tplv-goo7wpa0wc-image.image)
有了独占复用，模型权重在容器启动时加载一次，后续所有请求直接复用——冷启动问题解决了。
但这只是第一步。独占复用解决了"重复加载"的问题，却没解决"串行处理"的问题。
没开单任务多并发之前，典型的算子长这样：Handler 里初始化一个 `vllm.LLM` 对象，请求来了就调 `llm.generate(prompt)` 阻塞等结果。问题是 `llm.generate` 是同步的——就算平台给你分配了 5 个并发槽位，5 个请求还是只能排队一个一个跑。GPU 的计算单元大部分时间在发呆。
### 4.1 最佳实践：复用模型显存的并发推理
![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/ddb26a1a006546cb9c9ff6a6a6661050~tplv-goo7wpa0wc-image.image)
为了充分利用 vLLM 的上述特性，需要启用平台的算子单任务多并发功能（详见第 6 章）。
> **算子单任务多并发**
> 一个容器内不再局限于只能运行一个算子任务，而是可以以进程/线程的形式并发运行多个算子任务（每次算子 Handler 执行视作一个任务）。

架构变更： 不再是"一个请求独占一个模型"，而是"多个请求线程共享同一个异步推理引擎"。

* 单实例多线程：平台侧配置允许单算子实例同时拉起多个 Handler 线程，并发处理多个推理请求。
* 共享 Engine：所有线程向同一个全局单例 `AsyncLLMEngine` 提交任务。
* 自动 Batching：vLLM 会自动将这 N 个线程提交的 Prompt 合并计算，实现极高的吞吐量。

### 4.2 基于 APC 的公共上下文复用
在启用了上述"单实例多线程并发"后，我们发现在实际业务场景中，并发进入的多个请求往往携带**完全相同的 System Prompt**。
如果 vLLM 对每个请求都独立计算和存储这段公共前缀的 KV Cache，10 个并发请求就是 10 次重复的 Prefill 计算、10 份重复的显存占用。这显然是可以优化的。
vLLM 提供了 Automatic Prefix Caching (APC) 来解决这个问题：

* 引擎内部维护一张全局 KV 哈希表，发现不同请求有相同前缀时，自动匹配已有的 KV Block
* 公共前缀只在第一个请求到达时算一次 Prefill，后续请求直接引用同一块物理显存，跳过计算

收益是双重的：后续请求的首 Token 延迟大幅下降，显存利用率也上去了。
SGLang 的 RadixAttention 在前缀复用方面做得更彻底——基于 Radix Tree 的树状复用是它的原生设计，如果你的场景涉及大量多轮对话或共享前缀，SGLang 值得一试。
## 5. 代码迁移指南
![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/cb81f6551d5a400da21f9120a63d75fb~tplv-goo7wpa0wc-image.image)

### 5.1 旧代码（同步阻塞，需要改造）
```Python
# 请求串行，无法利用并发
from vllm import LLM

# 全局初始化（或懒加载）
llm = LLM(model="...") 

def handler(event, context):# 这里的 generate 会阻塞
    output = llm.generate(event['prompt']) 
    return output
```

### 5.2 新代码（异步并发，最佳实践）
核心改动是把 `LLM` 换成 `AsyncLLMEngine`，配合后台事件循环和平台侧的多线程并发。
> 如果不同请求间共享同一个或某几个 System Prompt 前缀，应开启 `enable_prefix_caching`，从而共享 System Prompt 的上下文，进一步加速推理。

#### 5.2.1 批式算子改造方案
![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/961c2b2365e846bdbfdf2bfe240061fb~tplv-goo7wpa0wc-image.image)
```Python
# 最佳实践：支持并发推理，自动 Batching
import asyncio
import threading
import uuid
from vllm.engine.async_llm_engine import AsyncLLMEngine
from vllm.engine.arg_utils import AsyncEngineArgs

# --- Global variables ---
_ENGINE = None
_LOOP = None

def _start_background_loop(loop):
    """在后台线程运行 asyncio 事件循环"""
    asyncio.set_event_loop(loop)
    loop.run_forever()

def get_engine():
    global _ENGINE, _LOOP
    if _ENGINE: return _ENGINE, _LOOP
    
    # 1. 初始化异步引擎 (注意配置 max_num_seqs 控制最大并发)
    engine_args = AsyncEngineArgs(
        model="/opt/model/path",
        gpu_memory_utilization=0.95, # 预留显存给 模型 和 KV Cache
        max_num_seqs=8,              # 允许 vLLM 内部同时处理多少个请求
        enable_prefix_caching=True,  # 必须设置为 True 才能自动共享System Prompt
        disable_log_requests=True
    )
    _ENGINE = AsyncLLMEngine.from_engine_args(engine_args)
    
    # 2. 启动后台 Loop 线程，不阻塞 Handler 主线程
    _LOOP = asyncio.new_event_loop()
    t = threading.Thread(target=_start_background_loop, args=(_LOOP,), daemon=True)
    t.start()
    
    return _ENGINE, _LOOP

# --- 连接同步 Handler 和异步 Engine ---
async def _generate_stream(engine, prompt, request_id, params):
    results_generator = engine.generate(prompt, params, request_id)
    final_output = None
    # 异步迭代，直到生成结束
    async for request_output in results_generator:
        final_output = request_output
    return final_output

# --- 用户 Handler 入口 ---
# 平台侧配置：Concurrency > 1 (e.g., 8)
def handler(event, context):
    engine, loop = get_engine()
    request_id = str(uuid.uuid4())
    
    # 1. 将推理任务append到后台 Loop
    # 这一步是非阻塞的，多个 Handler 线程可以瞬间提交多个任务
    future = asyncio.run_coroutine_threadsafe(
        _generate_stream(engine, event['prompt'], request_id, sampling_params),
        loop
    )
    
    # 2. 阻塞等待结果 (此时 GPU 正在并行处理其他线程的请求)
    # vLLM 内部会自动对这些并发请求进行 Batch Processing
    result = future.result() 
    
    return parse_result(result)
```

#### 5.2.2 流式算子改造方案
此方案必须配合 `bytedance.mipp >= 0.4.33` 使用。

##### 5.2.2.1 原生流式算子
MIPP 原生流式算子开启独占容器复用后，算子的 Class 级模块只会初始化一次并被缓存，后续每次请求会基于 Class 自动重新构造 Instance。这里有一个容易踩坑的地方——资源放在哪儿很关键：

* **类变量**：跨任务共享，不会重建。模型、引擎这类重资源放这里。
* **实例变量**（`self.xxx`）：每次任务自动回到初始状态。中间结果、计数器这类任务级状态放这里。

模型等重资源**应该**使用类变量存放（如 `_model = None`），不要放在 `self.model` 上，否则每次任务都会重新加载。

```Python
class CaptionOperator:
    """Reuse mode: distinguish class attributes from instance attributes"""
    
    _model = None  # Class attribute: loaded once, shared across tasks
    
    def __init__(self, ctx):
        if CaptionOperator._model is None:
            CaptionOperator._model = FakeModel()
        
        # Instance attributes: automatically fresh on each task
        self.caption_results = []
        self.options = {}
    
    def Start(self, node_id: int, options: str) -> int:
        """Optional: implement only if you need per-task options"""
        self.options = json.loads(options) if options else {}
        return 0
    
    def Process(self, task) -> int:
        packet = task.PopPacket(0)
        caption = CaptionOperator._model.generate(packet.data(), self.options)
        self.caption_results.append({
            "timestamp": packet.timestamp(),
            "caption": caption
        })
        task.set_timestamp(packet.timestamp())
        return 0
    
    def End(self, node_id: int) -> tuple[int, str]:
        result = json.dumps({
            "captions": self.caption_results,
            "count": len(self.caption_results)
        })
        return 0, result
```

以下展示流式算子独占复用 + vLLM AsyncLLMEngine 并发推理的最佳实践：
![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/755c536726384441804ab5a8f2ef7168~tplv-goo7wpa0wc-image.image)

```Python
# Async batch inference with model reuse
import json
import asyncio
import threading
import uuid
import bytedance.mipp
from vllm.engine.async_llm_engine import AsyncLLMEngine
from vllm.engine.arg_utils import AsyncEngineArgs
from vllm import SamplingParams

resource_gpu = mipp.Resource(
    resource_type=mipp.ResourceType.GPU_H100,
    cpu=8,
    mem=32,
    gpu=2,
)

@mipp.remote(resources=[resource_gpu])
class VLLMAsyncStreamOperator:
    """Process video frames with async batching"""
    
    # Class-level resources: loaded once, reused across tasks
    _engine = None
    _loop = None
    _loop_thread = None
    
    def __init__(self, ctx):
        # Global async engine: load once, reuse across tasks
        if VLLMAsyncStreamOperator._engine is None:
            engine_args = AsyncEngineArgs(
                model="/opt/model/path",
                gpu_memory_utilization=0.95,
                max_num_seqs=16,  # Allow batching up to 16 frames
                enable_prefix_caching=True,
                disable_log_requests=True
            )
            VLLMAsyncStreamOperator._engine = AsyncLLMEngine.from_engine_args(engine_args)
            
            # Background event loop for async execution
            VLLMAsyncStreamOperator._loop = asyncio.new_event_loop()
            VLLMAsyncStreamOperator._loop_thread = threading.Thread(
                target=self._run_loop, 
                args=(VLLMAsyncStreamOperator._loop,), 
                daemon=True
            )
            VLLMAsyncStreamOperator._loop_thread.start()
        
        # Task-level state (fresh on each task, no manual reset needed)
        self.pending_requests = []  # Store (request_id, timestamp, future)
        self.sampling_params = None
    
    def _run_loop(self, loop):
        """Run event loop in background thread"""
        asyncio.set_event_loop(loop)
        loop.run_forever()
    
    async def _generate_async(self, prompt, request_id, sampling_params):
        """Async inference coroutine"""
        results_generator = self._engine.generate(prompt, sampling_params, request_id)
        final_output = None
        async for request_output in results_generator:
            final_output = request_output
        return final_output
    
    def Start(self, node_id: int, options: str) -> int:
        # Parse options and create sampling params
        opts = json.loads(options) if options else {}
        self.sampling_params = SamplingParams(
            temperature=opts.get("temperature", 0.7),
            max_tokens=opts.get("max_tokens", 100),
            top_p=opts.get("top_p", 0.9)
        )
        return 0
    
    def Process(self, task) -> int:
        # Submit all frames from decoder to async engine (non-blocking)
        for stream_id in task.get_input_stream_ids():
            while not task.InputStreamEmpty(stream_id):
                pkt = task.PopPacket(stream_id)
                
                # Check for EOF
                if pkt.timestamp() == 9223372036854775804:  # TIMESTAMP_EOF
                    task.set_timestamp(9223372036854775807)  # TIMESTAMP_DONE
                    return 0
                
                # Extract frame data
                frame_data = pkt.data()
                prompt = self._build_prompt(frame_data)
                
                # Submit inference request asynchronously (non-blocking)
                request_id = str(uuid.uuid4())
                future = asyncio.run_coroutine_threadsafe(
                    self._generate_async(prompt, request_id, self.sampling_params),
                    self._loop
                )
                
                # Store request for later collection
                self.pending_requests.append({
                    "timestamp": pkt.timestamp(),
                    "request_id": request_id,
                    "future": future
                })
        
        return 0
    
    def _build_prompt(self, frame_data):
        # Build prompt from frame data
        return "Describe this frame: ..."
    
    def End(self, node_id: int) -> tuple[int, str]:
        # Wait for all pending requests to complete
        caption_results = []
        
        for req in self.pending_requests:
            try:
                # Block and get result (vLLM batches these internally)
                output = req["future"].result(timeout=30)
                caption = output.outputs[0].text
                
                caption_results.append({
                    "timestamp": req["timestamp"],
                    "request_id": req["request_id"],
                    "caption": caption
                })
            except Exception as e:
                caption_results.append({
                    "timestamp": req["timestamp"],
                    "request_id": req["request_id"],
                    "error": str(e)
                })
        
        # Sort by timestamp
        caption_results.sort(key=lambda x: x["timestamp"])
        
        result = json.dumps({
            "captions": caption_results,
            "count": len(caption_results)
        })
        return 0, result
```

##### 5.2.2.2 BMF 流式算子
MIPP 平台 BMF 流式算子开启独占容器复用的方式：

1. BMF 模块和 BMFOP 原生已支持同步模式和复用语义（通过 `dynamic_reset` 方法）。
2. 用户在开发 BMF 算子时，在 start 阶段加载全局模块，在 `dynamic_reset` 阶段恢复初始化上下文。平台不再调用 BMF 模块的 close 方法，而是通过 `_sync_module.get_result()` 接收结果，避免释放内存。

旧代码（每次重复加载 vLLM 模型，同步阻塞推理）：
```Python
from bmf import Module, Log, LogLevel, ProcessResult, Timestamp, VideoFrame
import json

class vllm_inference(Module):
    def __init__(self, node, option=None):
        self.node_ = node
        self.model_path = option.get("model_path", "Qwen/Qwen2-7B")
        self.result = []

        # 每次创建实例都重新加载模型，很慢
        from vllm import LLM
        self.llm = LLM(model=self.model_path)

    def process(self, task):
        for input_id, input_packets in task.get_inputs().items():
            output_queue = task.get_outputs().get(input_id, None)
            while not input_packets.empty():
                pkt = input_packets.get()
                if pkt.timestamp == Timestamp.EOF:
                    if output_queue:
                        output_queue.put(pkt)
                    task.timestamp = Timestamp.DONE
                    return ProcessResult.OK

                prompt = pkt.get(str)
                output = self.llm.generate([prompt])[0].outputs[0].text
                self.result.append(output)
                if output_queue:
                    output_queue.put(Packet(output))

        return ProcessResult.OK

    def get_result(self):
        return json.dumps(self.result, ensure_ascii=False)
```

新代码（跨请求复用 vLLM 模型，仅全局加载一次，异步动态批处理推理）：
```Python
from bmf import Module, Log, LogLevel, ProcessResult, Timestamp, VideoFrame
import json
import uuid
import asyncio
import threading
from vllm import SamplingParams
from vllm.engine.async_llm_engine import AsyncLLMEngine, AsyncEngineArgs


class GlobalState:
    def __init__(self):
        self.engine = None
        self.loop = None
        self.request_count = 0

global_state = GlobalState()


class vllm_inference(Module):
    def __init__(self, node, option=None):
        self.node_ = node
        self.model_path = option.get("model_path", "Qwen/Qwen2-7B")
        self.sampling_params = SamplingParams(max_tokens=512)
        self.futures = []
        self.result = []

    def init(self):
        if global_state.engine is None:
            args = AsyncEngineArgs(model=self.model_path)
            global_state.engine = AsyncLLMEngine.from_engine_args(args)
            global_state.loop = asyncio.new_event_loop()
            threading.Thread(target=global_state.loop.run_forever, daemon=True).start()

    async def _generate(self, prompt, request_id):
        final = None
        async for out in global_state.engine.generate(prompt, self.sampling_params, request_id):
            final = out
        return final

    def process(self, task):
        for input_id, input_packets in task.get_inputs().items():
            output_queue = task.get_outputs().get(input_id, None)
            while not input_packets.empty():
                pkt = input_packets.get()
                if pkt.timestamp == Timestamp.EOF:
                    if output_queue:
                        output_queue.put(pkt)
                    task.timestamp = Timestamp.DONE
                    return ProcessResult.OK

                # 只管提交，不等
                prompt = pkt.get(str)
                future = asyncio.run_coroutine_threadsafe(
                    self._generate(prompt, str(uuid.uuid4())),
                    global_state.loop,
                )
                self.futures.append(future)

        return ProcessResult.OK

    def dynamic_reset(self, opt_reset=None):
        self.futures.clear()
        self.result = []

    def get_result(self):
        # 这里统一阻塞等所有推理完成
        for future in self.futures:
            text = future.result().outputs[0].text
            self.result.append(text)
            global_state.request_count += 1
        self.futures.clear()

        return json.dumps({
            "results": self.result,
            "total_requests": global_state.request_count,
        }, ensure_ascii=False)
```

### 5.3 多卡推理场景
有些模型太大，单卡放不下——比如一个 70B 模型需要约 140 GB 显存，一张 H100 的 80 GB 根本不够。这时候就需要多卡并行推理，vLLM 对此有很好的原生支持。
**什么是张量并行？**
简单来说，就是把一个巨大的神经网络"切开"：

* 切分权重：如果一个矩阵乘法 A × W 太大，张量并行会把权重矩阵 W 竖着切成 [W₁, W₂]，分别放在 GPU1 和 GPU2 上。
* 并行计算：GPU1 计算 A × W₁，GPU2 计算 A × W₂。
* 通信合并：最后通过高速通信（All-Reduce）把结果拼合。

**核心收益**：

* 显存叠加：2 张 24 GB 显卡能跑起 30 GB 的模型。
* 计算加速：两张卡一起算，生成速度通常会提升（虽然有通信开销，但对大模型而言收益大于成本）。

```Python
import asyncio
import threading
import uuid
import os
import torch
from vllm.engine.async_llm_engine import AsyncLLMEngine
from vllm.engine.arg_utils import AsyncEngineArgs

# --- Global variables ---
_ENGINE = None
_LOOP = None

def _start_background_loop(loop):
    asyncio.set_event_loop(loop)
    loop.run_forever()

def get_engine():
    global _ENGINE, _LOOP
    if _ENGINE: return _ENGINE, _LOOP
    
    # 策略：自动检测环境中有几张卡，就用几张卡做并行
    # 也可以通过环境变量覆盖：os.getenv("TP_SIZE", 1)
    available_gpus = torch.cuda.device_count()
    print(f"Detected {available_gpus} GPUs")

    # --- 核心配置 ---
    engine_args = AsyncEngineArgs(
        model="/path/to/your/model", 
        
        # 设置张量并行度
        # 如果你有 4 张卡，这里设为 4，vLLM 会自动把模型切分到 4 张卡上
        tensor_parallel_size=available_gpus, 
        
        # 显存控制
        # 多卡模式下，每张卡都需要预留显存给 模型Partition, NCCL 通信库和 KV Cache
        # 建议不要超过 0.90，否则可能导致 OOM 或 NCCL 初始化失败
        gpu_memory_utilization=0.90, 
        
        # 分布式后端
        # 推荐 "ray"。它比 Python 原生 multiprocessing 更稳健，能更好处理死锁和脏进程清理
        distributed_executor_backend="ray",
        
        # 其他配置
        max_num_seqs=4,
        enable_prefix_caching=True,
        disable_log_requests=True,
        trust_remote_code=True
    )
    
    # 初始化引擎
    # 这一步会比较慢，因为要启动 Ray worker 进程并在多卡加载模型
    _ENGINE = AsyncLLMEngine.from_engine_args(engine_args)
    
    # 启动后台 Loop
    _LOOP = asyncio.new_event_loop()
    t = threading.Thread(target=_start_background_loop, args=(_LOOP,), daemon=True)
    t.start()
    
    return _ENGINE, _LOOP

# Handler 逻辑与之前一致，无需修改
# 外部调用时，vLLM 内部会自动处理多卡分发和结果聚合
```

**注意事项：**

* **模型切分限制**：`tensor_parallel_size` 必须能被模型的 Attention Head 总数整除。
   * 绝大多数主流模型（Llama、Qwen）的 Head 数都是 32、40、64 等偶数，通常能被 2、4、8 整除。
   * 如果用 3 张卡做张量并行，大概率会报错，因为 Head 数无法被 3 整除。
* **依赖安装**：算子需要安装 Ray（`pip install ray`）。

## 6. 算子资源独占复用与单任务多并发配置指南
### 6.1 批式算子
> 该功能作为平台高级功能，目前处于半开放阶段。使用前需确保集群已同步升级支持，并联系相关负责人为算子加白。


* 平台功能：平台支持批式算子 Handler 的并发调用，通过配置暴露给开发者。
   这里的并发数和 vLLM 的 `max_num_seqs` 是强相关的——可以把它理解为一道软限流。如果算子并发数设得比 `max_num_seqs` 还小，后者的实际生效值也会被压下来。
   实际开发中，这两个参数的最佳配比需要跑实验来摸。它们直接影响显存和 CUDA 核心利用率、端到端时延和吞吐，不同场景差异很大。

* 使用约束：算子单任务多并发必须配合容器独占复用一起使用，目前仅对 GPU 资源生效。
* 配置方式：开发者在创建算子版本时通过 Extension 进行配置，配置作用于算子版本维度。
* 适用范围：该功能仅支持批式算子。流式推理算子通过正确的实现方式天然支持单任务内 Continuous Batching 并发推理，无需开启此功能（见 5.2.2）。

**开启该功能的必要步骤：配置算子 Extension，开启独占复用和单任务多并发。**
**配置范例：**
假设你的模型参数占 500 GB 显存，每次推理需要约 100 GB KV Cache。那你可以配 8 张 H20（共 800 GB），500 GB 给模型，剩 300 GB 给 KV Cache，并发度就是 300 / 100 = 3。
> 这里也可以设置为 4，因为视频在被送入 vLLM 推理队列前可能还需要进行下载、解码、抽帧等预处理。

据此，用户可开启算子独占资源复用，将 Handler 执行模式设置为线程模式，单任务并发数设为 3。算子资源设置为 32 核 CPU、128 GB 内存、8 张 H20 显卡。
> 请求时如需传入 prefer resource，要保证每次传入的值一致。
> **注意**：算子任务加载后将一次性占满所有 8 张显卡、32 核 CPU 和 128 GB 内存资源，3 个 Handler 线程共享并抢占资源。这一设计与 vLLM / SGLang 等主流推理引擎理念一致——推理引擎在加载时即一次性持有全部声明的资源，每个批次的不同 sequence 共同争抢资源。

**独占复用与并发配置**（通过算子 Extension 配置）：

   * Key：`single_task_multi_concurrency`，Value：int32（并发数，大于 1 的整数）
   * Key：`dedicate_resource`，Value：true（开启独占复用）
   * Key：`runt_run_model`，Value：thread / process（线程/进程执行器模式）



   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/8ee5501c6f974243b4d48349fc6c0467~tplv-goo7wpa0wc-image.image)


**资源配置：**
![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/6fd9520fc36246fdb266dadbc7bd407e~tplv-goo7wpa0wc-image.image)

### 6.2 流式算子
由于流式算子的帧级数据流处理特性，天然支持 packet 间的并发，因此流式算子只需开启资源独占复用，无需单独开启单任务多并发功能。
创建算子/算子版本时，直接在控制台即可开启独占复用：

* Key：`dedicate_resource`，Value：true（开启独占复用）
* Key：`runt_run_model`，Value：thread（线程执行器模式，流式算子仅支持线程模式）


![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/68c8ae3ed46941d78ceb30be6ad245a2~tplv-goo7wpa0wc-image.image)

## 7. 配置与运维注意事项
以下是生产环境中需要遵守的配置规范：

* 执行器模式：根据需要选择线程模式或进程模式。
* 独占容器复用：确保算子已开启独占容器复用。
* 并发度配置（不同推理场景会有差异，仅供参考）：
   * single_task_multi_concurrency（平台侧）：需根据实验自行配置。过高可能导致显存/CPU 内存不足，从而增加延迟；过低则显存利用率不足。建议初始配置 4–8，根据实验结果调优。
   * max_num_seqs（vLLM 侧）：在代码中设置 `max_num_seqs`。当并发请求超过此数值时，vLLM 会将多余请求放入等待队列，防止 GPU 显存溢出。建议初始配置等于或略低于平台侧并发数。
* 配置范例（不同推理场景会有差异，仅供参考）：
   * 算子搭载一个 7B 模型，需要 15 GB 显存加载
   * 算子配置：线程模式 + 容器独占复用
   * 算子资源 = 1 张 A10 显卡（24 GB 显存）
   * `gpu_memory_utilization` = 0.95（预留 24 GB × 0.95 = 22.8 GB 给模型和 KV Cache）
   * 模型占用 15 GB，剩余 22.8 − 15 = 7.8 GB 用于推理
   * `max_num_seqs` = 4，推理引擎最多同时处理 4 个请求，并发争抢 7.8 GB 显存
   * `single_task_multi_concurrency` = 5，算子最多并发处理 5 个请求（有一个在排队期间可做视频下载/预处理）
* 其他参考：以下为 vLLM 论文原文中的实验配置，不同推理场景（纯文本/多模态、不同模型和 Prompt 规模）会有差异，仅供参考。


![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/c93ba8d82d324cfd849cbfad60731dbe~tplv-goo7wpa0wc-image.image)

![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/c9b44496dd444429a55c1854b46565e6~tplv-goo7wpa0wc-image.image)

## 8. 结论
按照本文的开发规范，在同等资源下做大批量推理，GPU 利用率和端到端时延都会有显著改善。核心收益来自两点：通过 System Prompt 上下文复用省掉了大量重复的 Prefill 计算，通过多请求并发大幅缩短了排队等待时间。

