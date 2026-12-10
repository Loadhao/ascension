# 内容大方向规划（Content Roadmap）

> 本文件是**内容优先级的唯一真源**：补哪个方向、补哪一篇、为什么补。
> 由用户于 2026-09-25 定向（Java 为主方向 + 高级工程师必备知识），会话内勘察生成。
> 无人值守轮次的 A 车道（新章节）**按本文件 §2 当前批次取点**，
> 作业规范见 `docs/evolution-recipes.md` §2；全局轮次编号仍以 `docs/evolution.md` 为唯一真源。

## 0. 这份文档怎么用

三条硬规则，缺一即条目不入表：

1. **每条必须写「教学问题」**——这篇笔记替读者回答的一个具体问题。写不出这句话，
   说明还不知道要写什么，条目直接删除，不留占位。凑数篇是负债，不是产出
   （与 `AGENTS.md` 图表质量红线同源）。
2. **每条必须带可复核证据**——站内命中文件路径，或「零命中」+ 搜过的关键词。
   勘察结论不写「感觉缺」；`已饱和`（§4）的主题一律不补，只做互链。
3. **批次有上限**：当前批次 B1 = 12 条。B1 清空即触发复评并开启 B2，
   不预先把 B2/B3 逐条细化——清单越长越容易诱导低质写作，且勘察证据会过期。

条目字段：`ID`（稳定编号，不复用不重排）· 落点 · 轴（广度/均衡/深度）· 教学问题 · 证据 · 状态。

三条轴的定义（用户 2026-09-25 确认三条都要）：

| 轴 | 含义 | 判定标准 |
| --- | --- | --- |
| **广度** | 站内完全没有的主题（新分类或新篇） | 关键词全库零命中 |
| **均衡** | 已有分类内**缺关键主题** | 判据是「该主题在该分类下有无专篇/专节」。**篇数只是信号，不是判据**——篇数少但主题齐不算缺（例：`design-pattern` 15 篇反而已饱和，`stream` 1 篇是因为 Collector/并行语义确实没有） |
| **深度** | 已有主题往下钻（参数级、源码级、现场级） | 现篇只到「表格一行 / 顺带提一句」 |

另有一条不迁移原则：**不因分类归属或命名偏好搬动既有笔记**——读者的学习状态
（localStorage 里的圆点）以笔记路径为键，改路径等于把已学记录清零。本文件所有
条目只做「新增 + 互链」，需要结构性搬迁必须单独提请用户裁决。

## 1. 高级 Java 能力地图

以「Java 高级工程师」为目标读者画像（用户主程序方向）分七个能力域。
本表只给判断与条目指针，正文清单在 §2/§3。

| # | 能力域 | 现有密度 | 判断 | 本文件条目 |
| --- | --- | --- | --- | --- |
| D1 | 语言与运行时底座（JVM/并发/GC/内存/IO） | **厚**：jvm 10 篇 + concurrent 12 篇 + io 4 篇 | 原理侧已够用，缺的是**取证侧工具箱与堆外那条线**（均已补） | JR-02 ✅ · JR-06 ✅ |
| D2 | 工程实践与代码资产（构建依赖、测试、重构、方法论） | **空白**：依赖仲裁、shade、enforcer、覆盖率、契约测试全零命中 | 高级工程师与「背熟八股」的主分界线，且是最干净的缺口 | JR-01 ✅ |
| D3 | 框架与生态落地（Spring 全家 / MyBatis / Dubbo / Cloud） | **中**：spring 10 + boot 5 + mvc 3，此前持久层只有 1 篇、dubbo 2 篇且不含落地面 | 框架原理厚、**日常写的东西薄**——MyBatis 实战、Dubbo 泛化与上下线均已补 | JR-03 ✅ · JR-04 ✅ · JR-05 ✅ |
| D4 | 数据与中间件（MySQL / Redis / MQ / ES） | **中偏薄**：mysql 21 · redis 16 · kafka 12 · rocketmq 11 · rabbitmq 7 | 原理与机制齐，此前**生产运维面与现场排查**近零——备份恢复/PITR、锁等待取证、Redisson 工具族、Redis 可观测面、Kafka 事务边界已补 | MY-01 ✅ · MY-02 ✅ · RD-01 ✅ · RD-02 ✅ · MQ-01 ✅ |
| D5 | 分布式与系统设计 | **厚**：81 篇，含 31 个设计案例 | 案例与理论饱和；缺的是 SLO/日志支柱/发布风险判据这类**治理指标** | B2 池 |
| D6 | 生产运维与稳定性（Linux/网络/容器/可观测） | **中**：linux 25 · network 18 · k8s 12 · docker 13 | 通用 Linux 排障厚；**「Java 应用在容器里」这条线已补**（CPU 配额 × GC 停顿 × 探针窗口 × 停机预算），后续增量集中在 B2 池 | OPS-01 ✅ · B2 池 |
| D7 | 工程方法论与协作（方案写作、CR、复盘、晋升） | **空白**：`聚合根`/`限界上下文`/`5Why`/`Code Review 规范` 全库零命中 | 内容确定缺，但**归属未定**（不是「技术/工具」，开新方向是结构性决策） | §5 待裁决 |

## 2. 当前批次 B1（12 条 · 定时任务唯一取点处）

优先级自上而下。A 车道每轮取**头部第一条非 `done` 条目**。

| ID | 方向 · 落点 | 轴 | 教学问题 | 证据（勘察命令可复核） | 状态 |
| --- | --- | --- | --- | --- | --- |
| **JR-01** | java · `java/intermediate/build/01-dependency-conflict.md`（新建 `build` 分类） | 广度 | 同一个类被两个 jar 提供时，JVM 实际加载哪个？为什么不是你以为的那个 | `shade`/`relocation`/`uber-jar`/`nearest`/`first-declared`/`requireUpperBoundDeps` 全库零命中；仅 `springcloud/01` 有 BOM 一节 | done 2026-09-25 · `java/intermediate/build/01-dependency-conflict.md` + 新建 build 分类 |
| **JR-02** | java · `java/advanced/jvm/10-arthas-jfr.md` | 深度 | 不能重启、不能加日志、接口每天偶发慢 3 秒，怎么在 5 分钟内拿到证据 | `jvm/08-troubleshooting.md:86-99` 只有一张 7 行命令表；`retransform`/`vmtool`/`StartFlightRecording`/`jfr` 全库零命中 | done 2026-09-25 · `java/advanced/jvm/10-arthas-jfr.md` |
| **JR-03** | java · `java/intermediate/spring/09-mybatis-in-practice.md` | 均衡 | 一句 `<association>` 和一次 `toString` 怎么把接口拖成 1+N 次查询 | `spring/05` 只讲 SqlSessionTemplate 代理；`PageHelper` 零命中；`rewriteBatchedStatements` 仅 `case-studies/17-excel.md:63` 提过一次 | done 2026-09-25 · `java/intermediate/spring/09-mybatis-in-practice.md` |
| JR-04 | java · `java/intermediate/stream/02-collectors.md` | 均衡 | 并行流下 `Collectors.toMap` 为什么抛 IllegalStateException，三特性各管什么 | `Characteristics`/自定义归约/`toMap` 合并冲突零命中；`stream/01` 已覆盖并行原理与 commonPool 污染（故主题缺口在 Collector 侧，不是"篇数少"） | done 2026-09-25 · `java/intermediate/stream/02-collectors.md` |
| JR-05 | java · `java/advanced/dubbo/03-generic-and-shutdown.md` | 广度 | 网关要做泛化调用、发布时怎么不丢在途请求 | `GenericService`/Dubbo 优雅停机零命中（超时×重试放大已在 `02-governance`，不重复） | done 2026-09-25 · `java/advanced/dubbo/03-generic-and-shutdown.md` |
| JR-06 | java · `java/basic/io/04-direct-memory.mdx` | 广度 | 堆内没满却 OOM，Netty 与驱动吃掉堆外怎么定位 | `jvm/02-memory` 有 `MaxDirectMemorySize` 症状行、`netty/02-refcount-leak` 讲引用计数，JDK 侧 Cleaner 归零 | done 2026-09-25 · `java/basic/io/04-direct-memory.md` |
| MY-01 | mysql · `mysql/advanced/performance-ha/04-backup-pitr.md` | 广度 | DROP 错一张表，30 分钟后怎么恢复、能丢多少 | `PITR`/`xtrabackup` 在 mysql 方向零命中；**`mongodb/intermediate/usage/10-backup.md:40` 已把「MySQL binlog PITR（三大日志篇）」当既有内容引流，指向空处** | done 2026-09-25 · `mysql/advanced/performance-ha/04-backup-pitr.md` |
| MY-02 | mysql · `mysql/intermediate/transaction-lock/04-lock-wait-triage.md` | 深度 | 谁堵了谁：锁等待链与长事务现场的取证顺序 | `innodb_lock_waits` 零命中，现只有 `innodb_trx` 一行 | done 2026-09-25 · `mysql/intermediate/transaction-lock/04-lock-wait-triage.md` |
| RD-01 | redis · `redis/intermediate/usage/07-redisson.md` | 广度 | 读写锁、信号量、限流器、延迟队列各解决什么问题、代价是什么 | `usage/03-distributed-lock.mdx` 只有可重入锁 + 看门狗 | done 2026-09-25 · `redis/intermediate/usage/07-redisson.md` |
| RD-02 | redis · `redis/intermediate/usage/08-observability.md` | 广度 | 一条命令怎么看出 Redis 快出事了 | `requirepass`/`ACL`/`slowlog`/INFO 指标在 redis 方向零命中 | done 2026-09-26 · `redis/intermediate/usage/08-observability.md` |
| MQ-01 | kafka · `kafka/intermediate/core/06-transactions-eos.md` | 深度 | Kafka 的 Exactly-Once 到哪儿就失效了 | `transactional.id` 零命中；`core/03-reliability-idempotent.md` 讲幂等专篇但事务只一行 | done 2026-09-26 · `kafka/intermediate/core/06-transactions-eos.md` |
| OPS-01 | kubernetes · `kubernetes/intermediate/ops/05-java-on-k8s.md` | 广度 | GC 停顿把探针打死过谁：探针选型、优雅停机与 CPU throttling 在 Java 上如何互相牵连 | `cfs_quota`/throttling 零命中；`k8s/ops/01-probes-lifecycle`、`jvm/07-tuning`、`docker/03-lifecycle` 各写一块未串联 | done 2026-09-26 · `kubernetes/intermediate/ops/05-java-on-k8s.md` |

**每条落地时的固定动作**（沿用 `AGENTS.md` 与配方既有约定，不另立规则）：
正文 + 侧边栏注册 + `src/data/graphs/<方向>.json` 节点与边 + 分类页 `index.mdx` 导读
（新分类另建分类页）+ 至少一张主题图（颜色全走令牌，改完跑对比度审计）
+ 首题入 `src/data/quiz/<方向>.json`（带 `difficulty`）+ 速答手册一行
+ 本篇卷一套入 `src/data/papers/<方向>.json`（5–10 题，逐题绑真实小节 + 正文逐字引文，过 `paper-verify`）
+ 回本表把状态改 `done <日期>`，并向 `docs/coverage-deepening.md` d 类入队第二题。

## 3. 后续池 B2 / B3（只列方向，不逐条细化）

**B2（B1 清空后复评再展开）**：测试进阶（覆盖率/JaCoCo、Testcontainers 配方、契约测试，
现只有三处顺带提及）、GraalVM/CDS 与启动加速、Tomcat 调优参数与类加载落地、
JDK 侧 mmap/DirectBuffer、Collector 之外的泛型实战、Kafka 分层存储与 Streams/Connect、
MQ 消息回溯与保留期、Redis Cluster reshard 与 Stream 实操、MySQL InnoDB 参数表与
慢查询剖析、`JSON`/窗口函数；治理指标线的 SLO 与错误预算、日志支柱（ELK/Loki）、
发布风险与回滚判据、舱壁式隔离专篇；运维线的 conntrack 表满与 fd 耗尽、
时钟同步与分布式系统的牵连、kswapd/THP/直接回收、eBPF 现代工具。

**B3（更靠后，需新证据）**：服务网格与多集群、任务编排（Temporal/DolphinScheduler）、
K8s×JVM 之后的容量与弹性联动、单元化落地细节。

**复评触发条件**：① B1 全 `done`；② 任一 `待办` 条目被并行会话写过（就地改 `done` 并
记对方轮次）；③ 出现真实读者数据（当前无，故一切判断仍以内容缺口为据）。

## 4. 已饱和清单（明确不再补，只做互链）

以下主题勘察结论为「已覆盖到专篇级」，**再写即重复**；需要引用时从新笔记链过去：

| 主题 | 代表篇 | 说明 |
| --- | --- | --- |
| 设计模式 | `java/intermediate/design-pattern/`（15 篇） | 全站最厚分类，不再加篇 |
| 虚拟线程落地 | `java/intermediate/version/04-java18-21.md` | M:N、pin、StructuredTaskScope 齐 |
| 日志体系与异步/MDC | `java/intermediate/log/01-logging-system.md` | 门面绑定、Disruptor、跨线程透传齐 |
| 生产故障排查方法论 | `java/advanced/jvm/08-troubleshooting.md` | 现象→现场→证据链框架与三大场景（JR-02 只补「工具取证与回放」，不重跑它的场景链） |
| 容器内 JVM 内存参数 | `java/advanced/jvm/07-tuning.md` | `MaxRAMPercentage`、OOM Killer 已命中 |
| 分布式锁与缓存一致性 | `redis/usage/03`、`distributed/consistency/02` | 含 binlog 订阅与延迟双删 |
| MQ 选型与可靠性 | `middleware/mq/02-mq-comparison.md`、`middleware/reliability/01` | 横向对比有专篇且在工具方向之外，符合粒度原则 |
| 系统设计案例群 | `distributed/intermediate/case-studies/`（31 篇） | 秒杀/对账/幂等/限流/延迟消息均已成篇 |
| ZK / Seata / ES 核心机制 | `zookeeper/*`、`seata/*`、`elasticsearch/*` | 死信、仲裁队列、深分页、聚合精度均已有专节 |

## 5. 待用户裁决（不擅自落地）

1. **D7 工程方法论与 DDD 的归属**：`聚合根`/`限界上下文`/`5Why`/`Code Review 规范`/
   技术方案写作与评审 全库零命中，但都不是「技术/工具」，按 `AGENTS.md` 方向粒度原则
   套不进现有目录。三个选项：① 新建 `engineering` 方向（四处同步，方向数 34→35）；
   ② 挂到 `java` 下新分类（会把横向内容焊死在 Java 上）；③ 归 `guide`（现定位为
   作者向元文档，读者向方法论混进去会稀释）。**未裁决前 B2 也不展开这一条。**
2. **core 星标是否给本批新篇**：evolution.md 候选项 2「36 个分类核心占比过高」仍挂待裁决，
   故 B1 已落地的 **6 篇新笔记一律不加 `core: true`**（已逐篇核为 0 处），等该决策落地后统一补标。
3. **是否把 B2 也逐条细化**：本文件推荐「不」（§0 规则 3）；若要一次性看全貌需同时接受
   清单过期风险，需你明确改 §0。

## 6. 变更记录

- 2026-09-25 · 建档：用户定向「Java 为主方向要补更多 + 高级工程师必备（MySQL/Redis/MQ 等）」，
  三条轴（广度/均衡/深度）全选、必备范围四组全选。据此做三路覆盖度勘察
  （Java 20 主题、中间件 60+ 主题、分布式/运维/方法论 33 主题），落 B1 = 12 条，
  首批 JR-01/JR-02/JR-03 同轮落地。接线见 `docs/evolution-recipes.md` §0.4 与 §2。
