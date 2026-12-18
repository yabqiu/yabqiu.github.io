---
title: "AWS Lambda MicroVMs 学习笔记"
url: /learning-aws-lambda-microvms/
date: 2026-12-18T16:24:20-06:00
featured: false
draft: false
type: post
toc: false
# menu: main
usePageBundles: true
thumbnail: "../images/logos/aws-logo.png"
categories:
  - AWS
tags:
  - AWS
  - Lambda
comment: true
codeMaxLines: 80
showLastmod: true
lastmod:
---

有了 AI 就有放弃学习的理由吗？不能。在你指挥编程 Agent 完全帮你写代码的时候还必须了解一些框架和云服务的新特性，一方面是能更好的为 AI 指明方向，
再就是 LLM 模型与现实可能有一年半载的时间差，需要不时的主动纠正 AI 的幻觉。有了 AI 的辅助，现在学习起来还是容易多了，但 Hands On 依然是必须的。

就如 AWS Lambda 那边，打开控制台你可能突然发现多了好几个东西，例如

1. Web Functions - 2026-10-17 [AWS Lambda announces Lambda Web Functions](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/): 在 Lambda 上部署 Web 变得更简单，
  不再需要依赖中间组件 `Mangum` 来部署 FastAPI 应用
2. MicroVMs - 2026-06-22 [AWS introduces Lambda MicroVMs for isolated execution of user and AI-generated code](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-lambda-microvms/): 一种介于 Function Lambda 和容器量级间的应用
3. Lambda Capacity providers - 2025-11-30 [Announcing AWS Lambda Managed Instances, a capability to run functions on your Amazon EC2 instances](https://aws.amazon.com/about-aws/whats-new/2025/11/aws-lambda-managed-instances): 让 Lambda 可跑在指定 EC2 的实例上，想要更强 CPU 成为可能

还有 Lambda@Edge function 可以自动在其他 Region 复制的功能等。

本来主要来学习和体验 Lambda MicroVMs 的功能与实现，从阅读官方文档开始，<!--more-->

- [AWS introduces Lambda MicroVMs for isolated execution of user and AI-generated code](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-lambda-microvms/)
- [Run isolated sandboxes with full lifecycle control: AWS Lambda introduces MicroVMs](https://aws.amazon.com/blogs/aws/run-isolated-sandboxes-with-full-lifecycle-control-aws-lambda-introduces-microvms/)
- 以及 MicroVMs 的首页 [AWS Lambda MicroVMs](https://aws.amazon.com/lambda/lambda-microvms/).

从介绍 Lambda MicroVMs 的文章看，它提供了虚拟机级别隔离，近似即时启动和恢复的速度，且提供可控的状态保持。如果以调用函数完成一个独立计算为目，
还是建议使用普通的 AWS Lambda, 它的隔离性也不错，主要是启动更快。用 MicroVMs 是虚拟机级别隔离，一个执行会话，包括挂起或恢复执行可达到 8 小时之久，
比如可用它来运行 AI Agent 来处理 LLM 会话。MicroVMs 虚拟机是 Firecracker, 需事先从放在 S3 中的 Dockerfile 和代码创建镜像来复用执行，
它会有一个专用的 HTTPs URL, 并支持 HTTP/2, gRPC 和 WebSockets.

还是先从体验一个真正的 MicroVMs Lambda 开始，完后才能说得清楚它与普通 Lambda 的区别，以及什么情况下应选择 MicroVMs.

要用 Lambda MicroVM 演示的是一个 FastAPI 实现的一个包含 HTTP 和 WebSocket 两个 Endpoint 的 Web 应用

#### 代码和 Dockerfile 文件准备

**app.py**

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()


@app.get("/")
def hello():
    print("Received request to hello world endpoint")
    return {"message": "Hello, World!"}

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    print("WebSocket client connected")
    try:
        while True:
            data = await websocket.receive_text()
            print(f"Received: {data}")
            await websocket.send_text(f"Echo: {data}")
    except WebSocketDisconnect:
        print("WebSocket client disconnected")
```

**Dockerfile** 文件

```Dockerfile
FROM public.ecr.aws/lambda/microvms:al2023-minimal

RUN dnf install -y python3.15 python3.15-pip \
    && dnf clean all

WORKDIR /app

RUN python3.15 -m pip install --no-cache-dir fastapi uvicorn[standard]

COPY app.py .

CMD ["uvicorn", "--host", "0.0.0.0", "--port", "8080", "app:app"]
```

不需要事先构建 Docker 镜像，而是用 Lambda MicroVM 的功能来构建镜像，该镜像也不放在 ECR 中，而是由 MicroVM 自己管理。

把代码和 `Dockerfile` 打包到一个 zip 文件中，注意的是它们要放在压缩包的根目录中

```bash
zip test-microvm.zip app.py Dockerfile
```

把该压缩包上传到 S3 bucket 中，如

```bash
aws s3 cp test-microvm.zip s3://yanbin-test-bucket/
```

#### 构建 Docker 镜像

构建 Docker 镜像是作为 Lambda MicroVM 的一个功能，这个过程应作为部署的一个步骤，运行时只选择相应的镜像。

**创建构建镜像的 IAM Role**

构建 MicroVM 镜像的 IAM Role 基本需求

1. 可被 `lambda.amazonaws.com` assume 的 Role
2. 可从 S3 bucket 下载代码和 Dockerfile 压缩包，如上面的 s3://yanbin-test-bucket/test-microvm.zip. 简单的加上 `AmazonS3ReadOnlyAccess`
3. 构建过程中能写日志到 CloudWatch, 简单的加上 `AWSLambdaBasicExecutionRole` policy 

完整的创建该 IAM Role `MicrovmBuildRole` 的 AWS CLI 代码如下

```bash
aws iam create-role \
  --role-name MicrovmBuildRole \
  --description "Build role for AWS Lambda MicroVMs" \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Principal": {
          "Service": "lambda.amazonaws.com"
        },
        "Action": "sts:AssumeRole"
      }
    ]
  }'
  
