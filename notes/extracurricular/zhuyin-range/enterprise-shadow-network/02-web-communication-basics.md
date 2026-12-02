# 第二讲：Web 通信基础

> 学习方向：信息安全 / Web 安全 / 烛阴（ZHUYIN）项目  
> 学习对象：从网络通信基础逐步理解 Web 应用的工作原理  
> 学习目标：能够看懂一次完整的 Web 通信，理解 HTTP、HTTPS、身份认证与 API，并能用这些概念读懂 ShadowNet 的实验记录。
>
> [返回影子网络目录](README.md) · [上一讲：Docker 与容器网络基础](01-docker-and-container-networking.md)

---

## 一、知识地图

    Web 通信基础
    ├─ 找到服务
    │  └─ URL 提供协议、主机和路径 → DNS 解析域名 → IP 和端口找到服务
    ├─ 建立传输
    │  ├─ HTTP/1.1、HTTP/2 通常走 TCP → 建连、可靠传输、关闭
    │  └─ HTTP/3 走基于 UDP 的 QUIC
    ├─ 保护通信
    │  └─ HTTPS 使用 TLS → 验证服务器身份、协商密钥、保护数据
    ├─ 读懂请求与响应 ★
    │  └─ HTTP 方法、请求头、请求体 → 状态码、响应头、响应体
    ├─ 识别用户与判断权限 ★
    │  ├─ Cookie 携带数据 → Session ID 关联服务端会话
    │  └─ Token 表示访问凭据 → JWT 是一种格式 → 验证签名和访问权限
    ├─ 程序调用
    │  └─ API 定义交互规则 → Endpoint 对应具体入口 → JSON 表示数据
    └─ 安全观察
       ├─ DoS / DDoS 影响可用性 → 从连接状态和服务指标排查
       └─ ShadowNet 复盘 → 分清服务端验证、用户会话和任务会话

以一次新建连接的 HTTP/1.1 或 HTTP/2 网站访问为例，可以沿着「URL → DNS → TCP → TLS（HTTPS）→ HTTP 请求和响应」复习。已有缓存或连接时，浏览器可能直接复用。响应内容可能是 HTML、JSON 或文件，取决于请求的资源。

---

## 二、URL 与 DNS：如何找到服务器

### 2.1 URL 是什么？

URL 全称：

Uniform Resource Locator（统一资源定位符）。

URL 用于定位网络资源。

例如：

```text
https://www.example.com:443/api/user?id=1001
```

主要组成：

| 部分 | 示例 | 含义 |
|---|---|---|
| Scheme | https | 使用的协议 |
| Host | `www.example.com` | 主机名或域名 |
| Port | 443 | 目标端口 |
| Path | /api/user | 资源路径 |
| Query | id=1001 | 查询参数 |

其中：

- Scheme 决定使用什么协议。
- Host 表示目标主机。
- Port 表示目标服务端口。
- Path 表示需要访问的资源位置。
- Query 用于传递查询参数。

注意：URL 中的 Fragment（片段标识符，例如 `#section1`）通常由浏览器本地处理，不会作为 HTTP 请求目标发送给服务器。

### 2.2 DNS 是什么？

DNS 全称：

Domain Name System（域名系统）。

主要作用：

**将域名解析为 IP 地址。**

例如：

```text
www.example.com
       |
       v
DNS 解析
       |
       v
192.0.2.10（文档示例地址）
```

为什么需要 DNS？

因为人类更容易记住域名，而计算机网络通信需要使用 IP 地址进行寻址。

DNS 负责在域名与 IP 地址之间建立映射关系。

### 2.3 完整 DNS 查询流程

当浏览器访问：

```text
www.example.com
```

可以把常见解析流程简化为：

```text
浏览器
  |
  v
检查浏览器 DNS 缓存
  |
  v
检查操作系统 DNS 缓存
  |
  v
检查本机 hosts 文件
  |
  v
本地找不到可用结果时，向配置的递归 DNS 解析器查询
  |
  v
递归解析器检查自身缓存
  |
  v
缓存未命中时，向根域名服务器查询
  |
  v
获得顶级域名服务器的指引
  |
  v
向顶级域名服务器查询
  |
  v
获得权威 DNS 服务器的指引
  |
  v
向权威 DNS 服务器查询
  |
  v
获得目标域名对应的 IP
  |
  v
返回客户端并缓存结果
```

注意：

- 浏览器缓存和操作系统缓存是不同层次的缓存。
- hosts 文件是本机静态域名映射配置，不等于 DNS 缓存。
- 递归解析器自身也有独立缓存。
- 缓存通常受 TTL（Time To Live，生存时间）控制。

实际解析顺序会受到操作系统、浏览器和网络配置影响，上面是便于理解的简化流程。

### 2.4 根域名、顶级域名和权威 DNS

例如：

```text
www.example.com
```

从右往左看：

- `.`：根域名。
- `com`：顶级域名。
- `example.com`：注册域名。
- `www`：主机名或子域名标签。

DNS 查询涉及三个重要角色：

| 服务器 | 作用 |
|---|---|
| 根域名服务器 | 提供顶级域名服务器的查询指引 |
| 顶级域名服务器 | 提供相应域名区域的权威 DNS 指引 |
| 权威 DNS 服务器 | 提供其负责域名的实际 DNS 记录 |

### 2.5 递归查询和迭代查询

这是两个容易混淆的概念。

**递归查询（Recursive Query）**

