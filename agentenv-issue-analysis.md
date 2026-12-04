# AgentENV 近期 Issue 与 v0.3.0 分析

截至 2026 年 12 月 3 日，AgentENV 最明确的版本主线是 v0.3.0 的 SQL 元数据改造。近一个月合入主干的改动集中在存储 I/O、快照效率和多节点集群的稳定性。分析覆盖 11 月 1 日至 12 月 3 日新建的 43 条公开 issue，统计时有 20 条仍开放，并对照了相关 PR 和发布记录。 [近期 Issues](https://github.com/kvcache-ai/AgentENV/issues?q=is%3Aissue+created%3A2026-11-01..2026-12-03) · [发布记录](https://github.com/kvcache-ai/AgentENV/releases)

## 版本状态

| 版本 | 截至 2026 年 12 月 3 日的状态 |
| --- | --- |
| **v0.2.6** | 11 月 29 日发布，是 GitHub 标记的最新稳定版。 [发布说明](https://github.com/kvcache-ai/AgentENV/releases/tag/v0.2.6) |
| **v0.3.0-beta.1** | 在准备中。#609 的目标是把 `v0.3.0-rc.1` 集成分支合入 `main`，为这个预发布版本做准备。该 PR 仍处于开放状态。 [PR #609](https://github.com/kvcache-ai/AgentENV/pull/609) |
| **v0.3.0 正式版** | 尚待发布。目前公开证据最明确的是首个 beta 的改动范围。 [发布记录](https://github.com/kvcache-ai/AgentENV/releases) |

## 近期开发重点

### 高密度沙箱的存储和快照性能

- **提高单机 I/O 效率。** 主干已合入 ublk 队列和内存占用优化，以及 OverlayBD 的并发读写改进。面向支持相关内核特性的 ublk 零拷贝实现仍在 PR 阶段。 [主干提交](https://github.com/kvcache-ai/AgentENV/commit/5e940708ad82d5ae07a23b423bce479deaca0023) · [零拷贝 PR #591](https://github.com/kvcache-ai/AgentENV/pull/591)
- **控制批量暂停的尾延迟和本地磁盘占用。** #506 描述了大量沙箱同时到期暂停时集中写入内存快照的问题。#525 提议把长期运行沙箱写入的冷数据块下沉到远端存储，降低可写层对本地盘的占用。 [批量暂停 #506](https://github.com/kvcache-ai/AgentENV/issues/506) · [冷数据下沉 #525](https://github.com/kvcache-ai/AgentENV/issues/525)
- **优化跨节点恢复的数据读取顺序。** 维护者在 #504 确认，现有 ublk + OverlayBD 已支持跨节点按需读取内存快照。实现默认开启后台下载，也可配置启动工作集预取，以减少启动时从远端逐页读取的等待。 [维护者回复](https://github.com/kvcache-ai/AgentENV/issues/504#issuecomment-6812355154)

### 多节点集群的故障隔离和可观测性

v0.2.5 已支持基于 Kubernetes Lease 的 Scheduler 高可用。v0.2.6 加入了排空在途 RPC 后再释放 leader lease 的改动、Gateway 在个别节点超时后的部分列表返回，以及沙箱 Guest 指标的 Prometheus 导出。开放的 #505 和 #596 关注 Gateway 路由缓存，希望减少数据面请求重复查询 Scheduler 或 Redis 的开销。 [v0.2.5](https://github.com/kvcache-ai/AgentENV/releases/tag/v0.2.5) · [v0.2.6](https://github.com/kvcache-ai/AgentENV/releases/tag/v0.2.6) · [路由缓存设计 #505](https://github.com/kvcache-ai/AgentENV/issues/505) · [TTL 缓存 PR #596](https://github.com/kvcache-ai/AgentENV/pull/596)

### E2B 兼容和镜像工作流

v0.2.6 的 `aenv compose up` 支持构建服务，拉取的 OCI 镜像也可以发布到共享仓库供各节点使用。主干已合入 E2B 兼容的暂停保留期。 [v0.2.6](https://github.com/kvcache-ai/AgentENV/releases/tag/v0.2.6) · [E2B 兼容矩阵 #5](https://github.com/kvcache-ai/AgentENV/issues/5) · [暂停保留期 #597](https://github.com/kvcache-ai/AgentENV/pull/597)

## 从 Issue 还原 v0.3.0 的开发范围

#360 是 SQL 快照目录与资源生命周期的总设计。#361–#365 的正文均注明已按集成分支上的实现更新，#609 把这些设计和相关改动放进了首个 beta 的合并范围。 [设计总览 #360](https://github.com/kvcache-ai/AgentENV/issues/360) · [集成 PR #609](https://github.com/kvcache-ai/AgentENV/pull/609)

1. **统一 SQL 元数据。** 快照、模板、卷、镜像标签、构建任务及共享层引用由 SQL 管理。别名、租约和资源引用可以通过事务一起更新。磁盘层和内存快照等数据继续存放在 OSS 或共享文件系统。单节点默认内置 SQLite，多节点共享 PostgreSQL，可直接连接或通过独立元数据服务访问。 [数据模型 #361](https://github.com/kvcache-ai/AgentENV/issues/361) · [部署文档](https://github.com/kvcache-ai/AgentENV/blob/v0.3.0-rc.1/docs/src/deployment/snapshot-metadata.md)
2. **保护活跃引用并回收底层数据。** 运行或暂停中的沙箱仍在使用某份快照时，引用记录会保护其数据层，节点重启后也会核对这些记录。删除快照会先释放别名，受管理的数据层在引用释放后才可回收。这回应了 #364 中删除快照后底层数据仍持续占用存储的反馈。 [引用保护 #362](https://github.com/kvcache-ai/AgentENV/issues/362) · [垃圾回收 #364](https://github.com/kvcache-ai/AgentENV/issues/364)
3. **增加本地快照和按需发布。** 创建时可选 `local` 或 `distributed`。本地快照绑定创建它的服务进程，需要用它启动新沙箱时，可调用 `promote` 发布到共享仓库。发布可以重复调用，无需重新暂停或捕获原沙箱。 [集成 PR #609](https://github.com/kvcache-ai/AgentENV/pull/609) · [快照文档](https://github.com/kvcache-ai/AgentENV/blob/v0.3.0-rc.1/docs/src/concepts/snapshots/create.md)
4. **分开模板构建和发布。** 构建任务用 SQL `build_jobs` 记录，模板发布后别名才可解析。#609 的测试覆盖了构建等待时按别名查询返回 `404`，对应 #546 中客户端把构建中的模板误判为可用的问题。 [模板问题 #546](https://github.com/kvcache-ai/AgentENV/issues/546) · [PR 改动](https://github.com/kvcache-ai/AgentENV/pull/609/files)
5. **提供 v0.2.x 的离线迁移路径。** 这是现有部署影响最大的变化。升级需要先处理旧节点上的暂停沙箱并停止旧写入，再迁移数据库结构、离线导入旧快照目录。#609 将相关命令统一到 `server db`、`server metadata serve` 和 `server snapshot`。 [旧数据迁移 #363](https://github.com/kvcache-ai/AgentENV/issues/363) · [数据库迁移 #365](https://github.com/kvcache-ai/AgentENV/issues/365) · [部署文档](https://github.com/kvcache-ai/AgentENV/blob/v0.3.0-rc.1/docs/src/deployment/snapshot-metadata.md)
6. **改进集群路由和运行时运维。** #609 包含 Gateway 和运行节点通过 HTTP `CONNECT` 转发原始 TCP、Gateway 节点排空状态和快照路由指标、Scheduler API Key 鉴权，以及运行时重启恢复和孤立本地卷清理。 [集成 PR #609](https://github.com/kvcache-ai/AgentENV/pull/609)

## 后续设计与实验

- **多租户。** #603 是基于 v0.3.0 SQL 元数据的 RFC。第一阶段面向共享集群的内部团队，设计团队 API Key、资源归属和模板命名空间。集群级配额和更强的网络隔离列在后续阶段。 [原始需求 #10](https://github.com/kvcache-ai/AgentENV/issues/10) · [多租户 RFC #603](https://github.com/kvcache-ai/AgentENV/issues/603)
- **QEMU 后端。** #544 是基于 v0.3.0 集成分支的实验草稿，先验证 Linux 和 Windows 沙箱的冷启动等能力。GPU 和 macOS 属于更广的后端扩展提案。 [QEMU 草稿 #544](https://github.com/kvcache-ai/AgentENV/pull/544) · [扩展提案 #390](https://github.com/kvcache-ai/AgentENV/issues/390) · [冷启动方案 #520](https://github.com/kvcache-ai/AgentENV/issues/520)
- **无中断节点升级。** #440 单独跟踪如何在节点进程升级期间继续运行沙箱，仍处于设计阶段。 [在线升级提案 #440](https://github.com/kvcache-ai/AgentENV/issues/440)