- 2026-09-25 · 首批三条落地并改 `done`：新增 `java/intermediate/build/`（分类页 +
  `01-dependency-conflict.md`）、`java/advanced/jvm/10-arthas-jfr.md`、
  `java/intermediate/spring/09-mybatis-in-practice.md`；三篇各带侧边栏注册、图谱节点与边、
  首题（`java-depconflict-133` / `java-arthasjfr-134` / `java-mybatisn1-135`，难度均 4）、
  速答行（新小节「Java 工程与构建」3 行 + JVM/Spring 各 1 行），第二题角度已入
  `coverage-deepening.md` d 类。**B1 余 9 条待办**，下一条为 JR-04。
- 落地时按新写的「不迁移原则」执行：三篇都是**新增 + 互链**，未搬动任何既有笔记路径
  （学习状态以路径为 localStorage 键，改路径会清零读者进度）。
- 2026-09-25 · 第二批：JR-04/JR-05/JR-06 落地，**Java 侧 6 条全部完成**——
  `stream/02-collectors.md`、`dubbo/03-generic-and-shutdown.md`、`io/04-direct-memory.md`，
  三件套与速答行、题库首题（难度 4）同轮配齐；第二题角度入 `coverage-deepening.md` d 类。
  **B1 余 6 条**（MY-01/MY-02/RD-01/RD-02/MQ-01/OPS-01），头部为 **MY-01 备份恢复与 PITR**
  ——它同时补掉 `mongodb/10-backup.md:40` 指向空处的那条引流。
- 2026-09-25 · 第三批：MY-01 / MY-02 / RD-01 落地。
  `mysql/advanced/performance-ha/04-backup-pitr.md`（三类灾难分层、
  `--single-transaction` + `--source-data` 的 PITR 配对、物理备份 `--prepare`
  不可跳的原因、反向 SQL 的四条前提、可传输表空间单表恢复、延迟从库与
  `sql_safe_updates` 预防），**并据实把 `mongodb/intermediate/usage/10-backup.md`
  中「MySQL binlog PITR（三大日志篇）」那条指向空处的引流改为指向真实新页**；
  `mysql/intermediate/transaction-lock/04-lock-wait-triage.md`（三类等待各自的
  超时、8.0 `data_locks`/`data_lock_waits` 与 `sys.innodb_lock_waits`、MDL
  写者优先、kill 前估 `trx_rows_modified`）与 `redis/intermediate/usage/07-redisson.md`
  （读写锁 / 带租约信号量 / GCRA 限流器 / 延迟队列 / `RFencedLock`）**刻意避开
  03 篇已讲的看门狗与 RedLock 论证**，只做锁之外那一族。
  三件套同轮配齐（侧边栏 3 条、图谱 mysql 2 节点 6 边 + redis 1 节点 3 边、
  首题 3 道难度 4、速答手册 5 行），第二题角度入 d 类。
  **B1 余 3 条**：RD-02、MQ-01、OPS-01。
- 2026-09-26 · 第四批：RD-02 落地 `redis/intermediate/usage/08-observability.md`。
  取证入口按「谁能回答哪个问题」切分：`INFO` 六种读法（命中率公式与
  `EXISTS` 判空也算 miss、`evicted_keys` vs `expired_keys` 分诊、碎片率虚高
  的三条官方成因、`latest_fork_usec` 与 THP、`mem_not_counted_for_evict`
  对 `maxmemory` 配置的影响、`commandstats` 按 `usec_per_call` 排序）、
  `SLOWLOG` 只量执行段这一条定义（配 `slowlog-max-argc` 截断与增量 ID）、
  `LATENCY` 事件表与「160 点 + 同秒取 max，所以要平时就开」、
  `--intrinsic-latency` 必须先在服务端定基线、`MONITOR` 掉一半吞吐的官方
  基准、`CLIENT LIST` 字段与「字段会加也会删」的解析警告、`SCAN` 的
  COUNT/MATCH 语义（附游标机制图）、ACL 侧的被拒可见性与四个坑
  （key pattern 拦不住 `FLUSHALL`、`SETUSER` 增量、类目不含模块命令、
  `CONFIG REWRITE` 不写 ACL 文件）。**所有事实逐条对官方文档核验后落笔**
  （latency / latency-monitor / slowlog / monitor / scan / client-list /
  memory-optimization / eviction / acl / acl-log 十篇），未采纳未经验证的
  默认值（如 `slowlog-log-slower-than` 的具体数字改为「单位微秒」表述）。
  同轮配齐：侧边栏 1 条、图谱 1 节点 5 边、首题 `redis-observe-020`
  （难度 5）、速答 4 行、分类页导读重写，第二题（SCAN 姿势）入 d 类。
  **B1 余 2 条**：MQ-01、OPS-01。
- 2026-09-26 · 第五批：MQ-01 落地 `kafka/intermediate/core/06-transactions-eos.md`。
  题眼是「**Kafka 的 EOS 只在"读 Kafka → 处理 → 写 Kafka"闭环内成立**」，
  支点为 design 文档那句"消费者的 position 本身是作为一条消息写进内部
  topic 的，所以能和输出数据放进同一个事务"。展开四条链：
  `transactional.id` 的**身份语义**（coordinator 抬 epoch 做 fencing，
  故 ID 必须与任务分区一一对应、不能随机生成；Admin API
  `fenceProducers` 才是处理 `INVALID_PRODUCER_EPOCH` 的正解，不是删
  `__transaction_state`）、KIP-890 起 `TimeoutException` 与
  `TransactionAbortableException` **都必须 abort 不得重试提交**、
  `read_committed` 作为事务的另一半（marker 由客户端过滤、lag/末端偏移
  按 LSO 而非 HW 算，故中止的消息仍占带宽、悬置事务会卡住整分区可见性）、
  `transaction.timeout.ms` 的双向权衡（推迟 fencing vs 延长下游阻塞）、
  以及 RF<3 官方判定"effectively voids EOS"。失效边界逐条给出处：
  源不在 Kafka、落点不在 Kafka（含 `prepareTransaction` 三段式只是挂载点）、
  副本因子、消费端漏配（MirrorMaker 两侧成对配置作对照）。
  **本篇事实全部取自 apache/kafka 仓库内文件与官方 Javadoc/升级说明**
  （design.md、KafkaProducer.java、SubscriptionState.java、
  config-streams.md、core-concepts.md、upgrade.md、geo-replication.md、
  FenceProducersHandler.java），未采信任何未经核实的数字——
  `commit.interval.ms` 只写"开 EOS 后为 100ms"而不写未验证的对照默认值。
  同轮配齐：侧边栏 1 条、图谱 1 节点 5 边、首题 `kafka-txn-016`（难度 5）、
  速答 4 行、分类页由"三个问题"改为"四个问题"，第二题（fencing 身份）入 d 类。
  **B1 余 1 条**：OPS-01。
- 2026-09-26 · 第六批：OPS-01 落地 `kubernetes/intermediate/ops/05-java-on-k8s.md`，
  **B1 十二条全部清空**。本篇不重复站内已有的探针篇/JVM 调优篇/容器生死篇，
  只算三者交叉处的账：`limits.cpu` 是**每 100ms 重发一次的时长配额**
  （内核 `cfs_period_us`/`cfs_quota_us` 语义、`-1` 为不限、`cpu.stat` 的
  `nr_periods`/`nr_throttled`/`throttled_time`）→ GC 并行阶段最容易吃光额度
  → 停顿被拉长 → 探针窗口（`periodSeconds × failureThreshold`）被击穿 →
  liveness 重启带来 JIT 冷启动又抬高 CPU 需求，**一张自激环图**收住全篇；
  另一半是 `requests` 的双重语义（K8s 侧是 shares 与 HPA 分母，而 JVM
  已按 JDK-8283356 停止用 shares 推核数，故只设 request 不设 limit 时
  JVM 按节点核数配线程池）。停机部分给出官方原文两条与 60/55/10 反例。
  **顺带据官方原文更正 `kubernetes/intermediate/ops/01-probes-lifecycle.md`
  的一处事实错误**：该篇原写「发 SIGTERM → preStop 执行」，官方为
  *"the hook must complete its execution before the TERM signal can be sent"*
  且宽限期覆盖「hook 执行 + 容器正常停止」两段——顺序与预算口径已改正，
  并加指向新篇的互链。
  同轮配齐：侧边栏 1 条、图谱 1 节点 4 边、首题 `k8s-cputhrottle-011`
  （难度 5）、**速答手册新增 `## Kubernetes` 小节 6 行**（此前全站速答对
  k8s 零覆盖），第二题（停机预算相加）入 d 类。
  未采纳的未核实数字：探针三参数默认值、cAdvisor 指标名、JVM 按核数算
  GC 线程的具体公式——均改为"查当前版本"或只给机制不给数字。
- 2026-12-10 · 用户定向「补充更多 Agent 开发知识库，从小白到大神之路」，
  新增 **§7 AG 批次（8 条）**：`ai` 方向机制侧已厚，缺口在「把 Agent 当软件
  系统交付」这条线（交互运行时、可测试性、沙箱、服务化、工具供应链、互操作、
  Agentic 后训练、检索型全案）。勘察证据为现算零命中关键词，逐条附在表内。

> **B1 已清空 → 触发 §0 规则 3 的复评。** 复评结论：B2 不自动展开，
> §5 的三项待裁决（D7 工程方法论与 DDD 归属、这 12 篇是否补 `core` 星标、
> B2 是否逐条细化）**均需用户拍板后才动**；在此之前，A 车道按配方
> 退回脚本候选池（`scripts/evolution-candidates.mjs`），不再从本文件取点。

## 7. Agent 开发能力地图与 AG 批次（用户 2026-12-10 定向）

用户定向「补充更多 Agent 开发知识库，从小白到大神之路」，故为本方向另开一批。
开批前 `ai` 方向 53 篇；本批落地后现算 **65 篇**（2026-12-10：foundation 8 ·
basic/agent 6 · llm 13 · intermediate/agent 19 · advanced/agent 17 ·
advanced/eval 2，方向页与分类页另计），**机制侧（循环/工具/权限/规划/
上下文/记忆/RAG/MCP/子代理/团队）已相当厚**，本批不重复；缺口集中在
**把 Agent 当成一个软件系统来交付**的那几条线。

阶梯与判定（判据同 §0：看主题有无专篇，不看篇数）：

| 阶段 | 读者要能做到 | 现有覆盖 | 缺口 |
| --- | --- | --- | --- |
| L1 跑通 | 手写最小循环 + 工具 + 权限 + 钩子 | `ai/basic/agent/00~05`（第 00 篇即「先判该不该做成 Agent」） | 无缺口，本层已成套（六篇各有本篇卷） |
| L2 做稳 | 规划、上下文、记忆、错误恢复、工具设计 | `ai/intermediate/agent/01~19`（本批补 17 流式与中断、18 可测试性、19 检索型 Agent 全案） | 成本与延迟账已有专篇（AG-11）；**本层 19 篇已全部配上本篇卷**（第十六/十七轮收掉最后四篇：13 视觉、18 可测试性、01 待办规划、19 检索型全案），本层配卷面缺口清空，余量转到 L3 协作层（第十八~二十五轮已收 13 篇，**现余 0 篇**：`advanced/agent/07`、`08` 于第二十五轮收卷，Agent 阶梯 50 篇自此每篇都有本篇卷；第二十四轮按磁盘现算把起点缺口由 5 订正为 6，原写法漏了第二十三轮新落的 `22-agent-rollout`，当时 `04`／`06`／`09`／`22` 四篇一并收卷。第二十六轮新落 L4 两篇 `23-durable-execution`／`24-human-in-the-loop` 并当轮各配 9 题，阶梯读数由 50 篇推到 **52 篇、每篇有本篇卷**——「现余 0 篇」这条读数在新篇加入当天即被重新闭合，不靠删篇维持）。**深度侧（配卷之外的另一条余量）本层薄篇口径在第二十七轮按磁盘现算订正**：`intermediate/agent` 未满 80 行的实为五篇（`15` 65／`12` 71／`16` 71／`10` 72／`11` 76）；本轮改动前该层未满 80 行的有七篇（加 `13` 79／`14` 67），上一轮入口「`13`／`14`／`15` 三篇 65~79 行是同层最明显薄篇」只点名其中三篇、漏了 `12`／`16`／`10`／`11` 四篇。本轮把 `13-computer-use`（79→232 行）／`14-agent-observability`（67→176 行）加深并当轮各配 2 题，同层薄篇余量转为 `15`／`12`／`16`／`10`／`11` 五篇 |
| L3 协作 | 子代理、团队、协议、worktree、综合 Harness | `ai/advanced/agent/01~11` + 本批 `16-coding-agent`（编码 Agent 全案已补）+ 第十一轮 `20-multi-agent-eval`（**多 Agent 的评测与失败模式**已成稿，AG-14 销号）+ 第二十二轮 `21-shared-knowledge`（**跨 Agent 的知识与记忆共享**成稿配卷，销号） | 上一处缺口已补：**跨 Agent 的知识与记忆共享**（`shared memory`/`知识共享`/`scratchpad` 在 `ai` 方向曾零命中，`05-agent-teams` 只给了「协调不需要共享内存，异步消息就够了」这句立场，没展开何时该共享）→ 第二十二轮成稿 246 行，把该立场展开为两条通道／四类载体／隔离谱系／黑板代价与五条判据（该行原写 247 是行数切分把末行空元素计入，第二十三轮按磁盘 `wc -l` 订正）。本层可勘察缺口转为：单篇笔记的**跨会话知识沉淀格式**（`05-agent-teams` 与各篇都只写运行时收件箱，未写「这一轮学到的东西以什么结构留下、下轮如何召回」），现算 `知识沉淀` 在 `ai` 方向零命中 → 未立候选，待勘察。**第二十六轮复核**：`知识沉淀` 在 `ai` 方向现算仍 0 命中（含本轮新篇），但「格式无人写」这个前提不成立——`21-shared-knowledge` §最小可用的共享层 已给出 `.team/knowledge/<scope>/<slug>.md` + `scope/owner/source/updated` 四字段 + 索引与正文分离 + 两把工具的草案，本轮又替它补了执行侧代价的入站互引。该行真余量因此改记为：草案的**召回质量与过期整理无实测、站内无可跑实现**（登记不销号，不当作已解决） |
| L4 交付 | 把 Agent 跑在服务端：隔离、并发、成本、安全 | 本批 `12-tool-sandbox`、`13-agent-serving`、`14-tool-supply-chain`、`15-agent-interop-a2a`、`17-voice-agent-runtime`、`18-agent-latency-budget`、`19-agent-identity` + 第二十三轮 `22-agent-rollout`（**变更上线与回滚**成稿，补上「跑起来之后改动怎么安全落地」这一面） | 上一版本行写「四条已齐、**本层缺口清空**」是误判：把「跑在服务端」当成全貌，漏了上线面。现算证据（排除新篇）——`放量`／`灰度`／`canary`／`影子`／`验收清单`／`golden` 在 ai 方向各 0 篇命中，`回滚` 4 篇顺带提及但全站 ai 方向无一节标题含 回滚/上线/放量/灰度 → 第二十三轮成稿 220 行，七行变更面表＋三道闸＋按会话放量＋回滚前三问＋10 项验收清单。上一处「新篇自身本篇卷未出」已于第二十四轮收掉（`roll-p01~p08` 真机 8/8 全对）；**上线侧互引一项已于第二十六轮收掉**——`13-agent-serving` 补三条（检查点背后的执行模型→`23`、最长的那次挂起→`24`、同版本之外的变更面→`22`）、`18-agent-latency-budget` 补两条（换模型的退路与观察窗口径→`22`、重放不重付已完成调用的钱→`23`），现算两篇的 `放量`／`回滚` 命中由 0 变为各 ≥1；同轮 `12-tool-sandbox`／`21-shared-knowledge`／`22-agent-rollout` 反向接上新篇。本层新增 `23-durable-execution`（281 行）／`24-human-in-the-loop`（242 行）两篇成稿并当轮各配 9 题 + 4 条全局题。本层缺口转为：**`14-tool-supply-chain`／`19-agent-identity` 与执行层零互引一项已于第二十七轮收掉**——前者速答段补一条同时挂 `23`／`24`（+5/−0），后者 §六 补一段同时挂 `14-agent-observability`／`23`／`24`（+10/−0），现算两篇对 `23-durable-execution` 与 `24-human-in-the-loop` 的路径命中均由 0 变为各 ≥1；同轮 `intermediate/agent/13`／`14` 两篇加深时又反向接上，引用 `23` 的文件由 5 篇增至 **9 篇**、引用 `24` 的由 4 篇增至 **7 篇**。本层余量转为一条术语缺口：`事件溯源` 作为独立机制在 `ai` 方向现算仍 **0 篇命中**（`23` 写的是「重放执行模型」四条纪律，通篇未出现该词） |
| L5 造模型 | 用自家 trace 把模型本身练强 | `foundation/04-lora`、`advanced/eval/01`、本批 `advanced/eval/02-agentic-post-training` | 后训练专篇已落（AG-07）、可验证奖励最小实现已落（AG-15）；**本层配卷面已清空**（第二十一轮收掉 `eval/01`、`eval/02` 两篇），配卷侧余量已于第二十五轮清零，并在第二十六轮随两篇新篇重新自洽——`advanced/agent/07`、`08` 收卷后阶梯 50 篇每篇有本篇卷、且每篇至少一条全局题（第二十四轮读数曾为「余 2 篇」）；本轮新落 `23`／`24` 使阶梯升到 52 篇，随即出 `dur-p01~p09`／`hitl-p01~p09` 两卷与 `ai-durable-078/079`、`ai-approval-080/081` 四条全局题，按磁盘现算把「无本篇卷」「无全局题」两个读数再次做到 0（探针把 `01-todo-planning.mdx` 的扩展名切掉三位算出假缺口，属读数口径而非站内缺口，已换口径复算）（新知侧「跨 Agent 的知识与记忆共享」已于第二十二轮成稿并配卷） |

