 MIPP 平台的能力市场提供了丰富的算子能力，可以帮助您快速搭建符合业务需求的工作任务。
## 音频编解码
| **模块** | **说明** | **范围** |
| --- | --- | --- |
| Simple Decoder | 输入单个视频 TOS 链接，输出解码后的音视频流。 | 公开 |
| Simple Encoder | 输入音视频流，输出编码后的文件并上传。 | 公开 |
## 基本处理（FFmpeg filter）
| **模块** | **说明** | **范围** |
| --- | --- | --- |
| simple_filter | 暴露 `name` 和 `para`， 供您使用更多的 ffmpeg filter 能力。 | 公开 |
| scale | 视频缩放。 | 公开 |
| setsar | 设置像素宽高比。 | 公开 |
| vflip | 垂直翻转。 | 公开 |
| hflip | 水平翻转。 | 公开 |
| crop | 视频裁剪。 | 公开 |
| transpose | 90° 倍数旋转（含镜像翻转）。 | 公开 |
| format  | 调整视频格式。 | 公开 |
| aformat | 调整音频格式，包括采样格式、采样率和声道布局。 | 公开 |
| volume | 音量调节。 | 公开 |
| aresample | 音频重采样。 | 公开 |
| rotate | 任意角度（0° - 360°）旋转。 | 公开 |
| eq | 调整视频的亮度、对比度、饱和度和伽马值，用于基本的色彩校正和画面风格化。 | 公开 |
| trim | 片段裁剪。 | 公开 |
| split_filter | 将单个输入流拆分为多个输出流。 | 公开 |
| Fps_filter | 抽帧 | 公开 |
## 工具模块Utils
| **模块** | **说明** | **范围** |
| --- | --- | --- |
| string_stream_sink | 将 json 流，或者 string 流 dump 出来，返回 result | 公开 |
| video_stream_demux_1_to_2 | Split 1 input video input stream into 2 output video streams | 公开 |
| video_stream_mux_2_to_1 | Join 2 input video streams into 1 output video stream | 公开 |
## 视频增强 
| **模块** | **说明** | **状态** |
| --- | --- | --- |
| artifact_removal | BSM（去压缩失真） | 授权使用 |
| super_resolution_2x | BSM（2倍超分） | 授权使用 |
| super_resolution_4x | BSM（4倍超分） | 授权使用 |
| deep_perceptual | BSM（降低码率） | 授权使用 |
| deblur | BSM（去模糊） | 授权使用 |
| text_enhance | BSM（文字增强） | 授权使用 |
| adasharper | BSM（锐化） | 授权使用 |
| bmf_roi_cpu | 输入输出视频流，mask | 授权使用 |
| mlnr | BMF_CV（cpu去噪） | 授权使用 |
| sp | BMF_CV（cpu智能增强） | 授权使用 |
| bmf_meow_sync_module | 人像增强 | 授权使用 |
## 音频增强 
| **模块** | **说明** | **范围** |
| --- | --- | --- |
| rx_audio_loudnorm_module | 响度均衡 | 授权使用 |
| audio_declipping_module | 爆音修复 | 授权使用 |
| audio_speech_enhance_module | 人声凸显 | 授权使用 |
| music_atmos_module | 全景声 | 授权使用 |
| music_3d_effect_module | 3d 音效 | 授权使用 |
| audio_super_resolution_module | 音频超分 | 授权使用 |

## 直播增强
| **模块** | **说明** | **范围** |
| --- | --- | --- |
| fake_resolution | 伪高清模块，用于给视频打分判断是否为高清视频 | 授权使用 |
| bas | 下采样模块 | 授权使用 |
| bap | 降噪模块，用bap onnx模型去做 | 授权使用 |
| roi | 提取视频重点区域 | 授权使用 |
| mlnr | 降噪模块，纯算法非模型 | 授权使用 |
| sharp | 锐化模块，纯算法非模型 | 授权使用 |
| jnd | 降噪模块，纯算法非模型 | 授权使用 |
## 视频质检
| **模块** | **说明** | **范围** |
| --- | --- | --- |
| tdi |  | 公开 |
| text_detect |  | 公开 |
| ocr_py |  | 公开 |
| ocd_py |  | 公开 |
| face_detect_py |  | 公开 |
| chiji_detect |  | 公开 |
| bmf_vcc |  | 公开 |
| blurface_detect |  | 公开 |
| noise |  | 公开 |
| vqscorentb |  | 公开 |
| title_detect |  | 公开 |
| textqa |  | 公开 |
| pillarbox_detect |  | 公开 |
| noiselive |  | 公开 |
| fake_resolution |  | 公开 |
| cg_detect |  | 公开 |
| nr_index |  | 公开 |
| blockiness |  | 公开 |
| srqa |  | 公开 |
| srclass |  | 公开 |
| sharpness |  | 公开 |
| sharp_potential |  | 公开 |
| faceqa |  | 公开 |
| facecrop |  | 公开 |
| vqscore |  | 公开 |
| sandwich_detect |  | 公开 |

## 音频质检
| **模块** | **说明** | **范围** |
| --- | --- | --- |
| rx_audio_loudnorm_module |  | 公开 |
| bmf_audio_ssi |  | 公开 |
| audio_score_module |  | 公开 |
| audio_metrics_v2 |  | 公开 |
| aed_module_bmf |  | 公开 |

## 大模型
| **模块** | **说明** | **范围** |
| --- | --- | --- |
| 方舟大模型 | 通过API调用方舟模型服务 | 公开 |
| Qwen 3 | 平台提供的开源大模型服务 | 公开 |

