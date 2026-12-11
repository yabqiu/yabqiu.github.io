---
title: "跨 AWS Account 访问私有服务(PrivateLink)"
url: /aws-cross-account-access-private-service/
date: 2026-12-10T23:00:20-06:00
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
comment: true
codeMaxLines: 80
showLastmod: true
lastmod:
---

两个 AWS 帐户之间的跨帐户访问是一个常见的需求，实现方案有多种，如 VPC Peering、Transit Gateway、PrivateLink 等。本文将实践如何使用 AWS
PrivateLink 的 Endpoint Service 实现跨 A 帐户单向访问 B 帐户下的私有服务。

基本的实现思路：

1. 在 B 帐户中创建一个 VPC Endpoint Service，关联一个 NLB, 把私有服务放在 NLB 后端。在 Allowed principals 里加上 
    `arn:aws:iam::<A帐户ID>:root`. 比如 NLB 可以通过一个 Target group 映射到某个 ALB 上，ALB 再设定规则转换请求到相应的私有服务。
2. A 端创建一个 Interface VPC Endpoint，关联到 B 端的 Endpoint Service Name(DNS)，选好子网和 Security group。
   这样 A 端就可以通过 VPC Endpoint 访问 B 端的私有服务。

VPC Endpoint Service 只支持两种类型的 Load Balancer: NLB(Network Load Balancer) 和 Gateway Load Balancer。不能直连 ALB(
Application Load Balancer), 因为它设计为更为广泛的网络通信。本文使用 NLB 作为示例。

假如具体的应用场景如下：<!--more-->

A 帐户的 EC2 -> A 帐户的 Interface VPC Endpoint -> B 帐户的 Endpoint Service -> B 帐户的 NLB -> B 帐户的 ALB -> B 帐户
Target group -> B 帐户的 EC2 上运行的 Apache 服务。

{{< bundle-image cross_account_privatelink.png 1000 >}}

下面开始实际操作(假设域名是在 Route 53 中管理的)：

### 在 B 帐户中

#### 创建一个 EC2 实例

在私有 VPC 中创建一个 EC2 实例，并安装启动了 Apache 服务，端口为 80. 确保 Apache 启动后 `curl -i http://localhost` 返回的状态码为 200。
如果 HTTP/1.1 403 Forbidden, 但也显示 `It works!`，的话，可能经过如下处理

```bash
echo "It works!" | sudo tee /var/www/html/index.html
sudo chown apache /var/www/html/index.html

#------------------------------------------

curl -i http://localhost
HTTP/1.1 200 OK
Date: Fri, 11 Dec 2026 01:28:52 GMT
Server: Apache/2.4.67 (Amazon Linux)
Last-Modified: Fri, 11 Dec 2026 01:27:30 GMT
ETag: "b-662519881d898"
Accept-Ranges: bytes
Content-Length: 11
Content-Type: text/html; charset=UTF-8

It works!
```

#### 创建 Target group

- Target type: Instance, 选 `IP address` 也行，只是后续注册 Target 时需要填入相应的 IP 地址
- Target group name: `test-tg`
- Protocol: HTTP, Port: 80
- IP address type: IPv4
- VPC: 选择私有网络的 VPC
- Protocol version: HTTP1

Register targets: 选择前面的 EC2 实例， B 帐户的启动 EC2 实例, 端口 80

#### 创建 ACM 证书

绑定到 VPC/PrivateLink and Lattice/Endpoints 的 Endpoint Services 的私有域名并不需要一条实际的域名记录，而且创建 ALB
的信任证书也同样不需要实际的域名记录。

比如我们可在 ACM(AWS Certificate Manager) 中创建一个证书，域名为 `testvpce.your-domain.com`, 选择 Public certificate 证书，
如果只在内部服务中使用也可选择 Private certificate。按照该证书请求的要求再回到 Route 53 中创建相应的 CNAME 完成验证
(Certificate 状态变成 `Issued`)。

#### 创建 ALB

- Load balancer name: test-alb
- Scheme: Internal, 因为测试的是私有服务，所以不选 Internet-facing
- IP address type: IPv4
- Network mapping: 选择私有网络的 VPC, 及其下的私有子网
- Security group: 允许 443 端口的访问，后面顺带测试 HTTPS 访问，及其对应的证书配置
- Listeners and routing: 选择 HTTPS, Port 443
- Default action: forward to target groups: 选择前面创建的 Target group `test-tg`
- Default SSL/TLS server certificate: 从 Certificate source: From ACM 中选择前面创建的证书 `testvpce.your-domain.com`