客户端向递归解析器提出请求，希望直接获得最终解析结果。

客户端不需要自己逐级查询。

**迭代查询（Iterative Query）**

被查询的 DNS 服务器如果没有最终答案，可以返回下一步应该询问的服务器。

递归解析器再根据指引继续查询。

可以这样理解：

```text
客户端
  |
  | 递归查询
  v
递归 DNS 解析器
  |
  | 迭代查询
  v
根 DNS
  |
  v
顶级域名 DNS
  |
  v
权威 DNS
  |
  v
最终 IP 地址
```

所以，递归与迭代的主要区别在于查询责任如何分配。

客户端通常只需要向递归解析器发起请求，递归解析器负责完成后续查询过程。

### 2.6 DNS 相关安全问题

本讲接触到的相关概念：

**DNS Spoofing（DNS 欺骗）**

攻击者试图使客户端获得错误的 DNS 解析结果。

**DNS Cache Poisoning（DNS 缓存投毒）**

攻击者试图污染 DNS 缓存，使后续查询返回错误记录。

**DNS Tunneling（DNS 隧道）**

利用 DNS 查询和响应传递非传统 DNS 数据，实现隐蔽通信或数据传输。

DNS 隧道涉及 DNS 流量、数据编码和通信行为分析，本讲暂不展开，后续再专门学习。

---

## 三、TCP：如何建立可靠的通信连接

### 3.1 TCP 是什么？

TCP 全称：

Transmission Control Protocol（传输控制协议）。

属于传输层协议。

主要提供：

- 面向连接。
- 可靠传输。
- 按序交付。
- 流量控制。
- 拥塞控制。
- 全双工通信。

TCP 的重要特点：

**TCP 提供可靠、有序的字节流传输。**

这里的字节流意味着 TCP 不会自动保留应用程序每次发送的数据边界。

TCP 负责传输，HTTP 负责定义应用层的请求和响应格式。

### 3.2 TCP 三次握手

TCP 在正式通信前需要建立连接。

这个过程叫：

Three-Way Handshake（三次握手）。

过程：

```text
客户端                         服务器

  SYN ------------------------>

       <---------------- SYN + ACK

  ACK ------------------------>

          连接建立
```

具体解释：

**第一次：SYN**

客户端发送 SYN，表示请求建立连接。

**第二次：SYN + ACK**

服务器收到 SYN 后，返回 SYN + ACK，表示同意建立连接，并确认客户端的请求。

**第三次：ACK**

客户端返回 ACK，确认服务器的响应。

至此，TCP 连接建立。

相关概念：

- SYN：同步序列号。
- ACK：确认标志。
- Sequence Number：序列号。
- Acknowledgment Number：确认号。

### 3.3 为什么需要三次握手？

主要目的是让通信双方确认彼此的发送和接收能力，并同步初始序列号。

简单理解：

1. 客户端用 SYN 提出自己的初始序列号。
2. 服务器用 SYN + ACK 提出自己的初始序列号，同时确认客户端的 SYN。客户端收到后可以确认它的 SYN 已抵达对端。
3. 客户端用 ACK 确认服务器的 SYN。服务器收到最终确认后，知道自己的 SYN 已抵达客户端。

### 3.4 TCP 四次挥手

TCP 连接建立后，通信双方可以独立关闭自己的发送方向。

关闭连接通常需要四次挥手：

```text
客户端                         服务器

  FIN ------------------------>

       <---------------- ACK

       <---------------- FIN

  ACK ------------------------>

          连接关闭
```

具体解释：

1. 客户端发送 FIN，表示自己不再发送数据。
2. 服务器返回 ACK，确认收到关闭请求。
3. 服务器继续处理并发送剩余数据，完成后发送 FIN。
4. 客户端返回 ACK，确认服务器也完成关闭。

服务器如果已经准备好关闭发送方向，可以合并第 2 步和第 3 步的 ACK 与 FIN。主动关闭的一端通常还会经历 `TIME-WAIT`（时间等待）状态。

为什么常见的是四次？

因为 TCP 是全双工通信协议。

两个方向的通信可以独立关闭，客户端停止发送不代表服务器也已经发送完数据。

### 3.5 半关闭（Half-Close）

当一方发送 FIN 后，它表示自己不再发送数据。

但仍可能继续接收对方发送的数据。

因此，TCP 可以出现一个方向已经关闭、另一个方向仍在通信的状态。

### 3.6 TCP 和 UDP

| 对比 | TCP | UDP |
|---|---|---|
| 是否面向连接 | 是 | 否 |
| 可靠性 | 提供可靠传输机制 | 不保证可靠交付 |
| 顺序 | 保证按序交付 | 不保证 |
| 传输形式 | 字节流 | 数据报 |
| 常见用途 | Web、文件传输 | DNS、实时音视频等 |

注意：UDP 本身不提供 TCP 那样的可靠传输保证，但应用程序可以在 UDP 之上自行实现可靠性机制。

### 3.7 端口（Port）

IP 地址用于定位网络中的主机。

端口用于区分同一主机上的不同网络服务。

常见端口：

| 端口 | 常见服务 |
|---|---|
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |
| 22 | SSH |
| 23 | Telnet |

例如：

```text
192.168.1.100:443
```

表示访问 IP 为 `192.168.1.100` 的主机上的 443 端口。

---

## 四、HTTP：客户端与服务器如何交换数据

### 4.1 HTTP 是什么？