**AG 批次（当前 15 条，优先级自上而下）**。证据为 2026-12-10 现算：
在 `src/content/docs` 全库对关键词做大小写不敏感检索，「零命中」即全站无专篇专节。

| ID | 方向 · 落点 | 轴 | 教学问题 | 证据（现算关键词） | 状态 |
| --- | --- | --- | --- | --- | --- |
| **AG-01** | ai · `ai/intermediate/agent/17-streaming-interrupt.md` | 广度 | 模型逐 token 吐、工具边跑边报、用户中途按停——事件怎么设计、断流怎么恢复、审批怎么把循环暂停住 | `人在环` 全库零命中；`HITL` 仅 `spring-ai/advanced/mcp/01` 命中；`ai` 方向内无 SSE 事件流专节 | done 2026-12-10 · `ai/intermediate/agent/17-streaming-interrupt.md`（三件套 + 速答行齐）|
| **AG-02** | ai · `ai/intermediate/agent/18-agent-testing.md` | 广度 | Agent 输出不确定，怎么写出敢改敢发版的测试 | `record-replay` 全库零命中；`mock` 在 `ai` 方向零命中；`02-pytest` 讲的是通用 Python | done 2026-12-10 · `ai/intermediate/agent/18-agent-testing.md`（三件套 + 速答行齐）|
| **AG-03** | ai · `ai/advanced/agent/12-tool-sandbox.md` | 广度 | Agent 要跑任意 shell 和代码，隔离边界画在哪一层、代价是什么 | `Firecracker`/`gVisor` 全库零命中；`沙箱` 在 `ai` 方向只有 4 处顺带提及（`05-guardrails`、`10-agent-frameworks`、`11-openclaw`、`13-computer-use`）均无实现级内容 | done 2026-12-10 · `ai/advanced/agent/12-tool-sandbox.md`（三件套 + 速答行齐）|
| **AG-04** | ai · `ai/advanced/agent/13-agent-serving.md` | 广度 | 一百个用户同时挂着一个跑了 8 分钟的 Agent，服务端怎么接、怎么不炸、怎么不亏 | `多租户` 在 `ai` 方向零命中（仅 `distributed/26` 与 `spring-ai` 顺带）；Agent 侧会话状态/并发/幂等无专篇 | done 2026-12-10 · `ai/advanced/agent/13-agent-serving.md`（三件套 + 速答行齐） |
| **AG-05** | ai · `ai/advanced/agent/14-tool-supply-chain.md` | 广度 | 装一个第三方 MCP server 到底把什么交给了它 | `工具投毒` 全库零命中；`05-guardrails` 讲的是注入攻击面，不含生态信任 | done 2026-12-10 · `ai/advanced/agent/14-tool-supply-chain.md`（三件套 + 速答行齐）|
| **AG-06** | ai · `ai/advanced/agent/15-agent-interop-a2a.md` | 广度 | Agent 之间怎么互相发现与委托任务，和 MCP 谁管谁 | `A2A`/`agent card` 全库零命中；`08-mcp` 只讲工具侧 | done 2026-12-10 · `ai/advanced/agent/15-agent-interop-a2a.md`（三件套 + 速答行齐） |
| **AG-07** | ai · `ai/advanced/eval/02-agentic-post-training.md` | 广度 | 拿自家 Agent 的成功轨迹去练模型，最小可行路线是什么、什么时候根本不该练 | `GRPO`/`后训练`/`agentic RL` 全库零命中；`04-lora` 只到原理、`eval/01` 只到 RLHF 概念 | done 2026-12-10 · `ai/advanced/eval/02-agentic-post-training.md`（三件套 + 速答行齐） |
| **AG-08** | ai · `ai/intermediate/agent/19-deep-research-agent.md` | 均衡 | 一个「查资料写到能引用」的 Agent 是怎么把检索、分支、汇总、引用缝起来的 | `Deep Research` 全库零命中；`11-rag-advanced` 停在单次召回质量 | done 2026-12-10 · `ai/intermediate/agent/19-deep-research-agent.md`（三件套 + 速答行齐）|
| **AG-09** | ai · `ai/basic/agent/00-when-not-to-agent.md` | 广度 | 拿到一个需求，先判它该做成单次调用、固定 workflow，还是真需要自主循环 | 「什么时候不用」全库零命中；`10-agent-frameworks` 只讲框架选型、不讲任务该不该自主 | done 2026-12-10 · `ai/basic/agent/00-when-not-to-agent.md`（三件套 + 速答行齐）|
| **AG-10** | ai · `ai/advanced/agent/19-agent-identity.md` | 广度 | Agent 代替用户去调第三方系统，身份怎么带、权限怎么收、事后怎么归因 | `on-behalf`/`委托身份` 全库零命中；`basic/agent/03-permission` 讲的是本机工具放行闸门，不是对外身份 | done 2026-12-10 · `ai/advanced/agent/19-agent-identity.md`（三件套 + 速答行 + 本篇卷齐；落点由计划的 18 顺延为 19）|
| **AG-14** | ai · `ai/advanced/agent/20-multi-agent-eval.md`（拟） | 深度 | 多 Agent 系统怎么判「搭得对不对」：单 Agent 指标为什么不够、协作失败有哪些可命名的类别 | `tau-bench`/`τ²-bench` 全库零命中；「失败模式」在 `ai` 方向只有 `advanced/agent/01-multi-agent` 一句转述（引书第 10 章，无评测口径）；`intermediate/agent/10-agent-evaluation` 停在单次任务评估 | done 2026-12-10 · `ai/advanced/agent/20-multi-agent-eval.md`（三件套 + 速答行 + 本篇卷齐；落点即拟定的 20 号）|
| **AG-15** | ai · `ai/advanced/eval/03-rlvr-minimal.md`（拟） | 深度 | 可验证奖励的最小可跑实现：verifier 怎么写、奖励怎么防 hack、单机能不能跑通一步 | `RLVR`/`可验证奖励` 只在 `eval/02-agentic-post-training` 出现（概念与取舍，无可跑实现）；`GRPO` 同篇只到「为什么省掉 value model」 | done（第十五轮成稿，落点即拟定的 `advanced/eval/03-rlvr-minimal.md`） |
| **AG-11** | ai · `ai/advanced/agent/18-agent-latency-budget.md` | 深度 | 一次 Agent 任务为什么跑 8 分钟、钱花在哪，怎么把账算出来再优化 | 「延迟预算」全库零命中；`llm/05-token-cost` 只算单次调用的账，不含轮次与工具串行 | done 2026-12-10 · `ai/advanced/agent/18-agent-latency-budget.md`（三件套 + 速答行 + 本篇卷齐；落点由计划的 19 提前到 18，AG-10 随之顺延为 19）|
| **AG-12** | ai · `ai/advanced/agent/16-coding-agent.md` | 均衡 | 一个会改代码的 Agent，怎么拿上下文、怎么落补丁、怎么靠反馈闭环收敛 | `SWE-bench` 全库零命中；`intermediate/agent/13-computer-use` 讲的是看屏幕操作 GUI | done 2026-12-10 · `ai/advanced/agent/16-coding-agent.md`（三件套 + 速答行齐）|
| **AG-13** | ai · `ai/advanced/agent/17-voice-agent-runtime.md` | 广度 | 语音 Agent 的运行时契约：实时传输、服务端 VAD、打断时挂起的工具调用怎么收 | `实时语音` 全库零命中；`intermediate/llm/09-voice` 讲三段流水线与延迟账，不含事件流与工具交错 | done 2026-12-10 · `ai/advanced/agent/17-voice-agent-runtime.md`（三件套 + 速答行齐；落点由计划的 19 改为 17，AG-10/AG-11 顺延 18/19）|

三条落地纪律（沿用 §5 与 B1 的做法）：

1. 每篇同轮配齐「三件套 + 速答行」：侧边栏注册、`src/data/graphs/ai.json`
   节点与边、`src/data/quiz/ai.json` 首题（难度 ≥4）、
   `guide/interview-cheatsheet.md` 的 `## AI 与大模型` 加行；
2. **不加 `core: true`**（§5 待裁决项 2 未拍板）；
3. 外部事实一律核官方文档后落地，核不实的数字不写进正文——本批八条
   API/产品细节多（事件名、内核机制、参数默认值），口述印象一律不进站。

落地进度（2026-12-10）：AG-01～AG-05、AG-06～AG-13 共 14 条已成稿
并按纪律接线（本句枚举的是 13 条，写下时候选表 `done` 行亦为 13，「共 14 条」多算一条，
读数差登记在此、不改旧句以免重写既有措辞；AG-14 已于第十一轮落笔成稿，表内 `done` 现算为 14）。
AG-15 已于第十五轮落笔成稿（`ai/advanced/eval/03-rlvr-minimal.md`），本批候选表内 `done` 现算 15 条、无遗留 todo。落点按「目录内第一个空号」定，
与计划编号有四处差异：AG-12 由
`18-coding-agent` 改为 `16-coding-agent`，AG-13 由 `19-voice-agent-runtime` 改为
`17-voice-agent-runtime`，AG-11 由 `19-agent-latency-budget` 提前为
`18-agent-latency-budget`（AG-11 的取证先到位，按空号先落先得），AG-10 的落点随之
顺延为 `19-agent-identity`。本批
`pnpm build` 与 `pnpm verify:docs` 48 项全绿。同批另补本篇卷 15 卷 120 题（`src/data/papers/ai.json`
由 1 卷/7 题增至 **31 卷/247 题**，分十五轮提交），至此 **L1 入门层 `basic/agent` 六篇全部有卷**、
L3/L4 各三篇有卷（流式与中断、编码 Agent、工具供应链、语音运行时 + 形态分档），
L5 生产层的 `12-tool-sandbox`、`13-agent-serving`、`18-agent-latency-budget`
三篇亦各有 8 题，L2 能力层十五篇成套（现算 `intermediate/agent` 下已配卷的宿主：`17-streaming-interrupt`、
`03-context-engineering`、`09-subagent`、`16-tool-design`、`04-memory`、`02-system-prompt`、
`07-error-recovery`、`08-mcp`、`05-skill-loading`、第十二轮加 `10-agent-evaluation`、`06-rag`、第十三轮加 `14-agent-observability`、`15-knowledge-base`、第十四轮加 `12-structured-output`、`11-rag-advanced`）；`16-tool-design` 的 relate 需先补图谱边
`tooldesign → recovery`（「错误分类触发不同恢复」，依据即本篇「不同类型触发不同行为
（错误恢复篇）」那句），是本批第一次为出题而补边；
第九轮的 `sp`（`02-system-prompt`）与 `rec`（`07-error-recovery`）两卷各 8 题，relate 都直接挂既有边
（`sysprompt → skill-loading`、`recovery ← tooldesign`，后者正是上一轮补的那条），未再新增边——
现算读数印证「为出题补边」只在宿主 note↔note 邻居为空时才发生，邻居非空即可挂；两卷的 `sp`/`rec`
前缀跨 `src/data/papers/*.json` 现算 0 撞号，题面与 760 题全局题库 0 重合，字段侧 0 反引号 0 星号
0 直双引号，`git diff` 纯增 304 行无删除；
第十轮的 `mcp`（`08-mcp`）与 `skill`（`05-skill-loading`）两卷各 8 题，`mcp` 的 relate 直接挂既有边
（`14-tool-supply-chain → mcp`，「工具描述就是攻击面」），`skill` 的 relate 需补图谱边
`skill → context`（「少带与丢得掉互补」，依据即本篇「这和上下文压缩自然衔接……compact 解决
该丢的怎么丢」那句）——是本批第二次为出题补边，也补上站内第一次把按需加载与压缩的分工画进图谱。
顺带记一处读数打架：`17-streaming-interrupt` 在上一段被算进「L3/L4 有卷」，按目录它其实落在
`intermediate/agent`，本轮新句改为按现算目录列举，不改旧句以免重写他人措辞。两卷 16 题同样
引文逐字现算、字段 0 反引号 0 星号 0 直双引号，`mcp`/`skill` 前缀跨 `src/data/papers/*.json`
现算 0 撞号，题面与全局题库 0 重合，`git diff` 两文件纯增 309 行 0 删除；
每卷 5 recall + 1 diverge + 1 interview + 1 relate，single/judge 混用；本段原写「六卷各带 1 道
multiple」是按首批读数，23 卷现算已是 **16 卷各带 1 道 multiple**（余 7 卷只用单选/判断），
第十一轮后现算 **24 卷里 17 卷带 multiple**：16 卷各 1 道、本轮 `mae` 卷带 2 道，余 7 卷仍只用
单选/判断；第十二轮 `eval`/`rag` 两卷各带 2 道（recall 多选 + diverge 多选）后，现算 **26 卷里 19 卷带 multiple**
（16 卷各 1 道、3 卷各 2 道），余 7 卷只用单选/判断；第十三轮 `obs` 卷带 2 道、`kb` 卷带 1 道后，
现算 **28 卷里 21 卷带 multiple**（17 卷各 1 道、4 卷各 2 道），仍余 7 卷只用单选/判断；第十四轮 `struct` 卷带 2 道、`ragadv` 卷带 1 道后，现算 **30 卷里 23 卷带 multiple**（18 卷各 1 道、5 卷各 2 道），余 7 卷只用单选/判断。同段那句「每卷 5 recall + 1 diverge + 1 interview + 1 relate」也是首批形状，本轮
`mae` 卷是 4 recall + 1 diverge + 2 relate + 1 interview（relate 顶掉一题 recall 以挂两条既有邻居边），
sp 与 rec 两卷的多选同形（三个正确项 + 两个被正文否掉的口径），引文全部现算为本篇连续原文（`norm()` 只剥 `**` 与空白，正文里 `*「英文原句」*`
这种**单星号斜体**会连星号一起留下，取引文时须绕开或整段照抄），`stream-pXX` 因与 js 方向同前缀撞号已改
`intpt-pXX`——题 id 是全站唯一，出题前须跨 `src/data/papers/*.json` 现算前缀。核不实而**主动不写**的内容登记在
此，免得下轮又去补：OpenAI `seed` 的逐字口径、Daytona 关于 Firecracker 的厂商
说法、Anthropic 取消后是否计费、Hugging Face OpenEnv/TRL 的实现细节、OpenAI
Codex 的仓库上下文机制（只写「未见公开说明」）、反馈闭环收益的论文级受控实验
（只引官方工程文档与工具自带对照）、社区流传的恶意技能批量入库数字（1100+ 与
341 两种口径互相冲突、一手来源不可达，一律不采信）、实时语音的毫秒级延迟区间
（OpenAI 文档只给 60 分钟会话上限与 token↔毫秒计费比，毫秒数只引 Moshi 论文并
标明是论文口径）、AG-11 侧的六项：任何「一次任务 = X 元 / X 分钟」的结论（型号
名与单价随版本漂移，且两家官方**都没有** duration/latency 字段）、Deep Research
类产品的官方典型耗时区间（未找到一手）、Gemini 的缓存折扣/存储价/TTL（四个官方
域名均不可达，只剩搜索摘要，一律不采信）、各型号「一份工具定义多少 token」
（定价页随版本变动项）、OpenAI `discounted up to 95%` 的适用条件（上下文不全，
宁可不写）、社区流传的「迭代上限默认 25」（一手文档核不到出处，只写能指认的
`DEFAULT_MAX_TURNS = 10` 与 LangGraph 的 10,007/10,000）。另记一条**待复算**：AG-13 的 Gemini Live 条目是经文档镜像核对
的（本网络直连 ai.google.dev 超时），落地后应点开原页复算字段名；AG-11 引的
Anthropic 多 Agent 工程页 dateModified 为 2026-10-09，其 4×/15× 属**漂移档**，
后续引用前重看原页。AG-10 单独记三条**取证结论**，免得下轮重做：① 本篇正文里所有英文原句都经
2026-12-10 逐字核对（MCP 规范 2025-06-18 / 2025-11-25 两版、RFC 9700、Entra
OBO、AWS STS 与全局条件键、Anthropic API keys / WIF / Compliance Activity Feed /
Claude Code MCP、OpenAI Responses 与 Audit Logs），访问日期未写进正文但取证口径
是当日；② 六项**主动不写**已同时在笔记末「本篇不写的东西」小节落字（RFC 8693 的
`act` 声明与 `subject_token`/`actor_token` 逐字定义未取得、Google Workspace 的
DWD 与 service account `subject` 三条取文通道全失败、OpenAI 无任何委托身份规范性
条款只找到归因字段、MCP security best practices 细则页本机不可达、没有厂商给过
「Agent 会话建议 TTL」、AWS 的 agent 条件键仍是 Preview）；③ **版本档位会改口**
——DCR 从 06-18 的 SHOULD 降到 11-25 的 MAY，引用协议必须带版本号，这条已写成
正文第八节。**待复算**同 AG-11 一条：AWS 那两个 MCP 条件键与 Anthropic 的
Activity Feed 字段属会漂移面，正文引用前应重看原页。当前缺口收敛为：AG-15
已于第十五轮成稿销号（AG-14 已于第十一轮成稿），候选表 15 条全部 done、唯一未立案的是「跨 Agent 的知识与记忆共享」那条候选；因此当前缺口收敛为 L2 配卷面「19 篇仅 15 篇配卷、余 4 篇」（未配：01 待办规划、
13 computer use、18 可测试性、19 检索型全案）。