aws iam attach-role-policy \
  --role-name MicrovmBuildRole \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
  
aws iam attach-role-policy \
  --role-name MicrovmBuildRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole  
```

**创建 MicroVM 镜像**

```bash
aws lambda-microvms create-microvm-image \
--code-artifact uri=s3://yanbin-test-bucket/test-microvm.zip --name test-microvm \
--base-image-arn arn:aws:lambda:us-east-1:aws:microvm-image:al2023-1 \
--build-role-arn arn:aws:iam::123456789012:role/MicrovmBuildRole
```

构建 MicroVM 镜像时还有几个其他关键参数

- --cpu-configurations architecture=[ARM_64|X86_64]   默认为 ARM_64
- --resources minimumMemoryInMiB=2048, 选择内存与基本内存，峰值内存，vCPU 的对应关系如下

|Baseline|	Peak	|Max disk space|
|------------------------|-------------------------------|------------------|
|0.5 GB memory, 0.25 vCPU|	2 GB memory, 1 vCPU|	10 GB|
|1 GB memory, 0.5 vCPU|	4 GB memory, 2 vCPU|	16 GB|
|2 GB memory, 1 vCPU| (default)	8 GB memory, 4 vCPU|	32 GB|
|4 GB memory, 2 vCPU	| 16 GB memory, 8 vCPU|	64 GB|
|8 GB memory, 4 vCPU|	32 GB memory, 16 vCPU|	128 GB|

当构建镜像是选择 Baseline 中的内存，查看虚拟机中的 `/proc/cpuinfo` 看到的是 Peak 时的 vCPU 数。例如构建镜像是选择 2048 内存，
`/proc/cpuinfo` 显示 4 vCPU, 构建时选择 8192 内存，`/proc/cpuinfo` 中看到 16 vCPU.

如果你的 `aws` 命令不支持 `lambda-microvms` 则请升级 `aws cli` 到最新版本。

这一 `create-microvm-image` 也可在 AWS 控制台 Lambda/MicroVMs/MicroVM Images 中选择 `Create MicroVM Image` 来完成。

该命令执行后可看到 `imageArn` 和 `ImageVersion`, 根据这两个信息可查看构建是否完成。命令是

```bash
aws lambda-microvms list-microvm-image-builds \
  --image-identifier arn:aws:lambda:us-east-1:123456789012:microvm-image:test-microvm \
  --image-version 1.0 \
  --output json
{
    "items": [
        {
            "imageArn": "arn:aws:lambda:us-east-1:123456789012:microvm-image:test-microvm",
            "imageVersion": "1.0",
            "buildId": "00bc4818-f445-4037-88d0-03f3ba314380",
            "buildState": "IN_PROGRESS",
            "architecture": "ARM_64",
            "chipset": "GRAVITON",
            "chipsetGeneration": "3",
            "createdAt": "2026-12-18T12:40:42.304000-06:00"
        },
        {
            "imageArn": "arn:aws:lambda:us-east-1:123456789012:microvm-image:test-microvm",
            "imageVersion": "1.0",
            "buildId": "0bbc57b4-0c43-4799-b8de-91c6ae56b400",
            "buildState": "IN_PROGRESS",
            "architecture": "ARM_64",
            "chipset": "GRAVITON",
            "chipsetGeneration": "4",
            "createdAt": "2026-12-18T12:40:42.304000-06:00"
        }
    ]
}
```

直到 `buildState` 变成 `SUCCESSFUL` 就说明构建成功。注意这不仅仅是构建镜像的过程，它实际还会在构建后执行 `CMD` 或 `ENTRYPOINT`
来验证是否能成功启动，也以此作为镜像的一个快照，以后能快速启动一个 MicroVM.

MicroVM image 创建好后，在 AWS 控制台会显示

{{< bundle-image lambda-microvm-images.png 1000 >}}

由于选择的 CPU 是 ARM_64, 分别构建了两个针对 Amazon 的 `Graviton 3` 和 `Graviton 4` 两款 CPU 对应的 Image. 建构过程的 Log 可点击 
`View logs` 链接查看 CloudWatch 中的日志。

后面再用 `update-microvm-image` 命令就会构建版本 `2.0`, `3.0` ...

#### 运行和使用 MicroVM

有了 MicroVM 镜像后可以步入到真正应用的过程了，运行和使用 MicroVM 实例。在上一张图中右上角可看到 `Run MicroVM` 的按钮，或者用命令来运行。

```bash
aws lambda-microvms run-microvm \
--image-identifier arn:aws:lambda:us-east-1:123456789012:microvm-image:test-microvm \
--image-version 1.0 \
--idle-policy '{"maxIdleDurationSeconds":300,"suspendedDurationSeconds":3600,"autoResumeEnabled":true}'
```

`run-microvm` 的其他关键参数

- --image-version: 默认取状态为 Successful 的最新版本
- --execution-role-arn: 指定执行 MicroVM 时的 IAM role, 无需访问外部其他 AWS 资源的话可以省略
- --ingress-network-connectors 默认启动 HTTP Ingress, 如果要同时启用 SHELL_INGRESS, 要指定两个值
  ```text
  --ingress-network-connectors \
    arn:aws:lambda:us-east-1:aws:network-connector:aws-network-connector:HTTP_INGRESS \
    arn:aws:lambda:us-east-1:aws:network-connector:aws-network-connector:SHELL_INGRESS
  ```
- --maximum-duration-in-seconds：最大执行时间，默认为 28800 秒(8 小时)
- --idle-policy：不指定的话则不会启动自动挂起机制，一直运行到 maximum-duration-in-seconds. idle-policy 可指定
  `maxIdleDurationSeconds`: 空闲多少秒自动挂起，`suspendedDurationSeconds`: 连续挂起多久(也没有请求)后自动销毁
  `autoResumeEnabled`: 收到请求后是否自动恢复

`run-microvm` 命令执行后的输出为

```json
{
    "microvmId": "microvm-b9020c73-a910-3904-a4bb-33da0b22f979",
    "state": "PENDING",
    "endpoint": "1cd14568-8e42-6e55-67a2-26a0704a0340.lambda-microvm.us-east-1.on.aws",
    "imageArn": "arn:aws:lambda:us-east-1:123456789012:microvm-image:test-microvm",
    "imageVersion": "1.0",
    "idlePolicy": {
        "maxIdleDurationSeconds": 300,
        "suspendedDurationSeconds": 3600,
        "autoResumeEnabled": true
    },
    "maximumDurationInSeconds": 28800,
    "startedAt": "2026-12-18T14:21:29.901000-06:00",
    "ingressNetworkConnectors": [
        "arn:aws:lambda:us-east-1:aws:network-connector:aws-network-connector:HTTP_INGRESS"
    ],
    "egressNetworkConnectors": [
        "arn:aws:lambda:us-east-1:aws:network-connector:aws-network-connector:INTERNET_EGRESS"
    ]
}
```

从这个输出看到 `endpoint`, 将要在后面用到的访问链接

通过控制台或用 `get-microvm` 命令看到该 MicroVM 的状态变成 `RUNNING` 状态几乎是瞬间，它有着近乎 Function Lambda 的启动速度，还有
ECS 容器的功能，除了最多活 8 小时的限制。

```bash
aws lambda-microvms get-microvm --microvm-identifier microvm-b9020c73-a910-3904-a4bb-33da0b22f979
```

在 AWS 控制台 Lambda/MicroVMs/MicroVMs 中看到已启动的虚拟机实例

{{<bundle-image lambda-microvm-list.png 1000 >}}

每一个实例都有自己独立的 `endpoint`

**访问 MicroVM**

启动 `MicroVM` 后立即得到 `endpoint`, 并且在状态变成 `RUNNING` 后(秒级)，就可以调用其中的服务。比如前面实现了一个 HTTP 和 WebSocket 服务。
MicroVM 默认请求都是通过 `endpoint`:443 转到内部的 `8080` 端口。

下面来看如何访问刚启动 MicroVM 实例，以上面的 `endpoint`: 1cd14568-8e42-6e55-67a2-26a0704a0340.lambda-microvm.us-east-1.on.aws
为例

先要获得一个 `JWE` Token, 要指定允许的端口号，指定单个或端口号的范围，下面粗暴的允许所有端口(实际应用中应避免)

```bash
aws lambda-microvms create-microvm-auth-token \
  --microvm-identifier microvm-b9020c73-a910-3904-a4bb-33da0b22f979  \
  --expiration-in-minutes 30 \
  --allowed-ports '[{"allPorts":{}}]'
{
    "authToken": {
        "X-aws-proxy-auth": "eyJraWQiOiJiY2I4NmU2Yi0zNDIxLTQ0NGQtYTM4Ni0xODkzODMwODVmMzIiLCJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIn0..djxrh50Ckug6FTli.5jESnigRahbfRDN1Kcq3EOL0C3cIyG11eVd94DUxpIUfK_cVkMJC3pYAMBhRnCwP19bN3QkpdqACfqdreQbOEIv4DBxsFlHhUGk6kq9OD7uRw9pRgJ-uz5x_m-Cc0p276EJPhCMpRd-gQZPaBKxGXO0DlhSnF_owij-mP_E8uUQ2wM398ZIok2Oiu6-frgRwuBIA7TC9zwblqdpRTmHjPIGzZjd9jmLtpNO-ZC6BC8lCE2fyPyt93gVX1NqHBCOuIWzHZsWNlw2ifQZNRcg3-Cij9NeM7JTIieWUhgWoGojkxbmLiYQ24hJC7nSagbRAkH4Q3von0-IuzPCdQDYVd1wTBJ_EBjQhikL982oHdiLeprNJwIRJ34ZWvHOMLyksReIwxdGfkXQiF5GJsBOGBjqF35kcYDAeTanhpu8gaOAJpRV3hAZntx3bQnx7gp2KPeOTLcRLgNU_lrluTdjur-iKjxLLMGzobMHSUunjqDBuqkqcbF7hxxf0e-7bMjizsGbZLhZgnj0kDOePHNM2gRaC_QRrpuCo8gQDYNnk3u0pZjsg3ffim_f2loeakqBBPIodgt3eFV2imEFgnUoR8kqhUafq9y1VcSLWNNAvIKboRmOkVZtqTvzFEQzdAfvV6sAoSShOM4SQDFr1NHSMSEvHRtossXqFjg80.o0X6Czy3ClKwEiaTmxfmKg"
    }
}
```
`X-aws-proxy-auth` 就是一个 JWE(JSON Web Encryption) 加密的 JWT Token, 所以无法解密出 Payload 的内容，只看解出第一段 `eyJraWQiOiI1NmYyN2Q4Ni1jN2NmLTQ5MTItOTc0Yy1kNzI1OTQ1Mjc3MWMiLCJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIn0` 的内容为

```json
{"kid":"56f27d86-c7cf-4912-974c-d7259452771c","alg":"dir","enc":"A256GCM"}
```

把以上返回的 `X-aws-proxy-auth` 保存为环境变量 `JWE_TOKEN`

**访问 MicroVM HTTP 服务**

```bash
curl -i https://1cd14568-8e42-6e55-67a2-26a0704a0340.lambda-microvm.us-east-1.on.aws/ \
--header "X-aws-proxy-auth:$JWE_TOKEN"