这时就可以用 ALB 的 DNS 进行访问，要主动信任证书，因为 ALB 上没有加上与 ALB DNS 对应的域名证书。

```bash
curl -k https://internal-test-alb-1170957477.us-east-1.elb.amazonaws.com
It works!
```

#### 创建 NLB 到 ALB 的 Target group

要让 NLB 转发到 ALB, 需要创建一个 Target type 为 `Application Load Balancer` 的 Target group

- Target group name: `test-alb-tg`
- Protocol: TCP, Port: 443
- VPC: 选择私有网络的 VPC
- Register Application Load Balancer: 选择前面创建的 ALB `test-alb`
- Health checks: 协议改成 HTTPS, Target group 将使用 ALB 的域名，检查 443 端口上 `/` 路径的健康状态, 健康检查时不校验证书

#### 创建 NLB

- Load balancer name: test-nlb
- Scheme, IP address type, Network mapping, Security group 与创建 ALB 时一样
- Listeners and routing: 选择 TCP, Port 443, 这里不选 TLS, 因为它会在 NLB 层做 TLS 加解密，需要证书配合，我们只用 NLB 做简单的 TCP
  转发，后续在 ALB 层做 TLS 处理
- Forward to target group: 选择前面创建的 Target group `test-alb-tg`

该 NLB Provisioned 之后，可以用 NLB 的 DNS 进行访问，也是要用 `curl` 的参数 `-k` 主动信任证书

```bash
curl -k https://test-nlb-be257f8a361db595.elb.us-east-1.amazonaws.com
It works!
```

#### 创建 VPC Endpoint Service

- Name - optional: `test-endpoint-service`, 名称居然是可选的，创建后也可以修改，但 Endpoint Service Name 是唯一的，创建后不能修改。
- Load balancer type: Network
- Load balancer: 选择前面创建的 NLB `test-nlb`
- Supported Regions: 如果想要接收除来自当前 Region 的请求，可以选择其他的 Region
- Additional settings: 可以不选 `Require acceptance`，这样 A 帐户创建 VPC Endpoint 时就不需要 B 帐户手动接受了。选上的话，A 帐户创建 VPC Endpoint 后，B 帐户需要在 VPC Endpoint Service 中手动接受。
- Allowed principals: 知道 A 帐户的 Account ID 的话就加上 `arn:aws:iam::<A Account-ID>:root`

Enable private DNS name: 可关联一个私有域名，比如复用上面的域名 `testvpce.your-domain.com`, 这样 A 帐户创建 VPC Endpoint 后，访问 `testvpce.your-domain.com` 就会自动解析到该 VPC Endpoint 的 DNS name 上。

如果绑定了一个 Private DNS name 还要按照要求对它进行验证。例如 Endpoint service 可能提示

- Domain verification name: _ubevfnkqdsfxpoeyae58
- Domain verification type: TXT
- Domain verification value: vpce:hNrtb5YGt484fxEGBwBw

需在 DNS 中创建一条 TXT 记录，Name 为 `_ubevfnkqdsfxpoeyae58.testvpce.your-domain.com`, Value 为 `vpce:hNrtb5YGt484fxEGBwBw`，
然后等待验证通过。

{{< bundle-image vpc-endpoint-service.png 1000 >}}

### 来到 A 帐户中

VPC/PrivateLink and Lattice/Endpoints 中， 创建 endpoint

- Name tag - optional: `test-vpce-to-b`, 名称可选
- Type: Endpoint services that use NLBs and GWLBs
- Service name: 填入前面在 B 帐户中创建的 Endpoint Service 的 Service name，如 `com.amazonaws.vpce.us-east-1.vpce-svc-05d2ad3fd95b42532`, 再 Verify service, 因为在 B 帐户中已经在 Allowed principals 中加上了 A 帐户的 ARN，所以可以验证通过
- 如果 Service name 来自于 B 帐户中与当前 Region 不同的 Region, 那么可勾选上 `Enable Cross Region endpoint` 后选择相应的 Region, 
  这样就会在相应 Region 中寻入你输入的 Service name.
- 这里也有 Enable private DNS name, 是否能选择它的前提是 B 帐户中的 Endpoint Service 启用了 Private DNS name, 并且通过了验证。
- 选择 VPC 和子网, 以及 Security group, 允许 443 端口的访问