第十一轮（AG-14 成稿）落 `ai/advanced/agent/20-multi-agent-eval.md`：365 行 / 14 个二级小节，
三件套 + 速答行 + 本篇卷 `mae-p01~p08` 同轮配齐，落点即候选表拟定的 20 号（无空号顺延）。
图谱现算节点 69→70、边 126→130：新节点 `maseval` 一次挂四条既有语义的边——
`multiagent → maseval`「编排要靠判据定夺」、`ageval → maseval`「指标要升级为 pass^k」、
`maseval → agentobs`「失败归因要有整条轨迹」、`maseval → budget`「方差八成来自 token 用量」；
这是本批第一次成稿即补齐四边，未出现「先出笔记、邻居待补」的中间态。题库 `src/data/quiz/ai.json`
69→70 题，首题 `ai-maseval-071` 难度 5，出题前现算该 `noteId` 在全局题库命中 0 条。
本篇卷侧：`mae` 前缀跨 `src/data/papers/*.json` 现算 0 撞号，八题题面与全局题库 0 重合，
字段侧 0 反引号 0 星号 0 直双引号，引文全部现算为本篇连续原文。

取证口径：正文数字与英文原句逐字取自当日抓取的六份一手页面（τ-bench 2406.12045v1、
τ²-bench 2506.07982v1、MAST 2503.13657v3、MultiAgentBench 2503.01935v1、Anthropic 多 Agent
工程页、OpenAI 评测最佳实践页），版本与日期写进正文表格，无发布日期的活文档统一写「访问于」。
站内第一例形状：`pass^k` 的**估计量是组合数之比而非幂**此前只出现在
`posttrain` 相关题的讲解里（方向正确、与本轮一致），幂误算这一具体坑（0.8^8 = 16.8% 对
2.2%）全站首次拆开算，并配一段可跑校验的 `comb` 代码。另记两条渲染/取文坑，比上一轮登记的
单星号斜体更硬：① 正文里 `**` 若落在行末、下一行才接正文，CommonMark 判它不是左 flanking，
星号会原样打出来——初稿「…兑现它。**↵improving…」即此形状，已改为开标记与正文同行；
② `norm()` 只剥 `**` 与空白，块引用行首的 `>` 仍是非空白字符，跨行摘引文时若中间隔了
`>` 前缀就不再是连续串，本轮引文一律取同一段内不含 `>` 的行。
主动不写（同时落字在笔记末「本篇不写的东西」）：不给任何当前榜首/SOTA 分（四份材料均未找到
官方 leaderboard 页）；不给「X% 的多 Agent 项目会失败」这类单一总数（唯一可指认区间是 MAST 的
41%–86.7%，且限定在它测的 7 个开源系统）；MAST 附录 A 十四条定义全文、Anthropic 的 last-mile
段、τ² 的 persona 三档本轮未逐字抄到，一律不写；`openai.github.io/openai-agents-python/eval/`
本机不可达、一次也没读到正文，永不引用；τ-bench Table 2 与 Table 3 的 airline gpt-4o 基线
35.2/33.2 冲突不引该组数；τ 与 τ² 的 retail 工具数口径不一致（7 write/8 non-write 对
7 write/6 read）不做加总；τ-bench 一处失败占比字符串在 arXiv HTML 渲染损坏，不采信不猜测。
**待复算**两条：MultiAgentBench 全部数字只取自 v1，v2 已于 2026-11-18 发布且全文体积变化明显，
后续引用前须按 v2 重算；Anthropic 工程页的 4×/15× 与 90.2% 沿用 AG-11 已登记的**漂移档**口径
（90.2% 的限定语 `on our internal research eval` 不可删）。
验证：`pnpm build` 771 页 exit 0，`pnpm verify:docs` 48 项全绿 exit 0（本篇卷 42→43 卷/
324→332 题、参与比对题库 760→761 题、空转守卫读数仍「方向 33｜已有卷 4｜存量待补 29」）；
本轮改动全部落在自有文件，他人未提交的 linux/python 两篇与 java testcontainers 新篇未 stage。

第十二轮（纯出题轮，L2 缺口收二）：`eval-p01~p08` 挂 `10-agent-evaluation`、`rag-p01~p08` 挂
`06-rag`，两卷各 8 题，形状同为 3 recall 分属三节 + 1 道 recall 判断 + 1 diverge + 2 relate +
1 interview。relate 全部挂既有边、本轮**未新增任何图谱边**：`eval` 卷第一次把第十一轮新立的
`20-multi-agent-eval` 当邻居用上（即本轮刚加的 `ageval → maseval`「指标要升级为 pass^k」），
另一条挂 `agentobs → ageval`「坏 case 回流评测」；`rag` 卷挂 `rag → ageval` 与 `rag → emb`，
后者把「入门层讲向量怎么来、本篇讲检索侧怎么用」的分工写进题面。`eval`/`rag` 前缀跨
`src/data/papers/*.json` 现算 0 撞号（js 侧占的是 `stream`/`emitter`/`memleak`），16 题题面与
761 题全局题库 0 重合，字段侧 0 反引号 0 星号 0 直双引号。

再记一条引文纪律，比上一轮的 `>` 教训更阴：初稿把带 `**` 的原句整段抄进 `quote`，`norm()` 剥星号
所以校验放行，但作答页按纯文本渲染会把星号露出来——本轮已在入库前把两处 `quote` 改成去星号版本
（正文原样不动）。同理，带直双引号的句子不作引文：`06-rag` 首段「把文档全塞给大模型」、
`10-agent-evaluation` 开头两处「感觉挺准的」「感觉这版更好」都因此被绕开，引文改取同节其他连续串。

现算收尾读数：`src/data/papers/ai.json` 26 卷/207 题（自本段起点 19 卷/151 题净增 7 卷/56 题，
逐卷 8 题逐笔可对；本段之前如何从台账早先写的「15 卷 120 题」涨到 19 卷未回头复核，含并行轮次的
补卷，登记不追）。全站本篇卷 43→45 卷/332→348 题。验证：`pnpm build` 771 页 exit 0，
`pnpm verify:docs` 48 项全绿 exit 0，空转守卫读数仍「方向 33｜已有卷 4｜存量待补 29」。
下一轮最近可取：L2 余 8 篇里 `14-agent-observability`（67 行）、`15-knowledge-base`（65 行）、
`12-structured-output`（71 行）三篇宿主最短、出题成本最低；`AG-15` 仍需先有取证材料才动笔。

第十三轮（纯出题轮，L2 缺口再收二）：`obs-p01~p08` 挂 `14-agent-observability`、`kb-p01~p08`
挂 `15-knowledge-base`，两卷形状同为 **4 recall 分属四个小节** + 1 diverge + 2 relate +
1 interview（比第十二轮各多一道 recall、少一道多选顶格），但多选落点不同形：`obs` 卷把两道
多选放在 recall 与 diverge，`kb` 卷只放 recall 一道、diverge 改单选。relate 仍全部挂既有边，
本轮**未新增任何图谱边**：`obs` 卷用 `agentobs → ageval`「坏 case 回流评测」与
`budget → agentobs`「耗时与 token 一起打点」，`kb` 卷用 `ragadv → kb`「技术装配成场景」与
`kb → deepres`「要不要上图谱」。顺带记一条站内顺序：`maseval → agentobs` 那条边是第十一轮为
新笔记补的，本轮 `agentobs` 才第一次作为宿主出卷——新节点先被别的题引用、后被自己考到，
属正常次序，登记以免下轮误判「边比卷早」是异常。

引文侧把上一轮的两条纪律再各用一次并补一条读数：① 表格单元格内不含 `|` 的连续串可作引文
（`obs-p01`/`obs-p02` 取的都是表行内半句）；② 跨软换行的同段散文可作引文，`obs-p07` 的引文
跨两行且中间含 `——`，`norm()` 剥空白后仍连续；③ 宿主小节标题自带的直双引号无法回避——
`关键监控点：Agent 的"生命体征"` 必须逐字命中才能过第 4 项，因此该串只出现在 `section` 字段、
**不作为引文**，引文一律取该节正文的无引号片段。`obs`/`kb` 前缀跨 `src/data/papers/*.json`
现算 0 撞号，16 题题面与 761 题全局题库 0 重合，`q`/`options`/`quote`/`why` 四类字段现算
0 反引号 0 星号 0 直双引号。

现算收尾读数：`src/data/papers/ai.json` 26→**28 卷/223 题**（本卷侧 207→223，逐卷 8 题逐笔可对），
全站本篇卷 45→**47 卷/364 题**，`intermediate/agent` 已配卷宿主 11→**13 篇**、余 **6 篇**。
验证：`pnpm build` 771 页 exit 0；`pnpm verify:docs` 48 项全绿 exit 0（第 1 项读数 4 文件/47 卷、
第 2 项 364 个题 id、第 8 项 761 题参与比对、空转守卫仍「方向 33｜已有卷 4｜存量待补 29」）；
`git diff --stat` 对 `src/data/papers/ai.json` 纯增 304 行 0 删除；`dist` 两宿主页各嵌 8 题且
序列化后的题目负载内 0 星号。他人未提交的 linux/python 两篇与 java testcontainers 新篇仍未 stage。
下一轮最近可取：L2 余 6 篇里 `12-structured-output`（72 行）、`11-rag-advanced`（77 行）、
`13-computer-use`（80 行）三篇宿主最短；`01-todo-planning`（188）/`18-agent-testing`（183）/
`19-deep-research-agent`（164）三篇长，出题成本高一档；`AG-15` 仍需先有取证材料才动笔。

第十四轮（纯出题轮，L2 缺口再收二、余 4 篇）：`struct-p01~p08` 挂 `12-structured-output`、
`ragadv-p01~p08` 挂 `11-rag-advanced`，两卷形状沿上一轮（4 recall 分属四节 + 1 diverge +
2 relate + 1 interview），但**多选配比刻意不同形**：`struct` 卷把 recall 多选做成四正确项
（四层防线整表），`ragadv` 卷的两道多选各只取两项（RRF 特点、cross-encoder 为何不能扫全库），
免得整站本篇卷的清一色「三对一错」形状。relate 仍零新边：`struct` 卷挂
`tooldesign → structout` 一侧之外的两条既有出边 `structout → ageval`「校验重试后回归」与
`structout → compuse`「动作格式约束」，后者把 `13-computer-use` 正文那句「结构化输出篇的受限
解码在这里是刚需」反向写成题面，是站内第一次让这两篇互为考点；`ragadv` 卷挂
`rag → ragadv`「检索质量进阶」与 `ragadv → kb`「技术装配成场景」，后者正是第十三轮刚出题那篇。

引文侧再登记一条：宿主正文大量用直双引号包短语（「偶发失败」「事后补救」「必须包含」等），
本篇卷的引文一律绕开这些片段，改取同段不含引号的连续串——`struct-p02` 不取解析容错那句、
改取受限解码那句，`struct-p05` 不取「打架」那句、改取重复循环那句，皆为此。另记 `section`
字段可含直双引号（`为什么"说清楚就行"不够` 必须逐字命中才能过第 4 项），它与 `quote` 的
渲染路径不同，前者走小节徽标、后者走引文块，不构成同一条卫生约束。`struct`/`ragadv` 前缀
跨 `src/data/papers/*.json` 现算 0 撞号（`ragadv` 与既有 `rag` 是不同 id 串，非同一卷），
16 题题面与 761 题全局题库 0 重合。

现算收尾读数：`src/data/papers/ai.json` 28→**30 卷/239 题**，全站本篇卷 47→**49 卷/380 题**，
`intermediate/agent` 已配卷宿主 13→**15 篇**、余 **4 篇**。验证：`pnpm build` 771 页 exit 0，
`pnpm verify:docs` 48 项全绿 exit 0（第 1 项 4 文件/49 卷、第 2 项 380 个题 id、第 8 项 761 题
参与比对、空转守卫仍「方向 33｜已有卷 4｜存量待补 29」）。他人未提交的 linux/python 两篇与
java testcontainers 新篇仍未 stage。下一轮最近可取：L2 余 4 篇全是最长的一档
（`13-computer-use` 80 行、`19-deep-research-agent` 164 行、`18-agent-testing` 183 行、
`01-todo-planning` 188 行且是 `.mdx`），出题成本高一档但仍是纯出题轮；若要回到「补新知」这条
主线，得先有 `AG-15` 的取证材料，或立「跨 Agent 的知识与记忆共享」那条未立案候选。