HTTP 全称：

HyperText Transfer Protocol（超文本传输协议）。

属于应用层协议。

主要作用：

规定客户端和服务器如何组织、发送和处理 Web 请求与响应。

典型关系：

| 协议 | 主要作用 |
|---|---|
| HTTP | 规定 Web 请求和响应 |
| TCP | 提供可靠、有序的字节流传输 |
| IP | 负责网络寻址和数据包转发 |

HTTP 不是用来替代 TCP 的。

HTTP/1.1 和 HTTP/2 通常使用 TCP。

HTTP/3 使用基于 UDP 的 QUIC 传输协议。

### 4.2 HTTP 无状态

HTTP 的一个重要特点：

Stateless（无状态）。

表示 HTTP 协议本身不会自动记住上一次请求中的用户身份和会话信息。

例如：

```text
第一次请求：
我是谁？

服务器：
你是 Tom。

第二次请求：
我要查看个人中心。

服务器：
你是谁？
```

每个请求在协议语义上都是独立的。

网站可以通过 Cookie、Session、Token 等机制管理用户状态。

### 4.3 HTTP 请求报文

Request Message（请求报文）。

一个典型 HTTP/1.1 请求：

```http
GET /api/user?id=1001 HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json

```

请求报文主要由四部分组成：

#### 1. 请求行（Request Line）

```http
GET /api/user?id=1001 HTTP/1.1
```

包含：

- 请求方法。
- 请求目标。
- HTTP 版本。

#### 2. 请求头（Request Headers）

例如：

```http
Host: example.com
User-Agent: Mozilla/5.0
Accept: application/json
```

用于提供请求的附加信息。

常见字段：

| 请求头 | 作用 |
|---|---|
| Host | 指定目标主机 |
| User-Agent | 描述客户端软件 |
| Accept | 表示客户端可以接受的响应媒体类型 |
| Content-Type | 指明请求体的数据类型 |
| Authorization | 携带认证信息 |
| Cookie | 携带 Cookie |

#### 3. 空行

分隔请求头与请求体。

HTTP/1.1 使用 CRLF（回车换行）作为行结束符。

#### 4. 请求体（Request Body）

用于携带请求数据。

例如：

```http
POST /api/login HTTP/1.1
Host: example.com
Content-Type: application/json
Content-Length: 48

{"username":"Tom","password":"example-password"}
```

请求体中包含 JSON 数据。

注意：请求体不是每个 HTTP 请求都必须存在。

### 4.4 HTTP 请求方法

请求方法（Method）表示客户端希望对目标资源执行什么操作。

| 方法 | 作用 |
|---|---|
| GET | 获取资源 |
| POST | 提交数据 |
| PUT | 创建或整体替换资源 |
| PATCH | 部分修改资源 |
| DELETE | 删除资源 |
| HEAD | 类似 GET，但不返回响应体 |
| OPTIONS | 查询通信选项或支持的方法 |

#### GET

主要用于获取资源。

```http
GET /api/users/1001 HTTP/1.1
```

#### POST

主要用于提交数据。

```http
POST /api/login HTTP/1.1
```

#### PUT

通常用于创建指定位置的资源或整体替换已有资源。

#### PATCH

用于部分修改资源。

#### DELETE

请求删除指定资源。

### 4.5 Safe Method：安全方法

这里的 Safe 不是网络安全，而是 HTTP 方法语义。

安全方法表示客户端请求的语义是只读的。

例如：

GET 应该用于获取资源，而不是修改资源。

注意：安全方法不意味着服务器完全没有任何附带活动，例如日志记录。

### 4.6 Idempotent：幂等性

幂等性表示：

同一个请求执行一次或执行多次，其预期最终效果相同。

例如：

```http
PUT /api/user/1001
```

每次都将用户年龄设置为 20。

执行一次和执行十次，最终年龄都是 20。

常见方法：

| 方法 | 是否幂等 |
|---|---|
| GET | 是 |
| HEAD | 是 |
| PUT | 是 |
| DELETE | 是 |
| POST | 通常不是 |
| PATCH | 取决于具体操作 |

注意：DELETE 重复执行可能返回不同状态码，但最终资源状态通常相同，因此仍具有幂等性。

### 4.7 HTTP 响应报文

Response Message（响应报文）。

例如：

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 28