HTTP/2 200
date: Fri, 18 Dec 2026 20:25:16 GMT
server: uvicorn
content-length: 27
content-type: application/json
x-amzn-requestid: 0f60614a-af74-48d9-8369-da36aa71d81d

{"message":"Hello, World!"}
```

**测试 WebSocket 接口**

可以用 Postman 或 mac OSX 下的 `websocat` 工具，安装命令

> brew install websocat

用 `websocat` 测试

```bash
websocat  wss://1cd14568-8e42-6e55-67a2-26a0704a0340.lambda-microvm.us-east-1.on.aws/ws \
  -H "X-aws-proxy-auth: $JWE_TOKEN"
hello websocket
Echo: hello websocket
```

**小结**

使用一个 Lambda MicroVM 实例的用法分三步

1. run-microvm: 得到 `endpoint` 和 `microvmId`
2. create-microvm-auth-token: 生成对应实例的 Token
3. 通过 HTTP/2.0(gRPC 也是用 HTTP/2.0 协议) 或 WebSocket，使用上步的 Token 访问服务

**X-aws-proxy-port 指定其他代理端口**

上面的 uvicorn 正好启动在 8080 端口上，所以请求头 X-aws-proxy-port 可以省略，它的默认值就是 8080. 如果在 Dockerfile 中指定别的端口，如

```Dockerfile
......
CMD ["uvicorn", "--host", "0.0.0.0", "--port", "8000", "app:app"]
```

在 `create-microvm-auth-token` 同样允许所有端口号时

```bash
curl -i https://5cd143df-55b1-03b9-2119-f8a14d96f520.lambda-microvm.us-east-1.on.aws \
--header "X-aws-proxy-auth:$JWE_TOKEN"
HTTP/2 502
date: Fri, 18 Dec 2026 06:04:57 GMT
x-aws-proxy-error: APP_CONNECT_FAILED
content-length: 0
x-amzn-requestid: f76469e3-763b-45e5-b2e9-8b0d634165a0
```

这时候就必须用 `X-aws-proxy-port` 指定代理端口 `8000`

```bash
curl --location --request GET 'https://22d143de-881f-3c95-cead-852ef5e8b20e.lambda-microvm.us-east-1.on.aws' \
--header 'X-aws-proxy-port: 8000' \
--header 'X-aws-proxy-auth: $JWE_TOKEN'
```

这时候如果在 `create-microvm-auth-token` 明确端口时应该指定为 `8000`. 

两种常见的访问错误

- 如果访问没有开放端口则会得到 `Access to port denied` 错误, 例如创建 token 时只指定开放 8000, 访问 8080 时
- 如果访问了开放的端口号，但该端口号上没有对应的进程，则会得到 `502 Bad Gateway`

有了 `X-aws-proxy-port` 指定不同端口的方式，我们就能在一个虚拟机上在多个端口上启动了多个服务，然后访问时用 `X-aws-proxy-port` 指定不同端口号。

如果实例是 suspended, 并且设置了自动 resume, 那么只要访问一下对应的 `endpoint` 就会自动 resume，未设置自动 resume 的话，就手动 resume,
否则就启动一个新的 Lambda MicroVM 实例。

### 诊断 MicroVM 实例

如果在 `run-microvm` 时指定同时启用了 `SHELL_INGRESS`, 

```bash
  --ingress-network-connectors \
    arn:aws:lambda:us-east-1:aws:network-connector:aws-network-connector:HTTP_INGRESS \
    arn:aws:lambda:us-east-1:aws:network-connector:aws-network-connector:SHELL_INGRESS