**第十五轮（2026-12-10）——AG-15 销号，L3 首次落到「造模型」侧的实现层**。取点不是再补一篇
概念篇，而是把 `eval/02-agentic-post-training` 停在「该不该练」的那条链路接到能被照着写的
颗粒度：verifier 的三种写法、判分器自身的三条工程约束、防黑客的奖励组合、一张卡能跑到哪一步、
以及 pass@k 之争该怎么读。成稿 `ai/advanced/eval/03-rlvr-minimal.md`（15 个小节），与 02 的分工
在正文开头写死（那篇答「该不该练、练什么数据、拿什么判」，本篇答「判分器怎么写、会不会把自己
跑挂、一张卡跑到哪一步」），避免两篇被读成重复。

取证全部走本机一手：五份论文正文（DeepSeekMath / DeepSeek-R1 / Tülu 3 / Yue et al. 2504.13837 /
反方 2506.14245）与四份实现源（TRL `accuracy_rewards.py` 与 GRPO 文档页、open-r1 的奖励实现与
`config_demo.yaml`、verl 的 `extract_solution`、open-instruct 的单卡调试脚本）。三条纪律本轮登记：

1. **子代理摘要的作者归属要回读原页**——上一轮的研究子代理把反方论文记作「Yuan et al.」，
   本轮抓到的正文里同等贡献作者行是 Xumeng Wen / Zihan Liu / Shun Zheng，正文与延伸阅读均已
   按原页改回；同一条摘要还给出 arXiv 编号缺失，本轮从页面尾部的版本行
   `arXiv:2506.14245v2 [cs.AI] 02 Oct 2025` 取到编号，上一版写的「编号未核到、只给标题」随之删除。
2. **路径不写死在自己没二次确认过的地方**——本轮两次抓取中 open-r1 奖励实现的确切目录
   （`src/open_r1/rewards.py` 还是 `src/open_r1/utils/rewards.py`）未取到 200 回执（后者 404、
   前者超时），verl 侧则是 `verl/utils/reward_score/gsm8k.py` 已 404、函数体在 `reward_loop/`
   一路下取到，而网络随后超时无法二次确认最终层级。故正文一律按**函数名与文件名**引用
   （`extract_solution` / `accuracy_rewards.py` / `rewards.py`），并把这两条不可指认写进
   「本篇不写的东西」，不给读者一条会 404 的路径。
3. **一条容易被写反的准确性陷阱**——DeepSeekMath 的 RL 阶段用的是**训练出来的奖励模型**
   （原文 4.2「We train our initial reward model based on the DeepSeekMath-Base 7B」），
   规则判分是 R1/Tülu 3 那条线；两件事在二手材料里被高频合并成「GRPO = 可验证奖励」。
   本轮把它单独设成一个小节，并让 `rlvr-p02` 专门考这条。

新形状一条：**L3 的实现级笔记首次以「代码块 + 官方日志原文」而非结论句支撑考点**——
`GRADE_TIMEOUT = 30` 那条分支（标准答案不可解析→跳过，判分超时→记 0 并重启判分进程）
在站内是第一次被写清，也是最容易被读者默认「两者都跳过」的地方，故 `rlvr-p03` 与题库
`ai-rlvr-072` 双点覆盖。图谱侧新增 1 节点 4 条边（`posttrain→rlvr`、`rlvr→sandbox`、
`rlvr→maseval`、`rlvr→agentobs`），relate 两题的邻居全部走这批新边；三清单复算时
`rlvr` 前缀跨 `src/data/papers/*.json` 现算 0 撞号，8 题题面与 762 题全局题库 0 重合
与 762 题全局题库的题面侧重合现算取**纯中文最长 11 字**
（`rlvr-p03` 题干「解析不出来与单条判分超」撞上本轮新入库的 `ai-rlvr-072`，未触 12 字红线，
但已登记为「同一事实被两处考」的最近邻，下轮再写判分分支时先读这两题）；另有一条
**讲解↔讲解共享**：两处讲解各自引用同一句英文日志原文（规范化后 39 字符），按既有口径
「两句讲解各自引用同一句正文属可接受的教学冗余」只计数不判红。规范化含 ASCII 时最长公共段
是「：DeepSeekMath」这类同域必撞标识符，非考点重合。

现算收尾读数：`src/data/papers/ai.json` 30→**31 卷/247 题**，全站本篇卷 49→**50 卷/388 题**；
带 multiple 的卷 23→**24 卷**（18 卷各 1 道、6 卷各 2 道），余 7 卷只用单选/判断；
`intermediate/agent` 已配卷宿主仍为 **15 篇**、余 **4 篇**（本轮增的是 L3 新笔记的卷，不动 L2 面）。
验证：`pnpm build` 772 页 exit 0（+1 即本篇），`pnpm verify:docs` 48 项全绿 exit 0
（第 1 项 4 文件/50 卷、第 2 项 388 个题 id、第 8 项 762 题参与比对、空转守卫读数不变
「方向 33｜已有卷 4｜存量待补 29」）。他人未提交的 linux/python 两篇改动与 java
testcontainers 新篇全程未 stage。下一轮最近可取：L2 余 4 篇纯出题轮，
`13-computer-use`（80 行）最短、先出它；若要再补 L3 新知，需先立「跨 Agent 的知识与记忆共享」
那条未立案候选，或按 §1 只登记不做。

第十六轮 + 第十七轮（连续两轮纯出题，L2 配卷面收口）：第十六轮 `cuse-p01~p08` 挂
`13-computer-use`、`agtest-p01~p08` 挂 `18-agent-testing`；第十七轮 `todo-p01~p10` 挂
`01-todo-planning`、`dres-p01~p10` 挂 `19-deep-research-agent`。至此
`intermediate/agent` 十九篇**全部**有卷（前一轮记的「余 4 篇」即这四篇，本轮销尽，
该旧句保留不改），L2 配卷面缺口清空，缺口转到 L3 协作层十二篇（`advanced/agent/01~11`
与 `15`）与 L5 的 `advanced/eval/01`、`02` 两篇。

**登记一条本轮自造的读数错误（教训级，值得下轮先查）**：出卷前我按「图谱节点 id ==
noteId」现算邻居，用完整路径去查 `src/data/graphs/ai.json` 的 `nodes[].id`，四篇宿主全部
得 0 邻居，于是按第 273 轮 java 那条「挂不出就不挂」的处置出了 relate=0 的卷。实际该图谱
节点 id 是短 slug（`planning`/`compuse`/`agenttest`/`deepres`），笔记路径在 `href` 字段上，
按 `href` 重算得 `planning` 3 条、`compuse` 2 条、`agenttest` 5 条、`deepres` 8 条
note↔note 边——**四篇都有邻居，只是我的键取错了**。处置：`cuse`/`agtest` 两卷的 relate
本来就正确挂在 `structout`、`multimodal`、`sandbox`、`posttrain` 四条既有边上（出卷时是按
`add-papers.mjs` 的邻居校验现算，不是按我这次的手工脚本），无需返修；`todo`/`dres` 两卷
各补到 10 题、每卷挂 2 条既有边（`planning → subagent`「大任务拆小」、`planning ← hooks`
「先计划再动手」、`deepres ← rag`「单次召回→自主多轮」、`deepres ← ageval`「终态评测与判
分器」），本轮**未新增任何图谱边**。口径固化为一条：现算邻居一律按 `href` 反查节点 id，
不得用 noteId 直接当 `nodes[].id`。

引文侧新增两条形状读数：① 宿主正文里 `**bold**` 与被引用片段交错时，`norm()` 剥星号后
跨换行仍算连续，故 `todo-p04`/`dres-p04` 这类「引文起于粗体之后」的取法可过第 5 项；
② 直双引号是硬约束而非风格——`13-computer-use` 表格里 `（认得"登录按钮"长什么样）`
经 `cat -A` 现算确认是 U+0022 而非「」，该句因此不能作引文，改取同节「价值在泛化」那句；
`01-todo-planning` 的 nag 句里 `"3 轮"` 同理被绕开，引文止于该串之前。另记 `01-todo-planning`
是 `ai` 方向**第一篇以 .mdx 为宿主的本篇卷**（全站 mdx 宿主此前只出现在 java 三卷），
引文一律取散文段、不取 `import` 与 `<AlgorithmVizIsland />` 行，`section` 仍逐字命中 `##` 标题。

现算收尾读数：`src/data/papers/ai.json` 31→**35 卷/283 题**（247→263→283，逐卷 8/8/10/10 题），
全站本篇卷 50→**54 卷/424 题**，`ai.json` 内带 multiple 的卷 24→**28 卷**。验证：`pnpm build` 772 页
exit 0；`pnpm verify:docs` 48 项全绿 exit 0（第 1 项 4 文件/54 卷、第 2 项 424 个题 id、
第 8 项 762 题参与比对、空转守卫读数不变「方向 33｜已有卷 4｜存量待补 29」）；
`git diff --stat` 对 `src/data/papers/ai.json` 纯增 386 行 0 删除。他人未提交的
linux/python 两篇改动与 java testcontainers 新篇全程未 stage。下一轮最近可取：L3 协作层
`advanced/agent/01~11` + `15` 共 12 篇未配卷（最短的先出），或按 §1 只登记不做；
若要再补 L3 新知，仍需先立「跨 Agent 的知识与记忆共享」那条未立案候选。

第十八轮（纯出题轮，首次动 L3 协作层）：`mma-p01~p08` 挂 `advanced/agent/01-multi-agent`、
`fwk-p01~p08` 挂 `advanced/agent/10-agent-frameworks`（本层最短的两篇：88 行 / 104 行），
L3 未配卷由 12 篇减为 **10 篇**。relate 各 1 题，全挂既有边 `multiagent → a2a`「跨组织版本」
与 `frameworks → openclaw`「落地产品」，`neighborTitle` 一律现算取邻居 frontmatter 标题
（`A2A 协议：Agent 之间怎么互相发现与委托`、`OpenClaw 个人 AI 助理`），本轮仍未新增图谱边。

**两条判红形状登记（此前按「≥3 分属不同小节」理解，实际更严）**：① 第 3 项的
「recall 小节重合」是**逐题互斥**——首版把 `mma-p02`（定时调度那行）与 `mma-p03`
（走完九阶段后循环没被换掉）同放「演进路线」即判红，把 `mma-p03` 的 kind 降为
diverge（题型仍是判断）才过，故一卷内 recall 每题必须占不同小节，配额不够就用
diverge 承接判断题型；② 第 5 项引文下限 12 字会卡掉表格里的短单元格
（`纯预处理步骤` 只有 6 字判红），改取同节含破折号的整句
「每次请求独立路由，无跨轮记忆——纯预处理步骤」即过。

现算收尾读数：`src/data/papers/ai.json` 35→**37 卷/299 题**，全站本篇卷 54→**56 卷/440 题**。
验证：`pnpm build` 772 页 exit 0、`pnpm verify:docs` 48 项全绿 exit 0（第 2 项 440 个题 id、
第 8 项 762 题参与比对、空转守卫「方向 33｜已有卷 4｜存量待补 29」不变）；
`git diff --stat` 对 `src/data/papers/ai.json` 纯增 0 删除。他人未提交的 linux/python
两篇与 java testcontainers 新篇仍未 stage。下一轮最近可取：L3 余 10 篇里
`11-openclaw`（158 行）、`15-agent-interop-a2a`（164 行）最短，`02/03/04/07` 四篇均在
260 行以上、出题成本高一档。

第十九轮（纯出题轮，L3 再收二）：`oclaw-p01~p08` 挂 `advanced/agent/11-openclaw`、
`a2a-p01~p08` 挂 `advanced/agent/15-agent-interop-a2a`，L3 未配卷由 10 篇减为 **8 篇**。
relate 共 3 题、全挂既有边（`frameworks → openclaw`、`mcp → a2a`），本轮未新增图谱边；
`openclaw` 卷只挂得出 1 条——按 `href` 现算它在图谱里只有 `frameworks` 一个 note↔note 邻居，
是上一轮那条形状的镜像（**邻居数决定 relate 上限，不为凑题补边**）。四题的
`neighborTitle` 逐条回读邻居 frontmatter 标题核过（MCP 协议 / Agent 框架版图 /
OpenClaw 个人 AI 助理 / A2A 协议：Agent 之间怎么互相发现与委托）。

引文与防判红三条读数：① 表格单元格含反引号时整串不可作引文
（`断线要能 GetTask 兜底` 那格被绕开），改取同节正文无标识符的句子
「A2A 传的是任务状态与产物，不是对方模型的原始输出流」；② 跨软换行且跨过粗体边界的
取法再次通过第 5 项（openclaw 首段「…个人 AI」+「助理**。」规范化后连续）；
③ 第 6 项「正确项不被引文命中」卡的正是**把整句结论同时写成引文与正确选项**这种搭配，
故本轮预先分开：`a2a-p02` 的引文取表内另一格「委托一个目标，对方自己规划步骤」，
判断口径那句只留给 `a2a-p07` 当引文，两题各得其所。

现算收尾读数：`src/data/papers/ai.json` 37→**39 卷/315 题**，全站本篇卷 56→**58 卷/456 题**。
验证：`pnpm build` 772 页 exit 0、`pnpm verify:docs` 48 项全绿 exit 0（第 2 项 456 个题 id、
第 8 项 762 题参与比对、空转守卫「方向 33｜已有卷 4｜存量待补 29」不变）；
`git diff --stat` 对 `src/data/papers/ai.json` 纯增 0 删除。他人未提交的 linux/python
两篇与 java testcontainers 新篇仍未 stage。下一轮最近可取：L3 余 8 篇
（`05-agent-teams` 218、`08-worktree-isolation` 215、`09-comprehensive-agent` 219、
`06-team-protocols` 232、`02-task-system` 264、`03-background-tasks` 265、
`07-autonomous-agents` 270、`04-cron-scheduler` 272）与 L5 的 `advanced/eval/01`、`02` 两篇；
新知侧仍未立案的那条是「跨 Agent 的知识与记忆共享」。

第二十轮（纯出题轮，L3 再收二）：`tsk-p01~p08` 挂 `advanced/agent/02-task-system`、
`bgt-p01~p08` 挂 `advanced/agent/03-background-tasks`，L3 未配卷由 8 篇减为 **6 篇**。
relate 各 1 题、全挂既有边（`subagent → tasksystem`「目标变任务图」、
`background → cron`「定时触发」），未新增图谱边。本轮现算出一处新形状并据此定处置：
`02` 与 `03` **互为邻居**（`tasksystem → background` 那条边），若两卷各引对方一次，
同一对笔记就会出两条镜像题，故各卷只取自己那条**方向唯一**的边（tsk 卷引上游 subagent、
bgt 卷引下游 cron），把 task↔background 这条边留作后续可挂的余量。两题都取「说反分工」
的判断口径：owner 记的是谁在做、不是给子任务换干净上下文；后台化只挪走等待、
不产生按时间表自己工作的能力。

判红一条如实记：`bgt-p05` 首版把正文原句「每种有自己的注册、生命周期和通知机制」
**同时**当引文与多选正确项，被第 6 项判「正确项[1]照抄引文」红——修法不是换引文，
而是把该事实改写进干扰项的反命题（「七种各写一套注册、生命周期与通知，而不是共用一个通道」），
原句只留作引文。这是第十八轮那条口径的第二种触发形状：**多选的正确项最容易顺手抄原句**。