{"id":1001,"username":"Tom"}
```

主要分为四部分：

1. 状态行。
2. 响应头。
3. 空行。
4. 响应体。

#### 状态行（Status Line）

```http
HTTP/1.1 200 OK
```

包含：

- HTTP 版本。
- 状态码。
- 原因短语。

#### 响应头（Response Headers）

常见字段：

| 响应头 | 作用 |
|---|---|
| Content-Type | 响应体的数据类型 |
| Content-Length | 响应体长度 |
| Server | 服务器软件相关信息 |
| Set-Cookie | 要求浏览器设置 Cookie |
| Location | 指示重定向位置 |
| Cache-Control | 控制缓存行为 |

#### 响应体（Response Body）

服务器返回的主要数据。

可能包含：

- HTML。
- JSON。
- 图片。
- 文件。
- 其他资源。

### 4.8 HTTP 状态码

状态码由三位数字组成。

第一位数字决定类别：

| 类别 | 含义 |
|---|---|
| 1xx | 信息响应 |
| 2xx | 成功响应 |
| 3xx | 重定向 |
| 4xx | 客户端错误 |
| 5xx | 服务器错误 |

常见状态码：

| 状态码 | 含义 |
|---|---|
| 200 | OK，请求成功 |
| 201 | Created，资源创建成功 |
| 204 | No Content，成功但无响应体 |
| 301 | 永久重定向 |
| 302 | 临时重定向 |
| 304 | 资源未修改，可使用缓存 |
| 400 | Bad Request，请求错误 |
| 401 | Unauthorized，缺少有效身份认证 |
| 403 | Forbidden，服务器拒绝授权访问 |
| 404 | Not Found，资源不存在或服务器不愿透露其存在 |
| 405 | Method Not Allowed，不支持该请求方法 |
| 429 | Too Many Requests，请求过于频繁 |
| 500 | Internal Server Error，服务器内部错误 |
| 502 | Bad Gateway，网关收到无效上游响应 |
| 503 | Service Unavailable，服务暂时不可用 |
| 504 | Gateway Timeout，网关等待上游超时 |

#### 401 与 403 的区别

401：

缺少有效身份认证信息，或者认证信息无效。

403：

服务器理解请求，但拒绝执行。权限不足是常见原因，其他服务端策略也可能产生 403。

简单记忆：401 先检查凭据是否有效，403 再结合权限和服务端策略排查。

### 4.9 虚拟主机（Virtual Hosting）

多个网站可以共用一个 IP 地址。

例如：

```text
192.168.1.100
    |
    +-- www.a.example
    |
    +-- www.b.example
    |
    +-- www.c.example
```

服务器可以通过 HTTP/1.1 请求中的 Host 字段区分目标网站。

例如：

```http
GET / HTTP/1.1
Host: www.a.example
```

和：

```http
GET / HTTP/1.1
Host: www.b.example
```

虽然 IP 一样，但 Host 不同。

HTTPS 中还存在：

SNI（Server Name Indication，服务器名称指示）。

SNI 允许客户端在 TLS 握手阶段提供目标域名，帮助服务器选择相应的证书和配置。

---

## 五、DoS 与 DDoS：拒绝服务攻击

### 5.1 DoS 是什么？

DoS 全称：

Denial of Service（拒绝服务攻击）。

核心目标：

通过消耗目标系统资源或干扰其正常运行，使正常用户无法获得服务。

### 5.2 DDoS 是什么？

DDoS 全称：

Distributed Denial of Service（分布式拒绝服务攻击）。

与 DoS 的核心目标相同，但攻击来源是多个分布式设备或节点。

两者的主要区别：

| 对比 | DoS | DDoS |
|---|---|---|
| 攻击来源 | 相对集中 | 多个分布式来源 |
| 攻击目标 | 使服务不可用 | 使服务不可用 |
| 流量来源 | 相对单一 | 多个来源 |

### 5.3 Botnet：僵尸网络

Botnet 指由被恶意软件控制的设备组成的网络。

攻击者可能利用这些设备共同发起分布式攻击。

被控制的设备通常称为 Bot（僵尸设备）。

### 5.4 SYN Flood

SYN Flood 是一种利用 TCP 三次握手过程的拒绝服务攻击技术。

正常 TCP 握手：

```text
客户端                    服务器

  SYN -------------------->

       <-------------- SYN + ACK

  ACK -------------------->

       连接建立
```

服务器收到 SYN 后，会进入等待最终确认的连接状态。

如果大量连接无法正常完成握手，就可能占用服务器资源，影响正常连接请求。

这里涉及：

Half-open Connection（半开连接）。

指 TCP 握手尚未完成的连接状态。

### 5.5 SYN Flood 与 DoS、DDoS 的关系

三个概念属于不同分类维度。

- DoS / DDoS：根据攻击来源是否分布式进行分类。
- SYN Flood：根据利用的具体技术进行分类。

因此：

| 场景 | 分类 |
|---|---|
| 单一来源发起 SYN Flood | DoS |
| 多个分布式来源共同发起 SYN Flood | DDoS |

### 5.6 其他常见拒绝服务攻击

| 类型 | 基本原理 |
|---|---|
| SYN Flood | 利用大量未完成的 TCP 连接消耗资源 |
| UDP Flood | 大量 UDP 数据报造成资源压力 |
| HTTP Flood | 大量 HTTP 请求消耗 Web 服务资源 |
| DNS 相关洪泛攻击 | 大量 DNS 请求造成解析服务压力 |

防御方向包括：

- SYN Cookies。
- 流量过滤。
- 速率限制。
- 上游 DDoS 防护。
- 监控异常流量和连接状态。

---

## 六、HTTPS 与 TLS：如何保护通信安全

### 6.1 HTTPS 是什么？

HTTPS 全称：

HyperText Transfer Protocol Secure（安全超文本传输协议）。

可以理解为：

```text
HTTPS = HTTP + TLS
```

TLS 全称：

Transport Layer Security（传输层安全协议）。

它为 HTTP 通信提供安全保护。

| 对比 | HTTP | HTTPS |
|---|---|---|
| 默认端口 | 80 | 443 |
| TLS 保护 | 没有 | 有 |
| 通信加密 | HTTP 本身不提供 | 提供 |
| 完整性保护 | 不提供 TLS 级别保护 | 提供 |
| 服务器身份认证 | 不提供 TLS 服务器认证 | 通常通过证书认证 |

### 6.2 TLS 的三个核心安全目标

#### 1. Confidentiality：机密性

防止通信内容被未授权的人读取。

例如：

账号密码在 TLS 保护下不会以原始明文形式暴露给普通网络旁观者。

#### 2. Integrity：完整性

确保传输数据没有被未授权地篡改。

例如：

转账金额在传输过程中不应该被恶意修改。

#### 3. Authentication：身份认证

验证通信对端的身份。

例如：

浏览器确认连接的服务器具有对应域名的有效证书。

注意：HTTPS 不代表网站本身没有漏洞，也不代表网站经营者一定可信。

### 6.3 数字证书（Digital Certificate）

数字证书可以理解为服务器的网络身份证明。

通常包含：

- 域名或主体信息。
- 服务器公钥。
- 证书颁发机构信息。
- 有效期。
- CA 的数字签名。

数字证书不是直接用来加密所有 HTTP 数据的。

它主要用于身份认证，并提供服务器公钥等密码学信息。

### 6.4 CA：证书颁发机构

CA 全称：

Certificate Authority（证书颁发机构）。

负责签发和管理数字证书。

浏览器或操作系统通过受信任的根证书验证证书链，并核对证书有效期及其是否覆盖请求的主机名。

### 6.5 公钥与私钥

非对称密码学使用一对密钥：

- Public Key：公钥。
- Private Key：私钥。

公钥可以公开，私钥必须妥善保管。

两种常见用途：

**公钥加密、私钥解密**

主要用于提供机密性。

**私钥签名、公钥验证**

主要用于验证数据来源和完整性。

特别注意：

数字签名不等于加密。

数字签名的目的不是隐藏内容，而是让接收方验证签名和数据。

在 TLS 1.3 中，服务器证书对应的私钥通常用于握手身份认证中的数字签名，而不是直接解密客户端发送的会话密钥。

### 6.6 TLS 握手（TLS Handshake）

以下以首次连接的常见 TLS 1.3 完整握手为例。应用数据通常在握手完成后传输。

主要目标：

1. 协商安全参数。
2. 验证服务器身份。
3. 建立共享密钥。
4. 派生会话密钥。
5. 开始安全通信。

TLS 1.3 简化流程：

```text
客户端                         服务器