```

则可以 AWS 控制台 `Connect` 就能进到该虚拟机的 Shell

{{< bundle-image lambda-microvm-socket-enabled.png 1000 >}}

还能够远程连接 MicroVM 的 Shell, 也是通过 WebSocket, 对应 `wss://<ENDPOINT>/shell` 服务，过程是

先用 `create-microvm-shell-auth-token` 获得 shell 专用 Token

```bash
aws lambda-microvms create-microvm-shell-auth-token \
  --microvm-identifier microvm-5e191c1d-2d03-3f38-a916-e3081cb4b706 \
  --expiration-in-minutes 30
{
    "authToken": {
        "X-aws-proxy-auth": "eyJraWQiOiJiYzE4MDU2Ni0wNjhlLTRjZDItYjRkZC0xM2NkZDlhYzllYTMiLCJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIn0..dKQiWZAvgV6ZIN0z.Arzhw5Nw0jIPU971Y_-lcodcZyZnOphOtMEHsmTbOZWb5DJ-Eos7zQb9xFNUGePCaldCbt95v1qVzBwECp82ra5hCTgOE9PZ2Wxrdt_t4pl_i44kpTx9thA-LBIEu-9e94Mh7VJVA9naWjfAuMJglSvbgj-Q616KjIRU4NMyAJTuGLiI5524Xus6IGA-5HV4tF3W23EH2B5RGLnMIb7_qfjvgFFprtk4anbzAWfCeM_meRJGqb9rJmJA47WmzQDTtspmsAJbW2lclsniEKEM6LZvtomS0t5XNRwnygbSbx-arS4OqBj2Z9t1hKFdJhB009EkrOtgPoFDrAv9IfnvST6Ijym2M-3Zxg_l8CbnlxyQcmbQHSY88VLlRRIFvX0aOhLjpRXOf1zVSc4SSd6n1gO5h7LWQctMHnJqxdz_bujqF1r7OI9bCgVzxJh8v0BtIbBWO1KcyEN1ojHAlp58mK1rPONunxjRbgGz5CSh10dm7zktgAjhp0615eLJCOL6AUTs68EI7feezcZsYlxvndNFDEQSoIG2IxS7sb6K-6fY1jaFwoX82iQYnHxc5Jh8yFi-47n_jYVyx3gvXlpVzranTvd2d3oNzSVquXp63_k-J3CLnEjCgjkAHLrZXHf3Uh8D6A483QjV18Wm8V5QwblLqbK_NZ6E3XDnfw.dNY4dXz-H0NwGRGKWbmPDw"
    }
}
```

