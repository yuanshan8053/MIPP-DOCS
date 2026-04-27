# **算子简述**
音频三轨分离批式算子（audio_separator）：将单个音频文件分离为语音（speech）、音乐（music）和音效（sfx）三条独立音轨，输出为三个 WAV 文件并上传至 TOS。
# 核心功能
将输入音频自动分离为 speech（语音）、music（音乐）、sfx（音效）三条独立音轨自动检测 GPU 类型（A10/L20），优先使用 TensorRT 加速模型，降级至 ONNX 通用模型输入音频自动预处理（重采样至 44100Hz 立体声 float32 格式），无需人工转换分离结果自动上传至指定 TOS bucket，返回各轨 TOS URI
# 应用场景
音频后期制作：从混合音频中分离出纯人声/纯背景音乐/纯音效，用于混音、替换或单独处理
内容审核与分析：单独提取语音轨进行 ASR 转写或内容审核，或提取音乐轨进行版权检测
数据集构建：批量生成干净的语音/音乐/音效数据集，用于模型训练或评测
短视频/直播场景：分离背景音乐与人声，实现配乐替换、人声增强、多语种翻译等后处理
# 性能指标
资源占用：需要 GPU 资源（推荐 A10 或 L20）
RTF：2.0（即10s音频约需要20s处理时长）
# 注意事项

1. 输入音频必须包含有效音频流，纯视频文件（无音频轨）将返回错误码 1009
2. 极短音频（<1s）或极长音频（>30min）可能影响分离质量或导致 GPU OOM
3. 上传所用 AK/SK 必须对目标 output_bucket 具有写权限，否则返回错误码 1004

# 效果预览
音频分离为非视觉类算子。典型效果：输入一段包含人声对话、背景音乐和环境音效的混合音频，输出三个 WAV 文件，分别仅包含人声、音乐、音效成分。

| 输入 | 输出效果 |
| --- | --- |
|  <br> <a href="https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/ae29a03f49de4be9a83d2af9a5439166~tplv-goo7wpa0wc-image.image" filename="zh_测试1.wav" download>zh_测试1.wav</a> <br>  <br>  |  <br> <a href="https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/e2a48b87e2b3472bad0c15706330006f~tplv-goo7wpa0wc-image.image" filename="zh_测试1_music.flac" download>zh_测试1_music.flac</a> <br> <a href="https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/a0f41cb6455c4d4d952d85b7ab8e10b1~tplv-goo7wpa0wc-image.image" filename="zh_测试1_speech.flac" download>zh_测试1_speech.flac</a> <br> <a href="https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/4d92b8ae3970434c962b92eda5c3f699~tplv-goo7wpa0wc-image.image" filename="zh_测试1_sfx.flac" download>zh_测试1_sfx.flac</a> <br>  |
# 版本说明
| 版本ID | 版本号 | 发布时间 | 更新说明 | 效果示例 |
| --- | --- | --- | --- | --- |
| lwdqdg | 20 | 26/4/22 | * 支持L20推理 <br> * 参数标准化 <br>  <br>  | https://cloud.bytedance.net/mipp/task_details?_idc=boe&_clu=default&domainId=mipp_multimedia_lab&x-resource-account=public&x-bc-region-id=bytedance&x-bc-vregion=China-North&x-bc-vdc=http&translatePayload=false&runId=l2%3A537%3A7631585235734581513 |
| tlh8fy | 8 | 26/4/17 | * 支持ONNX-CPU推理 | / |
# 输入参数格式
| 参数名 | 参数类型 | 默认值 | 必填 | 参数描述 |
| --- | --- | --- | --- | --- |
| input_file | string | 无 | 是 | 输入音频文件路径。支持 TOS URI（格式：tos://bucket/oid 或 bucket/oid）和 HTTP/HTTPS URL。音频格式支持 WAV、MP3、FLAC、AAC、OGG 等常见格式。 |
| output_bucket | string | "" | 是 | 输出文件上传的 TOS bucket 名称。需确保算子使用的 AK/SK 对该 bucket 有写权限。 |
| input_type | string | "uri" | 否 | 输入文件类型。"uri" 表示 TOS URI（默认），"url" 表示 HTTP/HTTPS 直链。 |
| output_prefix | string | "" | 否 | 输出文件在 TOS 中的对象键前缀。用于组织输出文件路径，例如 "separation_results/"。 |
|  |  |  |  | **说明**：模型路径（model_path）、GPU/模型选择等参数均由算子内部自动处理，无需外部传入。 |
# 输出参数格式
| 参数名 | 参数类型 | 参数描述 |
| --- | --- | --- |
| status | int | 状态码。0 表示成功，非 0 表示失败（见"常见报错处理"章节）。 |
| message | string | 状态描述信息。成功时为 "success"，失败时包含具体错误原因。 |
| input_file | string | 请求中传入的原始输入文件路径（回传，便于调用方关联）。 |
| outputs.speech | string | 语音轨（speech）分离结果的 TOS URI。格式为 tos://bucket/oid。失败时为 null。 |
| outputs.music | string | 音乐轨（music）分离结果的 TOS URI。格式为 tos://bucket/oid。失败时为 null。 |
| outputs.sfx | string | 音效轨（sfx）分离结果的 TOS URI。格式为 tos://bucket/oid。失败时为 null。 |
| download_time_ms | float | 输入文件下载耗时（毫秒）。 |
| separation_time_ms | float | BMF 分离处理耗时（毫秒），不含下载和上传。 |
| upload_time_ms | float | 三轨结果上传至 TOS 的总耗时（毫秒）。 |
# 输入示例
以 Prodia 算子框架调用为例，`EchoRequest.msg` 为 JSON 字符串：
```JSON
{
  "input_file": "tos://my_bucket/audio/mixed_audio.wav",
  "input_type": "uri",
  "output_bucket": "my_output_bucket",
  "output_prefix": "separation_results/"
}
```

