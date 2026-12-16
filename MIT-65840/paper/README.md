# MIT 6.824 中文讲义配套论文

按[MIT 6.824 中文 GitBook](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/)各讲开头列出的阅读材料整理。共 **8 篇独立论文，另附 1 份教材选读**。下表第二列是中文 Markdown，第三列是可离线打开的英文 PDF。讲义链接与在线来源需要联网。

| GitBook | 中文译文 | 本地原文 | 下载来源 | 选读位置 |
| --- | --- | --- | --- | --- |
| [第 1 讲](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/lecture-01-introduction) | **[MapReduce](translate/mapreduce.md)** | [PDF · 13 页](mapreduce.pdf) | [MIT](https://pdos.csail.mit.edu/6.824/papers/mapreduce.pdf) | §2–4 · 执行、任务重试与备份任务 |
| [第 3 讲](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/lecture-03-gfs) | **[GFS](translate/gfs.md)** | [PDF · 15 页](gfs.pdf) | [MIT](https://pdos.csail.mit.edu/6.824/papers/gfs.pdf) | [§2.7 一致性](translate/gfs.md#s-1-76)、[§3.1 租约](translate/gfs.md#s-1-93)、[§3.3 记录追加](translate/gfs.md#s-1-114) |
| [第 4 讲](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/lecture-04-vmware-ft) | **[VMware FT](translate/vm-ft.md)** | [PDF · 10 页](vm-ft.pdf) | [MIT](https://pdos.csail.mit.edu/6.824/papers/vm-ft.pdf) | [§2.2 输出规则](translate/vm-ft.md#s-2-27)、[§2.3 故障切换](translate/vm-ft.md#s-2-42) |
| [第 6 讲](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/lecture-06-raft1)、[第 7 讲](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/lecture-07-raft2) | **[Raft（扩展版）](translate/raft-extended.md)** | [PDF · 18 页](raft-extended.pdf) | [MIT](https://pdos.csail.mit.edu/6.824/papers/raft-extended.pdf) | [§5 共识算法](translate/raft-extended.md#s-3-46)、[§6 成员变更](translate/raft-extended.md#s-3-144)、[§8 客户端重试与只读请求](translate/raft-extended.md#s-3-179) |
| [第 8 讲](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/lecture-08-zookeeper) | **[ZooKeeper](translate/zookeeper.md)** | [PDF · 14 页](zookeeper.pdf) | [MIT](https://pdos.csail.mit.edu/6.824/papers/zookeeper.pdf) | [§2.2 API](translate/zookeeper.md#s-4-42)、[§2.3 顺序保证](translate/zookeeper.md#s-4-57)、[§2.4 锁和屏障](translate/zookeeper.md#s-4-72) |
| [第 9 讲](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/lecture-09-more-replication-craq) | **[CRAQ](translate/craq.md)** | [PDF · 16 页](craq.pdf) | [USENIX](https://www.usenix.org/legacy/event/usenix09/tech/full_papers/terrace/terrace.pdf) | [§2.3 脏版本读](translate/craq.md#s-5-42)、[§2.4 一致性选择](translate/craq.md#s-5-63) |
| [第 10 讲](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/lecture-10-cloud-replicated-db-aurora) | **[Amazon Aurora](translate/aurora.md)** | [PDF · 12 页](aurora.pdf) | [Amazon Science](https://cdn.amazon.science/dc/2b/4ef2b89649f9a393d37d3e042f4e/amazon-aurora-design-considerations-for-high-throughput-cloud-native-relational-databases.pdf) | [§3 存储层重做](translate/aurora.md#s-6-43)、[§4.1 日志截断点](translate/aurora.md#s-6-77) |
| [第 11 讲](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/lecture-11-cache-consistency-frangipani) | **[Frangipani](translate/thekkath-frangipani.md)** | [PDF · 14 页](thekkath-frangipani.pdf) | [MIT 存档](https://pdos.csail.mit.edu/archive/6.824-2007/papers/thekkath-frangipani.pdf) | [§4 恢复](translate/thekkath-frangipani.md#s-7-73)、[§6 租约过期后的写入](translate/thekkath-frangipani.md#s-7-98) |
| [第 12 讲](https://mit-public-courses-cn-translatio.gitbook.io/mit6-824/lecture-12-distributed-transaction) | **[原子性（教材选读）](translate/atomicity-ch9.md)** | [PDF · 118 页](atomicity-ch9.pdf) | [MIT OCW](https://ocw.mit.edu/courses/res-6-004-principles-of-computer-system-design-an-introduction-spring-2009/atomicity_open_5_0.pdf) | [§9.5.3 两阶段加锁](translate/atomicity-ch9.md#s-8-98)、[§9.6.3 两阶段提交](translate/atomicity-ch9.md#s-8-127) |

## 范围与版本

- 第 6、7 讲使用同一份 Raft 扩展版（2014-05-20），仅存一份。两讲分别指定前五节和第七节以后的内容。译稿也收入原文第六节“集群成员变更”。
- 第 9、10、11 讲的旧 PDF 链接本次均返回 404，分别改用 USENIX、Amazon Science 和 MIT 历年课程存档的论文。选择依据为标题、作者和内容；无法与失效地址逐字节比对。
- 第 12 讲不是论文，配套材料是 Saltzer 和 Kaashoek 的 *Principles of Computer System Design: An Introduction* 第 9 章（Version 5.0）。英文下载保留整章；中文只译讲义指定的 §9.1.5、§9.1.6、§9.5.2、§9.5.3、§9.6.3。原章及节选译文采用 [CC BY-NC-SA 3.0 US](https://creativecommons.org/licenses/by-nc-sa/3.0/us/)。
- 上表按各讲明确指定的原文去重，不包含视频、Lab、文中顺带提到的系统或参考文献中再引用的其他论文。

## 译稿如何使用

MapReduce 复用本地已整理的同版中文译文，调整了图像路径和导航。其余文件从对应 PDF 提取正文，按原文分节。它们是**机器辅助的学习译稿，不是逐句定稿**。摘要、章节名与选定的协议规则、失败条件、重试案例已对照原文另译。其他段落可能有不自然的表达、漏译或术语错误，尤其是复杂长句、数字、否定条件及公式。做实现或引用论文时请对照原文。

原始插图、数据表与图内公式按页裁取并本地引用，图中英文、参考文献题录、作者信息和代码标识符保留原貌。Raft 图 2 和图 13 另附中文规则对照。

除 MapReduce 外，其余译稿使用 [NLLB-200 distilled 600M](https://huggingface.co/facebook/nllb-200-distilled-600M) 和 [OPUS-MT en-zh](https://huggingface.co/Helsinki-NLP/opus-mt-en-zh) 生成初译或复译候选，结合术语校订和关键段落重译。不是 MIT 或各论文作者发布的官方中文版本。英文原件保留各自的版权和许可声明。

## 术语对照

| 原词 | 本组用语 | 在论文中的区别 |
| --- | --- | --- |
| master / primary | 主控节点 / 主副本 | GFS 的主控节点授予租约；持有某个数据块租约的主副本为该块的修改排定顺序。 |
| consistent / defined | 一致 / 已定义 | 在 GFS 中，各副本读到的内容相同，不一定意味着它们完整对应某一次写入。 |
| leader / follower / candidate / term | 领导者 / 跟随者 / 候选者 / 任期 | Raft 用任期号辨认过期请求；任期长短并不固定。 |
| committed / applied | 已提交 / 已应用 | 日志条目已经提交，不等于状态机已执行它，也不等于客户端已收到答复。 |
| at least once / exactly once | 至少一次 / 恰好一次 | 重试可能带来重复操作；Raft §8 用请求序列号和已保存的响应处理这类情况。 |
| watch / ephemeral znode | 监听 / 临时节点 | ZooKeeper 的监听用来通知变化；临时节点的生命周期与会话绑定。 |
| clean / dirty | 干净版本 / 脏版本 | CRAQ 中，读到脏版本时，在强一致模式下应向链尾查询已提交的版本号。 |
| lease | 租约 | Frangipani §6 区分客户端检查租约与存储端拒收过期写请求。后者是原论文讨论的改进方案。 |
| VCL / VDL | 卷完整位置 / 卷持久化位置 | Aurora 中日志连续到达 1007，若最近可截断的一致性点是 1000，则恢复时只保留到 1000。 |
| 2PL / 2PC | 两阶段加锁 / 两阶段提交 | 前者约束怎样获得与释放锁；后者协调各参与者共同提交或中止。 |

<details>
<summary>核对版本：原始 PDF 的 SHA-256</summary>

```text
9cfef3ef1b8fe1a1b66c7221f56c2eeca0b15d6608ea68b0c85a38bfbffd8ce5  mapreduce.pdf
1728013d8b50cf875a41d480acb16b112fda9513500c391caa2c8951acdf3329  gfs.pdf
f9da1a709d98d69c850e94c02952d95958585d4287b020f0c19626f4cafc79c5  vm-ft.pdf
5a5c679b6a7c88007faeff8c3eef19a77e9e5caa8bd7390922584fe8ecf0ce1f  raft-extended.pdf
743d56888f7b698cf4d0a86a4538793bbbf3c94c8e21d5c27dc34369d56102a0  zookeeper.pdf
43b0c05d694d602dbf6e085d8a3e91a4aa7fc1d7a55945b3bc97c68203d37df6  craq.pdf
ec3688a76e96c94bbac956980adc2291654d9f9d81e6f10597a1a45844c8f761  aurora.pdf
55451a1a44a93608f6ed2bd78e5f372d68e60e0b5b4dee1776afc7e38cc86cd0  thekkath-frangipani.pdf
4d792cb233b2f5a4676d80b75abdda74f3fe4c956e4769fee433f27bfe4c75ed  atomicity-ch9.pdf
```

</details>