小节侧沿用上一轮定的取向：宿主标题含 `\_` 转义记号的一律不选（02 篇四个工具小节
`create_task`/`can_start`/`claim_task`/`complete_task`、03 篇三个函数小节
`should_run_background`/`start_background_task`/`collect_background_results`），
只取无记号标题，避开第 268 轮那条「section 逐字命中 vs 纯文本渲染」未裁决口径；
代价是两篇 37 个小节标题里有 7 个被绕开（约五分之一），取点集中在数据结构、状态机、
锁机制、线程模型、看门狗、并发限制、七种类型与要点备忘。

三清单复算读数（照 `quiz/*.json` + `papers/*.json` + `interview/*.json` 现算）：
全局题库已有 `ai-task-014`、`ai-claimlock-032`、`ai-bg-015`、`ai-bgjudge-033` 四题
压在两篇的「相对 TodoWrite 升级」「防重复认领」「tool_use 配对」「怎么判断该不该丢后台」
四个面上，本轮十六题的题面一律不撞（第 8 项 762 题比对 0 命中）。**但「整面首次被考」
只在 03 篇成立**：`停滞`/`看门狗`/`七种`/`monitor_mcp`/`MAX_TOOL_USE_CONCURRENCY`/`fs.watch`
六个串在 ai 方向三处题目字段里现算 0 命中，属站内首次被任何题考到；02 篇侧则要更正一句
——`高水位`/`TOCTOU`/`unassign` 三个串已在 `ai-claimlock-032` 的字段里出现过、
`isTodoV2Enabled` 已在 `ai-todoccv2-056` 出现过，故 `tsk-p03`/`p04`/`p05` 不是首次吃到，
只是把这三条从「附在别的题的字段里」变成「独立成题并有自己的小节与引文」。
另两条整面留空不碰：`tool_use` 配对与后台判断主路径（各已被一题全局题吃下）。

现算收尾读数：`src/data/papers/ai.json` 39→**41 卷/331 题**，全站本篇卷 58→**60 卷/472 题**。
验证：`pnpm build` 772 页 exit 0、`pnpm verify:docs` 48 项全绿 exit 0（第 2 项 472 个题 id、
第 8 项 762 题参与比对、空转守卫「方向 33｜已有卷 4｜存量待补 29」不变）；
`git diff --stat` 对 `src/data/papers/ai.json` 纯增 303 行 0 删除。他人未提交的 linux/python
两篇与 java testcontainers 新篇全程未 stage。下一轮最近可取：L3 余 6 篇
（`05-agent-teams` 218、`08-worktree-isolation` 215、`09-comprehensive-agent` 219、
`06-team-protocols` 232、`07-autonomous-agents` 270、`04-cron-scheduler` 272）与 L5 的
`advanced/eval/01`、`02` 两篇；新知侧「跨 Agent 的知识与记忆共享」仍未立案。

第二十一轮（纯出题轮，首次清 L5 配卷面）：`align-p01~p08` 挂 `advanced/eval/01-evaluation-align`、
`post-p01~p09` 挂 `advanced/eval/02-agentic-post-training`，**L5 两篇未配卷清零**，
L3 未配卷仍为 6 篇。relate 共 2 题，各卷 1 题挂既有边（`eval → posttrain`「从评模型到练模型」、
`posttrain → serving`「环境即 rollout 集群」），未新增图谱边；`01 ↔ 02` 那条边只由 01 卷引一次、
02 卷不回引，避开上一轮记下的镜像形状。

引文侧零判红——首版一次通过第 5、6 两项，靠的是把第二十轮那条读数当先验写进去：多选的正确项
一律改写、不抄正文原句（`align-p05`、`post-p02`、`post-p03`、`post-p07` 的正确项都是口径改写或
反命题），原句只在 `quote` 一处出现。另记一条可用性读数：`01` 篇正文多处用**直双引号**
（前者回答"能力"、称为"回归"、模型变"温吞"）与表格竖线，这些句子整段不可作引文，
本篇五处引文全部改取无引号的句子；`02` 篇里那句英文原引文同样被直双引号包住而弃用，
改取同节的中文结论句。

题面侧三清单复算：全局题库 `ai-eval-019` 已吃「互补分工／三件套／RLHF 主路线」三条、
`ai-posttrain-059` 已吃「GRPO 不要 value model 且 KL 进 loss／pass^k 与 pass@k 相反／R1 回避神经
奖励模型／三类不该练的症状」四条，故本轮十七题不复述这些口径，改吃站内首次被任何题考到的点：
`回归`的定义、基座为何续写有害、RLHF 三条代价、RLAIF 只替代部分人工、DPO 不取消奖励模型，
以及数据三条纪律、K2 不用 GRPO 的反例、Kubernetes 万级并发与 partial rollout、`hack-check`、
τ-bench 的 POMDP 与终态判分与具体读数、小团队的退路。第 8 项以 762 题比对，0 命中。

顺带订正一处已提交笔记的笔误：`advanced/eval/01` 小结首条原写「评测和互为补充」（漏「对齐」
二字，读不通），按同段与本篇标题补成「评测和对齐互为补充」；该文件是已提交状态、非他人未提交
改动，1 行改 1 增 1 删。

现算收尾读数：`src/data/papers/ai.json` 41→**43 卷/348 题**，全站本篇卷 60→**62 卷/489 题**。
验证：`pnpm build` 772 页 exit 0、`pnpm verify:docs` 48 项全绿 exit 0（第 2 项 489 个题 id、
第 8 项 762 题参与比对、空转守卫「方向 33｜已有卷 4｜存量待补 29」不变）；`git diff --stat`
对 `src/data/papers/ai.json` 纯增 324 行 0 删除。他人未提交的 linux/python 两篇与 java
testcontainers 新篇全程未 stage。下一轮最近可取：L3 余 6 篇（`04`/`05`/`06`/`07`/`08`/`09`）；
新知侧「跨 Agent 的知识与记忆共享」的一手材料已核完（Anthropic 多 Agent 系统与 Agent SDK、
Claude Code 的 memory/sub-agents/sessions、LangGraph persistence 与 memory、A2A spec、
CrewAI memory、AutoGen teams 六处官方原句已取到），下一轮按四处同步立案成稿。

第二十二轮（新知立案成稿 + L3 再收一）：`advanced/agent/21-shared-knowledge.md` 落稿
246 行 / 14,199 字节 / 2,827 汉字 / 12 个小节，把 `05-agent-teams` 那句「协调不需要共享内存」
的立场展开成可回答的工程问题——两条通道（指令向下广播、经验不向下广播）、四类载体按时间尺度
分工（消息收件箱 / 产出物加引用 / 语义库 / 协议层 Task-Artifact）、共享对话历史 ≠ 共享语义记忆、
黑板架构 1986 年踩过的三条老代价与对应防线（写冲突→归属单写者、无主膨胀→索引与正文分离、
注入面→入层前脱敏）、五条「这轮该不该共享」判据（含 token 账与机器本地性）。四处同步取三处：
侧边栏 +1 行、`graphs/ai.json` 节点 71→72 与边 134→139（`memory→`「单体记忆到跨体」、
`teams→`「隔离讲完讲共享」、`worktree→`「目录隔开记忆共用」、`a2a→`「不共享内存共享什么」、
`→maseval`「共享要能被验证」）、分类页不动——`index.mdx` 用 `CategoryNotesIsland` 现聚合，
手写清单反而会和正文打架。

配卷面同时收 `05-agent-teams`：`shk-p01~p08` 挂新篇、`team-p01~p08` 挂 05，**L3 未配卷 6→5 篇**
（余 `04`/`06`/`07`/`08`/`09`）。relate 共 2 题，各 1 题：新篇挂 `08-worktree-isolation`、
05 篇反向挂 `21-shared-knowledge`，两条邻居边都是本轮刚写进 `graphs/ai.json` 的那两条，
出卷前先现算了邻居集合才落题，未为凑题另造连接。

引文侧首版判红三处，都记成可复用的读数：`shk-p03` 抄漏「大家」二字即非连续原文；`shk-p05` 
引的是草稿句、终稿同节已改写成「而黑板的老毛病一条没变，每条都有对应防线」——**终稿落笔后必须
从磁盘重取引文，别拿脑子里的句子进 JSON**；`team-p02` 源句把 `<teammate-message>` 用反引号包住，
`norm` 只剥 `**` 与空白、不剥反引号，故该句整段不可作引文，改取同节无记号的结论句。另现算登一条
站内第一例形状：引文串「团队 = 收件箱的集合：协调不需要共享内存，异步消息就够了」在 05 篇正文
第 208 行与新篇第 20 行（转引）同时成立，故三题共用它不判红，但**按 `quote` 反查宿主笔记不再唯一**，
后续工具或出题一律以 `noteId` 为准。

材料边界按实写：CrewAI 的共享内存行为本轮未取到官方原句，正文只作文档口径转述、不加引号；
Bushnell & Haren 1986 那句取自检索快照（原文在付费墙后），已在延伸阅读里标 Nii 1986 与
Hayes-Roth 1985 作书目，不冒充逐字引文。工具侧记一条坑：核「代码块 ≤80 视觉列」时若把 CJK 区间
写成以 U+0020 起始的字符类范围，ASCII 会被当全角双计、虚报 12 处超宽；按码点区间显式列段后新篇
非 mermaid 代码行超宽 0 处。

现算收尾读数：`src/data/papers/ai.json` 43→**45 卷/364 题**，全站本篇卷 62→**64 卷/505 题**。
验证：`pnpm build` 773 页 exit 0、`pnpm verify:docs` 48 项全绿 exit 0（第 8 项以 762 题比对 0 命中、
空转守卫「方向 33｜已有卷 4｜存量待补 29」不变、KNOWN_MISSING 未动）；内容侧 `git diff --stat`
为 3 文件 +332 行 **0 删除**（纯增，他人未提交的 linux/python 两篇与 java testcontainers 新篇
全程未 stage）。真机只读复用自起的 preview（PID 26988，lstart 14:41:22，收尾已停）：先证两页
served 与新鲜 dist 逐字节同（`cb6b252df6560ff2` / `6f2838867212eff8`）才驱动，两页各出 8 题、
进度 1/8、小节徽标「第一步：把「共享」拆成两条通道」与「MessageBus：文件收件箱」、`.np-quote`
逐字渲染并回正文命中、答对项标 `.is-correct`、`.np-source` 跳读链接在位、两页 console 各 0 条。
§7 三行同步翻转：L2 余量 6→5 篇、L3 新知候选销号并新登「跨会话知识沉淀格式」待勘察
（现算 `知识沉淀` 在 `ai` 方向 0 命中）、L5 指针改指 5 篇。下一轮最近可取：L3 余 5 篇
（`04-cron-scheduler` 272、`06-team-protocols` 232、`07-autonomous-agents` 270、
`08-worktree-isolation` 215、`09-comprehensive-agent` 219）；新篇的站内第一例跨篇转引形状若要在
全局题库或考点卡继续吃点，须先核是否会把两篇同句误判成重复。

第二十三轮（L4 交付层补第五篇「变更上线与回滚」）：`advanced/agent/22-agent-rollout.md` 落稿
220 行 / 15,759 字节 / 3,777 汉字 / 9 个小节。立案证据是现算的，且直接推翻上一行 §7 的口径：
排除新篇后 `放量`／`灰度`／`canary`／`影子`／`验收清单`／`golden` 在 `src/content/docs/ai`
各 **0 篇**命中，`回滚` 只有 4 篇顺带提到（`advanced/agent/08`、`advanced/eval/02`、
`basic/agent/00`、`intermediate/agent/10`），而整个 ai 方向**没有一个 `##`/`###` 小节标题**含
回滚／上线／放量／灰度。原 L4 行写「四条已齐、本层缺口清空」，漏的是把 Agent 跑起来之后
「改动怎么安全落到跑着的系统」这一整面——它不是服务端部署的重复，因为变更面里三类不受自己控制。

正文把「自己的口径」和「厂商的口径」分开钉死。七行变更面表（系统提示／模型 ID／采样参数与
API 版本／工具 schema／检索语料／编排逻辑／第三方 MCP server × 会不会静默生效·影响半径·
能否版本化并退回），结论句是「**表里最后一条列有三个「不一定」，它们全是上游**」。三道闸用一张
无硬编码色的 `flowchart LR`（变更提交→闸门一离线回归→闸门二影子跑→闸门三按会话小流量→
全量或退回）串起来：闸门一固定任务集＋末态判分＋重复采样，闸门二硬约束「**影子链路必须禁掉
副作用**」且写明要靠工具执行层统一判定、不指望提示词，闸门三把放量单位从请求换成会话——
现引 AWS 官方预置配置口径 `CodeDeployDefault.LambdaLinear10PercentEvery3Minutes` 与
`CodeDeployDefault.ECSCanary10Percent15Minutes`，再说明这套数字按请求与实例设计，5 分钟窗口
在几分钟一次的任务上只能看到「启动成功率」而不是「任务成功率」。回滚前先问三件事（目标还在吗／
副作用撤得掉吗／数据是不是新格式），第三问直接内链 `/ai/advanced/agent/21-shared-knowledge/`
把上一轮的新知接上。走查是 6 跳表并显式标注「虚构的构造走查（教学用，数字为假设值，非真实事件）」，
收在「**每一步都有局部理由，合起来没有退路。**」

事实全部取到官方页并写进延伸阅读（四链接）：Anthropic 官方那句
「For publicly released models, Anthropic gives at least 60 days' notice before retirement.」、
四态定义里 Deprecated「给出替代模型并指派退役日期」与 Retired「不再可用」、别名随同名一起退役、
请求返回 404 `not_found_error`、`anthropic-version` 同版本内允许兼容变更、
`2026-10-21` 起 `temperature`/`top_p`/`top_k` 移除——核心论点因此是「**回滚目标是有寿命的**」，
不是把服务侧蓝绿搬过来。

四处同步取三处：侧边栏 +1 行；`graphs/ai.json` 节点 72→**73**、边 139→**144**
（`ageval→`「从评什么到怎么放」、`serving→`「会话状态接上线闸门」、`supply→`「上游版本会变退路
有到期日」、`sharedmem→`「语料与索引也是变更面」、`rollout→budget`「影子跑先算成本账」）；
全局题库 71→**72** 题（`ai-rollout-073`，难度 5，唯一正确项「钉住带日期的模型快照，上线前核对
该快照的状态与退役日期，不带日期的别名不算退路」）。分类页仍不动。速答手册本轮补 **2 行**——
`21-shared-knowledge` 那行是上一轮没写的补记，别把 §7 L3 行的「四处同步取三处」读成速答行已就位。
配卷面本轮未动（ai 仍 45 卷／364 题、全站 64 卷／505 题），新篇自己的本篇卷留作下一轮入口。

记两条可复用读数。一、全局新题的真机逼出配方：`/guide/quiz` 出题按 `ascension-quiz-state-v1`
的 `done` 排除已刷过的 id，故把其余 **762** 个 id 全写进 `done`（`scope.checked=null`、
`round=null`）、用 `addInitScript` 种进 localStorage，点「开始新一轮」即出 **1/1** 单题轮，
不必碰方向勾选框去猜方向 slug。本轮读数：题干命中新题、难度 ★★★★★、点正确项后
`.quiz-opt.is-correct` 1 项且 `.is-wrong` 0、答对时 `.quiz-hint` 不渲染、跳读链接指向
`/ascension/ai/advanced/agent/22-agent-rollout/`。二、台账数字一律取磁盘态：`wc -c` 是 15,759，
编辑过程中估的 15,636 不进台账（同上一条 246/247 行的教训，本轮顺手把 §7 L3 行残留的
「247 行」订正为 246）。