ClientHello ------------------->

       <---------------- ServerHello
       <---------------- 服务器证书等信息
       <---------------- 身份验证信息
       <---------------- Finished

客户端验证证书和握手信息

Finished --------------------->

       双方开始安全通信
```

其中：

- ClientHello：客户端发起握手，提供支持的参数和密钥协商信息。
- ServerHello：服务器选择参数并提供密钥协商信息。
- Certificate：服务器提供数字证书。
- CertificateVerify：服务器使用证书对应的私钥进行签名证明。
- Finished：确认握手过程的完整性。

这是 TLS 1.3 的简化示意，实际报文顺序和加密保护范围以具体握手流程为准。

### 6.7 对称加密与非对称加密

**对称加密（Symmetric Encryption）**

使用同一个密钥加密和解密。

特点：

- 速度快。
- 适合大量数据传输。

**非对称密码学（Asymmetric Cryptography）**

使用公钥和私钥组成的密钥对。

特点：

- 可用于身份认证和数字签名。
- 可用于密钥协商或公钥加密。
- 直接处理大量数据的效率通常不如对称加密。

### 6.8 会话密钥（Session Key）

TLS 通过密钥协商建立共享秘密，再派生出会话密钥。

双方使用会话密钥保护后续通信数据。

常见对称加密算法：

- AES-GCM。
- ChaCha20-Poly1305。

为什么不一直使用公钥和私钥？

因为对称加密处理大量数据的效率更高。

### 6.9 ECDHE

ECDHE 全称：

Elliptic Curve Diffie-Hellman Ephemeral。

中文通常称为临时椭圆曲线 Diffie-Hellman 密钥交换。

它是现代 TLS 中常用的密钥协商机制。

核心作用：

通信双方不直接传输最终共享秘密，而是通过密钥交换计算出相同的共享秘密。

之后再派生会话密钥。

---

## 七、Cookie、Session、Token 与 JWT

本节是第二讲最需要反复复习的部分。

它们解决的问题：

**HTTP 本身无状态，Web 应用如何识别用户并维护登录状态？**

### 7.1 Cookie

Cookie 是浏览器保存和传递的一小段数据。

服务器可以通过 HTTP 响应头 Set-Cookie 要求浏览器保存 Cookie。

例如：

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123
```

浏览器保存后，在符合 Cookie 作用域和属性的后续请求中自动携带：

```http
GET /user/profile HTTP/1.1
Host: example.com
Cookie: session_id=abc123
```

Cookie 的主要作用：

在客户端保存并传递数据。

### 7.2 Cookie 的重要属性

| 属性 | 作用 |
|---|---|
| Expires | 指定过期时间 |
| Max-Age | 指定有效时长 |
| Domain | 限制适用域名 |
| Path | 限制适用路径 |
| Secure | 仅通过 HTTPS 发送 |
| HttpOnly | 禁止普通 JavaScript 通过 document.cookie 读取 |
| SameSite | 限制某些跨站请求携带 Cookie 的行为 |

三个重要安全属性：

**HttpOnly**

降低 Cookie 被恶意 JavaScript 直接读取的风险。

**Secure**

限制 Cookie 只通过 HTTPS 发送。

**SameSite**

帮助降低 CSRF 风险。

CSRF 全称：

Cross-Site Request Forgery（跨站请求伪造）。

