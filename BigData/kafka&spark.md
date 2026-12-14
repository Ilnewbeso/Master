题库主要考**定义、组件作用、易混淆点、架构对比**，下面按这个思路梳理。

## 一、Apache Kafka：负责传输数据

**定义（背英文）：** Kafka is a distributed event streaming platform based on publish/subscribe messaging.
（基于发布/订阅的分布式事件流平台。）

| 概念 | 作用 |
|---|---|
| Producer 生产者 | 发送消息 |
| Consumer 消费者 | 读取消息 |
| Broker 代理节点 | 单台 Kafka 服务器，接收并存储消息 |
| Cluster 集群 | 多个 broker 组成 |
| Topic 主题 | 消息的分类 |
| Partition 分区 | topic 的切分，用于并行和扩展 |
| Offset 偏移量 | 消息在分区内的序号 |
| Consumer Group 消费者组 | 组内成员分工读取不同分区 |
| Replication 副本 | 复制分区，用于容错 |

**常见陷阱：**
- 只保证**分区内**有序，不保证整个 topic 有序。
- 同一消费者组内，一个分区同一时间只分配给一个消费者。
- 消息被读取后**不会立即删除**，而是按保留策略（retention）处理。

## 二、Apache Spark：负责处理数据

**定义：** Spark is an open-source unified computing engine and a set of libraries for parallel data processing.

| 概念 | 作用 |
|---|---|
| Driver | 协调程序，生成并调度任务 |
| Executor | 执行任务，缓存数据 |
| Cluster Manager | 分配资源（Standalone、YARN、Kubernetes） |
| RDD / DataFrame | 分布式数据集 |
| Transformation 转换 | 如 `filter`、`map`，**惰性执行** |
| Action 行动 | 如 `count`、`collect`，**触发计算** |
| DAG | 执行计划的有向无环图 |
| Lineage 血缘 | 记录数据来源，丢失后可重算 |

**常见陷阱：**
- Spark **不是**存储系统。
- 内存计算不代表完全不写磁盘。
- Spark 不一定依赖 Hadoop 或 YARN。

## 三、两者如何配合

**数据源 → Kafka（摄取层）→ Spark Structured Streaming（处理层）→ 数据库或对象存储（存储层）→ 报表（服务层）**

## 四、简答题模板

**Q: What is the difference between Kafka and Spark?**

> Kafka is mainly used to ingest, store and transport streams of events, while Spark is used to process and analyze data. They are often used together: Spark reads data from Kafka, transforms it, and writes the results to a storage system.

**中文释义：** Kafka 主要负责摄取、存储和传输事件流，Spark 负责处理和分析数据。两者常配合使用：Spark 从 Kafka 读取数据，处理后写入存储系统。

补充：Kafka 也有 Kafka Streams 可以做流处理，但本题库的考法通常是 **"Kafka 传数据，Spark 算数据"**。



### 1. 大数据的 5V
前面讲了 Volume（量）、Velocity（速度）、Variety（多样性）、Veracity（真实性），常见的第五个是 **Value（价值）**：能否从数据中提取有用信息。

### 2. 扩展方式
- **Scale up（纵向扩展）**：升级单台机器，成本高、有上限。
- **Scale out（横向扩展）**：增加机器，是大数据系统的主要方式。

### 3. 数据仓库 vs. 数据湖

| | Data Warehouse | Data Lake |
|---|---|---|
| 数据 | 主要是处理过的结构化数据 | 各种原始数据 |
| 模式 | Schema-on-write（写入时定义） | Schema-on-read（读取时定义） |
| 用途 | BI 报表 | 数据科学、机器学习 |

### 4. Kafka 进阶
- **Leader / Follower**：生产者写入 leader，follower 复制数据。消费者默认也从 leader 读取。
- **ISR（In-Sync Replicas）**：与 leader 保持同步的副本。
- **acks**：`0` 不等确认；`1` 只等 leader 确认；`all` 等所有同步副本确认，最可靠。
- **ZooKeeper / KRaft**：用于管理集群元数据。旧版用 ZooKeeper，Kafka 4.0 起只用 KRaft。考试时以课件版本为准。

### 5. Spark 进阶
- **Narrow transformation（窄依赖）**：如 `map`、`filter`，通常不需要跨节点移动数据。
- **Wide transformation（宽依赖）**：如 `groupBy`、`join`，通常会触发 **shuffle**，开销大。
- **执行层级**：Action 触发 **Job**，Job 按 shuffle 边界分成 **Stage**，Stage 再分成 **Task**。通常一个分区对应一个 task。

### 最容易混淆的三组
- **HDFS / YARN / MapReduce**：存储 / 资源管理 / 计算。
- **Kafka partition / replica**：切分数据 / 复制数据。
- **Transformation / Action**：只记录计划 / 真正执行。


下面是另一批常见考点，仍以你的课件范围为准。

### 1. ETL vs. ELT
- **ETL**（Extract, Transform, Load）：先转换再加载，常见于数据仓库。
- **ELT**：先加载原始数据再转换，常见于数据湖和云数据仓库。

### 2. Lambda 和 Kappa 架构
- **Lambda**：批处理层 + 速度层（流处理）+ 服务层。兼顾准确和实时，但要维护两套逻辑。
- **Kappa**：只用一条流处理链路，需要时重放历史数据，结构更简单。

### 3. MapReduce 执行流程
**Map → Shuffle and Sort → Reduce**

以词频统计为例：Map 输出 `(word, 1)`，Shuffle 把相同单词归到一起，Reduce 求和。

### 4. HDFS 细节
- 适合**大文件**、一次写入多次读取（write once, read many）。
- 不适合大量小文件（增加 NameNode 内存负担）和低延迟访问。
- **数据本地性（data locality）**：尽量把计算任务放到数据所在的机器上。

### 5. Kafka 消息传递语义

| 语义 | 含义 |
|---|---|
| At-most-once | 最多一次，可能丢失，不重复 |
| At-least-once | 至少一次，不丢失，可能重复 |
| Exactly-once | 效果上恰好处理一次，需要额外机制配合 |

### 6. CAP 定理
分布式系统发生**网络分区（Partition）**时，需要在**一致性（Consistency）**和**可用性（Availability）**之间取舍。这里的 partition 指网络故障，和 Kafka 的分区不是一回事。

### 自测三题
1. Which MapReduce phase groups values by key?
2. Which delivery semantic may produce duplicates?
3. Which architecture uses both a batch layer and a speed layer?