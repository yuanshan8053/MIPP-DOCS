您需要通过引用算子的 SDK，开发能在 MIPP 平台上运行的算子。MIPP 平台目前支持多种语言的 SDK，请根据您的业务场景选择：

* [Python SDK（推荐）](/fgy8hcby/qzecgd0q)：使用最广泛，提供最丰富的 IO 拓展能力（内置 TOS、HDFS、LarkDrive 等文件的上传与下载），适用于绝大多数常规算子开发。
* [Golang SDK](/fgy8hcby/qzecgd0q)：高性能且接入简单，适合对并发有一定要求的常规业务。
* C++ SDK（仅限特定应用）：仅面向对极致性能有严苛要求，或存在大量 C++ 历史资产的业务。
   C++ SDK 不是算子开发的主要推荐方式，缺乏高级 IO 封装，使用前必须与 MIPP 团队进行需求评估。 详情请参阅[C++ SDK 开发指南（仅限特定应用）](/fgy8hcby/h4gug4kc)。


本文将重点介绍 Python SDK 和 Golang SDK 的接入方式及其提供的拓展能力。
# Python SDK（推荐）
Python SDK 使用更广泛，功能更丰富，例如提供了 TOS 上传与下载、HDFS 下载等功能。
## 安装
Python 库托管在公司的私有源 [Luban](https://luban.bytedance.net/pypi/publish/detail/233/) 上。在安装 Python SDK 前，请参考以下指南配置 pip 以使用私有源：

* [Python 私有源使用指南](https://bytedance.larkoffice.com/wiki/wikcnApN5RWx8y5oyDl3vXVq6lb?302from=wiki&redirect_from_shortcut=1)
* [pip 私有源设置](https://python.byted.org/pip-setup.html)

执行以下命令，安装最新版本的 Python SDK。
```Shell
pip3 install -i https://bytedpypi.byted.org/simple bytedance.prodia
```

## 引用 SDK

1. 进入您的项目目录。此处以目录 `operator` 为例。
   ```Bash
   cd operator
   ```

2. （可选 - 非 IDL 方式接入文档待补充）推荐定义算子接口，并生成代码。
   1. 创建 `protobuf` 接口文件，例如 `operators.proto`。
      ```Bash
      mkdir -p api/ && cd api
      vim operators.proto
      ```

   2. `protobuf` 接口文件内容如下所示。
      ```ProtoBuf
      syntax = "proto3";
      
      package bytedance.test;
      
      service ProdiaOperators {
        rpc Echo(EchoRequest) returns (EchoResponse) {}
      }
      
      message EchoRequest {
        string msg = 1;
      }
      
      message EchoResponse {
        string msg = 1;
      }
      ```

      其中，`service ProdiaOperators`为固定写法，后续通过 `cli` 生成框架代码依赖该定义。
   3. 从 `proto` 文件为对应语言生成模型代码文件。
      ```Bash
      > protoc --python_out=. --pyi_out=. operators.proto
      # 注意：--pyi_out 依赖 protoc version >= 3.20.0
      
      > tree .
      .
      └── api
          ├── operators.proto
          ├── operators_pb2.py
          └── operators_pb2.pyi
      ```

3. 编辑 `operator.py`，实现 TaskHandler（算子的能力）。
   ```Python
   from bytedance.prodia import operator
   from bytedance.prodia import error
   from bytedance.prodia import io
   from api import operators_pb2
   
   @operator.wrapper
   def my_operator(req: operators_pb2.EchoRequest, ctx: operator.Context):
       if not req.msg:
           # 0-99 为 MIPP 平台内部错误码，避免在 User Handler 中使用。
           raise error.ProdiaError(1000, "msg is required", None)
   
       resp = operators_pb2.EchoResponse()
       resp.msg = req.msg
   
       return resp
   ```


## 拓展能力
### 上传与下载文件
[io.py](https://code.byted.org/videoarch/prodia-sdk-py/blob/master/bytedance/prodia/io.py) 提供以下功能：

* 文件下载（`download`）：从 HTTP/HTTPS、TOS（Toutiao Object Storage，存储团队提供的对象存储服务）、tmp (临时存储目录)、LarkDrive、HDFS 等来源下载多种格式的文件到本地。
* 文件上传（`upload`）：将多种格式的本地文件上传至 TOS、Mosaic、LarkDrive 或 tmp。
* 文件夹创建（`create_folder`）：在云存储（通常是 TOS）中预先生成一个文件夹的 Object ID（OID），用于后续在该文件夹下上传或下载文件。

#### 前提条件

* 如需使用 SDK 提供的 HDFS 下载功能，您必须完成以下配置：
   * 添加 SCM 依赖：在创建算子时，添加 [hdfs_client](https://cloud.bytedance.net/scm/detail/260052/versions?x-resource-account=public&x-bc-region-id=bytedance) SCM 依赖，部署路径可设置为 `hdfs_client`。
      ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/232fe7830a5a4374b05b4840e479ce1f~tplv-goo7wpa0wc-image.image)
   * 添加环境变量：在创建算子时，添加环境变量 `HDFS_CLIENT_PATH` 并设置其值为 HDFS 二进制可执行文件的路径。例如当添加 SCM 依赖时将部署路径设置为 `hdfs_client`，则环境变量 `HDFS_CLIENT_PATH` 的值为 `/opt/tiger/hdfs_client/bin/hdfs`。
      ![Image](https://p9-arcosite.byteimg.com/tos-cn-i-goo7wpa0wc/f3f5fbb646f54067be9afd723d565566~tplv-goo7wpa0wc-image.image)
   * 配置 Consul 地址：SDK 会根据运行时（`Runtime`）所在的数据中心（IDC）自动配置 HDFS Consul 地址。一般无需手动配置，但在跨机房等特殊场景下，您可以通过添加环境变量 `CPP_HDFS_NN_CONSUL_NAME` 来指定 HDFS Consul 地址。
   * 配置 HDFS 鉴权：参考[配置 HDFS 鉴权](https://cloud.bytedance.net/docs/hdfs/docs/64352557d09433021c36170d/6454a7f08126d6021ca43b09?x-resource-account=public&x-bc-region-id=bytedance)，为 PSM `toutiao.videoarch.order` 及算子 PSM 授权。
      算子 PSM 可在算子详情页的**基础信息**页签下查看。

* TOS 文件的上传和下载均基于视频架构 [Terminator](https://bytedance.larkoffice.com/docx/GMrAd5lYdoNRmLxSuvccc6qwn0g) 组件实现，因此必须获取 IAM 凭证。
   1. 申请凭证：申请基于视频架构的 IAM 凭证。详见 [IAM 权限申请流程](https://bytedance.larkoffice.com/docx/doxcnT2orxANAKeMoBGSwvZHvMe)。申请通过后，可获得 AccessKey ID（AK）和 SecretAccess Key（SK）。
   2. 提供凭证：通过以下任一方式向 SDK 提供有效的 AK 和 SK。
      * 按次传入：在调用 `download` 或 `upload` 函数时，通过 `iam` 参数传入 `(ak, sk)`。
      * 全局设置：在创建 IOClient 实例时传入 `iam` 参数（详见[创建 IOClient 实例（进阶功能）](/fgy8hcby/qzecgd0q)），或通过 `prodia_io.set_iam(ak="YOUR_AK", sk="YOUR_SK")` 进行全局设置。
* **（进阶功能）​**SDK 默认连接 Terminator 的 `default` 集群。如果需要连接其他 Terminator 集群，您可以通过以下任一方式指定：
   * 通过 `prodia_io.set_terminator_cluster("your_cluster_name")` 进行全局设置。
   * 添加环境变量 `PRODIA_TERMINATOR_CLUSTER`，并将值设置为集群名称。
   * （生效优先级最高）在[创建 IOClient 实例（进阶功能）](/fgy8hcby/qzecgd0q)时，传入集群名称。

#### 使用说明
您可以通过以下方式调用 SDK：

* 调用顶层函数
   * `prodia_io.download()`：下载文件。详见[下载文件](/fgy8hcby/qzecgd0q)。
   * `prodia_io.upload()`：上传文件。详见[上传文件](/fgy8hcby/qzecgd0q)。
   * `prodia_io.create_folder()`：创建文件夹 OID。详见[创建文件夹 OID](/fgy8hcby/qzecgd0q)。
* 创建 `IOClient` 实例：创建 `prodia_io.IOClient` 实例并调用其成员方法。详见[创建 IOClient 实例（进阶功能）](/fgy8hcby/qzecgd0q)。

##### 下载文件
```Python
from bytedance.prodia import io as prodia_io
from bytedance.prodia import io_pb2

def download_a_file(lambda_context, file_uri, relative_download_path, iam_credentials=None):

    file_to_download = io_pb2.File()
    file_to_download.uri = file_uri
    
    # 可选：添加 header，设置下载超时时间和速度上限，防止长时间阻塞或过度占用带宽，避免资源浪费。
    # file_to_download.header[prodia_io.DOWNLOAD_TIMEOUT_KEY] = "600" # 下载时间超过 10 分钟后，下载失败。
    # file_to_download.header[prodia_io.DOWNLOAD_SPEED_LIMIT_KEY] = "204800" # 下载速度上限为 200 KB/s。

    # 可选：设置 TOS 的授权令牌。
    # file_to_download.authorization = "your_tos_auth_token"

    try:
        local_file_path = prodia_io.download(
            context=lambda_context,
            file=file_to_download,
            rel_path=relative_download_path,
            iam=iam_credentials # 如未进行全局设置，则在此以 (ak, sk)  的格式传入 IAM 凭证。
        )
        print(f"文件下载成功，本地绝对路径: {local_file_path}")
        return local_file_path 
    except prodia_io.InvalidParamError as e:
        print(f"参数错误: {e}")
    except prodia_io.HdfsDownloadError as e:
        print(f"HDFS 下载错误: {e}")
    except Exception as e:
        print(f"下载时发生未知错误: {e}")
    return None
```

**传入参数**
| 参数名 | 类型 | 是否必选 | 说明 |
| --- | --- | --- | --- |
| context | LambdaContext | 是 | LambdaContext 对象，通过 SDK 传入的 [ctx](https://mipp.arcosite.bytedance.com/fgy8hcby/qzecgd0q#00c495f5:~:text=req%3A%20operators_pb2.EchoRequest%2C-,ctx,-%3A%20operator.Context)%3A) 获取，实际调用形式为 `ctx.lambda_context`。 |
| file | [bytedance.prodia.io_pb2.File](/fgy8hcby/qzecgd0q) | 是 | 待下载文件的配置。 |
| rel_path | String | 是 | 文件下载后在本地存储的相对路径。 |
| iam | tuple | 否 | 格式为 (ak, sk) 的 IAM 凭证。如果已通过 `prodia_io.set_iam(ak="YOUR_AK", sk="YOUR_SK")`  进行全局设置或在创建 IOClient 实例时传入 `iam` 参数，则该参数可选。 |
###### **bytedance.prodia.io_pb2.File**
| 参数名 | 类型 | 是否必选 | 说明 |
| --- | --- | --- | --- |
| uri | String | 是 | 文件的源 URI。支持以下格式： <br>  <br> * HTTP/HTTPS：`http://` 或 `https://` <br> * TOS：`tos://bucket_name/object_key` <br> * tmp：`tmp://tmp_uri` (临时文件 URI) <br> * LarkDrive：`larkdrive://lark_uri` (LarkDrive 文件 URI) <br> * HDFS：`hdfs://path/to/file` |
| authorization | String | 否 | 授权令牌。仅当 `uri` 为火山引擎 TOS URI，需要传入该参数。 |
| header | map<string, string> | 否 |  附加的 HTTP header。 <br>  <br> * `DOWNLOAD_TIMEOUT_KEY`：下载超时时间。单位为秒。默认值为 `3600`。下载时间超过该值后，下载会失败。 <br> * `DOWNLOAD_SPEED_LIMIT_KEY`：下载速度的上限。单位为 byte/s。例如取值 `102400` 表示 100 KB/s。 |
| decryption | struct | 否 | 解密下载文件。 <br>  <br> * `key`：String 类型，解密密钥。 <br> * `method`：String 类型，解密方法。  |
**返回值**
下载文件的本地绝对路径。
如果下载失败，则抛出异常：`InvalidParamError`（参数错误）、`HdfsDownloadError`（HDFS 文件下载错误）或 `Exception`（其他标准异常）。

##### 上传文件
```Python
from bytedance.prodia import io as prodia_io
from bytedance.prodia import io_pb2

def upload_a_file(lambda_context, local_file_path, output_type, output_bucket,
                  output_oid=None, remote_folder="", file_format_hint=None, 
                  iam_credentials=None, upload_speed_limit=None):
                  
    output_path_config = io_pb2.OutputPath()
    output_path_config.type = output_type
    output_path_config.bucket = output_bucket
    if output_oid:
        output_path_config.oid = output_oid
    
    # 可选：设置上传速度上限，防止长时间阻塞或过度占用带宽，避免资源浪费。  
    if upload_speed_limit:
        output_path_config.header[prodia_io.UPLOAD_SPEED_LIMIT_KEY] = upload_speed_limit

    # 可选：如果将文件上传至 tmp，即内部临时存储，可以指定 space。当未传入 output_oid 时，SDK 会根据 space 辅助生成文件夹 OID。
    # if output_type == "tmp":
    #     output_path_config.space = "my_tmp_space"

    # 可选：额外信息，用于生成文件夹 OID。当未传入 output_oid 时，SDK 会根据 extra 辅助生成文件夹 OID。
    # if not output_oid:
    #    output_path_config.ooid_extra = '{"Vid": "some_video_id"}'

    try:
        remote_uri = prodia_io.upload(
            context=lambda_context,
            file_path=local_file_path,
            output=output_path_config,
            folder=remote_folder,
            file_format=file_format_hint,
            iam=iam_credentials # 如未进行全局设置，则在此以 (ak, sk)  的格式传入 IAM 凭证。
        )
        print(f"文件上传成功，远程 URI: {remote_uri}")
        return remote_uri
    except prodia_io.InvalidParamError as e:
        print(f"参数错误: {e}")
    except Exception as e:
        print(f"上传时发生未知错误: {e}")
    return None
```

**传入参数**
| 参数名 | 类型 | 是否必选 | 说明 |
| --- | --- | --- | --- |
| context | LambdaContext | 是 |  LambdaContext 对象，通过 SDK 传入的 [ctx](https://mipp.arcosite.bytedance.com/fgy8hcby/qzecgd0q#00c495f5:~:text=req%3A%20operators_pb2.EchoRequest%2C-,ctx,-%3A%20operator.Context)%3A) 获取，实际调用形式为 ctx.lambda_context。 |
| file_path | String | 是 | 本地待上传文件的绝对路径。 |
| output | [bytedance.prodia.io_pb2.OutputPath](/fgy8hcby/qzecgd0q) | 是 | 文件上传目标配置。 |
| folder | String | 否 | 远程文件夹的 TOS 路径。传入后，取值会作为 `oid` 取值的前缀。例如 `folder/oid`。 |
| file_format | String | 否 | 文件格式的提示，例如 `mp4`、`jpg`、`m3u8`。 |
| iam | tuple | 否 | 格式为 (ak, sk) 的 IAM 凭证。如果已通过 `prodia_io.set_iam(ak="YOUR_AK", sk="YOUR_SK")`  进行全局设置或在创建 IOClient 实例时传入 `iam` 参数，则该参数可选。 |
###### **bytedance.prodia.io_pb2.OutputPath**
| 参数名 | 类型 | 是否必选 | 说明 |
| --- | --- | --- | --- |
| type | String | 是 |  文件上传的目标。取值如下： <br>  <br> * `tos`：TOS。 <br> * `mosaic`：Mosaic。 <br> * `larkdrive`：LarkDrive。 <br> * `tmp`：文件将上传至内部临时存储，SDK 会根据配置和文件大小自动将文件上传至 DRTS（Data Redundancy Temporary Storage）或 TOS。生成的 URI 以 `tmp://` 开头。由于临时存储存在生命周期限制，不建议作为永久存储使用。 |
| bucket | String | 否 | TOS、Mosaic 或 LarkDrive 中的目标存储桶名称。 <br> 当 `type` 取值为 `tos`、`mosaic` 或 `larkdrive` 时，该参数必选。 <br>  |
| oid | String | 否 | 文件夹 OID。 <br> 可参考[创建文件夹 OID](/fgy8hcby/qzecgd0q) 生成文件夹 OID。如不传该参数，可基于 `folder`、`file_format`、`space`、`extra`、业务类型、文件大小等自动生成有业务含义的文件夹 OID。 <br> 如果文件夹 OID 生成失败，则使用 UUID 作为文件夹的唯一标识。 |
| authorization | String | 否 | 授权令牌。特定存储类型（如 TOS）需要的授权字符串/令牌。会作为 `"X-StorageGW-Authorization"` header 发送。 |
| header |  | 否 |  附加的 HTTP header。目前仅支持配置 `UPLOAD_SPEED_LIMIT_KEY`（String 类型），即上传速度的上限。单位为 byte/s。例如取值 `102400` 表示 100 KB/s。 |
| space | String | 否 | 内部临时存储的空间名称。 <br> 当 `type` 取值为 `tmp` 时，该参数生效。 <br>  |
| ooid_extra | String | 否 | 额外信息（JSON 字符串），用于生成文件夹 OID。 |
**返回值**
文件上传后的远程 URI，例如 `tos://bucket_name/object_key`。
如果上传失败，则抛出异常：`InvalidParamError`（参数错误）或 `Exception`（其他标准异常）。

##### 创建文件夹 OID
在云存储（通常是 TOS）中预先生成一个文件夹的 OID，后续可在该文件夹下上传或下载文件。
调用该方法后，可基于文件类型、额外信息、业务类型、文件大小等自动生成有业务含义的文件夹 OID。
```Python
from bytedance.prodia import io as prodia_io
from bytedance.prodia import io_pb2

def create_a_remote_folder(lambda_context, output_type, output_bucket,
                           ooid_extra_json=None, file_format_hint=None, iam_credentials=None):
    
    output_path_config = io_pb2.OutputPath()
    output_path_config.type = output_type # 通常是 "tos"
    output_path_config.bucket = output_bucket    
    if ooid_extra_json:
        output_path_config.ooid_extra = ooid_extra_json

    try:
        folder_oid = prodia_io.create_folder(
            context=lambda_context,
            output=output_path_config,
            file_format=file_format_hint,
            iam=iam_credentials # 如未进行全局设置，则在此以 (ak, sk)  的格式传入 IAM 凭证。
        )
        print(f"文件夹 OID 创建成功: {folder_oid}")
        return folder_oid
    except Exception as e:
        print(f"创建文件夹 OID 时发生错误: {e}")
    return None
```

**传入参数**
| 参数名 | 类型 | 是否必选 | 说明 |
| --- | --- | --- | --- |
| context | LambdaContext | 是 | LambdaContext 对象，通过 SDK 传入的 [ctx](https://mipp.arcosite.bytedance.com/fgy8hcby/qzecgd0q#00c495f5:~:text=req%3A%20operators_pb2.EchoRequest%2C-,ctx,-%3A%20operator.Context)%3A) 获取，实际调用形式为 ctx.lambda_context。 |
| output | [bytedance.prodia.io_pb2.OutputPath](/fgy8hcby/qzecgd0q) | 是 | 目标配置。 |
| file_format | String | 否 | 文件格式的提示，例如 `mp4`、`jpg`、`m3u8`。 <br> SDK 会根据该参数取值辅助生成文件夹 OID。 |
| iam | tuple | 否 | 格式为 (ak, sk) 的 IAM 凭证。如果已通过 `prodia_io.set_iam(ak="YOUR_AK", sk="YOUR_SK")`  进行全局设置或在创建 IOClient 实例时传入 `iam` 参数，则该参数可选。 |
###### **bytedance.prodia.io_pb2.OutputPath**
| 参数名 | 类型 | 是否必选 | 示例值 | 说明 |
| --- | --- | --- | --- | --- |
| type | String | 是 | `tos` | 文件夹所在的云存储类型。取值如下： <br>  <br> * `tos`：TOS。 <br> * `mosaic`：Mosaic。 |
| bucket | String | 是 | `bucketName` | 文件夹所在的存储桶名称。 |
| ooid_extra | String | 否 | `{"Vid": "video123"}` | 额外信息（JSON 字符串），用于生成文件夹 OID。 |
**返回值**
文件夹 OID。
如果创建文件夹 OID 失败，则抛出异常并使用 UUID 作为文件夹的唯一标识。

##### 创建 `IOClient` 实例（进阶功能）
当您需要执行多次上传或下载操作，或希望更细粒度地控制客户端实例时，例如为一组特定操作使用不同的 IAM 凭证，可以创建一个 `IOClient` 实例。
```Python
from bytedance.prodia import io as prodia_io
from bytedance.prodia import io_pb2

lambda_context = ... # 您 Lambda 函数的 context 对象。 
specific_iam = ("SPECIFIC_AK", "SPECIFIC_SK") # 您的 IAM 凭证（AK 和 SK）。

# 创建 IOClient 实例。
# 如果此处未配置 IAM 凭证或 Terminator 集群，则会使用全局设置或环境变量配置。
client = prodia_io.IOClient(context=lambda_context, iam=specific_iam)
# client.terminator_cluster = "my_other_cluster" # Terminator 集群名称。生效优先级高于全局配置和环境变量配置。

# 下载文件。
file_to_download = io_pb2.File()
file_to_download.uri = "http://example.com/somefile.txt"
local_path = client.download(file=file_to_download, rel_path="downloaded_file.txt")
print(f"Downloaded with client: {local_path}")

# 上传文件。
output_cfg = io_pb2.OutputPath()
output_cfg.type = "tos"
output_cfg.bucket = "my-bucket"
remote_uri = client.upload(file_path=local_path, output=output_cfg, file_format="txt")
print(f"Uploaded with client: {remote_uri}")
```

调用 `IOClient` 实例的成员方法时，传入参数和返回值与[下载文件](/fgy8hcby/qzecgd0q)和[上传文件](/fgy8hcby/qzecgd0q)相似，但由于已在创建 `IOClient` 实例时传入参数 `context` 和 `iam`，因此无需在调用成员方法时再次传入。
### Query Handler
您可以通过 SDK 的 `set_query_handler` 方法设置一个自定义的进度查询方法 `query_handler` 函数。设置后，服务端即可通过 `Query` 接口调用该函数，从而查询指定任务的运行状态。SDK 使用示例，详见[示例代码](https://code.byted.org/videoarch/prodia-sdk-py/blob/master/main.py#L80)。
# Golang SDK
Golang SDK 安装更简单。
## 安装
执行以下命令，安装最新版本的 Golang SDK。
```Go
go get code.byted.org/videoarch/prodia-sdk-go@latest
```

## 引用 SDK

1. （可选）推荐使用 `protobuf` 定义算子的输入和输出参数，并放在 `.proto` 文件中。例如：
   ```ProtoBuf
   syntax = "proto3";
   
   package bytedance.test;
   
   option go_package = "code.byted.org/prodia-examples/operators/api"; // 指定生成 code 的 go package
   
   service ProdiaOperators {
     rpc Echo(EchoRequest) returns (EchoResponse) {}
   }
   
   message EchoRequest {
     string msg = 1;
   }
   
   message EchoResponse {
     string msg = 1;
   }
   ```

2. 使用 `protoc` 生成 Golang 的 `xx.pb.go` 文件，用于在 Golang 代码中引用上述定义的参数类型。
3. 新建 `main.go` 文件，编写算子 User Handler 代码。
   ```Go
   package main
   
   import (
      "context"
   
      "code.byted.org/prodia-examples/operators/api" // 引用输入、输出参数所在的包，可根据实际情况调整。
      "code.byted.org/videoarch/prodia-sdk-go/status"
      "code.byted.org/videoarch/prodia-sdk-go/worker"
   )
   
   // 定义 User Handler，这里 Echo 与 proto 文件 service ProdiaOperators 中的方法名对齐。
   func Echo(ctx context.Context, req *api.EchoRequest) (*api.EchoResponse, error) {
      if req.Msg == "" {
          // 0-99 为 MIPP 平台内部错误码，避免在 User Handler 中使用。
          return nil, status.Error(1000, "msg is required")
      }
      
      return &api.EchoResponse{
          Msg: req.Msg,
      }, nil
   }
   
   func main() {
      w := worker.NewOperator()
      w.RegisterOperatorFunc(Echo) // User Handler 执行入口。
      w.Start()
   }
   ```


## 拓展能力
### Query Handler
详见[示例代码](https://code.byted.org/videoarch/prodia-sdk-go/blob/master/examples/operator-test/main.go#L143)。
```Go
func SetQueryHandler(ctx context.Context, queryType string, fn operator.QueryHandler) error

// QueryHandler is the type of query handler that could be set by SetQueryHandler in operator handler.
// The schema is: func(ctx ctx.Context, args ...interface{}) (interface{}, error)
// The first input arg should be ctx.Context, to provide context info i.e. logID, runID etc.
// After ctx, there could be 0 or multiple input args, all of them should be serializable.
// A QueryHandler must return exactly 2 results, the first is a serializable output, and the second
// should be error.
//
// Examples of valid QueryHandler:
// - func(ctx ctx.Context) (int, error)
// - func(ctx ctx.Context, x int) (string, error)
// - func(ctx ctx.Context, item InputItem) (OutputItem, error)
// Examples of invalid QueryHandler:
// - func() (int, error)
// - func(ctx ctx.Context) int
// - func(ctx ctx.Context) (int, string, error)
type QueryHandler interface{}
```

### 获取运行时参数
您可以调用以下函数来获取运行时参数：

* 获取 `logID`：调用 `operator.LogIDFromContext(ctx)`。SDK 的 `ctx` 会自动包含 `logID`，因此在使用 `oplog.CtxInfo` 等 `log` 方法时，会自动输出带 `logID` 的 Argos 日志。
* 获取运行环境 (`env`)：先调用 `operator.FromContext(ctx)` 获取 `operatorContext`，再通过 `operatorContext.Lambda.Lane` 获取 `env`。
* 获取算子所属工作流的执行 ID（`runID`）：调用 `operator.RunIDFromContext(ctx)`。

# 后续操作
在 SCM 上构建上述代码，并通过 MIPP 平台创建算子。详见[创建算子](/fgy8hcby/5c7cxw9r)。