它利用浏览器自动携带身份凭据等机制，诱导用户浏览器向目标网站发起非预期请求。

### 7.3 Session

Session 是服务器端维护用户会话状态的一种机制。

例如服务器保存：

```text
Session ID: abc123

username: Tom
role: user
login_status: true
```

浏览器只保存 Session ID：

```text
session_id=abc123
```

后续请求携带 Session ID，服务器就可以找到对应的会话信息。

### 7.4 Cookie 和 Session 的区别

| 对比 | Cookie | Session |
|---|---|---|
| 典型保存位置 | 客户端 | 服务器端 |
| 主要作用 | 保存和传递数据 | 维护用户会话状态 |
| 数据管理 | 浏览器与服务器共同参与 | 主要由服务器管理 |
| 是否可以配合使用 | 可以 | 可以 |

最重要的区别：

Cookie 是客户端存储和传递机制。

Session 是服务器端维护会话状态的机制。

两者经常配合使用，但不是同一个东西。

### 7.5 Token

Token 通常翻译为令牌。

它是一种用于表示身份、授权或其他访问凭据的数据。

例如：

```text
eyJhbGciOiJIUzI1NiJ9...
```

客户端可以在请求头中携带：

```http
GET /api/user/profile HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

Bearer 表示客户端通过携带令牌来证明自己持有相应凭据。

Token 是一种凭证，不是一种固定格式。

### 7.6 Session 和 Token 的区别

| 对比 | Session | Token |
|---|---|---|
| 典型保存方式 | 服务端保存会话状态 | 客户端持有令牌 |
| 请求时 | 携带 Session ID | 携带 Token |
| 服务端处理 | 根据 ID 查找会话 | 验证令牌或查询相关状态 |
| 是否必须查询服务器会话存储 | 通常需要 | 不一定 |

注意：

Token 不一定都是无状态的。

例如：

- JWT 可以设计为自包含令牌。
- 不透明 Token 通常需要服务器查询对应记录。

### 7.7 JWT

JWT 全称：

JSON Web Token。

它是一种常见的结构化 Token 格式。本节以采用 JWS（JSON Web Signature，JSON Web 签名）的紧凑格式为例。

签名形式通常由三个部分组成：

```text
Header.Payload.Signature
```

三个部分使用点号分隔。

#### Header：头部

例如：

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

- alg：签名算法。
- typ：令牌类型。

#### Payload：载荷

例如：

```json
{
  "sub": "1001",
  "username": "Tom",
  "role": "user",
  "exp": 1790000000
}
```

这些字段叫 Claims（声明）。

| 字段 | 含义 |
|---|---|
| sub | 主体标识 |
| username | 用户名 |
| role | 用户角色 |
| exp | 过期时间 |

重要：

签名形式的 Header 和 Payload 使用 Base64URL 编码。持有令牌的人可以解码读取这两段内容。密码等敏感信息应避免放入签名令牌的载荷。

#### Signature：签名

签名用于验证令牌内容是否被篡改，以及签名是否符合约定的算法和密钥。

服务器必须正确验证：

- 签名。
- 允许使用的算法。
- 有效期。
- 必要的签发者和受众等声明。
- 用户访问资源的权限。

签名验证通过不代表用户自动拥有所有权限。

身份认证和访问授权仍然需要分别处理。

### 7.8 ShadowNet L1 复盘：令牌验证与访问控制

提供的历史笔记把该案例归为 JWT 签名验证缺陷（JWT Signature Verification Failure）。它说明服务端把令牌中的身份、角色等声明用于访问判断前，必须验证这些声明的来源和完整性。服务端需要按配置固定允许的签名算法和密钥，校验签名、有效期、签发者与受众，并单独检查访问权限。

| 复习术语 | 含义 |
| --- | --- |
| Authentication Bypass | 身份认证绕过 |
| Broken Authentication | 身份认证机制存在缺陷 |
| CWE-347 | 加密签名验证不当 |

这段复盘来源于提供的学习记录。

### 7.9 四个概念的关系总结

```text
HTTP 无状态
    |
    v
需要额外机制维护用户状态
    |
    +---- Cookie
    |       客户端保存和传递数据
    |
    +---- Session
    |       服务端维护用户会话
    |
    +---- Token
            身份或授权凭证
                |
                v
               JWT
            Token 的一种具体格式
