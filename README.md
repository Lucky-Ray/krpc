# KRPC —— 基于 Netty + ZooKeeper 的轻量级 RPC 框架

## 项目简介

KRPC 是一个从零手写的轻量级 Java RPC 框架，基于 **Netty** 实现高性能网络通信，以 **ZooKeeper** 作为注册中心，支持多种序列化协议、负载均衡策略、容错机制和分布式链路追踪。

---

## 模块结构

```
krpc
├── krpc-api          # 接口定义层：服务接口、注解、公共 POJO
├── krpc-common       # 公共工具层：消息协议、编解码器、序列化实现、SPI 加载
├── krpc-core         # 框架核心：Netty 通信、服务注册/发现、负载均衡、容错、链路追踪
├── krpc-provider     # 服务提供方示例：实现 UserService 并启动 RPC Server
└── krpc-consumer     # 服务消费方示例：通过动态代理调用远程服务
```

依赖关系：`krpc-api` ← `krpc-common` ← `krpc-core` ← `krpc-provider / krpc-consumer`

---

## 核心特性

| 特性 | 实现方式 |
|------|---------|
| 网络通信 | Netty 4（NIO，长连接复用） |
| 服务注册/发现 | ZooKeeper + Apache Curator |
| 序列化 | JSON / Kryo / Hessian / Protostuff（通过 SPI 扩展） |
| 负载均衡 | 轮询 / 随机 / 一致性哈希 |
| 容错机制 | 熔断器（Circuit Breaker）+ Guava Retrying 重试 + 令牌桶限流 |
| 心跳保活 | Netty IdleStateHandler，定时检测连接存活 |
| 服务缓存 | 本地缓存 + ZooKeeper Watcher 动态感知节点变更 |
| 链路追踪 | Zipkin（通过 OkHttp3 Sender 上报） |
| 动态代理 | JDK Proxy，对调用方透明 |

---

## 快速启动

### 前置条件

- JDK 17+
- Maven 3.6+
- ZooKeeper（本地启动，默认端口 2181）
- Zipkin（用于链路追踪，默认端口 9411）

### 启动步骤

```bash
# 1. 根目录安装依赖
mvn clean install -DskipTests

# 2. 启动服务提供方
cd krpc-provider
mvn spring-boot:run

# 3. 启动服务消费方
cd krpc-consumer
mvn spring-boot:run
```

---

## 架构说明

```
Consumer                                    Provider
   │                                           │
ClientProxy (JDK动态代理)                ServiceProvider
   │                                           │
NettyRpcClient ──── ZooKeeper ──── ZKServiceRegister
   │            (服务发现/缓存)      (服务注册)    │
   │                                           │
   └────────── Netty Channel ─────────────────┘
               (自定义编解码 + 心跳)
```

1. **Provider 启动**：将服务地址注册至 ZooKeeper，启动 Netty Server 监听请求。
2. **Consumer 调用**：通过 `ClientProxy` 生成代理对象，调用时自动：从 ZK 获取服务地址列表 → 负载均衡选取节点 → 走断路器/限流检查 → 通过 Netty 发送序列化后的 `RpcRequest` → 等待 `RpcResponse` 返回。
3. **容错**：失败时由 `GuavaRetry` 按 `@Retryable` 注解配置自动重试，断路器在错误率过高时熔断保护。
4. **链路追踪**：每次调用生成 TraceId，通过 `ClientTraceInterceptor` / `ServerTraceInterceptor` 传递，异步上报至 Zipkin。

---

## 技术栈

- **Java 17** / **Spring Boot 3.3.5**
- **Netty 4.1.51**
- **ZooKeeper** (Curator 5.1.0)
- **Zipkin 3.4.0**
- **Kryo 4.0.2** / **Hessian 4.0.66** / **Protostuff 1.7.4** / **FastJSON 1.2.83**
- **Guava Retrying 2.0.0**
- **Hutool 5.8.10** / **Lombok 1.18.30**