**用 websocat 登陆 shell**

```bash
websocat --binary -H="X-aws-proxy-auth:$JWE_TOKEN" \
wss://6ed14577-ce26-199b-0f37-b0e0bc0cecbe.lambda-microvm.us-east-1.on.aws/shell
{"type":"session_init","session_id":"9a57d265-71c6-407e-a4c8-30873340a694"}λ $

λ $ uname -a
Linux localhost 6.1.189-236.400.amzn2023.aarch64.microvm #1 SMP Thu Oct 29 23:28:20 UTC 2026 aarch64 aarch64 aarch64 GNU/Linux
λ $ cat /proc/cpuinfo |grep processor
processor       : 0
processor       : 1
processor       : 2
processor       : 3
λ $ dnf install -y procps-ng net-tools
dnf install -y procps-ng net-tools
....... 安装过程省去
λ $ ps -ef
ps -ef
UID          PID    PPID  C STIME TTY          TIME CMD
root           1       0  0 20:53 ?        00:00:00 /usr/bin/python3.15 /usr/loc
root          73       1  0 21:02 ?        00:00:00 [gpg] <defunct>
root          75       1  0 21:02 ?        00:00:00 [gpg] <defunct>
root          77       1  0 21:02 ?        00:00:00 [gpg] <defunct>
root         255       0  0 21:06 pts/3    00:00:00 /bin/bash
root         263     255  0 21:06 pts/3    00:00:00 ps -ef
λ $ netstat -nap | grep 80
netstat -nap | grep 80
tcp        0      0 0.0.0.0:8080            0.0.0.0:*               LISTEN      1/python3.15
unix  3      [ ]         DGRAM      CONNECTED     800      -                    /run/systemd/notify
......
```