**参数说明**：

* `input_file`：指向 TOS 上的混合音频文件，支持 WAV/MP3/FLAC/AAC/OGG 等格式
* `input_type`：设为 `"uri"` 表示 TOS URI；若为 HTTP 直链，设为 `"url"`
* `output_bucket`：分离结果上传的目标 TOS bucket
* `output_prefix`：输出对象键前缀，用于分类管理

也可使用 HTTP URL 作为输入：
```JSON
{
  "input_file": "https://example.com/audio/sample.mp3",
  "input_type": "url",
  "output_bucket": "audiotagsample",
  "output_prefix": "test/"
}
```

# 输出示例
**成功响应**（`EchoResponse.msg` JSON）：
```JSON
{
    "status": 0,
    "message": "success",
    "input_file": "tos://my_bucket/audio/mixed_audio.wav",
    "download_time_ms": 32.4,
    "separation_time_ms": 19626.41,
    "upload_time_ms": 1922.03,
    "total_time_ms": 21607.75,
    "file_duration_ms": 10142,
    "outputs": {
      "speech": "tos://audiotagsample/test/32edcfaa0fc145e8b2226d810415d687/speech.wav",
      "music": "tos://audiotagsample/test/32edcfaa0fc145e8b2226d810415d687/music.wav",
      "sfx": "tos://audiotagsample/test/32edcfaa0fc145e8b2226d810415d687/sfx.wav"
    }
}
```

**失败响应**（输入文件无音频流）：
```JSON
{
  "status": 1009,
  "message": "invalid input audio: no valid audio stream detected",
  "input_file": "tos://my_bucket/video_only.mp4",
  "outputs": {
    "speech": null,
    "music": null,
    "sfx": null
  }
}
```

# 常见报错处理
| 错误类型 | 错误码 | 错误原因 | 解决方案 |
| --- | --- | --- | --- |
| 请求格式错误 | 1000 | req.msg 为空或不是合法 JSON 字符串 | 检查请求 msg 字段是否正确设置，确保为合法 JSON |
| 缺少输入文件 | 1001 | 请求 JSON 中缺少 input_file 字段 | 在请求 JSON 中添加 input_file 字段 |
| 下载失败 | 1002 | 无法从 TOS/URL 下载输入文件（网络问题、URI 不存在或无读权限） | 检查 input_file 路径是否正确、TOS bucket 是否可读、网络连通性 |
| 处理失败 | 1003 | BMF 分离过程异常（模型加载失败、GPU 不可用、输入格式不支持等） | 检查 GPU 资源是否正常、BMF 模块部署路径和模型文件是否完整、输入音频格式是否可解码 |
| 上传失败 | 1004 | 分离结果上传至 TOS 失败（AK/SK 无写权限、bucket 不存在、网络问题） | 确认 AK/SK 对 output_bucket 有写权限；检查 bucket 是否存在；如遇 TOS 403 verify signature error，需更换有效凭证 |
| 输出不完整 | 1005 | BMF 处理完成但未生成全部 3 个输出文件（speech/music/sfx） | 检查磁盘空间是否充足、BMF 模块版本是否正确、输入音频时长是否过短 |
| 缺少 output_bucket | 1006 | 请求 JSON 中缺少 output_bucket 字段 | 在请求 JSON 中添加 output_bucket 字段，或使用默认 bucket |
| 无效音频输入 | 1009 | 下载的文件不包含有效音频流（如纯视频文件、损坏文件等） | 确保输入文件包含至少一条音频轨；使用 ffprobe 预检查文件是否有音频流 |
# 
