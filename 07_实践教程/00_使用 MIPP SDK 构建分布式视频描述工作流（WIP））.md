本文将通过构建一个高性能、分布式的**视频描述工作流**，带您深入了解 MIPP SDK 的核心功能。您将学习如何利用分布式计算的强大能力，来高效处理单机难以应对的海量视频数据。
**通过本教程，您将掌握如何：**

* **构建混合工作流**：将平台创建的算子与您本地开发的自定义 Python 算子无缝集成。
* **代码编排工作流**：在 Python 中灵活地定义、连接和执行复杂的多阶段数据处理任务。
* **利用分布式计算**：通过与 Ray 的深度集成，将您的数据处理能力从单机扩展到大规模计算集群。
* **实现本地开发与云端部署**：在本地完成开发和调试，并无缝迁移到线上平台运行。

# 环境准备
## 步骤一：安装 Python 环境
确保已安装 Python 3.9 -3.12 版本。您可通过 `python --version` 命令查看当前版本。
## 步骤二：安装 MIPP CLI
MIPP CLI 是一个命令行工具，用于从 MIPP 平台拉取已创建的算子。
### 方式一：自动安装（推荐）
推荐您使用 [bytebm](https://tap.web.bytedance.net/) 工具进行一键安装。`bytebm` 是一个内部二进制包管理工具，类似于 Homebrew，可以为您自动处理下载、解压和路径配置。
```Bash
# 一键安装 bytebm。
curl -s http://bvc-cdn.byted.org/byteapi/bm | bash
# 使用 bytebm 安装最新版本的 MIPP CLI。
bytebm install mipp
```

<div style="text-align: center"><img src="https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/96317b728ec64bd6b9244613474bcabe~tplv-goo7wpa0wc-image.image" width="1756px" /></div>

### 方式二：手动安装
如果不想安装 `bytebm`，或者自动安装失败，也可以选择手动下载和安装。
MIPP SDK 后续计划提供一个独立的一键安装脚本来进一步简化此过程，在此之前，请先按照以下步骤操作。


1. 访问 [SCM 仓库](https://cloud.bytedance.net/scm/detail/513212/versions?x-resource-account=public&x-bc-region-id=bytedance)并下载最新线上版本的压缩包。
2. 解压下载的压缩包后，可看到如下文件目录结构。请根据您电脑的操作系统（`darwin` 指 macOS）和芯片架构（`amd64` 或 `arm64`），进入对应的文件夹，安装 `mipp` 可执行文件。
   ```Plain Text
   /tmp/bvc/videoarch/mipp/cli/
   └── bin
       ├── darwin-amd64
       │   └── mipp
       ├── darwin-arm64
       │   └── mipp
       ├── info.json
       ├── linux-amd64
       │   └── mipp
       └── linux-arm64
           └── mipp
   ```

   例如，如果您使用的是 Apple M1/M2/M3 芯片的 Mac，应进入 `bin/darwin-arm64` 文件夹，安装 `mipp` 可执行文件。

## 步骤三：安装 MIPP SDK
在您的本地 Python 环境中，通过 pip 安装 MIPP SDK。
```Bash
pip3 install -i https://bytedpypi.byted.org/simple bytedance.mipp

# 如果安装时出现 SSL 证书验证失败的错误，请改用以下命令
# pip3 install -i http://bytedpypi.byted.org/simple bytedance.mipp --trusted-host bytedpypi.byted.org
```

## 步骤四：配置 Docker 环境
在当前版本中，您必须安装并配置 Docker 环境，才能在本地运行从 MIPP 平台拉取的算子。这是因为 MIPP 平台上的算子目前是以独立的 Docker 镜像形式打包和分发的。
MIPP SDK 后续计划支持以进程模式直接运行从平台拉取的算子。届时，SDK 将直接在您的本机启动算子进程，而无需通过 Docker 容器，因此您将不再被强制要求安装 Docker。


1. 安装 Docker，详见官方文档 [Install Docker Engine](https://docs.docker.com/engine/install/)。
2. 配置用户权限：为避免每次都使用 `sudo`，建议执行以下命令，将当前用户添加到 Docker 用户组。详见官方文档 [Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)。
   ```Bash
   sudo groupadd docker
   sudo usermod -aG docker $USER
   # 注销并重新登录，以使新的用户组权限生效。仅仅关闭并重新打开一个终端窗口是无效的。
   # 验证是否可不使用 sudo 运行 docker 命令。如果能成功执行，则代表配置成功。
   docker run hello-world
   ```


## 步骤五：安装依赖项
在开始编写代码前，您需要安装项目所需的所有依赖项。这些依赖项为 MIPP SDK 的运行、AI 模型推理及数据处理等关键环节提供了核心支持。
打开终端，执行以下命令：
```bash
pip3 install \
\
# == MIPP 与 Ray 核心依赖 ==
# 安装 MIPP SDK 及其依赖的分布式计算框架 Ray。
bytedance.mipp \
"bytedray[default,data,serve,bytedance]"~=2.10.0.0 \
\
# == Web 服务与数据序列化 ==
# 安装 FastAPI、Uvicorn 等 Web 服务，以及 MIPP 底层数据交换所需的 Cap'n Proto 序列化库。
fastapi \
uvicorn \
cloudpickle \
pycapnp \
\
# == AI 模型与推理 ==
# 安装本教程所需的 vLLM 推理框架和 ModelScope 模型库，并固定版本以确保可复现性。
vllm==0.7.3 \
transformers==4.47.1 \
modelscope \
\
# == 其他辅助与工具库 ==
# 安装配置管理、张量操作、数值计算、文件锁等常用工具。
hydra-core \
"tensordict<0.6" \
numpy \
pytest \
pybind11 \
codetiming \
byted-wandb \
byted-hdfs-io \
attrs \
```

# 构建分布式视频描述工作流

<img src="data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHhtbG5zOnhsaW5rPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hsaW5rIiB2ZXJzaW9uPSIxLjEiIHdpZHRoPSIxMzI1cHgiIGhlaWdodD0iMzU1cHgiIHZpZXdCb3g9Ii0wLjUgLTAuNSAxMzI1IDM1NSI+PGRlZnMvPjxnPjxwYXRoIGQ9Ik0gMTIyIDE4MiBMIDE5NS42MyAxODIiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiBwb2ludGVyLWV2ZW50cz0ic3Ryb2tlIi8+PHBhdGggZD0iTSAyMDAuODggMTgyIEwgMTkzLjg4IDE4NS41IEwgMTk1LjYzIDE4MiBMIDE5My44OCAxNzguNSBaIiBmaWxsPSIjMDAwMDAwIiBzdHJva2U9IiMwMDAwMDAiIHN0cm9rZS1taXRlcmxpbWl0PSIxMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxyZWN0IHg9IjIiIHk9IjE1MiIgd2lkdGg9IjEyMCIgaGVpZ2h0PSI2MCIgcng9IjkiIHJ5PSI5IiBmaWxsPSIjZmZmZmZmIiBzdHJva2U9IiMwMDAwMDAiIHBvaW50ZXItZXZlbnRzPSJhbGwiLz48ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgtMC41IC0wLjUpIj48Zm9yZWlnbk9iamVjdCBzdHlsZT0ib3ZlcmZsb3c6IHZpc2libGU7IHRleHQtYWxpZ246IGxlZnQ7IiBwb2ludGVyLWV2ZW50cz0ibm9uZSIgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSI+PGRpdiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMTk5OS94aHRtbCIgc3R5bGU9ImRpc3BsYXk6IGZsZXg7IGFsaWduLWl0ZW1zOiB1bnNhZmUgY2VudGVyOyBqdXN0aWZ5LWNvbnRlbnQ6IHVuc2FmZSBjZW50ZXI7IHdpZHRoOiAxMThweDsgaGVpZ2h0OiAxcHg7IHBhZGRpbmctdG9wOiAxODJweDsgbWFyZ2luLWxlZnQ6IDNweDsiPjxkaXYgc3R5bGU9ImJveC1zaXppbmc6IGJvcmRlci1ib3g7IGZvbnQtc2l6ZTogMDsgdGV4dC1hbGlnbjogY2VudGVyOyAiPjxkaXYgc3R5bGU9ImRpc3BsYXk6IGlubGluZS1ibG9jazsgZm9udC1zaXplOiAxMnB4OyBmb250LWZhbWlseTogSGVsdmV0aWNhOyBjb2xvcjogIzAwMDAwMDsgbGluZS1oZWlnaHQ6IDEuMjsgcG9pbnRlci1ldmVudHM6IGFsbDsgd2hpdGUtc3BhY2U6IG5vcm1hbDsgd29yZC13cmFwOiBub3JtYWw7ICI+PGZvbnQgc3R5bGU9ImZvbnQtc2l6ZToxOHB4Ij5IREZTPC9mb250PjwvZGl2PjwvZGl2PjwvZGl2PjwvZm9yZWlnbk9iamVjdD48L2c+PHBhdGggZD0iTSAzMjIgMTgyIEwgMzk1LjYzIDE4MiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJzdHJva2UiLz48cGF0aCBkPSJNIDQwMC44OCAxODIgTCAzOTMuODggMTg1LjUgTCAzOTUuNjMgMTgyIEwgMzkzLjg4IDE3OC41IFoiIGZpbGw9IiMwMDAwMDAiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PHBhdGggZD0iTSAyNjIgMTUyIEwgMjYyIDMyIEwgMzk1LjYzIDMyIiBmaWxsPSJub25lIiBzdHJva2U9IiMwMDAwMDAiIHN0cm9rZS1taXRlcmxpbWl0PSIxMCIgcG9pbnRlci1ldmVudHM9InN0cm9rZSIvPjxwYXRoIGQ9Ik0gNDAwLjg4IDMyIEwgMzkzLjg4IDM1LjUgTCAzOTUuNjMgMzIgTCAzOTMuODggMjguNSBaIiBmaWxsPSIjMDAwMDAwIiBzdHJva2U9IiMwMDAwMDAiIHN0cm9rZS1taXRlcmxpbWl0PSIxMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxwYXRoIGQ9Ik0gMjYyIDIxMiBMIDI2MiAzMjkuNSBMIDM5My40NyAzMjkuNSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJzdHJva2UiLz48cGF0aCBkPSJNIDM5OC43MiAzMjkuNSBMIDM5MS43MiAzMzMgTCAzOTMuNDcgMzI5LjUgTCAzOTEuNzIgMzI2IFoiIGZpbGw9IiMwMDAwMDAiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PHJlY3QgeD0iMjAyIiB5PSIxNTIiIHdpZHRoPSIxMjAiIGhlaWdodD0iNjAiIHJ4PSI5IiByeT0iOSIgZmlsbD0iI2ZmZmZmZiIgc3Ryb2tlPSIjMDAwMDAwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoLTAuNSAtMC41KSI+PGZvcmVpZ25PYmplY3Qgc3R5bGU9Im92ZXJmbG93OiB2aXNpYmxlOyB0ZXh0LWFsaWduOiBsZWZ0OyIgcG9pbnRlci1ldmVudHM9Im5vbmUiIHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiPjxkaXYgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkveGh0bWwiIHN0eWxlPSJkaXNwbGF5OiBmbGV4OyBhbGlnbi1pdGVtczogdW5zYWZlIGNlbnRlcjsganVzdGlmeS1jb250ZW50OiB1bnNhZmUgY2VudGVyOyB3aWR0aDogMTE4cHg7IGhlaWdodDogMXB4OyBwYWRkaW5nLXRvcDogMTgycHg7IG1hcmdpbi1sZWZ0OiAyMDNweDsiPjxkaXYgc3R5bGU9ImJveC1zaXppbmc6IGJvcmRlci1ib3g7IGZvbnQtc2l6ZTogMDsgdGV4dC1hbGlnbjogY2VudGVyOyAiPjxkaXYgc3R5bGU9ImRpc3BsYXk6IGlubGluZS1ibG9jazsgZm9udC1zaXplOiAxMnB4OyBmb250LWZhbWlseTogSGVsdmV0aWNhOyBjb2xvcjogIzAwMDAwMDsgbGluZS1oZWlnaHQ6IDEuMjsgcG9pbnRlci1ldmVudHM6IGFsbDsgd2hpdGUtc3BhY2U6IG5vcm1hbDsgd29yZC13cmFwOiBub3JtYWw7ICI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZToxOHB4Ij5SYXkgRHJpdmVyPC9zcGFuPjwvZGl2PjwvZGl2PjwvZGl2PjwvZm9yZWlnbk9iamVjdD48L2c+PHBhdGggZD0iTSA1MjIgMTgyIEwgNTk1LjYzIDE4MiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJzdHJva2UiLz48cGF0aCBkPSJNIDYwMC44OCAxODIgTCA1OTMuODggMTg1LjUgTCA1OTUuNjMgMTgyIEwgNTkzLjg4IDE3OC41IFoiIGZpbGw9IiMwMDAwMDAiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PHJlY3QgeD0iNDAyIiB5PSIxNTIiIHdpZHRoPSIxMjAiIGhlaWdodD0iNjAiIHJ4PSI5IiByeT0iOSIgZmlsbD0iI2ZmZmZmZiIgc3Ryb2tlPSIjMDAwMDAwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoLTAuNSAtMC41KSI+PGZvcmVpZ25PYmplY3Qgc3R5bGU9Im92ZXJmbG93OiB2aXNpYmxlOyB0ZXh0LWFsaWduOiBsZWZ0OyIgcG9pbnRlci1ldmVudHM9Im5vbmUiIHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiPjxkaXYgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkveGh0bWwiIHN0eWxlPSJkaXNwbGF5OiBmbGV4OyBhbGlnbi1pdGVtczogdW5zYWZlIGNlbnRlcjsganVzdGlmeS1jb250ZW50OiB1bnNhZmUgY2VudGVyOyB3aWR0aDogMTE4cHg7IGhlaWdodDogMXB4OyBwYWRkaW5nLXRvcDogMTgycHg7IG1hcmdpbi1sZWZ0OiA0MDNweDsiPjxkaXYgc3R5bGU9ImJveC1zaXppbmc6IGJvcmRlci1ib3g7IGZvbnQtc2l6ZTogMDsgdGV4dC1hbGlnbjogY2VudGVyOyAiPjxkaXYgc3R5bGU9ImRpc3BsYXk6IGlubGluZS1ibG9jazsgZm9udC1zaXplOiAxMnB4OyBmb250LWZhbWlseTogSGVsdmV0aWNhOyBjb2xvcjogIzAwMDAwMDsgbGluZS1oZWlnaHQ6IDEuMjsgcG9pbnRlci1ldmVudHM6IGFsbDsgd2hpdGUtc3BhY2U6IG5vcm1hbDsgd29yZC13cmFwOiBub3JtYWw7ICI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZToxOHB4Ij5SYXkgV29ya2VyPC9zcGFuPjwvZGl2PjwvZGl2PjwvZGl2PjwvZm9yZWlnbk9iamVjdD48L2c+PHBhdGggZD0iTSA3MjIgMTgyIEwgNzk1LjYzIDE4MiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJzdHJva2UiLz48cGF0aCBkPSJNIDgwMC44OCAxODIgTCA3OTMuODggMTg1LjUgTCA3OTUuNjMgMTgyIEwgNzkzLjg4IDE3OC41IFoiIGZpbGw9IiMwMDAwMDAiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PHJlY3QgeD0iNjAyIiB5PSIxNTIiIHdpZHRoPSIxMjAiIGhlaWdodD0iNjAiIHJ4PSI5IiByeT0iOSIgZmlsbD0iI2ZmZmZmZiIgc3Ryb2tlPSIjMDAwMDAwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoLTAuNSAtMC41KSI+PGZvcmVpZ25PYmplY3Qgc3R5bGU9Im92ZXJmbG93OiB2aXNpYmxlOyB0ZXh0LWFsaWduOiBsZWZ0OyIgcG9pbnRlci1ldmVudHM9Im5vbmUiIHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiPjxkaXYgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkveGh0bWwiIHN0eWxlPSJkaXNwbGF5OiBmbGV4OyBhbGlnbi1pdGVtczogdW5zYWZlIGNlbnRlcjsganVzdGlmeS1jb250ZW50OiB1bnNhZmUgY2VudGVyOyB3aWR0aDogMTE4cHg7IGhlaWdodDogMXB4OyBwYWRkaW5nLXRvcDogMTgycHg7IG1hcmdpbi1sZWZ0OiA2MDNweDsiPjxkaXYgc3R5bGU9ImJveC1zaXppbmc6IGJvcmRlci1ib3g7IGZvbnQtc2l6ZTogMDsgdGV4dC1hbGlnbjogY2VudGVyOyAiPjxkaXYgc3R5bGU9ImRpc3BsYXk6IGlubGluZS1ibG9jazsgZm9udC1zaXplOiAxMnB4OyBmb250LWZhbWlseTogSGVsdmV0aWNhOyBjb2xvcjogIzAwMDAwMDsgbGluZS1oZWlnaHQ6IDEuMjsgcG9pbnRlci1ldmVudHM6IGFsbDsgd2hpdGUtc3BhY2U6IG5vcm1hbDsgd29yZC13cmFwOiBub3JtYWw7ICI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZToxOHB4Ij5EZWNvZGVyPC9zcGFuPjwvZGl2PjwvZGl2PjwvZGl2PjwvZm9yZWlnbk9iamVjdD48L2c+PHBhdGggZD0iTSA5MjIgMTgyIEwgOTk1LjYzIDE4MiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJzdHJva2UiLz48cGF0aCBkPSJNIDEwMDAuODggMTgyIEwgOTkzLjg4IDE4NS41IEwgOTk1LjYzIDE4MiBMIDk5My44OCAxNzguNSBaIiBmaWxsPSIjMDAwMDAwIiBzdHJva2U9IiMwMDAwMDAiIHN0cm9rZS1taXRlcmxpbWl0PSIxMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxyZWN0IHg9IjgwMiIgeT0iMTUyIiB3aWR0aD0iMTIwIiBoZWlnaHQ9IjYwIiByeD0iOSIgcnk9IjkiIGZpbGw9IiNmZmZmZmYiIHN0cm9rZT0iIzAwMDAwMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKC0wLjUgLTAuNSkiPjxmb3JlaWduT2JqZWN0IHN0eWxlPSJvdmVyZmxvdzogdmlzaWJsZTsgdGV4dC1hbGlnbjogbGVmdDsiIHBvaW50ZXItZXZlbnRzPSJub25lIiB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIj48ZGl2IHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hodG1sIiBzdHlsZT0iZGlzcGxheTogZmxleDsgYWxpZ24taXRlbXM6IHVuc2FmZSBjZW50ZXI7IGp1c3RpZnktY29udGVudDogdW5zYWZlIGNlbnRlcjsgd2lkdGg6IDExOHB4OyBoZWlnaHQ6IDFweDsgcGFkZGluZy10b3A6IDE4MnB4OyBtYXJnaW4tbGVmdDogODAzcHg7Ij48ZGl2IHN0eWxlPSJib3gtc2l6aW5nOiBib3JkZXItYm94OyBmb250LXNpemU6IDA7IHRleHQtYWxpZ246IGNlbnRlcjsgIj48ZGl2IHN0eWxlPSJkaXNwbGF5OiBpbmxpbmUtYmxvY2s7IGZvbnQtc2l6ZTogMTJweDsgZm9udC1mYW1pbHk6IEhlbHZldGljYTsgY29sb3I6ICMwMDAwMDA7IGxpbmUtaGVpZ2h0OiAxLjI7IHBvaW50ZXItZXZlbnRzOiBhbGw7IHdoaXRlLXNwYWNlOiBub3JtYWw7IHdvcmQtd3JhcDogbm9ybWFsOyAiPjxzcGFuIHN0eWxlPSJmb250LXNpemU6MThweCI+Q2FwdGlvbjwvc3Bhbj48L2Rpdj48L2Rpdj48L2Rpdj48L2ZvcmVpZ25PYmplY3Q+PC9nPjxwYXRoIGQ9Ik0gMTEyMiAxODIgTCAxMTk1LjYzIDE4MiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJzdHJva2UiLz48cGF0aCBkPSJNIDEyMDAuODggMTgyIEwgMTE5My44OCAxODUuNSBMIDExOTUuNjMgMTgyIEwgMTE5My44OCAxNzguNSBaIiBmaWxsPSIjMDAwMDAwIiBzdHJva2U9IiMwMDAwMDAiIHN0cm9rZS1taXRlcmxpbWl0PSIxMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxyZWN0IHg9IjEwMDIiIHk9IjE1MiIgd2lkdGg9IjEyMCIgaGVpZ2h0PSI2MCIgcng9IjkiIHJ5PSI5IiBmaWxsPSIjZmZmZmZmIiBzdHJva2U9IiMwMDAwMDAiIHBvaW50ZXItZXZlbnRzPSJhbGwiLz48ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgtMC41IC0wLjUpIj48Zm9yZWlnbk9iamVjdCBzdHlsZT0ib3ZlcmZsb3c6IHZpc2libGU7IHRleHQtYWxpZ246IGxlZnQ7IiBwb2ludGVyLWV2ZW50cz0ibm9uZSIgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSI+PGRpdiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMTk5OS94aHRtbCIgc3R5bGU9ImRpc3BsYXk6IGZsZXg7IGFsaWduLWl0ZW1zOiB1bnNhZmUgY2VudGVyOyBqdXN0aWZ5LWNvbnRlbnQ6IHVuc2FmZSBjZW50ZXI7IHdpZHRoOiAxMThweDsgaGVpZ2h0OiAxcHg7IHBhZGRpbmctdG9wOiAxODJweDsgbWFyZ2luLWxlZnQ6IDEwMDNweDsiPjxkaXYgc3R5bGU9ImJveC1zaXppbmc6IGJvcmRlci1ib3g7IGZvbnQtc2l6ZTogMDsgdGV4dC1hbGlnbjogY2VudGVyOyAiPjxkaXYgc3R5bGU9ImRpc3BsYXk6IGlubGluZS1ibG9jazsgZm9udC1zaXplOiAxMnB4OyBmb250LWZhbWlseTogSGVsdmV0aWNhOyBjb2xvcjogIzAwMDAwMDsgbGluZS1oZWlnaHQ6IDEuMjsgcG9pbnRlci1ldmVudHM6IGFsbDsgd2hpdGUtc3BhY2U6IG5vcm1hbDsgd29yZC13cmFwOiBub3JtYWw7ICI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZToxOHB4Ij5PdXRwdXRzPC9zcGFuPjwvZGl2PjwvZGl2PjwvZGl2PjwvZm9yZWlnbk9iamVjdD48L2c+PHJlY3QgeD0iMTIwMiIgeT0iMTUyIiB3aWR0aD0iMTIwIiBoZWlnaHQ9IjYwIiByeD0iOSIgcnk9IjkiIGZpbGw9IiNmZmZmZmYiIHN0cm9rZT0iIzAwMDAwMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKC0wLjUgLTAuNSkiPjxmb3JlaWduT2JqZWN0IHN0eWxlPSJvdmVyZmxvdzogdmlzaWJsZTsgdGV4dC1hbGlnbjogbGVmdDsiIHBvaW50ZXItZXZlbnRzPSJub25lIiB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIj48ZGl2IHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hodG1sIiBzdHlsZT0iZGlzcGxheTogZmxleDsgYWxpZ24taXRlbXM6IHVuc2FmZSBjZW50ZXI7IGp1c3RpZnktY29udGVudDogdW5zYWZlIGNlbnRlcjsgd2lkdGg6IDExOHB4OyBoZWlnaHQ6IDFweDsgcGFkZGluZy10b3A6IDE4MnB4OyBtYXJnaW4tbGVmdDogMTIwM3B4OyI+PGRpdiBzdHlsZT0iYm94LXNpemluZzogYm9yZGVyLWJveDsgZm9udC1zaXplOiAwOyB0ZXh0LWFsaWduOiBjZW50ZXI7ICI+PGRpdiBzdHlsZT0iZGlzcGxheTogaW5saW5lLWJsb2NrOyBmb250LXNpemU6IDEycHg7IGZvbnQtZmFtaWx5OiBIZWx2ZXRpY2E7IGNvbG9yOiAjMDAwMDAwOyBsaW5lLWhlaWdodDogMS4yOyBwb2ludGVyLWV2ZW50czogYWxsOyB3aGl0ZS1zcGFjZTogbm9ybWFsOyB3b3JkLXdyYXA6IG5vcm1hbDsgIj48c3BhbiBzdHlsZT0iZm9udC1zaXplOjE4cHgiPkhERlM8L3NwYW4+PC9kaXY+PC9kaXY+PC9kaXY+PC9mb3JlaWduT2JqZWN0PjwvZz48cGF0aCBkPSJNIDUyMiAzMiBMIDU5NS42MyAzMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJzdHJva2UiLz48cGF0aCBkPSJNIDYwMC44OCAzMiBMIDU5My44OCAzNS41IEwgNTk1LjYzIDMyIEwgNTkzLjg4IDI4LjUgWiIgZmlsbD0iIzAwMDAwMCIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJhbGwiLz48cmVjdCB4PSI0MDIiIHk9IjIiIHdpZHRoPSIxMjAiIGhlaWdodD0iNjAiIHJ4PSI5IiByeT0iOSIgZmlsbD0iI2ZmZmZmZiIgc3Ryb2tlPSIjMDAwMDAwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoLTAuNSAtMC41KSI+PGZvcmVpZ25PYmplY3Qgc3R5bGU9Im92ZXJmbG93OiB2aXNpYmxlOyB0ZXh0LWFsaWduOiBsZWZ0OyIgcG9pbnRlci1ldmVudHM9Im5vbmUiIHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiPjxkaXYgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkveGh0bWwiIHN0eWxlPSJkaXNwbGF5OiBmbGV4OyBhbGlnbi1pdGVtczogdW5zYWZlIGNlbnRlcjsganVzdGlmeS1jb250ZW50OiB1bnNhZmUgY2VudGVyOyB3aWR0aDogMTE4cHg7IGhlaWdodDogMXB4OyBwYWRkaW5nLXRvcDogMzJweDsgbWFyZ2luLWxlZnQ6IDQwM3B4OyI+PGRpdiBzdHlsZT0iYm94LXNpemluZzogYm9yZGVyLWJveDsgZm9udC1zaXplOiAwOyB0ZXh0LWFsaWduOiBjZW50ZXI7ICI+PGRpdiBzdHlsZT0iZGlzcGxheTogaW5saW5lLWJsb2NrOyBmb250LXNpemU6IDEycHg7IGZvbnQtZmFtaWx5OiBIZWx2ZXRpY2E7IGNvbG9yOiAjMDAwMDAwOyBsaW5lLWhlaWdodDogMS4yOyBwb2ludGVyLWV2ZW50czogYWxsOyB3aGl0ZS1zcGFjZTogbm9ybWFsOyB3b3JkLXdyYXA6IG5vcm1hbDsgIj48c3BhbiBzdHlsZT0iZm9udC1zaXplOjE4cHgiPlJheSBXb3JrZXI8L3NwYW4+PC9kaXY+PC9kaXY+PC9kaXY+PC9mb3JlaWduT2JqZWN0PjwvZz48cGF0aCBkPSJNIDcyMiAzMiBMIDc5NS42MyAzMiIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJzdHJva2UiLz48cGF0aCBkPSJNIDgwMC44OCAzMiBMIDc5My44OCAzNS41IEwgNzk1LjYzIDMyIEwgNzkzLjg4IDI4LjUgWiIgZmlsbD0iIzAwMDAwMCIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJhbGwiLz48cmVjdCB4PSI2MDIiIHk9IjIiIHdpZHRoPSIxMjAiIGhlaWdodD0iNjAiIHJ4PSI5IiByeT0iOSIgZmlsbD0iI2ZmZmZmZiIgc3Ryb2tlPSIjMDAwMDAwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoLTAuNSAtMC41KSI+PGZvcmVpZ25PYmplY3Qgc3R5bGU9Im92ZXJmbG93OiB2aXNpYmxlOyB0ZXh0LWFsaWduOiBsZWZ0OyIgcG9pbnRlci1ldmVudHM9Im5vbmUiIHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiPjxkaXYgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkveGh0bWwiIHN0eWxlPSJkaXNwbGF5OiBmbGV4OyBhbGlnbi1pdGVtczogdW5zYWZlIGNlbnRlcjsganVzdGlmeS1jb250ZW50OiB1bnNhZmUgY2VudGVyOyB3aWR0aDogMTE4cHg7IGhlaWdodDogMXB4OyBwYWRkaW5nLXRvcDogMzJweDsgbWFyZ2luLWxlZnQ6IDYwM3B4OyI+PGRpdiBzdHlsZT0iYm94LXNpemluZzogYm9yZGVyLWJveDsgZm9udC1zaXplOiAwOyB0ZXh0LWFsaWduOiBjZW50ZXI7ICI+PGRpdiBzdHlsZT0iZGlzcGxheTogaW5saW5lLWJsb2NrOyBmb250LXNpemU6IDEycHg7IGZvbnQtZmFtaWx5OiBIZWx2ZXRpY2E7IGNvbG9yOiAjMDAwMDAwOyBsaW5lLWhlaWdodDogMS4yOyBwb2ludGVyLWV2ZW50czogYWxsOyB3aGl0ZS1zcGFjZTogbm9ybWFsOyB3b3JkLXdyYXA6IG5vcm1hbDsgIj48c3BhbiBzdHlsZT0iZm9udC1zaXplOjE4cHgiPkRlY29kZXI8L3NwYW4+PC9kaXY+PC9kaXY+PC9kaXY+PC9mb3JlaWduT2JqZWN0PjwvZz48cGF0aCBkPSJNIDkyMiAzMiBMIDEwNzIgMzIgTCAxMDcyIDEzNS42MyIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJzdHJva2UiLz48cGF0aCBkPSJNIDEwNzIgMTQwLjg4IEwgMTA2OC41IDEzMy44OCBMIDEwNzIgMTM1LjYzIEwgMTA3NS41IDEzMy44OCBaIiBmaWxsPSIjMDAwMDAwIiBzdHJva2U9IiMwMDAwMDAiIHN0cm9rZS1taXRlcmxpbWl0PSIxMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxyZWN0IHg9IjgwMiIgeT0iMiIgd2lkdGg9IjEyMCIgaGVpZ2h0PSI2MCIgcng9IjkiIHJ5PSI5IiBmaWxsPSIjZmZmZmZmIiBzdHJva2U9IiMwMDAwMDAiIHBvaW50ZXItZXZlbnRzPSJhbGwiLz48ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgtMC41IC0wLjUpIj48Zm9yZWlnbk9iamVjdCBzdHlsZT0ib3ZlcmZsb3c6IHZpc2libGU7IHRleHQtYWxpZ246IGxlZnQ7IiBwb2ludGVyLWV2ZW50cz0ibm9uZSIgd2lkdGg9IjEwMCUiIGhlaWdodD0iMTAwJSI+PGRpdiB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMTk5OS94aHRtbCIgc3R5bGU9ImRpc3BsYXk6IGZsZXg7IGFsaWduLWl0ZW1zOiB1bnNhZmUgY2VudGVyOyBqdXN0aWZ5LWNvbnRlbnQ6IHVuc2FmZSBjZW50ZXI7IHdpZHRoOiAxMThweDsgaGVpZ2h0OiAxcHg7IHBhZGRpbmctdG9wOiAzMnB4OyBtYXJnaW4tbGVmdDogODAzcHg7Ij48ZGl2IHN0eWxlPSJib3gtc2l6aW5nOiBib3JkZXItYm94OyBmb250LXNpemU6IDA7IHRleHQtYWxpZ246IGNlbnRlcjsgIj48ZGl2IHN0eWxlPSJkaXNwbGF5OiBpbmxpbmUtYmxvY2s7IGZvbnQtc2l6ZTogMTJweDsgZm9udC1mYW1pbHk6IEhlbHZldGljYTsgY29sb3I6ICMwMDAwMDA7IGxpbmUtaGVpZ2h0OiAxLjI7IHBvaW50ZXItZXZlbnRzOiBhbGw7IHdoaXRlLXNwYWNlOiBub3JtYWw7IHdvcmQtd3JhcDogbm9ybWFsOyAiPjxzcGFuIHN0eWxlPSJmb250LXNpemU6MThweCI+Q2FwdGlvbjwvc3Bhbj48L2Rpdj48L2Rpdj48L2Rpdj48L2ZvcmVpZ25PYmplY3Q+PC9nPjxwYXRoIGQ9Ik0gNTIyIDMyMiBMIDU5NS42MyAzMjIiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiBwb2ludGVyLWV2ZW50cz0ic3Ryb2tlIi8+PHBhdGggZD0iTSA2MDAuODggMzIyIEwgNTkzLjg4IDMyNS41IEwgNTk1LjYzIDMyMiBMIDU5My44OCAzMTguNSBaIiBmaWxsPSIjMDAwMDAwIiBzdHJva2U9IiMwMDAwMDAiIHN0cm9rZS1taXRlcmxpbWl0PSIxMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxyZWN0IHg9IjQwMiIgeT0iMjkyIiB3aWR0aD0iMTIwIiBoZWlnaHQ9IjYwIiByeD0iOSIgcnk9IjkiIGZpbGw9IiNmZmZmZmYiIHN0cm9rZT0iIzAwMDAwMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKC0wLjUgLTAuNSkiPjxmb3JlaWduT2JqZWN0IHN0eWxlPSJvdmVyZmxvdzogdmlzaWJsZTsgdGV4dC1hbGlnbjogbGVmdDsiIHBvaW50ZXItZXZlbnRzPSJub25lIiB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIj48ZGl2IHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hodG1sIiBzdHlsZT0iZGlzcGxheTogZmxleDsgYWxpZ24taXRlbXM6IHVuc2FmZSBjZW50ZXI7IGp1c3RpZnktY29udGVudDogdW5zYWZlIGNlbnRlcjsgd2lkdGg6IDExOHB4OyBoZWlnaHQ6IDFweDsgcGFkZGluZy10b3A6IDMyMnB4OyBtYXJnaW4tbGVmdDogNDAzcHg7Ij48ZGl2IHN0eWxlPSJib3gtc2l6aW5nOiBib3JkZXItYm94OyBmb250LXNpemU6IDA7IHRleHQtYWxpZ246IGNlbnRlcjsgIj48ZGl2IHN0eWxlPSJkaXNwbGF5OiBpbmxpbmUtYmxvY2s7IGZvbnQtc2l6ZTogMTJweDsgZm9udC1mYW1pbHk6IEhlbHZldGljYTsgY29sb3I6ICMwMDAwMDA7IGxpbmUtaGVpZ2h0OiAxLjI7IHBvaW50ZXItZXZlbnRzOiBhbGw7IHdoaXRlLXNwYWNlOiBub3JtYWw7IHdvcmQtd3JhcDogbm9ybWFsOyAiPjxzcGFuIHN0eWxlPSJmb250LXNpemU6MThweCI+UmF5IFdvcmtlcjwvc3Bhbj48L2Rpdj48L2Rpdj48L2Rpdj48L2ZvcmVpZ25PYmplY3Q+PC9nPjxwYXRoIGQ9Ik0gNzIyIDMyMiBMIDc5NS42MyAzMjIiIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiBwb2ludGVyLWV2ZW50cz0ic3Ryb2tlIi8+PHBhdGggZD0iTSA4MDAuODggMzIyIEwgNzkzLjg4IDMyNS41IEwgNzk1LjYzIDMyMiBMIDc5My44OCAzMTguNSBaIiBmaWxsPSIjMDAwMDAwIiBzdHJva2U9IiMwMDAwMDAiIHN0cm9rZS1taXRlcmxpbWl0PSIxMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxyZWN0IHg9IjYwMiIgeT0iMjkyIiB3aWR0aD0iMTIwIiBoZWlnaHQ9IjYwIiByeD0iOSIgcnk9IjkiIGZpbGw9IiNmZmZmZmYiIHN0cm9rZT0iIzAwMDAwMCIgcG9pbnRlci1ldmVudHM9ImFsbCIvPjxnIHRyYW5zZm9ybT0idHJhbnNsYXRlKC0wLjUgLTAuNSkiPjxmb3JlaWduT2JqZWN0IHN0eWxlPSJvdmVyZmxvdzogdmlzaWJsZTsgdGV4dC1hbGlnbjogbGVmdDsiIHBvaW50ZXItZXZlbnRzPSJub25lIiB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIj48ZGl2IHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8xOTk5L3hodG1sIiBzdHlsZT0iZGlzcGxheTogZmxleDsgYWxpZ24taXRlbXM6IHVuc2FmZSBjZW50ZXI7IGp1c3RpZnktY29udGVudDogdW5zYWZlIGNlbnRlcjsgd2lkdGg6IDExOHB4OyBoZWlnaHQ6IDFweDsgcGFkZGluZy10b3A6IDMyMnB4OyBtYXJnaW4tbGVmdDogNjAzcHg7Ij48ZGl2IHN0eWxlPSJib3gtc2l6aW5nOiBib3JkZXItYm94OyBmb250LXNpemU6IDA7IHRleHQtYWxpZ246IGNlbnRlcjsgIj48ZGl2IHN0eWxlPSJkaXNwbGF5OiBpbmxpbmUtYmxvY2s7IGZvbnQtc2l6ZTogMTJweDsgZm9udC1mYW1pbHk6IEhlbHZldGljYTsgY29sb3I6ICMwMDAwMDA7IGxpbmUtaGVpZ2h0OiAxLjI7IHBvaW50ZXItZXZlbnRzOiBhbGw7IHdoaXRlLXNwYWNlOiBub3JtYWw7IHdvcmQtd3JhcDogbm9ybWFsOyAiPjxzcGFuIHN0eWxlPSJmb250LXNpemU6MThweCI+RGVjb2Rlcjwvc3Bhbj48L2Rpdj48L2Rpdj48L2Rpdj48L2ZvcmVpZ25PYmplY3Q+PC9nPjxwYXRoIGQ9Ik0gOTIyIDMyMiBMIDEwNzYuMiAzMjIgTCAxMDc2LjE2IDIyMi4zOSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjMDAwMDAwIiBzdHJva2UtbWl0ZXJsaW1pdD0iMTAiIHBvaW50ZXItZXZlbnRzPSJzdHJva2UiLz48cGF0aCBkPSJNIDEwNzYuMTYgMjE3LjE0IEwgMTA3OS42NiAyMjQuMTQgTCAxMDc2LjE2IDIyMi4zOSBMIDEwNzIuNjYgMjI0LjE0IFoiIGZpbGw9IiMwMDAwMDAiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PHJlY3QgeD0iODAyIiB5PSIyOTIiIHdpZHRoPSIxMjAiIGhlaWdodD0iNjAiIHJ4PSI5IiByeT0iOSIgZmlsbD0iI2ZmZmZmZiIgc3Ryb2tlPSIjMDAwMDAwIiBwb2ludGVyLWV2ZW50cz0iYWxsIi8+PGcgdHJhbnNmb3JtPSJ0cmFuc2xhdGUoLTAuNSAtMC41KSI+PGZvcmVpZ25PYmplY3Qgc3R5bGU9Im92ZXJmbG93OiB2aXNpYmxlOyB0ZXh0LWFsaWduOiBsZWZ0OyIgcG9pbnRlci1ldmVudHM9Im5vbmUiIHdpZHRoPSIxMDAlIiBoZWlnaHQ9IjEwMCUiPjxkaXYgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkveGh0bWwiIHN0eWxlPSJkaXNwbGF5OiBmbGV4OyBhbGlnbi1pdGVtczogdW5zYWZlIGNlbnRlcjsganVzdGlmeS1jb250ZW50OiB1bnNhZmUgY2VudGVyOyB3aWR0aDogMTE4cHg7IGhlaWdodDogMXB4OyBwYWRkaW5nLXRvcDogMzIycHg7IG1hcmdpbi1sZWZ0OiA4MDNweDsiPjxkaXYgc3R5bGU9ImJveC1zaXppbmc6IGJvcmRlci1ib3g7IGZvbnQtc2l6ZTogMDsgdGV4dC1hbGlnbjogY2VudGVyOyAiPjxkaXYgc3R5bGU9ImRpc3BsYXk6IGlubGluZS1ibG9jazsgZm9udC1zaXplOiAxMnB4OyBmb250LWZhbWlseTogSGVsdmV0aWNhOyBjb2xvcjogIzAwMDAwMDsgbGluZS1oZWlnaHQ6IDEuMjsgcG9pbnRlci1ldmVudHM6IGFsbDsgd2hpdGUtc3BhY2U6IG5vcm1hbDsgd29yZC13cmFwOiBub3JtYWw7ICI+PHNwYW4gc3R5bGU9ImZvbnQtc2l6ZToxOHB4Ij5DYXB0aW9uPC9zcGFuPjwvZGl2PjwvZGl2PjwvZGl2PjwvZm9yZWlnbk9iamVjdD48L2c+PC9nPjwvc3ZnPg==" from="flow-chart" payload="{&quot;data&quot;:{&quot;mxGraphModel&quot;:{&quot;dx&quot;:&quot;1319&quot;,&quot;dy&quot;:&quot;781&quot;,&quot;grid&quot;:&quot;1&quot;,&quot;gridSize&quot;:&quot;10&quot;,&quot;guides&quot;:&quot;1&quot;,&quot;tooltips&quot;:&quot;1&quot;,&quot;connect&quot;:&quot;1&quot;,&quot;arrows&quot;:&quot;1&quot;,&quot;fold&quot;:&quot;1&quot;,&quot;page&quot;:&quot;1&quot;,&quot;pageScale&quot;:&quot;1&quot;,&quot;pageWidth&quot;:&quot;827&quot;,&quot;pageHeight&quot;:&quot;1169&quot;},&quot;mxCellMap&quot;:{&quot;8ScGjli6&quot;:{&quot;id&quot;:&quot;8ScGjli6&quot;},&quot;ggMlGRBT&quot;:{&quot;id&quot;:&quot;ggMlGRBT&quot;,&quot;parent&quot;:&quot;8ScGjli6&quot;},&quot;YQKwW8Rd&quot;:{&quot;id&quot;:&quot;YQKwW8Rd&quot;,&quot;value&quot;:&quot;&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;sxKFLraT&quot;,&quot;target&quot;:&quot;hZtmC9f3&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;sxKFLraT&quot;:{&quot;id&quot;:&quot;sxKFLraT&quot;,&quot;value&quot;:&quot;<font style=\&quot;font-size:18px\&quot;>HDFS</font>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;100&quot;,&quot;y&quot;:&quot;320&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;BmbcXV7w&quot;:{&quot;id&quot;:&quot;BmbcXV7w&quot;,&quot;value&quot;:&quot;&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;hZtmC9f3&quot;,&quot;target&quot;:&quot;x8UWOZL0&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;IdooxfMo&quot;:{&quot;id&quot;:&quot;IdooxfMo&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.5;exitY=0;exitDx=0;exitDy=0;entryX=0;entryY=0.5;entryDx=0;entryDy=0;&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;hZtmC9f3&quot;,&quot;target&quot;:&quot;5g1sgWL1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;rMfySsYC&quot;:{&quot;id&quot;:&quot;rMfySsYC&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.5;exitY=1;exitDx=0;exitDy=0;entryX=-0.018;entryY=0.625;entryDx=0;entryDy=0;entryPerimeter=0;&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;hZtmC9f3&quot;,&quot;target&quot;:&quot;8yv2thU8&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;,&quot;-0-Array&quot;:{&quot;as&quot;:&quot;points&quot;,&quot;-0-mxPoint&quot;:{&quot;x&quot;:&quot;360&quot;,&quot;y&quot;:&quot;498&quot;}}}},&quot;hZtmC9f3&quot;:{&quot;id&quot;:&quot;hZtmC9f3&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Ray Driver</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;300&quot;,&quot;y&quot;:&quot;320&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;p5g83eJb&quot;:{&quot;id&quot;:&quot;p5g83eJb&quot;,&quot;value&quot;:&quot;&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;x8UWOZL0&quot;,&quot;target&quot;:&quot;zD9ONQJU&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;x8UWOZL0&quot;:{&quot;id&quot;:&quot;x8UWOZL0&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Ray Worker</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;500&quot;,&quot;y&quot;:&quot;320&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;2Epbzoaz&quot;:{&quot;id&quot;:&quot;2Epbzoaz&quot;,&quot;value&quot;:&quot;&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;zD9ONQJU&quot;,&quot;target&quot;:&quot;GWeDewob&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;zD9ONQJU&quot;:{&quot;id&quot;:&quot;zD9ONQJU&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Decoder</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;700&quot;,&quot;y&quot;:&quot;320&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;LOtcGzMp&quot;:{&quot;id&quot;:&quot;LOtcGzMp&quot;,&quot;value&quot;:&quot;&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;GWeDewob&quot;,&quot;target&quot;:&quot;DBWDF5jk&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;GWeDewob&quot;:{&quot;id&quot;:&quot;GWeDewob&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Caption</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;900&quot;,&quot;y&quot;:&quot;320&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;v86LNAxz&quot;:{&quot;id&quot;:&quot;v86LNAxz&quot;,&quot;value&quot;:&quot;&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;DBWDF5jk&quot;,&quot;target&quot;:&quot;hBvQ6Hsw&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;DBWDF5jk&quot;:{&quot;id&quot;:&quot;DBWDF5jk&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Outputs</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;1100&quot;,&quot;y&quot;:&quot;320&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;hBvQ6Hsw&quot;:{&quot;id&quot;:&quot;hBvQ6Hsw&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>HDFS</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;1300&quot;,&quot;y&quot;:&quot;320&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;HBfcHi4d&quot;:{&quot;id&quot;:&quot;HBfcHi4d&quot;,&quot;value&quot;:&quot;&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;5g1sgWL1&quot;,&quot;target&quot;:&quot;d5wKuDzh&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;5g1sgWL1&quot;:{&quot;id&quot;:&quot;5g1sgWL1&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Ray Worker</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;500&quot;,&quot;y&quot;:&quot;170&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;svNEE2Z2&quot;:{&quot;id&quot;:&quot;svNEE2Z2&quot;,&quot;value&quot;:&quot;&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;d5wKuDzh&quot;,&quot;target&quot;:&quot;BxoVblJh&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;d5wKuDzh&quot;:{&quot;id&quot;:&quot;d5wKuDzh&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Decoder</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;700&quot;,&quot;y&quot;:&quot;170&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;rTyYR8zl&quot;:{&quot;id&quot;:&quot;rTyYR8zl&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;BxoVblJh&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;,&quot;-0-mxPoint&quot;:{&quot;x&quot;:&quot;1170&quot;,&quot;y&quot;:&quot;310&quot;,&quot;as&quot;:&quot;targetPoint&quot;}}},&quot;BxoVblJh&quot;:{&quot;id&quot;:&quot;BxoVblJh&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Caption</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;900&quot;,&quot;y&quot;:&quot;170&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;9AafuzTN&quot;:{&quot;id&quot;:&quot;9AafuzTN&quot;,&quot;value&quot;:&quot;&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;8yv2thU8&quot;,&quot;target&quot;:&quot;ApAhYgTc&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;8yv2thU8&quot;:{&quot;id&quot;:&quot;8yv2thU8&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Ray Worker</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;500&quot;,&quot;y&quot;:&quot;460&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;Ax6n8Hkd&quot;:{&quot;id&quot;:&quot;Ax6n8Hkd&quot;,&quot;value&quot;:&quot;&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;ApAhYgTc&quot;,&quot;target&quot;:&quot;ukMOH0up&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;ApAhYgTc&quot;:{&quot;id&quot;:&quot;ApAhYgTc&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Decoder</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;700&quot;,&quot;y&quot;:&quot;460&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;eVdwIDrF&quot;:{&quot;id&quot;:&quot;eVdwIDrF&quot;,&quot;style&quot;:&quot;edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;entryX=0.618;entryY=1.067;entryDx=0;entryDy=0;entryPerimeter=0;&quot;,&quot;edge&quot;:&quot;1&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;source&quot;:&quot;ukMOH0up&quot;,&quot;target&quot;:&quot;DBWDF5jk&quot;,&quot;-0-mxGeometry&quot;:{&quot;relative&quot;:&quot;1&quot;,&quot;as&quot;:&quot;geometry&quot;}},&quot;ukMOH0up&quot;:{&quot;id&quot;:&quot;ukMOH0up&quot;,&quot;value&quot;:&quot;<span style=\&quot;font-size:18px\&quot;>Caption</span>&quot;,&quot;style&quot;:&quot;rounded=1;whiteSpace=wrap;html=1;&quot;,&quot;parent&quot;:&quot;ggMlGRBT&quot;,&quot;vertex&quot;:&quot;1&quot;,&quot;diagramName&quot;:&quot;RoundedRectangle&quot;,&quot;diagramCategory&quot;:&quot;general&quot;,&quot;-0-mxGeometry&quot;:{&quot;x&quot;:&quot;900&quot;,&quot;y&quot;:&quot;460&quot;,&quot;width&quot;:&quot;120&quot;,&quot;height&quot;:&quot;60&quot;,&quot;as&quot;:&quot;geometry&quot;}}},&quot;mxCellList&quot;:[&quot;8ScGjli6&quot;,&quot;ggMlGRBT&quot;,&quot;YQKwW8Rd&quot;,&quot;sxKFLraT&quot;,&quot;BmbcXV7w&quot;,&quot;IdooxfMo&quot;,&quot;rMfySsYC&quot;,&quot;hZtmC9f3&quot;,&quot;p5g83eJb&quot;,&quot;x8UWOZL0&quot;,&quot;2Epbzoaz&quot;,&quot;zD9ONQJU&quot;,&quot;LOtcGzMp&quot;,&quot;GWeDewob&quot;,&quot;v86LNAxz&quot;,&quot;DBWDF5jk&quot;,&quot;hBvQ6Hsw&quot;,&quot;HBfcHi4d&quot;,&quot;5g1sgWL1&quot;,&quot;svNEE2Z2&quot;,&quot;d5wKuDzh&quot;,&quot;rTyYR8zl&quot;,&quot;BxoVblJh&quot;,&quot;9AafuzTN&quot;,&quot;8yv2thU8&quot;,&quot;Ax6n8Hkd&quot;,&quot;ApAhYgTc&quot;,&quot;eVdwIDrF&quot;,&quot;ukMOH0up&quot;]},&quot;lastEditTime&quot;:0,&quot;snapshot&quot;:&quot;&quot;}" />

分布式视频描述工作流能够将海量视频转化为视频内容的文字描述。

1. 数据输入
   工作流的起点是一个位于指定 HDFS 上的 Parquet 文件。该文件的每一行代表一个独立的处理任务，并包含两个关键字段：视频文件 URI（`video_path`）和所需 AI 模型 ID（`model_id`）。
2. 任务分发
   主程序（`main.py`）作为 Ray Driver 负责读取 Parquet 文件。通过调用 MIPP SDK 的 `mipp.workflow()` 方法，将任务分发至集群中的多个 Ray Worker 进程，以实现大规模的并行处理。
3. 数据处理
   在每个 Ray Worker 内部，都会针对分配到的任务执行一个由两个节点组成的 MIPP Graph：
   * Decoder 节点：视频解码
      * 此节点使用从 MIPP 平台拉取的算子 `ffmpeg_decoder_1`。
      * 该算子根据输入的 `video_path` 解码视频，并产出视频帧流，然后将视频帧流传递给下一个节点。
   * Caption 节点：内容描述
      * 此节点运行您本地编写的 `CaptionWorker` 算子，并接收上一节点输出的视频帧流。
      * 其内部逻辑包括：对视频帧流进行采样（抽帧），调用 AI 模型为每个采样帧生成描述性文本，最后将所有结果汇总起来。
4. 结果输出
   MIPP 负责收集所有 Ray Worker 的返回结果，并最终将这些结构化数据以 Parquet 格式写回指定 HDFS。


Parquet 文件格式如下所示。
| id | video_path | model_id |
| --- | --- | --- |
| 0 | hdfs://big_bunny_10s_30fps.mp4 | Qwen/Qwen2-VL-2B-Instruct |
| 1 | hdfs://big_bunny_10s_30fps.mp4 | Qwen/Qwen2-VL-2B-Instruct |
## 步骤一：拉取平台算子到本地
使用 MIPP CLI，将 MIPP 平台上创建好的 `ffmpeg_decoder_1` 算子拉取到本地，用于将视频解码为视频帧流。

1. 设置 MIPP 平台访问凭证。
   选择以下任一方式，在终端执行相应命令。
   * 方式一：使用服务账号密钥（Secret）。您可在[我的服务账号列表](https://cloud.bytedance.net/iam/acls/account/list?listTab=1&x-resource-account=public&x-bc-region-id=bytedance&x-bc-vregion=China-North&x-bc-vdc=http)，单击服务账号，进入详情页查看服务账号密钥。
      ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/f30e7f60b9b14764a1c7695c28c09e1c~tplv-goo7wpa0wc-image.image)
      ```Bash
      export MIPP_CLI_SECRET="your-service-account-secret"
      ```

   * 方式二：使用 JWT Token。有关如何获取 JWT Token，详见[获取 JWT Token](https://cloud.bytedance.net/docs/bytecloud/docs/63c4c6df7e9d2a021ec21002/6440b460e22f2f0253c7c7f4?x-resource-account=public&x-bc-region-id=bytedance&x-bc-vregion=China-North&x-bc-vdc=http#8612778f)。
      ```Bash
      export MIPP_CLI_JWT_TOKEN="your-jwt-token"
      ```

   以上命令设置的凭证仅在当前终端窗口内有效。如果关闭或新开一个终端窗口，您需要重新运行此命令。
   如果您希望每次打开终端时都无需重复设置，可以将 `export` 命令添加到您终端的启动配置文件中。
   
   1. 在您的 `~/.zshrc` (推荐，适用于 macOS) 或 `~/.bashrc` (适用于 Linux/旧版 macOS) 文件的末尾添加上述 `export` 命令。
   2. 保存文件，然后重新打开一个新的终端窗口即可生效。

2. 执行以下命令，拉取算子元信息到本地。
   ```Plain Text
   # @1 表示算子版本 1，本地运行算子需要指定具体的算子版本。此处表示拉取 prodia_test 空间下 ffmpeg_decoder_1 算子的算子版本 1。
   # --idc 表示指定机房，--force 表示覆盖本地同名文件。
   mipp pull prodia_test/ffmpeg_decoder_1@1 --idc=cn --force
   ```

   命令执行成功后，会返回算子元数据文件的路径，其中 `meta.yaml `文件内包含算子的 Docker 镜像地址。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/2013e83914704f028510641a71c42bcf~tplv-goo7wpa0wc-image.image)
3. 拉取算子 Docker 镜像到本地。
   打开 `meta.yaml` 文件，找到 `image_url` 字段，并使用 `docker pull` 命令将镜像拉取到本地。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/356e8d01a2374cedb1d472852b475fa3~tplv-goo7wpa0wc-image.image)
   ```Plain Text
   # 从 meta.yaml 文件中找到类似下面的镜像地址并拉取。
   docker pull hub.byted.org/videofaas/toutiao.v_lambda.p_simple_decoder_fux7pg:c8c38d78ee2bb61be89093cb30bea15d
   ```


## 步骤二：编写 CaptionWorker 算子

1. 在编写 `CaptionWorker` 算子之前，您必须先定义视频帧的数据结构，以确保算子能够正确解析上游节点传入的二进制数据。
   在您的项目根目录下创建 `utils.py` 文件，并将以下内容粘贴到其中。
   ```Python
   VIDEO_FRAME_CAPNP = """@0xee3aa07a81b47f44;
   
   struct Rational {
       num @0 :Int64;
       den @1 :Int64;
   }
   
   struct Map(Key, Value) {
     entries @0 :List(Entry);
     struct Entry {
       key @0 :Key;
       value @1 :Value;
     }
   }
   
   struct Buffer {
       data @0: Data;
       numelement @1: Int64;
       scalartype @2: Int64;
   }
   
   struct Tensor {
       buffer @0 :Buffer;
       shape @1 :List(Int64);
       strides @2 :List(Int64);
   }
   
   struct PixelInfo {
       pixelformat @0 :Int64;
       colorspace @1 :Int64;
       colorrange @2 :Int64;
       colorprimaries @3 :Int64;
       colortrc @4 :Int64;
   }
   
   struct VideoFrame {
       pts @0 :Int64;
       duration @1 :Int64;
       timebase @2 :Rational;
       metadata @3 :Map(Text, Text);
       width @4 :Int32;
       height @5 :Int32;
       tensors @6 :List(Tensor);
       pixelinfo @7 :PixelInfo;
   }
   """
   ```

2. 编写 `CaptionWorker` 算子。该算子负责接收视频帧流、抽帧并调用 AI 模型生成描述文本。
   将算子实现为一个 Python 类可以更好地管理昂贵的 AI 模型资源（只加载一次）。MIPP 框架会按约定调用该类的生命周期方法。
   在您的项目根目录下创建 `caption.py` 文件，并将以下内容粘贴到其中。
   ```Python
   import os
   import logging
   import json
   import numpy as np
   from PIL import Image
   import capnp
   import torch
   from utils import VIDEO_FRAME_CAPNP
   from filelock import FileLock
   from modelscope import snapshot_download
   from bytedance import mipp
   import ray
   from typing import Any, Dict
   
   # 环境变量。设置多 GPU 通信库 NCCL 的兼容性参数。
   # 在某些不支持 GPU 间点对点(P2P)直接通信的环境中，此设置可防止程序因 NCCL 错误而崩溃。
   os.environ["NCCL_IGNORE_DISABLED_P2P"] = "1"
   
   logging.basicConfig(level=logging.INFO, format="%(message)s")
   
   
   # 定义 CaptionWorker 算子所需的计算资源。
   resource_caption = mipp.Resource(
       # 指定资源的类型：请求一台配备了 A10 型号 GPU 的机器。
       resource_type=mipp.ResourceType.GPU_A10,
       # 分配 16 个 CPU 核心。
       cpu=16
       # 分配 32 GB (32 * 1024 MB) 内存。      
       mem=32 * 1024,
       # 指定资源的数量：需要分配 1 张 A10 类型的 GPU 卡。    
       gpu=1,
   )
   
   
   # 定义 CaptionWorker 算子。
   # @mipp.remote 装饰器会将这个普通的 Python 类，转换为一个可被 MIPP 框架远程调度和执行的算子。
   @mipp.remote(resources=[resource_caption])
   class CaptionWorker:
   # 实现算子生命周期方法。
       def __init__(self, option=None):
           """
           生命周期方法 1: 构造函数 (轻量级初始化)
           在这里设置初始变量，不执行任何耗时操作。
           """    
           self.option = option or {}
           self.frame_count = 0
           self.video_schema = None     # 用于解析视频帧数据。
           self.llm = None              # vLLM 推理引擎实例。
           self.sampling_params = None  # 模型采样参数。
           self.results = []            # 存储所有帧的推理结果。
   
           #  获取要使用的模型 ID，例如，Qwen/Qwen2-VL-2B-Instruct。
           self.model_id = self.option.get("model_id")
           self.local_model_path = None  # 模型下载后的本地绝对路径。
   
       def _lazy_init(self):
           """
           重量级初始化函数（懒加载）。
           包含模型下载和加载等耗时操作，通过 start() 方法被调用。
           """        
           # 为 vLLM 设置必要的环境变量。
           os.environ["VLLM_WORKER_MULTIPROC_METHOD"] = "spawn"
           os.environ["VLLM_INSPECT_IN_PROCESS"] = "1"
           os.environ["VLLM_REGISTER_DUMMY_DEVICES"] = "1"
           os.environ["VLLM_SKIP_PEXPECT_CHECK"] = "1"
           os.environ["VLLM_PYTHON_EXECUTABLE"] = "/usr/local/bin/python3"
           import sys
           if not sys.executable:
               sys.executable = "/usr/local/bin/python3"
       
           # 1. 加载视频帧的数据结构（Schema）。具体数据结构，详见上一步。
           if self.video_schema is None:
               if not os.path.exists("video_frame.capnp"):
                   with open("video_frame.capnp", "w") as f: f.write(VIDEO_FRAME_CAPNP)
               self.video_schema = capnp.load("video_frame.capnp")
   
           # 2. 下载并缓存模型 (带文件锁的并发安全下载)。
           # 将模型统一下载到同一个宿主机的 /tmp/mipp/models 文件夹，供所有 Ray Worker 复用。
           if self.local_model_path is None:
               base_cache_dir = "/tmp/mipp/models"
               os.makedirs(base_cache_dir, exist_ok=True)
   
               lock_file = os.path.join(base_cache_dir, "download.lock")
               logging.info(f">>> [Init] Checking model '{self.model_id}' in {base_cache_dir}...")
   
               try:
                   # 使用文件锁，防止多个 Ray Worker 进程同时下载同一个模型导致文件损坏。
                   with FileLock(lock_file):
                       # snapshot_download 内部会自动判断模型缓存是否存在，存在则直接返回路径，不存在则下载。    
                       self.local_model_path = snapshot_download(
                           self.model_id,
                           cache_dir=base_cache_dir
                       )
                   logging.info(f">>> [Init] Model ready at: {self.local_model_path}")
               except Exception as e:
                   logging.info(f">>> [Init] Model download failed: {e}")
                   return  # 停止初始化。
   
           # 3. 初始化 vLLM 推理引擎。
           if self.llm is None:
               try:
                   from vllm import LLM, SamplingParams
                   logging.info(f">>> [Init] Loading vLLM from {self.local_model_path}...")
   
                   self.llm = LLM(
                       model=self.local_model_path,  # 使用下载后的绝对路径。
                       trust_remote_code=True,
                       dtype="bfloat16",
                       gpu_memory_utilization=0.4, 
                       enforce_eager=True,
                       enable_chunked_prefill=False,
                       max_num_seqs=1,
                       limit_mm_per_prompt={"image": 1},
                       max_model_len=4096
                   )
                   self.sampling_params = SamplingParams(temperature=0.1, max_tokens=50, stop=["<|endoftext|>"])
                   logging.info(">>> [Init] Ready.")
               except Exception as e:
                   logging.info(f">>> [Init] Failed: {e}")
   
       def start(self, node_id: int, options: str) -> int:
           """
           生命周期方法 2: 启动
           执行懒加载。
           """
           self._lazy_init()
           # 如果初始化失败（如模型加载失败），返回非 0 以表示错误。
           if self.video_schema is None or self.llm is None: return -1
           return 0
   
       def process(self, task):
           """
           生命周期方法 3: 处理
           核心处理循环，MIPP 会反复调用此方法，直到上游节点结束输出。
           """
           input_ids = task.get_input_stream_ids()
           for in_id in input_ids:
               while not task.InputStreamEmpty(in_id):
                   try:
                       pkt = task.PopPacket(in_id)
                       if pkt.timestamp() > 9e18:  # EOF
                           task.set_timestamp(9223372036854775807)
                           return 0
   
                       self.frame_count += 1
                       # 抽帧逻辑：每 30 秒抽一帧。
                       if self.frame_count % 30 != 1: continue
   
                       # 通过预定义的 Schema，将分段的原始二进制数据反序列化成一个 VideoFrame 对象。
                       raw_ref = pkt.data()
                       segs = raw_ref.segments() if callable(raw_ref.segments) else raw_ref.segments
                       seg_bytes = [bytes(s) for s in segs]
                       vf = self.video_schema.VideoFrame.from_segments(seg_bytes)
   
                       # 色彩空间转换：将 I420 (YUV) 格式转换为模型可用的 RGB 格式。
                       planes = [t.buffer.data for t in vf.tensors]
                       yuv = np.frombuffer(b''.join(planes), dtype=np.uint8)
                       
                       h, w = vf.height, vf.width
                       Y = yuv[0 : w*h].reshape((h, w))
                       U_start = w * h
                       U_end = U_start + (w * h) // 4
                       U = yuv[U_start : U_end].reshape((h // 2, w // 2))
                       V = yuv[U_end : ].reshape((h // 2, w // 2))
                       U = U.repeat(2, axis=0).repeat(2, axis=1)
                       V = V.repeat(2, axis=0).repeat(2, axis=1)
                       U = U[:h, :w]
                       V = V[:h, :w]
                       Y, U, V = Y.astype(np.int32), U.astype(np.int32), V.astype(np.int32)
                       rgb = np.zeros((h, w, 3), dtype=np.uint8)
                       rgb[..., 0] = np.clip(Y + 1.402 * (V - 128), 0, 255)
                       rgb[..., 1] = np.clip(Y - 0.344136 * (U - 128) - 0.714136 * (V - 128), 0, 255)
                       rgb[..., 2] = np.clip(Y + 1.772 * (U - 128), 0, 255)
                       pil_img = Image.fromarray(rgb)
   
                       # 调用 AI 模型进行推理。
                       prompt = "<|vision_start|><|image_pad|><|vision_end|>Describe this image."
                       inputs = {"prompt": prompt, "multi_modal_data": {"image": pil_img}}
   
                       req_out = self.llm.generate([inputs], self.sampling_params)
                       text = req_out[0].outputs[0].text.strip()
                       # 记录推理结果。
                       logging.info(f">>> #{self.frame_count}: {text}")
                       self.results.append({"frame": self.frame_count, "caption": text})
   
                       # 清理内存，防止在 GPU 循环中出现内存泄漏或竞争问题。
                       del inputs, pil_img, yuv, rgb
                       if torch.cuda.is_available(): torch.cuda.synchronize()
   
                   except Exception as e:
                       logging.info(f">>> Error: {e}")
                       return -1
           return 0
   
       def close(self, node_id):
           """
           生命周期方法 4: 关闭
           在所有数据都处理完毕后被调用，用于返回最终的汇总结果。
           返回值必须是 (code, str) 格式，其中 code 为状态码，str 为结果数据。
           """
           return 0, json.dumps(self.results)
   ```


## 步骤三：编排工作流
将平台拉取的 `ffmpeg_decoder_1` 算子和上一步编写的 `CaptionWorker` 算子组合成一个完整的工作流，并在真实的数据上运行起来。
在 `caption.py` 文件中，添加以下内容，编排工作流。
```Python
import os
import logging
import json
import numpy as np
from PIL import Image
import capnp
import torch
from utils import VIDEO_FRAME_CAPNP
from filelock import FileLock
from modelscope import snapshot_download
from bytedance import mipp
import ray
from typing import Any, Dict


# ___ 定义 CaptionWorker 算子。 ___
# ...... 详见步骤二 ......

# 定义工作流资源配置。这只是 run_caption 函数本身所需的资源，非常小。真正消耗资源的 CaptionWorker 算子，其资源已在其定义中声明 (resource_caption)。
resource_driver = mipp.Resource(
    resource_type=mipp.ResourceType.CPU,
    cpu=1,
    mem=1024,
)

# 定义工作流函数 (每行数据的处理逻辑) 。该函数将被应用到输入数据集的每一行。
@mipp.remote(resources=[resource_driver])
def run_caption(row: Dict[str, Any]) -> Dict[str, Any]:    
    """
    为单条数据（一个视频）构建并运行 MIPP Graph。
    """
    # 从输入行中获取视频路径和模型 ID。
    model_id = str(row.get("model_id", "") or "")
    video_path = str(row.get("video_path", "") or "")
    cur_id = str(row.get("id", "") or "")

    # 在本地测试时，必须开启 Docker 模式，以便运行容器化的 ffmpeg_decoder_1 算子。
    mipp.init(enable_docker=True, runtime_env={})

    try:
    # 创建一个 Graph，用于定义本次任务的数据流。
        graph = mipp.Graph()

        # 添加 decoder 节点 (容器模式)。ffmpeg_decoder_1 是从 MIPP 平台拉取的算子，以“容器模式”运行，即在一个独立的、隔离的 Docker 容器中执行。
        decoder = graph.module('prodia_test/ffmpeg_decoder_1@1',
                               outputs=['video', 'audio'], #  声明希望从该节点获取 video 和 audio 两个输出流。
                               option={"input_path": video_path})

        # 添加 CaptionWorker 节点 (进程模式)。CaptionWorker 是您本地编写的算子，以“进程模式”运行，即作为一个普通进程直接在主机上执行，使其能直接访问主机文件系统（/tmp/mipp/models 路径），从而实现 AI 模型的共享缓存。
        graph.module(CaptionWorker,
                    # 将此节点的输入连接到 decoder 节点的 video 输出流。
                     inputs=[decoder['video']],
                     outputs=[], 
                     option={"debug": True, "model_id": model_id})
        # 执行 Graph，并等待其完成。
        logging.info(">>> Running...")
        res = graph.run()
        # 返回结果。
        logging.info(f">>> Finished. Captions: {len(json.loads(res['node_results'][1]['output']))}")
        logging.info(f">>> Finished. Captions: {res}")
        return {
            "result_data": res,
            "id": cur_id,
        }

    except Exception as e:
        logging.info(f">>> Failed: {e}")
        return {
            "result_data": f"run graph failed: {str(e)}",
            "id": cur_id,
        }

# 程序主入口：定义数据源、执行工作流并保存结果。
if __name__ == "__main__":
    # 初始化 Ray 和 MIPP SDK。
    ray.init(ignore_reinit_error=True)
    mipp.init()
    
    # 从 HDFS 读取 Parquet 文件作为输入数据集。请将 "hdfs://xxx/" 替换为您的实际文件路径。
    ds = ray.data.read_parquet("hdfs://xxx/")
    # 将工作流应用到数据集的每一行。 MIPP SDK 会负责底层的分布式调度和执行。
    out_ds = mipp.workflow(
        dataset=ds,
        fn=run_caption, 
        runtime_env={}, 
        # 性能调优参数（适用于高级用户）
        # （可选）提交阶段配置。
        submit_batch_size=1, 
        submit_ray_actor_pool_size=1,  
        cpus_per_submit_actor=0.2, 
        # （可选）任务队列中最多允许堆积多少个待处理的任务。这是一个“反压”机制，可以防止因处理速度跟不上提交速度而导致的内存溢出。
        max_pending=30, 
        # （可选）结果获取阶段配置。
        get_batch_size=1, 
        get_ray_actor_pool_size=1, 
        cpus_per_get_actor=0.2 
    )

    # (可选，用于本地调试) 打印输出结果，以便快速验证。
    #results = out_ds.take_all()
    #for i, row in enumerate(results):
    #    logging.info(f"Row {i}: {row}")
        
    # 将汇总的输出结果以 Parquet 格式写回 HDFS。 请将 "hdfs://xxx/" 替换为您的目标输出路径。
    out_ds.write_parquet("hdfs://xxx/")
```

## 步骤四：本地运行和验证
在项目根目录下，直接运行 `caption.py` 程序。
```Python
python3 caption.py
```

工作流函数会自动搭建模拟环境，启动 MIPP Agent Server 进程、Ray 任务，以及相关 Ray Worker 进程。
输出结果示例如下所示。
```JSON
Row 0: {'result_data': {'code': 0, 'node_results': {0: {'code': 0, 'output': ''}, 1: {'code': 0, 'output': '[{"frame": 1, "caption": "A black and white photo of a man in a suit and tie standing in front of a white wall."}, {"frame": 31, "caption": "In this image, we can see a white background with a blue text that says \\"Big Buck Bunny.\\" There is also a butterfly silhouette on the right side of the text. The text and the butterfly are the only elements in the image."}, {"frame": 61, "caption": "The image is a logo for a company called \\"Big Buck Bunny.\\" The logo features the words \\"Big Buck Bunny\\" in a stylized font, with a butterfly silhouette on the right side of the text. The butterfly is white and has a blue"}, {"frame": 91, "caption": ""}, {"frame": 121, "caption": "In the image, there is a blue background with a white butterfly flying in the middle. The butterfly is positioned in the middle of the image, slightly to the right. The butterfly is white and has a small tail. The background is light blue and"}, {"frame": 151, "caption": "A pink cloud is floating in the sky, with a tree and a bird flying nearby. The sky is partly cloudy."}, {"frame": 181, "caption": "This image is a beautiful and serene scene of a pink and blue sky with fluffy clouds. The sky is filled with a mix of pink and blue hues, creating a soft and dreamy atmosphere. In the foreground, there are green trees and bushes,"}, {"frame": 211, "caption": "A pink cloud is in the sky, with a forest in the foreground. The sky is partly cloudy."}, {"frame": 241, "caption": "A pink cloud is in the sky, and there are trees and bushes in the foreground. The sky is blue with some clouds. The trees and bushes are green. The image has a dreamy, pastel-colored filter."}, {"frame": 271, "caption": ""}]'}}}, 'id': '0'}
Row 1: {'result_data': {'code': 0, 'node_results': {0: {'code': 0, 'output': ''}, 1: {'code': 0, 'output': '[{"frame": 1, "caption": "A black and white photo of a man in a suit and tie standing in front of a white wall."}, {"frame": 31, "caption": "In this image, we can see a white background with a blue text that says \\"Big Buck Bunny.\\" There is also a butterfly silhouette on the right side of the text. The text and the butterfly are the only elements in the image."}, {"frame": 61, "caption": "The image is a logo for a company called \\"Big Buck Bunny.\\" The logo features the words \\"Big Buck Bunny\\" in a stylized font, with a butterfly silhouette on the right side of the text. The butterfly is white and has a blue"}, {"frame": 91, "caption": ""}, {"frame": 121, "caption": "In the image, there is a blue background with a white butterfly flying in the middle. The butterfly is positioned in the middle of the image, slightly to the right. The butterfly is white and has a small tail. The background is light blue and"}, {"frame": 151, "caption": "A pink cloud is floating in the sky, with a tree and a bird flying nearby. The sky is partly cloudy."}, {"frame": 181, "caption": "This image is a beautiful and serene scene of a pink and blue sky with fluffy clouds. The sky is filled with a mix of pink and blue hues, creating a soft and dreamy atmosphere. In the foreground, there are green trees and bushes,"}, {"frame": 211, "caption": "A pink cloud is in the sky, with a forest in the foreground. The sky is partly cloudy."}, {"frame": 241, "caption": "A pink cloud is in the sky, and there are trees and bushes in the foreground. The sky is blue with some clouds. The trees and bushes are green. The image has a dreamy, pastel-colored filter."}, {"frame": 271, "caption": ""}]'}}}, 'id': '1'}
```

## 步骤五：将工作流提交到平台
当您在本地完成开发和调试后，只需微小的改动即可将工作流提交到 MIPP 平台，利用平台强大的计算资源进行大规模处理。

1. 修改工作流代码，将其修改为线上模式。
   ```Python
   @mipp.remote(resources=[resource_driver])
   def run_caption(row: Dict[str, Any]) -> Dict[str, Any]:
       model_id = str(row.get("model_id", "") or "")
       video_path = str(row.get("video_path", "") or "")
       cur_id = str(row.get("id", "") or "")
   
       # 关闭 Docker 模式：线上环境由平台管理资源，不再需要本地 Docker。
       mipp.init(runtime_env={})
   
       try:
           graph = mipp.Graph()
   
           #  调整算子名称：线上调用算子时，无需指定算子版本（如 @1），平台会默认使用当前区域下业务版本（Deployment）绑定的算子版本。
           decoder = graph.module('prodia_test/ffmpeg_decoder_1',
                                  outputs=['video', 'audio'],
                                  option={"input_path": video_path})
   
           graph.module(CaptionWorker,
                        inputs=[decoder['video']],
                        outputs=[],
                        option={"debug": True, "model_id": model_id})
   
           logging.info(">>> Running...")
           res = graph.run()
           logging.info(f">>> Finished. Captions: {len(json.loads(res['node_results'][1]['output']))}")
           logging.info(f">>> Finished. Captions: {res}")
           return {
               "result_data": res,
               "id": cur_id,
           }
   
       except Exception as e:
           logging.info(f">>> Failed: {e}")
           return {
               "result_data": f"run graph failed: {str(e)}",
               "id": cur_id,
           }
   ```

2. 将工作流代码打包上传到 SCM 仓库。
3. 构建基础镜像，并打包相关依赖。
   ```Plain Text
   ARG REGION=china-north-lf
   
   FROM aliyun-sin-hub.byted.org/base/debian.bookworm.python311:latest as aliyun_sg
   FROM aliyun-va-hub.byted.org/base/debian.bookworm.python311:latest as aliyun_va
   FROM hub.byted.org/base/debian.bookworm.python311:latest as china-north-lf
   FROM use-hub.byted.org/base/debian.bookworm.python311:latest as us-east
   FROM hub.tiktoke.org/base/debian.bookworm.python311:latest as us-east-red
   
   FROM ${REGION}
   
   ENV DEBIAN_FRONTEND=noninteractive \
       PATH=/opt/common_tools:$PATH \
       # 此处强制 pip 使用公司内部的高速镜像源。确保无论基础镜像如何配置，您都能快速、可靠地安装所有 Python 依赖，避免因网络问题导致的安装缓慢或失败。
       PIP_INDEX_URL=https://bytedpypi.byted.org/simple \
       PIP_TRUSTED_HOST=bytedpypi.byted.org
   
   RUN apt-get update && apt-get install -y --no-install-recommends \
       build-essential \
       curl \
       wget \
       git \
       vim \
       unzip \
       procps \
       && apt-get clean && rm -rf /var/lib/apt/lists/*
   
   RUN pip3 install --upgrade pip setuptools wheel
   
   RUN pip3 install --no-cache-dir vllm==0.7.3 && \
       pip3 install --no-cache-dir \
           transformers==4.47.1 \
           hydra-core \
           "tensordict<0.6" \
           numpy \
           pytest \
           pybind11 \
           codetiming \
           byted-wandb
   
   RUN pip3 uninstall -y ray bytedray && \
       pip3 install "bytedray[default,data,serve,bytedance]"~=2.10.0.0 && \
       pip3 install --no-cache-dir pydantic --upgrade && \
       pip3 install byted-hdfs-io attrs
   
   RUN pip3 install \
       "bytedance-mipp" \
       "pycapnp" \
       "modelscope"
   ```

4. 进入 MIPP [批量处理](https://cloud.bytedance.net/mipp/batch_jobs_2?_clu=default&_idc=lf&domainId=prodia_test&x-bc-vdc=http&x-bc-vregion=China-North&x-resource-account=public&x-bc-region-id=bytedance)页面，完成以下操作：
   1. 单击**新建**，新建一个批量处理任务。
   2. 在 **Create Batch Job** 页面选择 **Ray 作业**。
   3. 完成以下配置并单击**确认**，MIPP 平台会基于提交的表单构建一个新的镜像，作为 Ray Worker、工作流和 Caption Operator 的镜像
      ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/7e8a4acfe1f2498c9971768f82b066be~tplv-goo7wpa0wc-image.image)
      | 参数 | 描述 |
      | --- | --- |
      | Task List | 执行任务的 MIPP 任务队列。详见[任务队列](/fgy8hcby/dzetv8l6)。 |
      | Cluster/Megatron Queue Name | Ray Worker 的资源来源，不填用 MIPP 平台资源，否则用用户资源。 |
      | Scm 仓库 | Ray Driver 代码仓库，需要包含 Python Driver 文件 (即上面的文件)。 |
      | Scm 版本 | Ray Driver 代码仓库版本。 |
      | SCM Load Path | Ray Driver 代码仓库的目标部署路径。示例值：`modules`。 |
      | Runtime | 用于指定 MIPP 平台在执行您的工作流代码时，应该使用哪个版本的 Python 解释器。此处选择的版本，**必须**与您本地开发、测试和打包依赖时所使用的 Python 版本**严格保持一致**。 |
      | Runtime Binary Path | 基础镜像的 Python 路径。 |
      | Base Image | 您在上一步构建的基础镜像，如 `hub.byted.org/base/xxxx:xxxxxx` |
      | Architecture | 用于指定 MIPP 平台应该使用哪一种类型的 CPU 来运行您的任务。 <br>  <br> * **x86_64**：目前最主流、最通用的处理器架构。多数情况选择该选项。 <br> * **aarch64：​**一种更现代、通常能效比更高的处理器架构。**只有当您明确知道**您的基础镜像和所有依赖都是为 `aarch64` 架构编译和构建时，才选择该选项。 |
      | Ray Boot Script <br>  | Ray Driver 进程的启动脚本，如 `python3 /opt/tiger/modules/main.py`，指向您 SCM 部署位置的 Python 文件。 |
      |  Ray Head Resource | Ray Driver 节点资源规格。根据您的算子资源需求填写。 |
      | Ray Worker Resource | Ray Worker 节点资源规格。根据您的算子资源需求填写。 |
      |  Number of Ray Workers | 启动的 Ray Worker 数量。 |
      | Ray Parameters | Ray 原生参数。 <br> 建议传入以下参数，传入后即便 Ray 作业完成，集群也不会退出，从而保证 Ray Dashboard URL 仍然可用，便于查看结果和排查问题，确认无误后手动停止批量处理任务即可释放资源。 <br>  <br> * **key**：`ray.io/dont-shutdown-cluster-after-job-finished` <br> * **value**：`true` <br>  <br> Ray 作业被停止后，Ray Dashboard URL 将不再可用。 <br>  |
      | Envs | 工作流执行所在镜像需要包含的环境变量。必须包含以下环境变量配置： <br>  <br> * **key**：`MIPP_SECRET` <br> * **value**：访问 MIPP 平台的服务账号 Secret。 |
      | Image Dependencies | 工作流镜像需要的其他依赖，如 SCM、APT、PIP、BMF 等。 |
      | Container Resource | 可以留空，默认已支持 CPU、A10、L20、H20。 |

## 步骤六： 管理任务与查看运行结果
当您将工作流提交到 MIPP 平台后，可在 MIPP 平台监控任务状态、查看运行结果等。
### 管理批量处理任务
在 MIPP [批量处理](https://cloud.bytedance.net/mipp/batch_jobs_2?_clu=default&_idc=lf&domainId=prodia_test&x-bc-vdc=http&x-bc-vregion=China-North&x-resource-account=public&x-bc-region-id=bytedance)页面，您可以完成以下操作：

* 单击 **Details**，在**任务详情**页查看任务详情。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/cc275648c9ab4ab79525ab5e61413cad~tplv-goo7wpa0wc-image.image)
* 通过 Ray Dashboard URL 查看 Ray 作业执行详情。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/ce8cb87613714e4da885663bb9a206a2~tplv-goo7wpa0wc-image.image)
* 查看任务实时状态。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/3a71c3bb2fd74f96af802cf8a66bd69d~tplv-goo7wpa0wc-image.image)
* **停止与重启**：您可以随时手动停止正在运行的任务，或重启暂停的任务。
   ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/2186d130358a42858c1372efae05ced0~tplv-goo7wpa0wc-image.image)