这是 `Dockerfile` 中启动 `uvicorn` 在端口号 `8080` 的情况。

如果 `uvicorn` 启动在 `8000` 端口号时在 shell 中看到

```bash
λ $ netstat -nap|grep 80
tcp        0      0 0.0.0.0:8000            0.0.0.0:*               LISTEN      1/python3.15
```

**远程登陆 MicroVM ID 的完整脚本**

**microvm-shell 脚本**

```bash
#!/usr/bin/env bash

MICROVM_ID="${1:?Usage: $0 <microvm-id>}"

ENDPOINT=$(aws lambda-microvms get-microvm \
  --microvm-identifier "$MICROVM_ID" --query 'endpoint' --output text)

TOKEN=$(aws lambda-microvms create-microvm-shell-auth-token \
    --microvm-identifier "$MICROVM_ID" --expiration-in-minutes 30 \
    --query 'authToken."X-aws-proxy-auth"' --output text)

websocat --binary -H="X-aws-proxy-auth: $TOKEN" "wss://$ENDPOINT/shell"
```

`chmod +x microvm-shell` 修改为可执行，现在已知 `MicroVM ID` 时就只要

```bash
microvm-shell microvm-a310edaa-e0a3-3b55-b2c3-8561abeddb74
{"type":"session_init","session_id":"ab103eb0-ca55-4999-a5fe-ce93c63542d4"}λ $

λ $ uname -a
uname -a
Linux localhost 6.1.189-236.400.amzn2023.aarch64.microvm #1 SMP Thu Oct 29 23:28:20 UTC 2026 aarch64 aarch64 aarch64 GNU/Linux
```

