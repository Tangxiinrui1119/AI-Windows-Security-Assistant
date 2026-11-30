# 第一讲：Docker 与容器网络基础

> [返回影子网络目录](README.md) · 本讲从 Windows 上的容器运行环境讲起，最后用企业影子网络（Enterprise Shadow Network，简称 ShadowNet）的部署记录解释容器通信。

## 一、知识地图

    Docker 与容器网络基础
    ├─ 运行应用
    │  ├─ 镜像（Image）提供应用、运行时与依赖 → 容器（Container）运行程序
    │  ├─ 命令行客户端（Docker CLI）→ 应用程序编程接口（API）→ Docker 引擎（Engine）
    │  └─ 多容器编排（Docker Compose）→ 声明服务、网络、端口与存储
    ├─ Windows 运行环境
    │  ├─ Docker Desktop 桌面应用 → WSL 2 的 Linux 内核（Kernel）
    │  ├─ 健康检查（Health Check）→ 进程运行与服务健康是两个状态
    │  └─ 虚拟硬盘（VHDX）、目录联接（Junction）、代理（Proxy）各管什么
    ├─ 容器通信 ★
    │  ├─ Docker 网络（Docker Network）→ 桥接驱动（Bridge）→ 连通与隔离
    │  ├─ 网络协议地址（IP Address）定位接口，端口（Port）定位服务
    │  ├─ 回环地址（Loopback Address）127.0.0.1 指向当前网络环境
    │  └─ 同网访问靠服务发现（Service Discovery）和容器端口
    │     主机入站看端口映射（Port Mapping），默认桥接出站可用网络地址转换（NAT）
    └─ ShadowNet 部署复盘
       ├─ Windows 浏览器经宿主机（Host）发布的端口访问 Portal
       ├─ 共享网络中的容器可经内部地址和服务端口访问 Portal
       └─ 只读检查：核对网络成员、地址归属、端口发布与容器状态

先问自己三件事：请求从哪里发出，目标服务监听什么地址和端口，中间是否要经过宿主机发布端口。

## 二、Docker 如何运行应用

### 1. 镜像与容器

Docker 是容器化平台（Containerization Platform）。例如，Flask 项目可能需要 Python 3.11、Flask、Requests 和项目代码。镜像把这些文件、应用运行时（Runtime）、依赖、默认启动命令和元数据（Metadata）组织起来。只传 Python 源文件时，接收方得自己配齐环境。使用同一镜像时，兼容的 Docker 环境可以复用这套文件与启动配置。中央处理器架构（CPU Architecture）、内核特性、可用资源和外部服务仍然影响能否运行。

镜像由只读镜像层（Image Layer）组成。例如，底层是基础文件系统，其上依次加入 Python、第三方依赖和业务代码。修改业务代码后，构建时通常可以复用前面未改变的层和构建缓存（Build Cache）。

用镜像创建容器时，Docker 会附加容器的可写层（Writable Layer），并设置启动命令、存储和网络。运行中的容器内有应用进程（Process），停止后的容器仍保有配置和可写层。同一镜像可启动多个容器，各自拥有运行状态和可写层。删除容器会丢弃可写层，其中需要留存的数据可以放到数据卷（Volume）中。

虚拟机（Virtual Machine，VM）通常运行自己的客户机内核（Guest Kernel）。同一个 Linux 容器宿主上的容器通常共享该宿主的 Linux 内核。命名空间（Namespace）提供隔离视图，控制组（Control Groups，cgroups）用于计量和限制资源。本讲先记住共享内核带来的轻量化和兼容性边界。

### 2. Docker Desktop、Engine、CLI 与 Compose

| 组件 | 负责什么 |
| --- | --- |
| Docker Desktop（桌面应用） | 管理桌面环境、设置和图形界面。Windows 可使用 WSL 2 后端。 |
| Docker Engine（Docker 引擎） | 后台的 Docker 守护进程（Docker Daemon）接收 API 请求，管理镜像、容器、网络和数据卷。 |
| Docker CLI（Command Line Interface，命令行客户端） | 读取 `docker ps` 等命令，经 Docker API 向所选引擎发请求，然后显示结果。 |
| Docker Compose（多容器编排工具） | 用 YAML 配置文件描述服务（Service）、镜像、环境变量、数据卷、网络、端口及依赖，由同一项目统一管理。 |