验证：`pnpm build` exit 0（**774 页**）、`pnpm verify:docs` **48 项全绿** exit 0（题库体检以
763 题比对 0 命中、同篇题对 293 组不变、本篇卷空转守卫「带题库方向 33 个｜已有卷 4 个｜
存量待补 29 个」一字未动、KNOWN_MISSING 未动）、`node scripts/mermaid-contrast-verify.mjs`
通过「441 页 × 2 主题所有图表双主题对比度 ≥ 4.5:1」。真机自起 preview（PID 46338，
lstart 15:03:20，收尾已停、端口已无监听）：新篇先证 served 与新鲜 dist 逐字节同
（`2eca81a7e7b767de`）才驱动，读数 9 小节／表格 2／svg 20／超宽 `pre` 0／暗色正文
`rgb(212, 212, 212)` 配 `rgb(0, 0, 0)`／console 错误 0；作答页 200 且 served==dist。
内容侧改动：新篇 +220 行，四处同步共 4 文件 **+52/−1**（唯一删除是 `src/data/quiz/ai.json`
末项闭合行被重写成续行以接新元素，非内容删减）。他人未提交的 linux/python 两篇与 java
testcontainers 新篇全程未 stage。

下一轮最近可取：新篇 22 与 21 各自的本篇卷 8 题（两篇都还没有卷，按 §7「每篇配卷」口径是当前
最欠的账面）；L3 协作层余 5 篇（`04`272／`06`232／`07`270／`08`215／`09`219）；新知侧若继续在
全局题库吃 21↔22 的跨篇同句形状，须先核重复判定会不会把两篇同句误判。

第二十四轮（Agent 阶梯「每篇配卷」收口：四卷 31 题 + 一条全局题 + 一处只有真机才暴露的渲染缺陷）：
起点现算——Agent 阶梯共 50 篇（`basic/agent` 6／`intermediate/agent` 19／`advanced/agent` 22／
`advanced/eval` 3），逐篇比对 `src/data/papers/ai.json` 得无卷 6 篇（`advanced/agent` 的 `04`／
`06`／`07`／`08`／`09`／`22`）；§7 L2 行尾原写「现余 5 篇」漏的正是第二十三轮自己落的新篇 22，
本轮按磁盘现算订正并收掉四篇——`22-agent-rollout` 出 `roll-p01~p08`、`09-comprehensive-agent` 出
`comp-p01~comp-p08`、`04-cron-scheduler` 出 `cron-p01~cron-p08`、`06-team-protocols` 出
`prot-p01~prot-p07`。四卷形状可复核：31 题落在互不相同的小节（8/8、8/8、8/8、7/7 去重后题数不变）、
每卷各三种题型；前三卷 5 recall + 1 diverge + 1 interview + 1 relate，prot 卷因该篇没有「两头都答」
的发散点，取 5 recall + 1 interview + 1 relate 共 7 题，不为凑数硬造 diverge。取点前逐篇重读全文
（`04` 273 行、`06` 233 行、`09` 219 行），引文一律取正文连续句并经归一化复算 ≥12 字、`why` 不复述
引文；四卷字段现算 0 反引号 0 星号 0 直双引号（全站 536 题另有 44 处此类字符、分布在 20 个宿主，
属既有存量而非本轮引入，闸门口径也不判它）。

全局题库侧补 21 篇的最后一条缺口：`src/data/quiz/ai.json` 末项追加 `ai-shmem-074`（single／
difficulty 5，考「主会话刚学到的经验能否被子 Agent 用上」的通道判据，三个干扰项分别把「仓库级=自动
注入」「写进 CLAUDE.md 无成本」「带检索=自动进上下文」三种误读摆出来；该篇此前 0 条全局题但已有
`shk-p01~p08` 本篇卷，属账面漏配而非新内容）。出题前把新题题干与正确项对全站 49 卷 536 题的题干／
正确项做最长连续汉字段复算，最大重合 5 字，远低于判红线 12。写入走文本态插入（该文件非规范化
JSON，不整档重排），插入后复算 JSON 可解析、题数 72→73、无孤立逗号行；首次插入因切点落在末项闭合行
之后而多出一行 `    },` 导致解析失败，当场以「给前一行补逗号、删那行多余闭合」定向修回，没有用
`git checkout` 回退该文件——同文件里若有他人改动会被一起抹掉。