如果在 B 帐户的 VPC Endpoint Service 中没有选上 `Require acceptance`, 那么 A 帐户创建 VPC Endpoint 后就可以直接使用了。否则需要回到 B 帐户的相应 VPC Endpoint Service 的 Endpoint connections 中手动接受。

连接成功后，在 A 帐户的 VPC/PrivateLink and Lattice/Endpoints 中就能看到

{{< bundle-image a-account-vpc-privatelink-endpoint.png 850 >}}

在 B 帐户的 VPC/PrivateLink and Lattice/Endpoint services 中的 Endpoint connections 也能看到

{{< bundle-image b-account-vpc-private-link-endpoint-service-connection.png 1000 >}}

点击 A 帐号的 VPC Endpoint `test-vpce-to-b`, 可以看到多个 DNS names,

{{< bundle-image vpc-endpoint-dns-names.png 1000 >}}

从看图可看到多个 DNS names, 第一个是一个不带 Zone 的 DNS name, 最后一个关联的 Private DNS name, 中间的 DNS names 
是为所选择的每一个 Zone 创建的相应的 DNS name. 在不用确定 Zone 的情况下，我们可用第一个 DNS name 来发送请求，不过它是随机名称，
最好还是使用定制的 Private DNS name 来访问。

在 A 帐户的一个 EC2 实例中，我们可以尝试一个 DNS name, 在一个 Windows EC2 实例中

```batch
PS C:\> curl.exe -ki https://vpce-0cf86a439dd4a4e74-ghdd4c09.vpce-svc-05d2ad3fd95b42532.us-east-1.vpce.amazonaws.com
HTTP/1.1 200 OK
Date: Fri, 11 Dec 2026 04:07:32 GMT
Content-Type: text/html; charset=UTF-8
Content-Length: 11
Connection: keep-alive
Server: Apache/2.4.67 (Amazon Linux)
Last-Modified: Fri, 11 Dec 2026 01:27:30 GMT
ETag: "b-662519881d898"
Accept-Ranges: bytes

It works!
```

走通了，A 帐户的 EC2 通过 VPC Endpoint 成功访问了 B 帐户的私有服务。

使用 Private DNS name

```batch
curl.exe https://testvpce.your-domain.com
It works!
```

使用私有域名时，由于在 B 帐户的 `test-alb` 上配置了证书，所以不需要加上 `-k` 参数。并且不必在生成的三个域名中选择了，绑定了
Private DNS name 就简单了还不用选择。那么前面 Endpoint Service 的 DNS name `vpce-svc-05d2ad3fd95b42532.us-east-1.vpce.amazonaws.com`
有什么用呢？它不能用来访问，基本就是一个标识。

### 后记

最后几点需多加注意的地方：

1. 创建 Load Balancer 或 Target group 时需留意选择的 VPC, 以及子网, Security group, Health check 等配置。
2. 最好为 Endpoint Service 绑定一个 Private DNS name, 并完成域名验证，这样 A 帐户创建 VPC Endpoint 后就可以直接使用该域名访问 B 帐户的私有服务。
3. 同时如果在 B 帐户的 ALB 绑定以上 Private DNS name 的证书, 那么从 A 帐户访问时就是可信任的证书，在 B 帐户端也方便用该域名进行测试。
4. 绑定的 Private DNS name 不需要是一个实际的域名记录，绑定给 ALB 需要相应证书， 分配给 Endpoint Service 需要在 DNS 中创建一条 TXT 记录完成验证。
5. 在 B 帐户中创建 Endpoint Service 时，选上 `Require acceptance` 的话，在 A 帐户创建 VPC Endpoint 后，B 帐户需要手动接受，想要自动接受的话就不要选上它。
6. B 帐户的 Endpoint Service 的 Allowed principals 中必须加上 A 帐户的 ARN, 否则 A 帐户创建 VPC Endpoint 时无法验证通过。
7. B 帐户中 Endpoint Service 的 Service name 需要提供给 A 帐户，而它的 DNS name 不能用来访问， 似乎只是一个标识。
8. 关于 Failover 或 DR 切换，可以在建立两个 Endpoint Service 时分别指定不同的 Private DNS name, 如 dns1 和 dns2, 然后在 A
   帐户中创建两个相应的 VPC Endpoint, A 不直接发送请求到 dns1 或 dns2。这时候再创建一个新的 DNS name, 如 dns3 让它指向 dns1 或 dns2,
   这样 A 帐户的 EC2 访问 dns3 就可以实现 Failover 或 DR 切换。