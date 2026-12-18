---
title: "AWS Lambda MicroVMs 学习笔记"
url: /learning-aws-lambda-microvms/
date: 2026-12-16T11:00:20-06:00
featured: false
draft: true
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
再就是 LLM 与现实可能有一年半载的时间差，需要不时的纠正 AI 的幻觉。而且现在学习起来还更容易，可以让 AI 辅助学习。

就如 AWS Lambda 那边，打开控制台你可能突然发现多了好几个东西，例发

1. Web Functions - 2026-11-17 [AWS Lambda announces Lambda Web Functions](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-lambda-web-functions/)
2. MicroVMs - 2026-06-22 [AWS introduces Lambda MicroVMs for isolated execution of user and AI-generated code](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-lambda-microvms/)
3. Lambda Capacity providers - 2025-11-30 [Announcing AWS Lambda Managed Instances, a capability to run functions on your Amazon EC2 instances](https://aws.amazon.com/about-aws/whats-new/2025/11/aws-lambda-managed-instances)

还有 Lambda@Edge function 可以自动在其他 Region 复制的功能等。

本来主要来学习和体验 Lambda MicroVMs 的功能与实现，从阅读官方文档开始，<!--more-->

- [AWS introduces Lambda MicroVMs for isolated execution of user and AI-generated code](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-lambda-microvms/)
- [Run isolated sandboxes with full lifecycle control: AWS Lambda introduces MicroVMs](https://aws.amazon.com/blogs/aws/run-isolated-sandboxes-with-full-lifecycle-control-aws-lambda-introduces-microvms/)
- 以及 MicroMVs 的首页 [AWS Lambda MicroVMs](https://aws.amazon.com/lambda/lambda-microvms/).

从介绍 Lambda MicroVMs 的文章看，它提供了虚拟机级别隔离，近似即时启动和恢复的速度，且提供可控的状态保持。如果以调用函数完成一个独产计算为目，
还是建议使用普通的 AWS Lambda, 它的隔离性更好，启动也更快。用 MicroVMs 是虚拟级隔离，一个执行会话，包括挂起或恢复执行可达到 8 小时之久，
比如可它来运行 AI Agent 来处理 LLM 会话。MicroVMs 虚拟机是 Firecracker, 它自动从提供的 Dockerfile 和代码创建镜像来复用执行，
它会有一个专用的 HTTPs URL, 并支持 HTTP/2, gRPC 和 WebSockets.

还是先从体验一个真正的 MicroVMs Lambda 开始，完后才可能说得清楚它与普通 Lambda 的区别，以及什么情况下应选择 MicroVMs.

app.py

```python
import uvicorn
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def hello():
    print("Received request to hello world endpoint")
    return {"message": "Hello, World!"}
```

```Dockerfile
FROM public.ecr.aws/lambda/microvms:al2023-minimal

RUN dnf install -y python3.15 python3.15-pip \
    && dnf clean all

WORKDIR /app

RUN python3.15 -m pip install --no-cache-dir fastapi uvicorn

COPY app.py .

CMD ["uvicorn", "--host", "0.0.0.0", "--port", "8080", "app:app"]
```

```bash
unzip -l test-microvm.zip

unzip -l test-microvm.zip
Archive:  test-microvm.zip
  Length      Date    Time    Name
---------  ---------- -----   ----
      359  12-17-2026 21:52   app.py
      239  12-17-2026 21:54   Dockerfile
---------                     -------
      598                     2 files
```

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

```bash
aws lambda-microvms create-microvm-image \
--code-artifact uri=s3://mstar-ade-non-prod-miscellaneous/test-microvm.zip --name test-microvm \
--base-image-arn arn:aws:lambda:us-east-1:aws:microvm-image:al2023-1 \
--build-role-arn arn:aws:iam::123456789012:role/MicrovmBuildRole
```

构建失败在 CloudWatch 中还看不到具体的原因，用

```bash
aws lambda-microvms list-microvm-image-builds \
  --image-identifier arn:aws:lambda:us-east-1:123456789012:microvm-image:test-microvm \
  --image-version 3.0 \
  --output json
{
    "items": [
        {
            "imageArn": "arn:aws:lambda:us-east-1:123456789012:microvm-image:test-microvm",
            "imageVersion": "3.0",
            "buildId": "53528a1e-2a6d-470f-80a7-991f6032c74d",
            "buildState": "FAILED",
            "architecture": "ARM_64",
            "chipset": "GRAVITON",
            "chipsetGeneration": "4",
            "stateReason": "Failed to run application container: Failed to start container.",
            "createdAt": "2026-12-17T22:55:40.263000-06:00"
        },
        {
            "imageArn": "arn:aws:lambda:us-east-1:123456789012:microvm-image:test-microvm",
            "imageVersion": "3.0",
            "buildId": "6b8b07ea-b165-426b-8407-9f2c88ac2c23",
            "buildState": "FAILED",
            "architecture": "ARM_64",
            "chipset": "GRAVITON",
            "chipsetGeneration": "3",
            "stateReason": "Failed to run application container: Failed to start container.",
            "createdAt": "2026-12-17T22:55:40.263000-06:00"
        }
    ]
} 
```

或者通过 AWS 控制台创建

run

```bash
aws lambda-microvms run-microvm \
--image-identifier arn:aws:lambda:us-east-1:123456789012:microvm-image:test-microvm \
--idle-policy '{"maxIdleDurationSeconds":900,"suspendedDurationSeconds":300,"autoResumeEnabled":true}'
```

Endpoint: 00d143d1-826f-2546-b38d-d1eb658d2334.lambda-microvm.us-east-1.on.aws

```bash
aws lambda-microvms create-microvm-auth-token \
  --microvm-identifier  microvm-b5a7c7d1-a6f1-3e53-81bd-5196adeff388 \
  --expiration-in-minutes 30 \
  --allowed-ports '[{"allPorts":{}}]'
{
    "authToken": {
        "X-aws-proxy-auth": "eyJraWQiOiI1NmYyN2Q4Ni1jN2NmLTQ5MTItOTc0Yy1kNzI1OTQ1Mjc3MWMiLCJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIn0..83Vo5Y0inJbMvBWc.Y40Z_EMWEPMnUIW6N6vCfftpfe8sBO9QyqfwiwYZ56CVQt-wj6fyQ4mLwQJo5Jox0Pu22XaSMn4oVZXUE_sLwBALA24JbViAEq1U0NW9udxRbDhFSXVAm3bWP1MvI3tiz5_neBssB2KdIwnq9VhjgbWFnjlqV5sOtDRAJONd-T3Wp0P0YE1DT83DBF558IUa207A0vkhnTgpzhzLe0XVRFJReYEfoMghXXhHjbuE5lyh1q71DQRXAPXogWO8IzRCYDvaSklvKgcN_BXR0kBbj6Cbys2nAtGpdvFXXs-a82PzRO5FMqrhPD6TB3oAkYBH0kjktx3flFt4WO8eXZnsARPGohGG9scdoqQ8fUHl4NKiQNffjg-ZmaNX4zv3gqWsM5ERyE-0oWTHiwNoh_12OkjTdRiUBjqT0K1QCDN1aYRy0l6fI4-RWVk7Ib51lXtOS5qsaJunKxxqm7i4v3qSUTWtB-fqHQGGbLBiwmPXIR_db-bVtgFuhJBafEfJ0dKco1QFax9Ug190vfDRSQ8X-KOtAo3Uf90V5N5Atu6FEE7aYANA0g2KwSiQayDBG6gllVCaNGzhk9cvgPFQ_3HKltyJKPfihi8MO8gvJLCzJN9o4En7rKDuaP_uIJ5APBDpdBAoTYtMmTP8Dtw9kWorRpFG6b-6JC6HuSTn.HNQw9TKCn1WD9nKs6rjRUg"
    }
}
```
得到一个 JWE(JSON Web Encryption), 一个加密的 JWT Token, 所以无法解密出 Payload 的内容，只看解出第一段 `eyJraWQiOiI1NmYyN2Q4Ni1jN2NmLTQ5MTItOTc0Yy1kNzI1OTQ1Mjc3MWMiLCJhbGciOiJkaXIiLCJlbmMiOiJBMjU2R0NNIn0` 的内容为

```json
{"kid":"56f27d86-c7cf-4912-974c-d7259452771c","alg":"dir","enc":"A256GCM"}
```

每个 MicroVM 都有自己的 Endpoint, `X-aws-proxy-auth` 也是特定于某一个实例才有效。

```bash
curl -i https://00d143d1-826f-2546-b38d-d1eb658d2334.lambda-microvm.us-east-1.on.aws \
--header 'X-aws-proxy-auth:<JWE Token>' 

HTTP/2 200
date: Fri, 18 Dec 2026 05:45:04 GMT
server: uvicorn
content-length: 27
content-type: application/json
x-amzn-requestid: 6b2eafa1-a25e-4f35-b3da-00a84e002701

{"message":"Hello, World!"}
```

所以用法是三步

1. run-microvm: 得到 Endpoint
2. create-microvm-auth-token: 生成对应实例的 Token
3. 通过 HTTP/2.0(gRPC 也是用 HTTP/2.0 协议) 或 WebSocket，使用上步的 Token 访问服务

header X-aws-proxy-port 的作用

上面的 uvicorn 正好启动在 8080 端口上，所以请求头 X-aws-proxy-port 可以省略，它的默认值就是 8080. 如果在 Dockerfile 中指定别的端口，如

```Dockerfile
......
CMD ["uvicorn", "--host", "0.0.0.0", "--port", "8000", "app:app"]
```

run-microvm, 在 create-microvm-auth-token 同样允许所有端口号时

```bash
curl -i https://5cd143df-55b1-03b9-2119-f8a14d96f520.lambda-microvm.us-east-1.on.aws \
--header 'X-aws-proxy-auth: <JWE Token>'
HTTP/2 502
date: Fri, 18 Dec 2026 06:04:57 GMT
x-aws-proxy-error: APP_CONNECT_FAILED
content-length: 0
x-amzn-requestid: f76469e3-763b-45e5-b2e9-8b0d634165a0
```

就必须用该头

```bash
curl --location --request GET 'https://22d143de-881f-3c95-cead-852ef5e8b20e.lambda-microvm.us-east-1.on.aws' \
--header 'X-aws-proxy-port: 8000' \
--header 'X-aws-proxy-auth: <JWT Token>'
```

例如一个虚拟机上在多个端口上启动了服务的话，未使用默认端口号 8080 的服务就用 `X-aws-proxy-port` 头指定。

如果实例是 suspended, 就 resume 它，状态还在，没在的话就启动一个新的 Lambda MicroVM 实例。