真机驱动暴露一处纯闸门抓不到的缺陷（值得单记）：prot-p03 的依据小节是
`### 统一 inbox 消费：consume\_lead\_inbox`，题库里 `section` 存的是 Markdown 原文（带 `\_` 转义），
而 `NotePaper` 查锚点用的是 Starlight 渲染后的 `headings[].text`（转义已解），两种形态不同形——
徽标向读者露出反斜杠、「跳过去读」链接静默消失，而 `pnpm verify:docs` 的本篇卷 9 项全绿（校验器只按
原文小节列表判 `section`）。现算全站 536 题仅此 1 题命中此形状，就是本轮这条。修法取渲染侧：
`src/components/quiz/NotePaper.tsx:61` 加 `pretty()` 解 `\_`／`\*`／`` `\` ``／`\[`／`\]`／`\~`
转义，锚点查找与两处展示（小节徽标、「依据 ·」）共用。不改题库数据，因为闸门与校验器的既有口径都是
「小节逐字命中原文」，把 `section` 改成渲染态反而与第 268 轮那条未裁决口径纠缠。

验证：`pnpm verify:docs` 48 项全绿 exit 0、`pnpm build` 774 页（无新页，只动数据与组件）。真机自起
`pnpm preview`（PID 79170，lstart 15:25:28 属本轮，收尾据此停掉；首次探测因服务只监听 `[::1]` 而
`127.0.0.1` 全 000，改 `localhost` 才通），先证两页 served 与新鲜 dist 的 sha256 前 16 位逐字节同
才驱动：`04` 卷 8 题全对 8/8、`06` 卷 7 题全对 7/7，逐题进度串「1/8」「1/7」对齐，小节徽标与
`.np-quote` 引文逐字命中、`is-correct` 标记数与答案数一致，末屏同为「这一篇都答住了」且回读列表
0 条，两页 console 各 0 条、超宽 `pre` 0 处。修完组件重跑读数不变，并加两条逐题断言：15 题全部给出
可跳转链接、锚点 hash 在页面上确有对应标题元素。回归另抽四卷（`22`／`21`／`intermediate/agent/08-mcp`／
`advanced/agent/05-agent-teams`）共 32 题，32/32 可跳转、0 处露转义、console 0 条，证明 `pretty()`
只影响带转义的那一条。

§7 三处随销：L2 行尾余量 5→2 并写明起点按磁盘现算订正为 6、L4 行「新篇自身本篇卷未出」销号（保留
`13-agent-serving`／`18-agent-latency-budget` 两篇缺上线侧互引）、L5 行指针同步为 L3 余 2 篇。
账面变化：ai 卷 45→49、篇卷题 364→395（`src/data/papers/ai.json` 360,103→392,782 字节，diff 592
插入 0 删除）、全站 64→68 卷／505→536 题、ai 全局题 72→73（+17 行 0 删除）。本轮共动 4 个文件：
两本数据、`NotePaper.tsx`（+7/−3，三处删除正是把 `q.section` 原样查键与渲染的旧行换成经 `pretty()`）、本台账；他人未提交的 linux／python 两篇与 java testcontainers
新篇全程未 stage。

下一轮最近可取：Agent 阶梯配卷面只剩 `07-autonomous-agents`（270 行）与 `08-worktree-isolation`
（215 行），收完即「50 篇全配卷」；全局题库侧按 noteId 现算仍有 3 篇 Agent 笔记一条全局题都没有
（`intermediate/agent/13-computer-use`、`14-agent-observability`、`15-knowledge-base`）；新知侧
继续挂 L4 的上线面互引缺口与 L3 的「跨会话知识沉淀格式」待勘察项。

第二十五轮（Agent 阶梯「每篇配卷」全部收口：末两篇 07／08 出 16 题，三篇零全局题补齐）：
起点现算——`src/data/papers/ai.json` 仍缺 `advanced/agent/07-autonomous-agents`（270 行）与
`08-worktree-isolation`（215 行）两篇，出 `autox-p01~p08`／`wtx-p01~p08` 后 ai 卷 49→51、
篇卷题 395→411，全站 68→70 卷／536→552 题；阶梯 50 篇（basic 6／intermediate 19／advanced 22／
eval 3）逐篇比对，无卷篇数首次归 0。两卷形状沿用上轮口径：8 题落在 8 个互不相同小节、各三种题型、
5 recall + 1 diverge + 1 interview + 1 relate，取点前重读全文——07 卷吃「看板不是调度器」的机制面
（IDLE 5s×12=60s、scan 三条件、CC 四机制被合并成单个 idle_poll、proper-lockfile 防 TOCTOU、
两阶段都能接 shutdown），08 卷吃「隔离的最后一公里」的落地面（绑定不改状态、remove 遇未提交改动
默认拒绝、CC 是 `process.chdir()` 的进程级目录变更而非 prompt 提醒、`PersistedWorktreeSession`
没有 taskId）。relate 邻居现算登一条口径教训：`src/data/graphs/ai.json` 节点 id 是短 slug
（`autonomous`／`worktree`），笔记级邻居要先按 `href` 反查节点 id 再取边，拿 noteId 直接比恒得 0，
会把「有邻居」误读成「无处可挂」；现算 07 邻居 = {08 出, 06-team-protocols 入}、08 =
{09, 12, 21 出, 07 入}，两卷各挂一条真邻居。三清单复算：两宿主各自既有 2 条全局题一律不作正确项，
新 16 题的题干与正确项对全站 767 题（题干+全部选项）做最长连续汉字段复算最大重合 6 字
（`wtx-p03` × `ai-worktree-027` 的「有未提交改动」），远低于判红线 12。

全局题库侧收掉最后一处账面缺口：`intermediate/agent` 的 `13-computer-use`／`14-agent-observability`／
`15-knowledge-base` 此前按 noteId 现算各 0 条全局题，本轮补 `ai-computer-075`（d4）／`ai-obs-076`（d5）／
`ai-kb-077`（d5），ai 全局题 73→76、全站 764→767，阶梯「无全局题」篇数同时归 0。三条考点分别落在
「坐标空间为何不能按截图像素直接写」「耗时归因要分哪几段」「检索命中≠进上下文」；出题前对全站
1423 段文本复算最大连续汉字重合 6 字、判红 0。写入沿上轮教训锚定文件尾 `'    }\n  ]\n}\n'`
做文本态插入（该文件非规范化 JSON，不整档重排），插入后复算可解析、题数 76、孤立逗号行 0。

验证：`pnpm verify:docs` 48 项全绿 exit 0、`pnpm build` 774 页（只动数据无新页）。真机自起
`pnpm preview`，先证两页 served 与新鲜 dist 的 sha256 前 16 位逐字节同才驱动：`autox` 卷 8/8、
`wtx` 卷 8/8 全对，逐题进度串对齐、`.np-quote` 引文与小节徽标逐字命中、`is-correct` 标记数与答案数
一致，两页末屏同为「这一篇都答住了」且回读 0 条、超宽 `pre` 0 处、console 各 0 条。其中
`autox-p04` 的依据小节是带转义的 `scan\_unclaimed\_tasks`，是上轮 `pretty()` 修法落地后第一个由
新卷在真机验证到「徽标不露反斜杠、锚点确有对应标题」的形状，等于给那次渲染侧修法补了正向用例。
三条全局题各跑两遍（done-seeding：全站 767 个 id 除目标外全部标已做，队列严格 1/1）：题干逐字、
选项数一致，答对遍 `is-correct` 1 个且无 hint，答错遍 `is-correct` 1 + `is-wrong` 1 且 hint 与数据
逐字相同，每题「查看完整笔记」回链 2 处，六遍 console 全 0；作答页读数同步到 AI 76、全站 767 题。

§7 随销两处：L2 行尾「现余 2 篇未配卷」改为本层配卷面全收（50 篇各有本篇卷），L5 行余量指针同步
为「四层配卷面已齐，增量只剩新知与薄篇加深」。账面文件：`src/data/papers/ai.json` 407,805 字节
（+307 行 0 删除）、`src/data/quiz/ai.json` 102,101 字节（+51 行 0 删除）。他人未提交的 linux／python
两篇与 java testcontainers 新篇全程未 stage；工作区另有一笔 `stash@{0}: autostash` 非本轮产生、未动。

下一轮最近可取：账面「每篇配卷 + 每篇有全局题」已齐，再补题面对读者增益递减。真欠的是两处内容——
L3 协作层新知（`知识沉淀` 在 `ai` 方向仍零命中，跨会话沉淀格式无人写过）与 L4 的
`13-agent-serving`／`18-agent-latency-budget` 上线侧互引；深度侧 `intermediate/agent/13/14/15`
三篇只有 65~79 行，同层其余十六篇与 advanced 各篇普遍 200~270 行，是小白到大神阶梯上最明显的薄篇，
加深它们（补机制、边界、生产取舍与源码核查）比继续吃题面更能推进目标。

第二十六轮（Agent 阶梯 L4 交付层新知 2 篇 + 当轮配卷 18 题 + 四条全局题 + 五篇旧笔记的上线侧互引）：

按用户指令「补更多 Agent 开发知识库、把小白到大神之路补全」在内容侧起轮，选题口径是先补**站内零命中的
主题**而不是继续吃题面：起轮按 HEAD 现算 `可恢复执行`／`事件溯源`／`人在环路`／`HITL`／`知识沉淀`
在 `src/content/docs/ai` 下**全部 0 文件命中**（终算：`可恢复执行` 6 文件、`人在环路` 5 文件、
`审批疲劳` 1 文件、`Continue-As-New` 2 文件；`事件溯源`／`HITL`／`知识沉淀` 仍 0，`知识沉淀`
那条见 L3 行的复核记）。`13-agent-serving` §三只写到「每轮打一个检查点」这一
做法、`17-streaming-interrupt` §六只给进程内 `canUseTool` 的 API 形状，两者的**执行模型与问人之后的
时间轴**都无人写过，故取这两面成稿。

新篇 1 `ai/advanced/agent/23-durable-execution.md`（281 行）：三条纪律（事实外置／决策可重放／副作用
外推）+ 重放四步对照表 + 超步边界（含 `persist(messages=…, cursor=(turn, tc_index))` 的落点与「边界
不是越细越好」）+ 恢复时最贵的一刀（`dangerous_node` 与 `safe_node` 对照，中断点之前的副作用会重跑）+
历史膨胀数值表 + 心跳与默认无限重试 + 恢复语义三档表 + 五种断电瞬间走查 + 最小恢复层骨架。新篇 2
`ai/advanced/agent/24-human-in-the-loop.md`（242 行）：回调的四个不成立假设 + `stateDiagram-v2` 五态
审批机 + Temporal 四条可照抄形状（等待带截止、Signal 只改状态不返回值、EscalatingApproval、
Updatable Timer）+ 等待落数据的三层对照 + 批计划／批动作／批模式三档与偏离对账 + 疲劳三条 +
给审批人看的四行信息表（模型声称 vs 执行器实测分栏）+ 结论落账四字段 + T0~T7 七行走查 + 最小审批层。

事实核查手段：Context7 直取 Temporal《Event History》《Retry Policies》《Design Patterns》与 LangGraph
《Checkpointers》《Interrupts》原句，Anthropic《Building effective agents》经一次 WebFetch 复核，两处
英文引文按原文录入并标访问日期。并行子代理本轮不可用（`context7:docs-researcher` 报 Model 'sonnet' is
unavailable），全部核查改为主会话直调，未把该回退当作已完成的独立复核。

配卷：`dur-p01~p09`／`hitl-p01~p09` 各 9 题（前者 recall 5 + diverge 2 + interview 1 + relate 1，后者
recall 6 + diverge 1 + interview 1 + relate 1），九个小节各被考到、引文最短 17／12 字，字段现算 0 反引号
0 星号 0 直双引号；relate 双向挂 `23 ↔ 24`（图谱边 `durable→hitl`），是站内首次由 relate 题串起「恢复
模型 ↔ 最长的一次等待」。三清单复算按 HEAD 现算（767 条全局题面 / 1238 段卷侧题干+正确项）：18 题题干
对全局题库最大连续汉字重合 6 字（`dur-p02` 的「的关键机制是」）、对卷侧最大 8 字（`dur-p07` 的
「框架是不是就不用」），命中项全是提问套语、无一处撞考点。ai 卷 51→53、卷内题 411→429，全站本篇卷
70→72 卷／552→570 题。

全局题 4 条：`ai-durable-078`（d4）／`ai-durable-079`（d5）／`ai-approval-080`（d4）／`ai-approval-081`
（d5）。首跑复算判红一处——`ai-approval-081` 题干与 `hitl-p05` 题干撞「把审批疲劳当安全缺陷处理」12 字，
改写成「五十次弹窗之后人一定会盲点同意」后判红 0；按 HEAD 现算 2005 段比对文本（全局题面 + 各卷题干
与正确项）四条题干最大连续汉字重合 6 字（「下列哪些属于」「哪些判断成立」），距 12 字判红线有余量。写入沿既有
教训锚定文件尾 `'    }\n  ]\n}\n'` 做文本态插入（该文件非规范化 JSON，不整档重排），插入后复算可解析、
题数 80、孤立逗号行 0。ai 全局题 76→80、全站 767→771。

图谱四处同步：新节点 `durable`／`hitl` + 新边 12 条（`serving/background/tasksystem/sharedmem→durable`、
`durable→hitl`、`permission/guardrails→hitl`、`hitl→rollout`、`budget→durable`、`rollout→durable`、
`rollout→hitl`、`sandbox→hitl`），`astro.config.mjs` 侧边栏补 2 行，`guide/interview-cheatsheet.md`
「AI 与大模型」组补 2 行速答。旧笔记入站互引 5 篇共 9 处（13 三处、18 两处、21 一处、22 两处、12 一处），
九处均为**要点行新增或同一条 bullet 的句末续写**：`12-tool-sandbox` +3/−0 纯新增，其余三篇的删除行
合计 4 行（13 −1、21 −1、22 −2），逐行核过全部是**原句保留为前缀**的续写（如 22 的验收项 8 原文
「在途长会话的处理策略：迁移、跑完不改、还是强制终止并提示重试」整句在位，只在分号后追加审批作废）。
阶梯侧的既有结论、数字与引文一条未改。边与节点数按 diff 复算＝2 节点 + 12 边（+72 行 0 删除）。
入站引用读数：`23` 被 13／18／21／22 四篇旧笔记 + 新篇 24（2 处）+ 手册引用，`24` 被 12／13／22
三篇旧笔记 + 新篇 23（2 处）+ 手册引用；`14-tool-supply-chain`／`19-agent-identity` 两篇均不在清单内。

验证：`pnpm verify:docs` 本轮改动后复跑五次均 48 项全绿 exit 0（末项轮次增量仍按 `第 273 轮` 认提交，
Agent 线中文轮次号与之不同轨，属已登记的假绿形状）；`pnpm build` 774→**776 页**（Pagefind 同为 776）。
真机只读复用 4321 上的 preview 进程（PID 90749，lstart 15:39:42 早于本轮任何起服动作，归属存疑故
**不停**），先证 **10 个驱动页面**（两篇新注 + `advanced/agent/` 方向页 + 速答手册 + 作答页 + 五篇被改
旧注）served 与新鲜 dist 的 sha256 逐字节同才驱动：两卷各 **9/9 全对**、进度串 1/9…9/9 对齐、`.np-quote`
引文 9+9 条逐字、小节徽标落空 0、末屏同为「这一篇都答住了」且回读 0、超宽 `pre` 0、console 各 0；
四条全局题 done-seeding（全站 771 个 id 除目标外全标已做）双跑 8 遍，题干逐字、多选正确标 3 个、
答错遍 hint 与数据逐字相同、回链 2 处、console 全 0，作答页读数同步 AI 80／全站 771。两篇新图未写
任何颜色：全站 `mermaid-contrast-verify` 443 页 × 2 主题通过，另按新图专项现算最坏对比度亮 10.60／
暗 11.96（`g.node` 文字底色按形状 fill 解析，非垫黑底）。

账面文件：`src/data/papers/ai.json` 407,805→428,737 字节（+340 行 0 删除，前 51 卷逐卷 JSON 等价
核验未改动）、`src/data/quiz/ai.json` 102,101→108,275 字节（+72 行 0 删除）、`src/data/graphs/ai.json`
纯追加、`astro.config.mjs` +2、速答手册 +2、五篇旧笔记共 +24/−4（删除行均为原句续写，见上一段）。他人未提交的 linux／python 两篇与
java testcontainers 新篇全程未 stage；工作区那笔 `stash@{0}: autostash` 非本轮产生、未动。

下一轮最近可取：L4 余量 `14-tool-supply-chain`／`19-agent-identity` 不在新篇入站清单内（与执行层零互引）；
深度侧 `intermediate/agent/13/14/15` 三篇仍 65~79 行，是同层最明显的薄篇；L3 的沉淀草案仍无实测。
新篇自身的题目已齐（阶梯 52 篇每篇有本篇卷、每篇有全局题），再靠加题推进目标的新篇侧题面增益最低（补记见下）。

第二十六轮补记（提交后复跑闸门抓出本轮自有断链 1 处，并登一条闸门作用域形状）：按收尾顺序在提交
`415d1cc` 之后复跑 `pnpm verify:docs`，第 5 项「笔记内绝对内链断链」由前面五次全绿转为**判红 1 处**——
`ai/advanced/agent/24-human-in-the-loop.md:117` 把站内链接写成 `/ai/intermediate/agent/01-todo-planning.mdx`
（带扩展名，路由里不存在）。根因不在漏跑闸门，而在**该项的笔记集取自 `execSync('git ls-files
src/content/docs')`**（`scripts/consistency-verify.mjs:24`），未 stage 的新文件整篇不参与扫描，而本轮前五次
复跑全在 `git add` 之前，所以新注自身的断链在提交前**结构上不可能被抓到**——这与候选表第 28 行那条
假绿形状方向相反（那条是上一轮的已提交文件把本轮零产出放行，这条是本轮的新文件在本轮闸门里隐身），
属站内第一例可测量的「新文件缺陷被提交前闸门系统性放过」。按 §1 不越界只改内容不改脚本：链接改成
路由形式 `/ai/intermediate/agent/01-todo-planning/`；「闸门第 5 项是否把未跟踪新篇并入扫描」登记待裁决、
本轮不动 `consistency-verify.mjs`。同时把该项手工前移成动作：对本轮八篇涉及文件现算 **495 条绝对内链**，
扩展名后缀形状 0 处（首算命中即 24 这一处）、MISS 0 处。复跑：`pnpm build` 776 页不变、
`pnpm verify:docs` 48 项全绿 exit 0。真机先证 served 与新鲜 dist sha256 逐字节同（`bb53d44b94b9aa7b`）
再读该页：该句渲染 2 条锚点、href 均为 `/ascension/ai/intermediate/agent/01-todo-planning/`、
fetch 目标路由 **200**、超宽 `pre` 0、console 0 条。另登一条探针口径教训：首跑用 `#sw-main a[href]`
查锚点得空，实为页面**没有 `#sw-main` 这个 id**（Starlight 该版本的 `<main>` 不带它），作用域选错会把
「查不到」误读成「没渲染」；断言一律改用 `main` 或全局选择器，本轮其余探针自始至终用的是 `main`／
全局选择器，读数不受影响。

第二十七轮（Agent 阶梯 L2 薄篇加深 2 篇 + L4 零互引收口 + 加深面配卷 4 题）：起点按第二十六轮
入口取两处——L4 的 `14-tool-supply-chain`／`19-agent-identity` 与新增执行层零互引，深度侧
`intermediate/agent` 的薄篇机制加深。本轮不出新篇（阶梯仍 52 篇），把增益放在「同一篇能不能讲透」。

`13-computer-use` 79→232 行（+154/−1，唯一删除是 frontmatter `description` 重写）：新增六节——
**动作空间**（`computer_toolset_20260801` 的 17 个成员按观察／鼠标／键盘与时间分三组、动作名即
`tool_use.name` 且块带 `toolset_name`、旧形态 `computer_20251124` 迁移时 `name`／`display_width_px`／
`display_height_px`／`display_number`／`enable_zoom` 会被 `invalid_request_error` 直接拒、`configs.<member>.enabled`
与 `defer_loading` 是逐成员的）、**坐标空间**（官方口径是"坐标是截图的像素空间"，`zoom` 不改变它、
缩放与回乘必须成对、Retina DPR=2 要么发图前缩小要么把坐标除以 2、桌面 1024x768／1280x720 与
Web 1280x800／1366x768 的建议、避免高于 1920x1080，新档长边 2,576px／4,784 视觉 token（`⌈w/28⌉×⌈h/28⌉`，
约 3.75 兆像素）对旧档 1,568px／约 1.15 兆像素，并按"自家模型档现算别照抄常量"落地）、
**批量动作**（同轮多块按序执行、首败即停、每块都必须回带 `toolset_name` 的 `tool_result`、官方提示是
批次通常以 `screenshot` 收尾，省的是往返粗掉的是中断粒度）、**点击失准怎么定位**（官方诊断表四行：
坐标空间不一致排第一嫌疑）、**截图历史**（每图约 1,000~1,800 输入 token、单请求超 20 图另有限制、
官方合理默认是保留最近 3 张且每 25 轮清一次、每轮丢一张等于每轮改前缀会让提示缓存全废、
客户端裁剪在部分模型档会使后续 thinking 块失效）、**官方列出的局限**八条照抄口径；安全段补注入
分类器与"这是客户端工具、数据留存按 ZDR 口径"两处，速答 +2、小结 +3。

`14-agent-observability` 67→176 行（+110/−1，同上）：新增 **落到字段：OpenTelemetry 的 GenAI 语义约定**
（span 名 `{gen_ai.operation.name} {gen_ai.agent.name}`、操作名分 `create_agent`／`invoke_agent`／`invoke_workflow`／
`plan`／`execute_tool`、span kind 在"调远端 Agent 服务"与"进程内"之间的分工、`gen_ai.agent.name` 必须
低基数、`gen_ai.conversation.id` 串多轮、移交类工具调用记 `gen_ai.transfer.mode`
（`return_to_caller`／`pass_control`）与 `gen_ai.transfer.target.name`、最外层另标
`gen_ai.agent.invocation.root: true`，配一段"值为示意"的 jsonc span 与四条判据）、**采样：要留对的那批，
不是全留**（含创建期就要留下的属性清单）、**span 不是审计账本**（敏感内容默认不落、Opt-In 才写正文、
要留正文用引用形状 `gen_ai.*.messages_ref`／`.*.tool.definitions_ref`、子 Agent 的工具定义不许跨 Agent
合并、把 trace 当合规证据＝建在最不可靠的通道上）；生命体征表 +3 行、速答 +2、小结 +4，工具成功
一律按结果对象判定而不是 span 状态，并把执行侧的落点指到 `23`／`24`。

事实取证路径：Anthropic 计算机使用官方文档整页存盘 2,314 行，逐段读 Handle errors／Size screenshots／
Diagnose click issues／Limitations／Data retention／Pricing；OpenTelemetry 侧 `opentelemetry.io` 的 GenAI
规范页现在只返回 Moved 桩，改从 `semantic-conventions-genai` 仓库 raw 取 `gen-ai-agent-spans.md`（678 行）
与 `execute-tool.md`（1,138 行）拿属性表与 `gen_ai.execute_tool.duration` 的直方图桶边界。两条红线执行：
官方页**不给** OSWorld／WebArena 等成绩，故站内不写任何基准数字，只留"要谈准确率须查最新榜单"的口径；
jsonc 里非官方的数值一律标"值为示意"。本轮未新增任何图（新增行 mermaid 计数 0），不涉及配色审计。

零互引收口：`14-tool-supply-chain` 速答段补一条同时挂 `23`／`24`（+5/−0）、`19-agent-identity` §六 补一段
同时挂 `14-agent-observability`／`23`／`24`（+10/−0），现算两篇对两条新篇的路径命中由 0 变为各 ≥1；
加上两篇加深时的反向引用，引用 `23-durable-execution` 的文件由 5 篇增至 **9 篇**、引用
`24-human-in-the-loop` 的由 4 篇增至 **7 篇**。图谱侧 `graphs/ai.json` 纯追加 8 条边（156→164，+40/−0，
节点数 75 未增），每条边对应正文里真实存在的一条链接，重复边对现算 0。

配卷吃加深面：`cuse-p09/p10`（坐标空间／截图历史）、`obs-p09/p10`（落到字段／span 不是审计账本），
四题只取本轮新增小节，两宿主各 8→10 题；ai 卷 53 卷、卷内题 429→433、全站 72 卷/574 题，
`papers/ai.json` 428,737→433,211 字节（+75/−1，唯一删除是 `cuse-p01` 题干里残留的英文 "singled out"
换成中文——上轮未复查的英文残留，本轮按字段现算抓到）。四题引文 25/19/56/30 字（≥12 判据），
各卷 recall 小节互不重合、题型各 ≥3 类；三清单按 HEAD 现算，四题题面对全站 771 条全局题与其余
70 卷题干做最长连续汉字段复算最大重合 **6 字**且是提问套语「，按本篇口径」，ASCII 侧只有
`workflow` 8~9 字属字段名本身。

验证：`pnpm verify:docs` 48 项全绿 exit 0、`pnpm build` 776 页；按第二十六轮补记定的"手工前移"动作
对本轮四篇现算 **11 条绝对内链**、去重 5 个目标、MISS 0、带扩展名形状 0；两篇加深笔记的非 mermaid
代码块最宽 72／49 视觉列（≤80）。真机只读复用 4321 上的 preview 进程（未重启未停），先证四条路由
served 与新鲜 dist 的 sha256 逐字节同（`5ca10e5b…`／`c79f4120…`／`4b0fdf6d…`／`cbe7f6e9…`）才驱动：
两页本篇卷各 10 题按序全对、进度串 1/10…10/10、四道新题的小节徽标与 `.np-quote` 引文跟 JSON 逐字一致、
`.is-correct` 数与答案数一致（单选 1、多选 2~3）、超宽 `pre` 0、console 各 0 条。另登一条探针口径
教训：`.np-bar` 在点开作答后即从 DOM 移除，拿它当作用域从第二题起恒选空，作答区断言一律用
`.np-run`；`.np-quote` 只在作答后渲染，答前 grep 必空，别把"答前查不到"读成"没有引文"。

§7 随改两处：L2 行按磁盘现算**订正薄篇口径**（该层未满 80 行的本轮改动前实为七篇，上一轮入口
只点名 13/14/15 三篇，漏了 `12`／`16`／`10`／`11`），并记加深读数；L4 行销掉"零互引"一项，余量改记
`事件溯源` 这条术语缺口。他人未提交的 linux（+21）／python（+19）两篇与 java testcontainers 新篇
全程未 stage；工作区那笔 `stash@{0}: autostash` 非本轮产生、未动。

下一轮最近可取：术语侧 `事件溯源` 在 `ai` 方向现算仍 0 篇命中（`23` 写的是"重放执行模型"四条纪律，
通篇未出现该词，属"机制已成稿、术语未成页"的形状）；深度侧同层薄篇余量 `15-knowledge-base`(65)、
`12-structured-output`(71)、`16-tool-design`(71)、`10-agent-evaluation`(72)、`11-rag-advanced`(76) 五篇；
L3 的沉淀草案仍无实测。
