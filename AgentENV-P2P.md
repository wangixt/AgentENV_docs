# AgentENV P2P 产物分发

> **在 Typora 中查看图表。** 直接打开这份 `README.md`，或复制 Markdown 源码后用 `Ctrl+Shift+V` 粘贴。在「偏好设置 → Markdown → 语法支持」中启用「图表（Diagrams）」。如果正在看源码，用 `Ctrl+/` 切回预览。 [Typora 图表说明](https://support.typora.io/Draw-Diagrams-With-Markdown/) · [粘贴说明](https://support.typora.io/Copy-and-Paste/)

## P2P 的作用

AgentENV P2P 让 runtime 节点复用其他节点已有的文件，包括 Firecracker 快照文件、OverlayBD 层和标准 OCI 镜像的转换结果。快照仓库负责持久化快照，Registry 提供源镜像。P2P 在节点之间分发已有产物，可以减少重复回源和镜像转换。 [P2P 设计文档](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/docs/src/internals/p2p-design.md)

业务模块通过 `P2pTransport` 发布、查找和拉取文件。业务 `key` 标识要找的产物。节点的产物目录（catalog）保存描述符，其中包括提供者、`blob hash` 和业务元数据。`iroh-blobs` 用这个哈希定位 blob 并校验传输内容。Scheduler 保存 `key → 候选节点` 的内存索引，目录查询和文件传输都由 runtime 节点之间的 Iroh 连接完成。 [传输接口](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/transport.rs) · [Iroh 后端](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/docs/src/internals/p2p-design.md#L77-L98)

在 `v0.2.6` 中，P2P 仍是实验性功能。`[p2p].enabled` 默认是 `false`。快照子开关 `[snapshot].p2p_enabled` 默认是 `true`，在 P2P 总开关打开后生效。跨节点自动发现使用 `[cluster].scheduler_endpoint` 指定的 Scheduler。 [默认配置](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/config/default.toml#L123-L150) · [快照开关](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/config/default.toml#L239-L242)

## Iroh 与 iroh-blobs

**Iroh 是开源的 Rust 点对点网络库，crate 名为 `iroh`。** 它提供 `Endpoint`、对端身份验证和加密的 QUIC 连接。AgentENV 用它让运行在 A、B 节点上的 P2P 后端建立连接。 [Iroh 文档](https://docs.rs/iroh/1.0.3/iroh/)

**`iroh-blobs` 是 Iroh 生态中单独发布的文件传输 crate，依赖 `iroh`。** 接入它之后，节点可以在 Iroh 连接上按 `blob hash` 拉取完整文件或指定区间，并校验收到的内容。时序图里的 `FsStore` 也由这个 crate 提供，负责导入和保存本机的 blob。AgentENV `v0.2.6` 在 `Cargo.toml` 中分别声明了 `iroh = "1.0.3"` 和 `iroh-blobs = "0.103.0"`。 [Iroh 协议生态](https://www.iroh.computer/proto) · [文件传输协议](https://docs.rs/iroh-blobs/0.103.0/iroh_blobs/protocol/index.html) · [FsStore 文档](https://docs.rs/iroh-blobs/0.103.0/iroh_blobs/store/fs/struct.FsStore.html) · [AgentENV 依赖声明](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/Cargo.toml#L117-L118)

时序图里的 **Iroh 后端**指 AgentENV 进程内的 `IrohBlobsP2pTransport`。这个实现用 `iroh` 创建一个 Endpoint，再在上面注册两种上层协议。 [后端注册实现](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L115-L149)

- **查目录**走 AgentENV 的 `/agentenv/artifact-catalog/v1`。B 发 JSON 请求查询业务 `key`，A 返回包含 `blob hash` 的描述符。
- **拉文件**走 `iroh-blobs` 的 `/iroh-bytes/4`。B 用查到的 `blob hash` 从 A 取文件内容，收到的数据写入 B 的 `FsStore`。

## 发布流程

```mermaid
flowchart TD
    request(["业务模块提交发布请求"])
    store["导入本地 FsStore<br/>按 key 添加保留标签"]
    catalog["写入本地 RocksDB 目录"]
    index["向 Scheduler 登记 key 和节点"]
    warn["记录 Scheduler 登记失败的告警"]
    published(["发布成功，本机可提供产物"])
    failed(["向业务模块返回 P2P 发布错误"])

    request --> store
    store -->|成功| catalog
    store -->|失败| failed
    catalog -->|成功| index
    catalog -->|失败| failed
    index -->|成功| published
    index -->|失败| warn
    warn --> published
```

1. **业务模块准备产物。** 发布请求包含业务 `key`、本地文件或内存中的字节，以及业务元数据。以快照为例，`SnapshotManager` 先提交快照仓库，再发布 `vm_state.bin`、`firecracker-manifest.json` 和符合条件的 OverlayBD 层。发布失败时记录告警，API 仍返回已提交的快照记录。 [快照提交与发布](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/snapshot/manager.rs#L119-L182) · [发布失败处理](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/snapshot/manager.rs#L219-L235)
2. **发布节点导入文件并登记本地目录。** Iroh 将产物导入本地 `FsStore`，用基于业务 `key` 的保留标签保护 blob，再把 `key`、`blob hash` 和业务元数据写入 RocksDB 目录。文件可以按 `Copy` 模式导入，也可以按 `Reference` 模式尝试引用已有文件。 [导入实现](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L636-L670) · [本地登记](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L362-L382)
3. **发布节点通知 Scheduler。** 节点通过心跳上报自己的 P2P Endpoint，通过 `RecordP2pArtifact` 登记可提供的 `key`。这条登记失败时，本地目录仍可响应其他节点的查询。 [节点发现与索引](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/docs/src/internals/p2p-design.md#L111-L128)

### 发布端交互时序

```mermaid
sequenceDiagram
    participant Biz as 业务模块
    participant P2P as P2pTransport（Iroh）
    participant FS as 本地 FsStore
    participant DB as 本地 RocksDB
    participant S as Scheduler

    Note over Biz,DB: 发布节点 A
    Biz->>P2P: publish(P2pPublishRequest)<br/>key、source、metadata、publish_mode
    P2P->>FS: 导入文件或字节
    FS-->>P2P: 返回临时标签（含 blob hash）
    P2P->>FS: 按 key 为 blob 设置保留标签
    FS-->>P2P: 保留标签写入成功
    P2P->>DB: 写入 key 对应的描述符<br/>blob hash、元数据、提供者
    DB-->>P2P: 描述符写入成功
    P2P->>P2P: 更新内存中的产物目录

    Note over P2P,S: A 的 P2P Endpoint 通过独立的心跳上报
    P2P->>S: RecordP2pArtifact(cluster_id, backend, key, node_id)
    alt Scheduler 登记成功
        S->>S: 将 A 加入该 key 的候选节点集合
        S-->>P2P: 返回登记成功
    else 登记报错或超时
        P2P->>P2P: 记录告警
    end
    P2P-->>Biz: 返回发布成功
```

本地文件导入、保留标签写入或目录登记失败时，`publish` 向业务模块返回错误。 [发布顺序](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L636-L670) · [目录持久化](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/catalog.rs#L88-L96) · [Scheduler 登记](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/services/scheduler/internal/service.go#L380-L396)

## 读取流程

```mermaid
flowchart TD
    request(["业务模块按 key 发起查找"])
    local_hit{"本机产物目录命中？"}
    local_read["从本机 FsStore 读取"]
    indexed_peers["向 Scheduler 查询候选节点<br/>再向候选节点查目录"]
    indexed_hit{"找到描述符？"}
    known_peers["用调用方线索和缓存的节点列表<br/>查询远端目录"]
    known_hit{"找到描述符？"}
    remote_read["按 blob hash 向提供节点拉取"]
    read_ok{"取得可用结果？"}
    result(["返回文件、完整字节或 Range 流"])
    fallback(["调用方按场景回源或返回错误"])
    advertise["远端完整下载后<br/>默认尝试登记本地副本"]

    request --> local_hit
    local_hit -->|是| local_read
    local_hit -->|否| indexed_peers
    indexed_peers --> indexed_hit
    indexed_hit -->|是| remote_read
    indexed_hit -->|否| known_peers
    known_peers --> known_hit
    known_hit -->|是| remote_read
    known_hit -->|否| fallback
    local_read --> read_ok
    remote_read --> read_ok
    remote_read -.-> advertise
    read_ok -->|是| result
    read_ok -->|否| fallback
```

1. **按业务 `key` 找提供者。** 读取节点先查本机目录。未命中时，先按 `key` 向 Scheduler 查询候选节点，再向这些节点查目录。如果这一步未找到描述符，就用调用方提供的节点线索和本机缓存的节点列表继续查询。查询时最多同时访问 4 个候选节点，按候选顺序取第一个命中。 [查找顺序](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L463-L498) · [并发目录查询](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L221-L250)
2. **按 `blob hash` 取数据。** 本机命中时直接从 `FsStore` 读取。远端命中时向提供节点下载。`fetch` 把完整文件导出到指定路径，`fetch_bytes` 返回完整字节，`fetch_byte_range` 按所需区间取数据并返回流。 [整文件拉取](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L500-L583) · [Range 拉取](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L585-L630)
3. **复用已下载数据。** 节点默认在完整下载后尝试登记本地副本，供其他节点读取。标准 OCI 转换层先校验摘要、大小和 UUID，再登记副本。Range 读取用临时标签保护读到的数据，完整层的发布由业务模块发起。 [全量下载登记](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L385-L403) · [OCI 转换层校验](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/image/cache/service.rs#L1304-L1358)

### 读取端交互时序

```mermaid
sequenceDiagram
    box transparent 读取节点 B
        participant B as B 业务模块
        participant BP as B Iroh 后端
        participant BF as B FsStore
    end
    participant S as Scheduler
    box transparent 提供节点 A
        participant AP as A Iroh 后端
        participant AF as A FsStore
    end
    participant O as OSS 或 Registry

    B->>BP: lookup(key)
    BP->>BP: 查本机内存产物目录
    alt 本机目录命中
        BP-->>B: 返回本机描述符
    else 本机目录未命中
        BP->>S: gRPC · LookupP2pArtifact(key)
        S-->>BP: 候选节点和 Endpoint，或空结果／错误
        opt 索引返回候选节点，以 A 为例
            BP->>AP: Iroh QUIC · /agentenv/artifact-catalog/v1<br/>JSON 请求 CatalogRequest(key)
            AP->>AP: 查本机内存产物目录
            AP-->>BP: JSON 响应描述符或 null
        end
        opt 索引查询失败、无候选或候选目录均未命中
            BP->>BP: 合并调用方线索和本机缓存的节点列表
            BP->>AP: 用同一 Iroh QUIC 目录协议查询候选节点，以 A 为例
            AP-->>BP: JSON 响应描述符或 null
        end
        BP-->>B: 返回首个命中的描述符，或查找未命中
    end

    opt B 拿到可用描述符
        B->>BP: fetch、fetch_bytes 或 fetch_byte_range
        BP->>BF: 创建临时标签保护 blob
        opt B 需要向 A 拉取数据
            BP->>AP: Iroh QUIC · /iroh-bytes/4<br/>Get(blob hash, chunk ranges)
            AP->>AF: 读取所需数据块和校验信息
            AF-->>AP: 返回所需数据
            AP-->>BP: 发送 Bao 编码的数据
            BP->>BF: 校验并写入收到的数据
            opt 完整下载成功且允许自动再发布
                BP->>BP: 按发布流程登记 B 的副本
            end
        end
        alt 所需数据可读
            BP->>BF: 导出文件、读取字节或打开 Range 流
            BP-->>B: 返回读取结果
        else 拉取或导出失败
            BP-->>B: 返回读取错误
        end
    end
    opt 查找、读取或校验失败，且业务有回源路径
        B->>O: HTTP(S) · 请求原始文件或镜像层
        O-->>B: 返回源数据或错误
    end
```


## A 与 B 的端到端交互

以 `v0.2.6` 为准。A、B 已启用 Iroh 后端并使用同一个 Scheduler。Runtime 泳道包含业务模块和心跳上报器，`Heartbeat` 由心跳上报器发送。A 发起 `publish` 时，业务产物已就绪，例如快照仓库已提交，或 OCI 转换层已写入本地缓存。 [服务接线](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/bin/server.rs#L88-L111) · [快照发布](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/snapshot/manager.rs#L119-L140)

```mermaid
sequenceDiagram
    box transparent 节点 A
        participant A as A Runtime
        participant AF as A FsStore
        participant AD as A RocksDB
        participant AP as A Iroh 后端
    end
    participant S as Scheduler
    box transparent 节点 B
        participant BP as B Iroh 后端
        participant BF as B FsStore
        participant BD as B RocksDB
        participant B as B Runtime
    end
    participant O as OSS 或 Registry

    Note over A,B: 节点初始化与后台发现
    AP->>AF: 打开本地 blob store
    AP->>AD: 启动时加载产物目录到内存
    BP->>BF: 打开本地 blob store
    BP->>BD: 启动时加载产物目录到内存
    par A 和 B 定期上报
        A->>S: gRPC · Heartbeat(A, Endpoint A)
        S-->>A: 心跳响应
        B->>S: gRPC · Heartbeat(B, Endpoint B)
        S-->>B: 心跳响应
    and B 后台刷新候选节点
        BP->>S: gRPC · ListP2pPeers(cluster, backend, exclude=B)
        S-->>BP: 同集群、同后端的 READY 节点及 Endpoint
        BP->>BP: 更新本机节点列表，默认刷新间隔 5 秒
    end

    Note over A,B: A 发布已就绪的产物
    A->>AP: publish(key、文件或字节、元数据)
    alt A 本地导入和登记成功
        AP->>AF: 导入产物
        AF-->>AP: 临时标签，含 blob hash
        AP->>AF: 按 key 为该 blob 写保留标签
        AP->>AD: 写入 key 对应的描述符<br/>blob hash、元数据、提供者标记
        AD-->>AP: 写入成功
        AP->>AP: 更新内存目录
        AP->>S: gRPC · RecordP2pArtifact(cluster, backend, key, A)
        alt Scheduler 登记成功
            S->>S: 将 A 加入该 key 的提供节点集合
            S-->>AP: 登记成功
        else RPC 报错或超时
            AP->>AP: 记录告警
        end
        AP-->>A: 发布成功
    else 本地导入、标签或目录写入失败
        AP-->>A: 发布错误
    end

    Note over A,B: B 需要产物时主动查找
    B->>BP: lookup(key)
    BP->>BP: 查 B 的内存目录
    alt 命中本机目录
        BP-->>B: 返回本机描述符
    else 本机未命中
        BP->>S: gRPC · LookupP2pArtifact(cluster, backend, key, exclude=B)
        S-->>BP: 候选节点及 Endpoint，或空结果／错误
        opt Scheduler 索引给出候选节点，以 A 为例
            BP->>AP: QUIC · /agentenv/artifact-catalog/v1<br/>JSON 请求 CatalogRequest(key)
            AP->>AP: 查 A 的内存目录，命中时填入 A 的 Endpoint
            AP-->>BP: JSON 响应 CatalogResponse(descriptor 或 null)
        end
        opt 索引查询失败或候选目录均未命中
            BP->>BP: 合并调用方线索与本地缓存的节点列表
            BP->>AP: 按相同 QUIC 目录协议查询候选节点，以 A 为例
            AP-->>BP: JSON 描述符或 null
        end
        BP-->>B: 返回首个命中的描述符，或查找未命中
    end

    Note over A,B: B 取数及再发布
    alt B 有可用的描述符
        B->>BP: fetch、fetch_bytes 或 fetch_byte_range
        BP->>BF: 创建临时标签保护 blob
        opt B 需要从远端提供者 A 取数
            BP->>AP: QUIC · /iroh-bytes/4<br/>Get(blob hash, chunk ranges)
            AP->>AF: 读取请求的 blob 区间和校验数据
            AF-->>AP: 返回所需数据
            AP-->>BP: 返回 Bao 编码的数据
            BP->>BF: 依据 blob hash 验证并写入收到的数据
            opt 完整下载成功且允许自动再发布
                BP->>BF: 为完整 blob 写保留标签
                BP->>BD: 写入以 B 为提供者的描述符
                BP->>BP: 更新内存目录
                BP->>S: gRPC · RecordP2pArtifact(cluster, backend, key, B)
                S-->>BP: 登记结果
            end
        end
        alt B 本地可读取所需数据
            BP->>BF: 导出文件、读取完整字节或打开 Range 流
            BP-->>B: 返回结果或流
            opt 由业务校验后发布，例如标准 OCI 转换层
                B->>B: 校验摘要、大小和 UUID，持久化文件
                B->>BP: 按同一 publish 流程登记 B 的副本
            end
        else 拉取或读取失败
            BP-->>B: 读取错误
        end
    end
    opt 未命中、读取或业务校验失败，且业务有回源路径
        B->>O: HTTP(S) · 读 OSS 对象或 Registry 镜像层
        O-->>B: 返回源数据或错误
    end
```

目录查询对每组候选节点最多并行发起 4 个请求，按候选顺序取第一个命中的描述符。图中以向 A 查询为例。Scheduler 登记失败时，B 可通过已缓存的候选节点地址查 A 的目录。B 自动登记完整副本同样是尽力执行。 [查找顺序](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L463-L498) · [并发目录查询](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L221-L250) · [副本登记](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L385-L403)

Range 请求将所需字节区间映射成 blob 的块范围。B 返回的 Range 流持有临时标签，流结束或释放时解除保护。标准 OCI 转换层用 `advertise=false` 拉取，验证并持久化后再发布。OverlayBD 的 HTTP 回源发生在响应头发出前，响应流中途失败时由 HTTP 流传递错误。 [Range 实现](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L585-L630) · [OCI 校验后发布](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/image/cache/service.rs#L1304-L1358) · [HTTP 回源边界](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/overlaybd/p2p/facade.rs#L385-L419)

### 协议对照

| 链路 | 协议 | 消息与数据 |
| --- | --- | --- |
| A 或 B ↔ Scheduler | **gRPC over HTTP/2 + Protobuf** | 心跳上报 Endpoint，`ListP2pPeers` 刷新节点地址，`RecordP2pArtifact` 登记提供者，`LookupP2pArtifact` 按 key 返回候选节点。 [Scheduler Proto](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/services/api/proto/scheduler.proto#L1-L19) · [gRPC 协议](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md) |
| B ↔ A 产物目录 | **Iroh QUIC + TLS**，ALPN `/agentenv/artifact-catalog/v1` | 自定义 JSON 请求和响应通过 QUIC 双向流传输。B 发业务 key，A 返回描述符或空结果。 [目录协议](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/catalog.rs#L15-L34) · [远端查询](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L173-L207) |
| B ↔ A 文件字节 | **Iroh QUIC + TLS**，ALPN `/iroh-bytes/4` | `iroh-blobs` 按 BLAKE3 blob hash 请求整块内容或指定块范围，用 Bao 编码返回数据和校验信息。 [iroh-blobs ALPN](https://docs.rs/iroh-blobs/0.103.0/iroh_blobs/protocol/constant.ALPN.html) · [iroh-blobs 协议](https://docs.rs/iroh-blobs/0.103.0/iroh_blobs/protocol/index.html) |
| B 的 OverlayBD 读取方 ↔ B 本机 facade | **本机 HTTP Range** | `/p2p-http/{origin}` 和 `/p2p-uuid/{uuid}` 接收本机 Range 请求，facade 通过 P2P 接口把请求转成上述目录查询和取数。 [Facade 路由](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/overlaybd/p2p/facade.rs#L142-L179) |
| B ↔ 原始仓库 | **HTTP(S)** | OSS 快照产物可走 S3 兼容接口，Registry 镜像层走 Registry HTTP API。各业务决定回源路径。 [OSS 后端](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/repository/backends/oss/client.rs) · [Registry 读取](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/storage/overlaybd/src/backend/registryfs_v2.rs) |

节点直连时，QUIC 承载于 UDP。Iroh 在 TLS 握手中验证对端的 EndpointId，并通过 ALPN 选择要运行的上层协议。AgentENV 在同一个 Iroh Endpoint 上注册目录查询和文件传输这两个协议。FsStore 与 RocksDB 的读写是所在节点内的调用。 [Endpoint 注册](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/iroh/transport.rs#L130-L149) · [Iroh 连接与身份验证](https://docs.rs/iroh/1.0.3/iroh/#connection-establishment)

## 各场景如何回源

| 场景 | 读取和回源 |
| --- | --- |
| Firecracker 快照文件 | OSS 后端的 `vm_state.bin` 和 `firecracker-manifest.json` 使用 `snapshot/v1/artifacts/{snapshot_id}/{文件名}`。P2P 未命中或拉取失败时回 OSS，manifest 解析失败也回 OSS。POSIX 后端直接从仓库路径读取这两个文件。 [快照解析](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/snapshot/resolver.rs#L162-L242) |
| OverlayBD 层 | `/p2p-http/{origin}` 在本机接收 HTTP Range 请求，通过层 digest 等信息构造 `key`。默认给目录查找 300 ms，给 P2P Range 获取 2 秒。查不到或在返回响应前取数失败时，facade 向原始地址请求同一区间。按 UUID 读取走 `/p2p-uuid/{uuid}`，由调用方处理失败。 [Range 处理](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/overlaybd/p2p/facade.rs#L246-L339) · [超时配置](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/config/default.toml#L336-L339) |
| 标准 OCI 转换层 | 节点解析源镜像的 manifest 和 config，再按源层摘要、转换器、父层 commit 等上下文构造 `oci-layer/v1/{context-hash}`。本地或 P2P 命中的 `.commit` 可直接复用。查找、拉取或校验失败时，从 Registry 下载源层并在本地转换。 [转换 key](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/image/oci_image.rs#L277-L299) · [镜像复用与回退](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/docs/src/internals/p2p-design.md#L156-L168) |

## 官方 P2P 设计文档译文

译自 AgentENV `v0.2.6` 的《P2P Artifact Transport》。 [英文原文](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/docs/src/internals/p2p-design.md) · [MIT 许可](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/LICENSE)

AgentENV 在 `src/p2p/` 中提供供整个项目使用的 P2P 产物传输层。运行时模块可以通过统一接口发布、发现和拉取经校验的产物文件，传输实现由后端负责。

第一个传输后端嵌在 AgentENV 服务进程中，使用 `iroh` 和 `iroh-blobs`。公共接口由 Rust trait 和可序列化的数据类型组成，今后可以通过配置选择其他后端。

### 设计目标

- 为多个 AgentENV 模块提供一套可复用的节点间产物传输机制。
- 让业务模块与具体传输后端解耦。
- 由 Scheduler 发现节点 Endpoint，并维护轻量的产物到节点内存索引。产物元数据和字节传输由各节点处理。
- 让各后端使用自身的内容寻址或完整性校验机制，同时给调用方提供统一接口。
- 让单节点部署能以低开销、安全的方式禁用 P2P。

### 模块结构

| 路径 | 职责 |
| --- | --- |
| `src/p2p/mod.rs` | 导出公共接口，提供 `transport_from_config` 工厂函数。 |
| `src/p2p/config.rs` | 解析 P2P 配置并选择传输类型。 |
| `src/p2p/types.rs` | 定义与具体后端解耦的产物、Endpoint、对端节点和发布请求类型。 |
| `src/p2p/transport.rs` | 定义 `P2pTransport` trait 和禁用模式的实现。 |
| `src/p2p/discovery/` | 提供 Scheduler、静态和空操作实现，用于发现对端节点并取得产物索引线索。 |
| `src/p2p/iroh/` | 实现嵌入式 `iroh` 与 `iroh-blobs` 后端及产物目录协议。 |

### 公共接口

调用方通过 `Arc<dyn P2pTransport>` 使用传输层。

```rust
#[async_trait]
pub trait P2pTransport: Send + Sync {
    async fn lookup(&self, key: &P2pArtifactKey) -> Result<Option<P2pArtifactDescriptor>>;
    async fn lookup_with_hints(
        &self,
        key: &P2pArtifactKey,
        hints: &[P2pArtifactProviderHint],
    ) -> Result<Option<P2pArtifactDescriptor>>;
    async fn fetch(&self, descriptor: &P2pArtifactDescriptor, destination: &Path) -> Result<u64>;
    async fn fetch_bytes(&self, descriptor: &P2pArtifactDescriptor) -> Result<Bytes>;
    async fn fetch_byte_range(
        &self,
        descriptor: &P2pArtifactDescriptor,
        offset: u64,
        len: usize,
    ) -> Result<Bytes>;
    async fn publish(&self, request: &P2pPublishRequest) -> Result<()>;
    async fn unpublish(&self, key: &P2pArtifactKey) -> Result<bool>;
    fn local_endpoint(&self) -> Option<P2pEndpoint>;
    async fn shutdown(&self) -> Result<()>;
}
```

> **译注。** 上面是官方设计文档中的接口示例。AgentENV `v0.2.6` 的实现中，`fetch_byte_range` 返回 `Result<P2pByteStream>`，全量拉取也有可指定 `P2pFetchOptions` 的接口。 [实际接口定义](https://github.com/kvcache-ai/AgentENV/blob/v0.2.6/src/p2p/transport.rs#L30-L73)

`P2pArtifactKey` 是调用模块选定的稳定字符串，每个 key 对应一个逻辑产物。调用方应把完整的缓存上下文编码进 key，并利用描述符元数据执行本模块所需的校验。

`P2pArtifactDescriptor` 包含以下字段。

- `key` 是用于查询的稳定 key。
- `providers` 是能够提供产物的节点列表，对端节点用 `P2pPeer` 表示。
- `backend_locator` 是可选的、由对应传输后端解释的定位字符串。在 Iroh 后端中，它是 `iroh-blobs` 的哈希。
- `metadata` 是调用模块自定义的 JSON，供调用方解释文件内容。

`P2pPublishRequest` 包含稳定 key、本地文件路径或内存字节、可选元数据，以及发布模式 `P2pPublishMode`。`P2pPublishRequest::file(key, source)` 默认将元数据设为 `null`，发布模式设为 `Copy`。`P2pPublishRequest::bytes(key, bytes)` 发布已缓存在内存中的字节。`Copy` 允许后端将字节复制到自身的存储中，支持 `Reference` 的后端可以保留或索引现有文件。

### 禁用传输

当 `[p2p].enabled = false` 或 `[p2p].transport = "disabled"` 时，AgentENV 选择 `DisabledP2pTransport`。

- `lookup` 返回 `Ok(None)`。
- `publish` 执行空操作并返回成功。
- `unpublish` 执行空操作并返回 `Ok(false)`。
- `fetch` 返回 `TransportDisabled`。
- `local_endpoint` 返回 `None`。

调用方可以统一调用 P2P 接口。采用默认配置时，这些调用会按禁用模式的上述行为处理。

### Iroh 后端

当 `[p2p].enabled = true` 且 `[p2p].transport = "iroh"` 时，AgentENV 选择 `IrohBlobsP2pTransport`。后端启动时会执行以下操作。

1. 创建配置指定的 blob 存储目录。
2. 打开 `iroh_blobs::store::fs::FsStore`，启用按需执行的后台垃圾回收（GC）。
3. 打开本地 RocksDB 产物目录 `<p2p.store_dir>/iroh/catalog.db`。
4. 绑定 Iroh Endpoint，可以通过 `[p2p].listen_addr` 指定监听地址。
5. 启动一个 Router，同时提供 `iroh-blobs` 数据协议和 AgentENV 的产物目录协议。
6. 通过 `local_endpoint()` 暴露本机 Endpoint，供心跳上报。

后端使用一份本地发布目录，把产物 key 映射到本机可提供的描述符。启动时从 RocksDB 加载到内存。RocksDB 中每个值都是紧凑的 JSON 描述符。

**查找。** 先查本机发布目录，再向 Scheduler 查询索引里登记了这个 key 的节点，最后按调用方线索和节点发现列表的顺序，通过 AgentENV 目录 ALPN 查询发现的对端。来自 Scheduler 索引和后备列表的候选都要通过对应节点的目录查询确认。Scheduler 保存候选位置，各节点的描述符提供定位字符串和元数据。描述符的 `backend_locator` 携带 Iroh blob 哈希，`fetch` 可以直接凭描述符取数。

**拉取。** 后端把描述符的定位字符串解析成 Iroh blob 哈希，将描述符中的全部提供节点交给 `iroh-blobs`，把 blob 下载到本机 `FsStore`，再导出到调用方指定的目的地。Iroh 的内容寻址传输按这个哈希校验字节。提供者列表包含本机时，直接从本机存储导出。

**拉取后的再发布。** 远端 blob 完整下载到本机后，Iroh 后端会尝试登记本地副本。它使用与发布相同的确定性保留标签，构建一份以本机为唯一提供者的描述符，写入或更新本机目录，并向 Scheduler 登记这个 key。这样拉取节点也能给后续对端提供产物，副本可以在集群中逐步扩散。下载和导出的结果决定 `fetch` 的成败，副本登记或 Scheduler 索引登记失败只记日志。

**发布。** 后端将本地文件导入 `FsStore`，据产物 key 生成确定性的保留标签 `agentenv:p2p:v1:{sha256(key)}`。它构建描述符，填入本机提供者、本机 Endpoint、Iroh blob 哈希和请求元数据，再写入或更新本地目录，并尽力向 Scheduler 登记该 key。

**解除发布。** 后端从本地目录移除 key 并持久化目录变更，删除对应的确定性标签，并从 Scheduler 撤销登记。返回值表示是否移除了本地发布项。解除发布后，目录查询立即找不到这条记录。随后由 Iroh 存储的 GC 回收未受标签保护的 blob 字节。

**垃圾回收。** 后端用待执行标志控制全量扫描，只在有待回收工作时运行标记和清扫。

- 启动时先安排一次待执行的 GC，以便在重启后清理上一个进程退出前已移除保留标签的 blob。
- `unpublish` 删除保留标签后，将 GC 标记为待执行。
- 每逢 GC 间隔，`iroh-blobs` 的 GC 任务都会唤醒。`add_protected` 回调根据待执行标志决定是否继续本轮标记和清扫。
- 有待执行标志时，GC 执行一次完整的标记和清扫，保留带正式或临时标签的 blob，并删除已失去保护的 blob。

### Scheduler 节点发现与产物索引

Scheduler 保存节点 Endpoint 和产物所在节点的线索。

1. AgentENV 在 `src/bin/server.rs` 启动配置指定的 P2P 后端。
2. 后端暴露 `local_endpoint()` 时，`ObservabilityReporter` 把它放进心跳请求。
3. Scheduler 将该 Endpoint 与观测到的节点记录一起保存。
4. `SchedulerPeerDiscovery` 周期性调用 `ListP2pPeers(cluster_id, backend, exclude_node_id)`。
5. Scheduler 返回处于就绪状态、Endpoint 非空且匹配指定后端的节点。
6. P2P 后端直接连接对端节点，查询目录并传输产物字节。

Iroh 后端通过以下 RPC 加快按产物查找节点。

- `RecordP2pArtifact(cluster_id, backend, key, node_id)` 在发布后调用。远端拉取完成且本地副本成功发布后也会调用。
- `ForgetP2pArtifact(cluster_id, backend, key, node_id)` 在本地解除发布后调用。
- `LookupP2pArtifact(cluster_id, backend, key, exclude_node_id)` 在向更广泛的候选节点查询前调用。

产物索引保存在 Scheduler 内存里，内容为 key 到提供节点的映射。查找结果沿用 `ListP2pPeers` 的节点就绪状态和后端 Endpoint 检查。注销节点时，会移除它的全部产物映射。持久化产物目录、解析元数据与定位字符串、传输字节均由各运行时节点负责。

### 快照与 OverlayBD 调用方

`src/snapshot/p2p.rs` 是快照存储与 P2P 的集成层。快照管理器在配置指定的仓库提交成功后发布产物。运行时解析器将 P2P 用作可选的加速路径，快照仓库的提交记录是持久化依据。

快照发布会登记两类产物。

- 固定的 Firecracker 文件使用 `snapshot/v1/artifacts/{snapshot_id}/{relative_path}`。
  - `vm_state.bin` 从本地文件路径发布。
  - `firecracker-manifest.json` 由已提交的 manifest 序列化成字节后发布。
- 快照的 rootfs、内存和附加盘镜像配置引用的 OverlayBD 层复用 `src/overlaybd/p2p/artifact.rs` 定义的层协议。它们使用 `overlaybd-layer/v1/sha256:<digest>` 一类的 key，以及 OverlayBD HTTP 门面可识别的 `LayerMetadata`。

OSS 仓库返回已提交记录及为上传准备好的本地层文件。快照管理器复用它们已有的摘要和大小描述符，省去重复计算 SHA256。压缩或密集导出的临时文件会保留到提交后的 P2P 复制完成。本地路径仅用于此次处理，持久化记录保存提交后的产物引用。运行时镜像配置仍可按 UUID 发布层，相同的摘要 key 只发布一次。

按运行时镜像配置的摘要发布时，管理器会核对已提交记录。只有记录中的同一对象，也就是内存、rootfs 或对应附加盘，引用了这个摘要，才会以 `overlaybd-layer/v1/sha256:<digest>` 发布本地层。`[snapshot.publish_compression]` 将原始层重新封装成 ZFile 后，上传准备阶段会提供压缩后的字节和描述符，发布时跳过原始层的摘要。ZFile 层在已提交记录中的 LSMT UUID 为 `None`。OSS 运行时若要按摘要直接读取这些已发布的层，需要另外接入对应的读取路由。

快照固定文件按一份快照 ID 定位，供快照运行时解析器读取。OverlayBD commit 层按内容寻址，可供任意 OverlayBD 运行时路径复用，包括通过 `/p2p-http/{origin}` 的前台 Range 读取。OverlayBD 层应沿用既有层 key 格式，以便读取端按同一个 key 发现它们。

OSS 快照解析优先从 P2P 读取固定文件。

- `vm_state.bin` 从 P2P 拉取到本机 `LocalArtifactCache`，未命中或取数失败时回退到 OSS。
- `firecracker-manifest.json` 通过 `fetch_bytes` 从 P2P 拉取并在内存中解析，未命中、取数失败或解析失败时回退到 OSS。

POSIX 快照解析直接访问已提交的仓库文件，缺少必需文件时返回 `ArtifactNotFound`。运行时块读取中的 OverlayBD 层加速由 OverlayBD P2P 门面负责。

快照的 P2P 发布尽力而为。发布失败时只记告警，已提交的快照记录继续有效。仓库是快照的权威来源，P2P 可以让对端尽早发现新产物，减轻后端下载或上传的压力。

### 完整性与产物归属

产物的业务含义由调用模块定义。各模块负责以下事项。

- 构造稳定的 key。
- 在发布请求中填写元数据。
- 校验元数据，再使用拉取的产物。
- 决定是否发布本地产物以及发布时机。

这样的边界让传输层可以在模块之间复用。各模块自行维护缓存语义。

镜像解析器也通过这套接口处理标准 OCI 转换产物。转换后的 OverlayBD commit 持久化到本机镜像缓存后，镜像模块会以 `oci-layer/v1/{context-hash}` 发布它。这里的哈希根据序列化后的 `LayerConversionKey` 计算，描述符的元数据包含协议版本、转换产物的 commit 摘要和大小。消费节点仍从 Registry 解析源 OCI 镜像的 manifest 和 config，再按每层的转换上下文查 P2P。未命中时下载原始 OCI 层并在本机转换。

拉取到的文件经校验确认为已封存的 OverlayBD 层后，才会登记到本机索引。P2P 发布或查找失败按加速未命中处理。成功发布的 key 会记在镜像缓存里对应的 hard commit 记录上，使 GC 可以在删除文件前解除该发布。

### 原文版权与许可

```text
MIT License

Copyright (c) 2026 AgentENV

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