#### 思索 Lambda MicroVM 的适用场景

对 Lambda MicroVM 有过一番体验之后，最直接联想到的就是 JupyterLab 为 Session 分配的 Python 虚拟机，超时自动关闭。
这就很适合我们为用户分配短期使用的虚拟机的场景, 例如为如今的各种 AI Bot 快速启动专用虚拟机, 或者用于 CI/CD 的 Pipeline。

这里我们非常有必要拿它与 Function Lambda, ECS 容器进行简单对比

Function Lambda 主要应用于事件快速触发，它是运行在 Firecracker 中的函数实例，在某种情况下可以想像 Firecracker 虚拟机实例是已准备好，
当有事件触发时立即执行相应的函数，实例在短期内(如几分钟内)是共享的，根据内存配置 vCPU 数最多为 6 个。它执行时间最长 30 分钟(异步或在
Managed 实例中执行可达 90 分钟)。启动最快，并发能力极强。

Lambda MicroVM 是虚拟机级别隔离的环境，它们就是一个个 Firecracker 虚拟机，但相对于 ECS 容器，它有近乎即时的启动速度。它可以使用到最多 16
个 vCPU, 例如前面创建 Docker 镜像是参数为 --resources minimumMemoryInMiB=2048 时在 `/prod/cpuinfo` 中看到是 4 个 vCPU, 如果配置
--resources minimumMemoryInMiB=8192 的话，看到的 MicroVM 实例中会有 16 个 vCPU。

Lambda MicroVM 支持 `--idle-policy` 设置，可以明确配置为空闲多久挂起，挂起多久没被激活过自动关闭，挂起后收到请求后自动激活，
挂起期间可节约一部分费用，而且内存状态是保持了的，这与 Function Lambda 的不确定的实例多久就会被销毁不同。忘了关闭实例也没关系，最多
8 个小时就会自动关闭。

我们也可以想像 Function Lambda 的 `idle-policy` 配置为 `{"maxIdleDurationSeconds":0,"suspendedDurationSeconds":60,"autoResumeEnabled":true}`,
即每次调用完后都挂起，挂起后一分钟之内没有请求即销毁。

这儿有 AWS 官方关于 `Lambda Event Functions`, `Lambda Web Functions`, 和 `Lambda MicroVMS` 的比较，
[How Lambda compute primitives compare](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html#lambda-comparison). 
这里简单的说 Lambda MicroVMs 适于运行用户或 AI 生成的不信任的代码的持久性(最多 8 小时)的环境。

当我们创建一个 MicroVM 镜像后，不仅仅是创建了该镜像，AWS 还会执行 CMD 或 ENTRYPOINT，并把运行后的状态生成一个 Snapshot, 以后每次运行一个
MicroVM 实例实际上是从 Snapshot 恢复过来的，这也是为什么 Lambda MicroVM 能够有近乎即时的启动速度。这一点和 Function Lambda 的 SnapStart
非常相似，也许内部就是相同的实现。

Lambda MicroVM 实际上能支持协议包含 `HTTP/1.1`, `HTTP/2`, `WebSockets`, `gRPC`, 和 `Server-Sent Events(SSE)`, 这些协议存在着重叠关系，
SSE 可用于跑 MCP 服务。

最后，从 Lambda MicroVM 中暴露的接口都是 Public 口，用于部署私有的服务可要注意安全性问题。

更深入的使用 MicroVM 的话，可通过它的 Lifecycle hooks 监听各种事件，如

- 从 Snapshot 启动 MicroVM 后
- 从挂起的 MicroVM 实例恢复后
- 在 MicroVM 挂起前
- 在 MicroVM 销毁前

链接：

1. [AWS Lambda MicroVMs](https://docs.aws.amazon.com/lambda/latest/dg/lambda-microvms-guide.html)