```

注意：

Cookie 和 Token 不是同一层面的概念。

Token 可以放在 Cookie 中，也可以放在 Authorization 请求头中。

---

## 八、API、Endpoint、REST 与 JSON

### 8.1 API 是什么？

API 全称：

Application Programming Interface（应用程序编程接口）。

API 的核心作用：

让不同程序按照约定进行交互。

例如：

某个网站提供用户查询功能。

客户端不需要知道服务器内部的数据库和代码实现，只需要按照 API 规定发送请求。

### 8.2 Web API

Web API 通常通过 HTTP/HTTPS 提供服务。

例如：

```text
https://example.com/api/users
```

客户端发送 HTTP 请求，服务器处理后返回数据。

注意：

API 不等于 URL。

API 是一套程序交互接口，通常包含多个具体入口、请求方法、参数和响应规则。

### 8.3 Endpoint：接口端点

Endpoint 指 API 中一个具体的访问入口。

例如：

```http
GET /api/users/1001
```

这里：

- API：用户管理接口体系。
- Endpoint：具体的接口入口。
- GET：请求方法。
- `/api/users/1001`：请求路径。

简单记忆：

API 是一套接口，Endpoint 是其中一个具体入口。

### 8.4 REST API

REST 全称：

Representational State Transfer（表述性状态转移）。

它是一种软件架构风格。

REST API 通常以资源为中心组织接口，并使用 HTTP 方法表达操作意图。

例如：

| HTTP 方法 | Endpoint | 操作 |
|---|---|---|
| GET | /api/users | 获取用户列表 |
| GET | /api/users/1001 | 获取指定用户 |
| POST | /api/users | 创建用户 |
| PUT | /api/users/1001 | 整体替换用户 |
| PATCH | /api/users/1001 | 修改部分信息 |
| DELETE | /api/users/1001 | 删除用户 |

REST 不是新的网络协议。

### 8.5 JSON 是什么？

JSON 全称：

JavaScript Object Notation（JavaScript 对象表示法）。

是一种轻量级的数据交换格式。

例如：

```json
{
  "username": "Tom",
  "age": 20,
  "role": "user"
}
```

JSON 主要由键值对、对象和数组等结构组成。

#### Object：对象

使用 `{}` 表示。

```json
{
  "username": "Tom",
  "age": 20
}
```

#### Array：数组

使用 `[]` 表示。

```json
{
  "students": [
    "Tom",
    "Jerry",
    "Alice"
  ]
}
```

### 8.6 JSON 与 Python 的关系

| JSON | Python |
|---|---|
| Object `{}` | dict |
| Array `[]` | list |
| String | str |
| Number | int / float |
| Boolean | bool |
| null | None |

例如：

JSON：

```json
{
  "username": "Tom",
  "age": 20,
  "skills": ["Python", "C++"]
}
```

对应 Python：

```python
data = {
    "username": "Tom",
    "age": 20,
    "skills": ["Python", "C++"]
}
```

JSON 的字符串和键名使用双引号，不能使用 Python 风格的单引号，也不能在最后一个元素后添加多余逗号。

### 8.7 为什么 Web API 经常使用 JSON？

主要原因：

- 格式简单。
- 结构清晰。
- 易于阅读。
- 多种编程语言都支持。
- 适合表示嵌套数据。

HTTP 中经常使用：

```http
Content-Type: application/json
```

表示请求体或响应体使用 JSON 格式。

### 8.8 API 与 HTTP、JSON 的关系

```text
API
规定程序之间如何交互
    |
    v
HTTP
负责传递请求与响应
    |
    v
JSON
负责组织和表示数据
```

三者不是同一个东西。

### 8.9 API 与 MCP 的区别

MCP 全称：

Model Context Protocol（模型上下文协议）。

它是一套面向 AI 应用与外部工具、资源等交互的标准协议。

两者的区别：

| 对比 | API | MCP |
|---|---|---|
| 本质 | 程序交互接口 | 面向 AI 应用的交互协议 |
| 主要作用 | 提供程序可调用的能力 | 标准化 AI 与工具、资源等的交互 |
| 适用范围 | 非常广泛 | 主要面向 AI 应用生态 |
| 是否可以配合 | 可以 | 可以 |

例如：

```text
学习笔记助手
    |
    v
MCP Client
    |
    v
MCP Server
    |
    v
资料查询 API
```

MCP Server 可以把底层 API 包装成 AI 更容易发现和调用的工具。

因此：

API 和 MCP 有相似之处，但不是同一种东西，也不是相互替代的关系。

---

## 九、结合烛阴与 ShadowNet 复习

历史实验记录中，烛阴管理平台内的任务，ShadowNet 提供被观察的 Web 应用。阅读 HTTP 记录时，先看记录来自哪一套系统，再理解其中的 API 和 Session。

| 在记录里看到什么 | 如何理解 |
| --- | --- |
| 烛阴的任务管理接口 | 负责平台的任务状态。这类 Session 指一次应用层任务。 |
| ShadowNet 的业务接口 | 负责目标应用的业务数据。浏览器的登录 Session 属于这一侧。 |
| TCP 连接 | 提供传输层通信，可以承载多条 HTTP 请求。 |
| 请求方法和路径 | 一起描述客户端请求哪项资源操作。 |
| Cookie 或 Authorization | 表明客户端携带了何种凭据。服务端需验证凭据和资源权限。 |
| 状态码和 JSON 响应 | 提供应用如何处理该请求的线索。理解结果时要结合 API 定义和服务端日志。 |

例如，教学用接口 `GET /api/profile` 可以返回自己的资料。收到 `401` 时先检查凭据，收到 `403` 则结合权限和服务策略分析。显示任务已创建的响应属于任务管理系统。两个系统都可能用 HTTP 传输 JSON，因此还要结合主机名、请求路径和记录来源来判断。

---

## 十、本讲专业名词速查表

| 名词 | 英文全称 | 中文含义 |
|---|---|---|
| URL | Uniform Resource Locator | 统一资源定位符 |
| DNS | Domain Name System | 域名系统 |
| TTL | Time To Live | 生存时间 |
| TCP | Transmission Control Protocol | 传输控制协议 |
| UDP | User Datagram Protocol | 用户数据报协议 |
| SYN | Synchronize | 同步标志 |
| ACK | Acknowledgment | 确认标志 |
| HTTP | HyperText Transfer Protocol | 超文本传输协议 |
| HTTPS | HyperText Transfer Protocol Secure | 安全超文本传输协议 |
| TLS | Transport Layer Security | 传输层安全协议 |
| DoS | Denial of Service | 拒绝服务攻击 |
| DDoS | Distributed Denial of Service | 分布式拒绝服务攻击 |
| SYN Flood | SYN Flood Attack | SYN 洪泛攻击 |
| Botnet | Bot Network | 僵尸网络 |
| CA | Certificate Authority | 证书颁发机构 |
| SNI | Server Name Indication | 服务器名称指示 |
| ECDHE | Elliptic Curve Diffie-Hellman Ephemeral | 临时椭圆曲线密钥交换 |
| Cookie | Cookie | 客户端数据存储与传递机制 |
| Session | Session | 会话 |
| Token | Token | 令牌 |
| JWT | JSON Web Token | JSON Web 令牌 |
| API | Application Programming Interface | 应用程序编程接口 |
| REST | Representational State Transfer | 表述性状态转移 |
| JSON | JavaScript Object Notation | JavaScript 对象表示法 |
| MCP | Model Context Protocol | 模型上下文协议 |
| Endpoint | Endpoint | 接口端点 |
| CSRF | Cross-Site Request Forgery | 跨站请求伪造 |
| CWE | Common Weakness Enumeration | 通用弱点枚举 |

---

## 十一、本讲最终记忆框架

```text
一、网络通信基础
URL → DNS → IP → TCP