```mermaid
flowchart LR
    CLI["Docker CLI"] -->|"Docker API"| Engine["Docker Engine"]
    YAML["compose.yaml"] --> Compose["Docker Compose"]
    Compose -->|"Docker API"| Engine
    Engine --> Image["镜像"]
    Image --> Container["容器"]
    Engine --> Network["网络与数据卷"]
```

教学示例 `compose.yaml` 使用 Nginx 网页服务和一个闲置的客户端容器。网页端口只向宿主机本机发布。

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
  client:
    image: alpine:3
    command: ["sleep", "3600"]
```

在该示例文件所在目录执行 `docker compose up -d`，Compose 会按需拉取镜像并在后台创建或启动服务。在未指定网络时，Compose 为该项目创建默认网络。`client` 可在这个网络上把服务名 `web` 解析为容器地址，并访问 `web:80`。Compose 定义项目和服务如何组织，网络驱动实现具体的连接和隔离。

### 3. Windows 上的 WSL 2、数据位置和代理

**WSL 2（Windows Subsystem for Linux 2，适用于 Linux 的 Windows 子系统第 2 版）**利用轻量虚拟化提供 Linux 内核。在这套 Windows 开发环境里，Docker Desktop 以 WSL 2 为后端，Linux 容器使用该 Linux 内核。Ubuntu 等原生 Linux 主机可以直接运行 Docker Engine。

**VHDX（Virtual Hard Disk v2，虚拟硬盘文件格式）**可以存放 Docker Desktop 的 Linux 数据。迁移前需要识别 Docker 所用的虚拟磁盘和实际存储位置。**Junction（目录联接）**是 NTFS（New Technology File System，新技术文件系统）的目录重定向机制。例如访问 `C:\DockerData` 时，联接可以把路径重定向到 `D:\DockerData`。文件迁移与建立联接是两步，磁盘上的文件位置取决于数据实际搬到了哪里。

**Proxy（代理）**代客户端转发请求。用户记录中的 Clash Verge 在 Windows 上监听 `127.0.0.1:7897`，同时出现了 Docker Desktop 的内部代理中继地址 `http.docker.internal:3128`。后者是当时环境中的记录值。Windows 浏览器可以使用 Windows 的代理配置，Docker Desktop 有自己的代理设置，容器里的应用也可以使用自己的代理环境变量。每一层的 `127.0.0.1` 要按发起请求的进程所在网络来解释。

遇到代理问题时，先区分是 Docker 拉取镜像失败、构建步骤联网失败，还是容器内应用运行时访问失败。三个阶段的请求发起者可能不同，设置的生效范围也不同。

### 4. 容器状态与健康检查

健康检查按间隔执行容器内的检查命令，以退出状态（Exit Status）判断探测是否成功。比如 Flask 进程可能一直在运行，但数据库连接已经断开。如果健康检查只验证进程或 HTTP 地址是否响应，仍需看探测项是否覆盖数据库连接。

| 状态 | 在 `docker ps` 中怎样理解 |
| --- | --- |
| `Up` | 容器主进程正在运行。健康状态需要另看。 |
| `starting` | 已配置健康检查，正在等待初始结果。 |
| `healthy` | 最近的检查通过了已配置的条件。 |
| `unhealthy` | 健康检查已连续失败并达到所设的重试阈值。 |

参考 [Docker 概览](https://docs.docker.com/get-started/docker-overview/)、[WSL 2 后端](https://docs.docker.com/desktop/features/wsl/)、[Docker Desktop 设置](https://docs.docker.com/desktop/settings-and-maintenance/settings/)、[代理配置](https://docs.docker.com/engine/cli/proxy/)、[健康检查](https://docs.docker.com/reference/dockerfile/#healthcheck)和 [Microsoft 目录联接说明](https://learn.microsoft.com/en-us/windows/win32/fileio/hard-links-and-junctions)。

## 三、Docker 网络

### 1. 网络对象、网络驱动和 VLAN

Docker 网络对象管理容器接入哪一个逻辑网络、取得什么地址、能与谁通信。网络驱动（Network Driver）定义这个网络以什么方式实现。例如 `bridge` 是驱动名，一个使用该驱动的网络可以叫 `my-network`。

| 网络驱动 | 典型用途 |
| --- | --- |
| `bridge`（桥接） | 在同一个 Docker 主机上给容器提供虚拟桥接网络。本讲重点。 |
| `host`（宿主网络） | 使用宿主的网络环境，具体支持受平台与配置影响。 |
| `none`（无网络） | 仅保留回环接口，不接入常规网络。 |
| `overlay`（覆盖网络） | 为不同 Docker 主机上的容器提供跨主机网络。 |

容器加入用户自定义桥接网络（User-defined Bridge Network）时，会在该网络上获得接口和地址。同网容器一般可直接通信。独立的用户自定义桥接网络默认隔离。一个容器还可以同时拥有多个网络连接，其各个地址归属于对应的网络。

虚拟局域网（Virtual Local Area Network，VLAN）通过以太网（Ethernet）二层划分广播域。Docker Bridge 使用虚拟桥接组织同一主机上的容器网络。两种机制都可以形成逻辑分组。理解相似之处时，要先确认分组和隔离发生在哪一层、哪些设备或容器属于这个分组。

### 2. IP、端口及 `127.0.0.1`

IP 地址标识网络接口，传输层（Transport Layer）端口用于把数据交给相应服务。以 `192.168.1.10:8000` 为例，前半段是目标 IP 地址，`8000` 是目标端口。容器重建后可能拿到不同地址，所以同一 Compose 项目内通常优先用服务名。

`127.0.0.1` 是互联网协议第 4 版（Internet Protocol version 4，IPv4）的回环地址。同一个数字从 Windows、Portal 容器和其他具有独立网络命名空间（Network Namespace）的容器里访问时，各自回到调用方所在的网络环境。服务如果只监听容器内的 `127.0.0.1`，同网的其他容器通过它的网络接口地址一般也连不上。排查时同时看目标地址和服务监听绑定（Listen Binding）。

### 3. 服务发现、端口映射与 NAT

| 机制 | 解决的问题 |
| --- | --- |
| 服务发现（Service Discovery） | 在共享的用户自定义网络中，Docker 内置域名系统（Domain Name System，DNS）把服务名或网络别名（Network Alias）解析成地址。Compose 例子中的 `web:80` 使用容器端口。 |
| 端口发布（Port Publishing，也称 Port Mapping） | `ports` 中的 `8080:80` 把宿主机的 `8080` 发布到容器的 `80`。示例添加 `127.0.0.1:` 后，将发布地址限定为宿主机回环接口。 |
| 端口声明（`expose`） | 声明容器使用的内部端口，宿主机不会因此得到已发布端口。同网容器只要能到达目标接口，且目标服务在相应端口监听，通常就能直接访问。 |
| 网络地址转换（Network Address Translation，NAT） | 默认配置的 Docker Bridge 可利用地址伪装（Masquerading）进行出站转换，让容器私有源地址经宿主机出口访问外部网络，原理类似家庭路由器的出站 NAT。 |

从请求方向来区分这几个概念。对于同网访问，先看服务名或内部地址及监听端口。对于宿主机浏览器访问，先看发布地址和宿主机端口。对于容器出站，先看网关（Gateway）、出站转换和应用代理。

参考 [Docker Bridge 驱动](https://docs.docker.com/engine/network/drivers/bridge/)、[Compose 网络](https://docs.docker.com/compose/how-tos/networking/)和 [Docker 端口发布](https://docs.docker.com/engine/network/port-publishing/)。

## 四、ShadowNet 与烛阴部署复盘

ShadowNet 是模拟企业网络的实验环境，记录中有 Portal、Jump、SSO（Single Sign-On，单点登录）、Docs 和 Telnet（远程终端协议）等服务。烛阴的执行沙箱（Sandbox）和 ShadowNet 起初位于各自的网络环境，服务名解析和直接通信受网络成员关系约束。

用户提供的部署记录把 `zhuyin-range` 记为共享网络。Portal 保留 ShadowNet 原有的 Compose 网络连接，同时出现在共享网络上，说明同一容器可以属于多个网络。共享网络的成员是按容器记录的，不能从 Portal 的连接推断其他服务一并接入。该记录中 `172.18.0.2` 对应 **ShadowNet Portal**，沙箱自身地址未记录。这个地址只适用于当时的网络状态。

```mermaid
flowchart TD
    Browser["Windows 浏览器"] -->|"宿主机发布端口"| Publish["Docker 端口映射"]
    Publish -->|"容器监听端口"| Portal["ShadowNet Portal"]
    Client["同网客户端容器"] -->|"容器地址和监听端口"| Shared["共享 Docker 网络"]
    Shared --> Portal
    Portal --- Original["ShadowNet 原有 Compose 网络"]