### 查看运行结果
当任务完成后，输出的结果会写入您指定的 HDFS 路径。
每一行结果的输出样例如下所示。
```JSON
Row 0: {'result_data': {'run_id': 'l2:385:75969********', 'code': 0, 'error': '', 'node_results': {0: {}, 1: {'output': '[{"frame": 1, "caption": ""}, {"frame": 31, "caption": ""}, {"frame": 61, "caption": ""}, {"frame": 91, "caption": ""}, {"frame": 121, "caption": ""}, {"frame": 151, "caption": "A tree with moss on it."}, {"frame": 181, "caption": ""}, {"frame": 211, "caption": "A tree trunk with moss and roots growing out of it. The trunk is surrounded by grass and rocks. The background is a forest with trees and bushes. The lighting is bright and sunny. The image has a magical and serene atmosphere."}, {"frame": 241, "caption": "A large tree with moss on it."}, {"frame": 271, "caption": ""}]'}}}, 'id': '0'}
```

# 附录
## 使用 `mipp.workflow_batch` 进行批处理
当需要处理海量数据（例如，数万个视频文件）时，逐个启动 MIPP Graph 会产生较大的调度开销。批处理允许将多个任务（例如 10 个视频）打包成一个批次，然后用一个函数统一处理，从而：

* **摊薄开销**：显著减少任务调度和资源初始化的次数。
* **提升吞吐**：尤其是在 AI 推理等场景下，一次向 GPU 提交一个批次的数据，能更充分地利用硬件，效率远高于逐个提交。

`mipp.workflow_batch` 与 `mipp.workflow` 存在以下差异。

* `mipp.workflow_batch`（批处理模式）
   * **工作模式**：从数据集中批量读取多行数据（批次大小由 `size` 参数指定），将多行数据打包成一个列表，然后将这**整个批次**一次性传递给您的处理函数。例如，`mipp.workflow_batch(ds, rayhandler, size=10)` 会对数据集 `ds` 中的每 10 行 `row` 执行一次 `rayhandler([row1, row2, ..., row10])`。
   * **适用场景**：当您需要最大化处理吞吐量时，应使用此模式。通过一次性处理多条数据，您可以显著分摊模型加载、资源初始化等固定开销。这在 GPU 推理等计算密集型任务中，性能提升尤为明显。
* `mipp.workflow`（逐行处理模式）
   * **工作模式**：逐行读取数据集，并为**每一行数据**都独立调用一次您的处理函数。例如，`mipp.workflow(ds, my_handler)` 会对数据集 `ds` 中的每一行 `row` 都执行一次 `my_handler(row)`。
   * **适用场景**：当处理逻辑相对简单，且每次操作之间相互独立时，此模式是理想选择。代码直观，非常适合用于功能入门和快速验证。