二、Web 通信
HTTP Request → Server → HTTP Response

三、通信安全
HTTPS → TLS → CA → 数字证书 → 密钥协商

四、身份认证
Cookie 可携带会话 ID → 服务端查询 Session
Token 表示凭据 → JWT 是其中一种格式

五、程序交互
API → Endpoint → REST → JSON

六、信息安全
DoS / DDoS
SYN Flood
JWT 签名验证缺陷
API 访问控制
```

---

## 十二、第二讲复习自测

以下题目用于后续复习，不要求一次性全部完成。

### 第一部分：DNS 与 TCP

1. DNS 的作用是什么？为什么不能直接依赖域名进行 IP 网络寻址？
2. 本地 DNS 缓存、hosts 文件、递归 DNS 解析器的缓存有什么区别？
3. 递归查询和迭代查询有什么区别？
4. TCP 为什么需要三次握手？
5. TCP 为什么需要四次挥手？
6. TCP 的半关闭是什么意思？

### 第二部分：HTTP

7. HTTP 和 TCP 分别负责什么？
8. HTTP 无状态是什么意思？
9. HTTP 请求报文由哪四部分组成？
10. GET、POST、PUT、PATCH、DELETE 有什么区别？
11. Safe Method 和 Idempotent 分别是什么意思？
12. 401 和 403 有什么区别？
13. 301、302、304 分别代表什么？
14. 为什么多个网站可以共用一个 IP？

### 第三部分：DoS / DDoS

15. DoS 和 DDoS 的区别是什么？
16. SYN Flood 利用了 TCP 的什么特点？
17. Half-open Connection 是什么？
18. SYN Flood 与 DoS、DDoS 是什么关系？

### 第四部分：HTTPS / TLS

19. HTTPS 和 HTTP 有什么区别？
20. TLS 的三个核心安全目标是什么？
21. 数字证书和 CA 分别是什么？
22. 公钥和私钥有什么作用？
23. 数字签名和加密有什么区别？
24. 为什么 TLS 需要会话密钥？
25. ECDHE 的主要作用是什么？

### 第五部分：身份认证

26. Cookie 和 Session 有什么区别？
27. HTTP 无状态，为什么 Cookie 能帮助网站维持登录状态？
28. Token 是什么？
29. JWT 的三部分分别是什么？
30. 为什么签名形式的 JWT 载荷仍可被读取？
31. 服务端为什么要在使用 JWT 声明之前校验签名？
32. 为什么 JWT 签名验证通过也不意味着用户一定有管理员权限？

### 第六部分：API 与 JSON

33. API 和 HTTP 是什么关系？
34. Endpoint 是什么？
35. REST API 是什么？
36. JSON Object 和 Array 分别对应 Python 的什么数据结构？
37. API 和 MCP 有什么区别？
38. 烛阴任务会话、ShadowNet 用户会话和 TCP 连接分别处于哪一层、维护什么状态？

---

## 十三、学习完成标准

本讲并不要求把所有专业名词背得滚瓜烂熟。

真正的完成标准是：

- 能够解释一次网站访问的基本通信过程。
- 能够读懂常见 HTTP 请求与响应。
- 能够区分 TCP、HTTP、TLS 的职责。
- 能够理解 Cookie、Session、Token、JWT 的关系。
- 能够解释 API、Endpoint、JSON 的作用。
- 能够结合烛阴与 ShadowNet 的记录区分任务会话和 Web 用户会话。
- 能够解释 JWT 签名验证和资源授权分别解决什么问题。

**最终目标：从记忆专业名词，过渡到能够理解真实 Web 通信和安全问题。**

## 参考资料

- DNS 与 TCP。[RFC 1034](https://www.rfc-editor.org/rfc/rfc1034.html) · [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html)
- HTTP 语义、HTTP/1.1 报文与 HTTP/3。[RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) · [RFC 9112](https://www.rfc-editor.org/rfc/rfc9112.html) · [RFC 9114](https://www.rfc-editor.org/rfc/rfc9114.html)
- TLS 1.3 与 JWT 校验。[RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.html) · [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html)
