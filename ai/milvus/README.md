# Milvus

Milvus 是面向大规模向量数据的分布式向量数据库，常用于语义搜索、RAG、图片检索和推荐系统。它采用计算与存储分离的架构，让查询、写入和后台数据处理可以独立扩展。

## 整体架构

```mermaid
flowchart TB
    Client["客户端<br/>Python / Go / Java SDK<br/>REST API"]

    subgraph Access["① 访问层 Access Layer"]
        LB["负载均衡<br/>Ingress / Nginx"]
        Proxy["Proxy 集群<br/>请求校验、路由、结果聚合"]
        LB --> Proxy
    end

    subgraph Control["② 协调层 Coordinator"]
        Coord["Coordinator<br/>集群拓扑与任务调度<br/>DDL / TSO / 一致性<br/>负载均衡与 Segment 管理"]
    end

    subgraph Workers["③ Worker 计算层"]
        Streaming["Streaming Node<br/>处理写入和实时数据<br/>查询 Growing Segment"]
        Query["Query Node<br/>加载并查询 Sealed Segment<br/>执行向量搜索"]
        Data["Data Node<br/>Compaction<br/>构建向量索引"]
    end

    subgraph Storage["④ 存储层"]
        Meta["Meta Store<br/>etcd<br/>Schema、状态、检查点"]
        WAL["WAL Storage<br/>Woodpecker / Kafka / Pulsar<br/>写入日志与故障恢复"]
        Object["Object Storage<br/>S3 / MinIO / Azure Blob<br/>数据、Binlog、向量索引"]
    end

    Client --> LB
    Proxy -. "控制请求" .-> Coord
    Coord -. "调度与管理" .-> Streaming
    Coord -. "调度与管理" .-> Query
    Coord -. "调度与管理" .-> Data

    Proxy -->|"insert / delete / upsert"| Streaming
    Proxy -->|"search / query"| Streaming
    Streaming -->|"历史数据查询"| Query
    Query -->|"局部搜索结果"| Streaming
    Streaming -->|"合并结果"| Proxy

    Streaming -->|"先写日志"| WAL
    Streaming -->|"封存 Segment"| Object
    Data <-->|"读取数据、写入索引"| Object
    Query <-->|"加载数据和索引"| Object

    Coord <-->|"元数据"| Meta
    Streaming -.->|"检查点"| Meta
```

## 核心组件

- **Proxy**：系统入口，负责请求校验、路由和搜索结果汇总。
- **Coordinator**：系统控制面，维护集群拓扑、任务调度、时间戳和 Segment 状态。
- **Streaming Node**：处理实时写入以及 Growing Segment 的查询。
- **Query Node**：加载和查询已经封存的 Sealed Segment。
- **Data Node**：负责 Compaction、索引构建等后台任务。
- **Meta Store**：通常使用 etcd，保存 Schema、组件状态和检查点。
- **WAL Storage**：保存预写日志，保障写入持久性和故障恢复。
- **Object Storage**：保存数据文件、Binlog 和向量索引。

## 查询流程

```text
客户端 → Proxy → Streaming Node
                    ├─ 查询实时数据
                    └─ Query Node 查询历史数据
                              ↓
                    合并结果 → Proxy → 客户端
```

## 写入流程

```text
客户端 → Proxy → Streaming Node → WAL
                              ↓
                       Growing Segment
                              ↓
                       Sealed Segment
                              ↓
              Data Node 构建索引 → 对象存储
                              ↓
                     Query Node 加载查询
```

## 关键设计

Milvus 将控制面、计算层和存储层解耦。查询压力增大时可以扩展 Query Node；写入或索引任务增多时，可以分别扩展 Streaming Node 或 Data Node，而不需要同步扩大所有组件。

## 参考资料

- [Milvus Architecture Overview](https://milvus.io/docs/architecture_overview.md)
- [Milvus Main Components](https://milvus.io/docs/main_components.md)