```

图中上方从 Windows 发出请求，入口是宿主机发布的端口。下方展示一个已在共享网络中的客户端如何理解地址归属，入口是 Portal 的内部地址与监听端口。图依据提供的部署记录整理，未对当前实例重新测量可达性、端口或应用健康状态。

## 五、只读检查命令

以下命令读取 Docker 当前配置。示例中的 `my-network`、`my-container` 请换成自己要核对的对象名称。

| 命令 | 查看什么 |
| --- | --- |
| `docker ps` | 查看运行中的容器、`STATUS` 及 `PORTS`。要包含停止的容器可用 `docker ps -a`。 |
| `docker images` | 查看本地镜像名称、标签和镜像 ID。 |
| `docker network ls` | 查看已有网络及相应的驱动。 |
| `docker network inspect my-network` | 查看地址管理（IP Address Management，IPAM）中的 `Subnet`（子网）和 `Gateway`（网关），再看 `Containers` 成员及其 `IPv4Address`。 |
| `docker port my-container` | 查看对宿主机发布的端口和绑定地址。 |
| `docker inspect my-container` | 查看 `NetworkSettings.Networks` 下各网络自己的地址、`NetworkSettings.Ports` 下的端口记录，以及已配置健康检查时的 `State.Health`。 |

确认地址归属时可以从两个方向交叉检查。先从网络对象查成员和地址，再从容器对象查它加入的网络。看到端口发布后，还要核对服务实际监听的端口和地址。

## 六、术语速查

| 英文 | 中文 | 快速记忆 |
| --- | --- | --- |
| Docker Desktop / Engine / CLI | 桌面应用 / Docker 引擎 / 命令行客户端 | 桌面环境、管理操作、发请求。 |
| Image / Container | 镜像 / 容器 | 只读模板与实例。 |
| Docker Compose | 多容器编排工具 | 用配置文件组织一组服务。 |
| WSL 2 | 适用于 Linux 的 Windows 子系统第 2 版 | 这里提供 Linux 内核。 |
| Health Check | 健康检查 | 检查已定义的服务条件。 |
| VHDX / Junction | 虚拟硬盘文件格式 / 目录联接 | 存储数据与路径重定向。 |
| Proxy | 代理 | 代客户端请求。 |
| Network / Network Driver | 网络 / 网络驱动 | 网络对象与连接实现。 |
| Bridge / VLAN | 桥接 / 虚拟局域网 | 容器虚拟网络与以太网逻辑分组。 |
| IP Address / Port | IP 地址 / 端口 | 找接口，再找服务。 |
| Loopback | 回环 | 当前网络环境里的本机通信。 |
| DNS / Service Discovery | 域名系统 / 服务发现 | 在可用范围内把名称解析为地址。 |
| Port Mapping / NAT | 端口映射 / 网络地址转换 | 发布服务入口与转换地址。 |

## 七、复习与后续

1. 为什么同一个镜像能运行多个容器？文件写入后，变化保存在哪一层？
2. 分别从 Windows 浏览器和同网客户端访问同一服务时，应填写哪一侧的地址和端口？
3. 为什么来自不同容器的 `127.0.0.1` 指向不同的地方？如果服务只监听回环地址，会怎样影响同网访问？
4. 如何用 `docker network inspect` 和 `docker inspect` 核对一个 IP 属于哪个容器？为什么不能把 `Up` 或一个历史地址当作当前健康状态的证据？

本讲应掌握镜像和容器的关系，理解 Engine、CLI 与 Compose 的分工，并能够说明桥接网络内外的两条访问路径。网络命名空间、控制组、虚拟以太网接口对（Virtual Ethernet Pair，veth Pair）、Linux 网桥（Linux Bridge）和高级覆盖网络配置留到后续。烛阴的沙箱、冒烟测试（Smoke Test）与智能体（Agent）执行环境属于后续架构专题。
