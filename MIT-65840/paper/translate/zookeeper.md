# ZooKeeper：互联网规模系统的无等待协调服务

*ZooKeeper: Wait-free coordination for Internet-scale systems*  
Patrick Hunt、Mahadev Konar · Yahoo! Grid；Flavio P. Junqueira、Benjamin Reed · Yahoo! Research

## 目录

[1 引言](#s-4-5) · [2 ZooKeeper 服务](#s-4-23) · [3 ZooKeeper 的应用](#s-4-120) · [4 ZooKeeper 的实现](#s-4-135) · [5 评估](#s-4-167) · [6 相关工作](#s-4-211) · [7 结论](#s-4-221) · [致谢](#s-4-225) · [参考文献](#s-4-227)

## 摘要

本文介绍 ZooKeeper，一种协调分布式应用进程的服务。作为关键基础设施的一部分，ZooKeeper 的目标是提供一个简单、高性能的内核，让客户端在此基础上组合出更复杂的协调原语。它把群组消息传递、共享寄存器和分布式锁服务的部分机制结合起来，形成一个逻辑上集中、由多个副本实现的服务。它的接口既具有共享寄存器的无等待特性，又提供类似分布式文件系统缓存失效通知的事件驱动机制，因而简单而强大。

这样的接口也为高性能实现创造了条件。除了无等待，ZooKeeper 还保证按先进先出（FIFO）的顺序执行同一客户端发出的请求，并保证所有改变 ZooKeeper 状态的请求都具有线性一致性。基于这些选择，我们能以流水线方式高效处理请求，由本地服务器直接响应读请求。实验表明，在目标负载下（读写比从 2∶1 到 100∶1），ZooKeeper 每秒能处理数万到数十万笔事务。因此，客户端应用可以频繁使用这项服务。

<a id="s-4-5"></a>

## 1 引言

大规模分布式应用需要多种形式的协调。配置就是最基本的一种。最简单的配置不过是一张供系统进程使用的运行参数表；更复杂的系统还会动态调整配置参数。群组成员管理和领导者选举在分布式系统中也很常见：一个进程经常需要知道，还有哪些进程活着，它们各自负责什么。锁则是一种强大的协调原语，可以让进程以互斥方式访问关键资源。

协调的一个方法是为各个不同协调需求开发服务。例如，Amazon 简单排队服务 3 特别关注排队。其他服务专门用于领导者选举和配置.（二）。实现更强大的原语的服务可以用于实现更低强大的服务。例如，Chubby 是一个具有强大的同步保障的锁定服务。锁可以用于领导者选举，团体成员等。 〔原文引注：[3]、[25]、[27]、[6]〕

在设计我们的协调服务时，我们离开了在服务器侧实施特定的原语，而我们选择了暴露一个 API，让应用程序开发人员实现自己的原语。这种选择导致了实现协调内核，它可以实现新的原语性，而无需对服务核心进行更改。这种方法可以使多种形式的协调适应应用程序的要求，而不是限制开发人员使用固定的原语程序。

在设计 ZooKeeper 的 API 时，我们避开了锁这类阻塞式原语。阻断协调服务原语的原因可能是其他问题，缓慢或故障的客户端对更快的客户端的性能产生负面影响。如果处理请求取决于其他客户端的响应和检测故障，则服务本身的实施变得更加复杂。我们的系统，ZooKeeper，因此，执行一个 API，操作简单的无等待数据对象，按文件系统中的等级排列。实际上，ZooKeeper API 类似于任何其他文件系统的 API，只看了 API 签名，ZooKeeper 似乎是无锁方法的 Chubby，开放和关闭。然而，实施无等待数据对象，使 ZooKeeper 与基于阻止锁等原语的系统显著地区别。虽然无等待性质对于性能和容错性很重要，但对于协调性来说并不够。我们还必须提供订单保证。特别是，我们发现，确保 FIFO 客户端对所有操作的订单和可线性化写单，使得服务能够有效地实现，并且足以实现我们应用程序所感兴趣的协调原语。事实上，我们可以通过我们的 API 实现任何数量的进程的共识，根据 Herlihy 的层次结构，ZooKeeper 实现了一个普遍的对象。 〔原文引注：[14]〕

ZooKeeper 服务包括使用复制服务器的服务器组，以实现高可用性和性能。它的高性能使得包括大量过程的应用程序能够使用这种协调核来管理协调的所有方面。我们用简单的流水线架构实现了 ZooKeeper。即使同时有数百乃至数千个在途请求，系统依然能保持较低的延迟。这种管道自然可以从单个客户端进行 FIFO 顺序的运营。确保 FIFO 客户端订单使客户端能够异步提交操作。在非同步操作中，客户端可以同时进行多次未完成的操作。例如，当一个新客户端成为领导者，并且必须操纵元数据并根据此更新时，这种功能是理想的。没有多次未完成操作的可能性，初始化时间可以是秒次，而不是次次。

为了确保更新操作能够实现线性化，我们实施了基于领导的原子广播协议，称为 Zab。然而，一个典型的 ZooKeeper 应用程序的工作负载由读操作主导，因此扩展读取吞吐量成为理想的。在 ZooKeeper 中，服务器在本地处理读操作，我们不使用 Zab 为这些操作建立全序。 〔原文引注：[23]、[24]〕

客户端面收集数据是提高读数表现的重要方法。例如，一个过程可以缓存当前领导者的识别器，而不是每次需要了解领导者时检查 ZooKeeper。ZooKeeper 使用监听机制，使客户端可以缓存数据，而不需要直接管理客户端缓存。通过此机制，客户端可以查看给定的数据对象的更新，并在更新时收到通知。查比直接管理客户端缓存。它会阻止更新，使所有客户端的缓存无效。根据这个设计，如果这些客户端中的任何一个缓慢或有缺陷，更新会延迟。查比利用租约来阻止一个错误的客户端无限期地封锁系统。然而，租约只限制了缓慢或缺陷的客户端的影响，而 ZooKeeper 监听完全避免了这个问题。

本文讨论了我们设计和实施的 ZooKeeper。ZooKeeper 只对写操作保证线性一致性，但我们依然可以用它实现应用需要的全部协调原语。为了验证我们的方法，我们展示了如何与 ZooKeeper 实现一些协调原语的方法。

总结来说，我们在本文中的主要贡献是：

- 协调核：我们建议在分布式系统中使用无阻协调服务，提供放松的一致性保障。我们特别描述了我们设计并实施了协调核心，我们在许多关键应用中使用了这些技术来实施各种协调技术。

- 协调配方：我们展示了如何使用 ZooKeeper 构建更高水平的协调原语，甚至是阻断和强有力的一致的原语，这些操作通常用于分布式应用。协调实践：我们介绍自己使用 ZooKeeper 的几种方式，并评估它的性能。

<a id="s-4-23"></a>

## 2 ZooKeeper 服务

客户端通过客户端 API 向 ZooKeeper 提交请求，使用 ZooKeeper 客户端库。除了通过客户端 API 暴露 ZooKeeper 服务界面外，客户端库还管理客户端和 ZooKeeper 服务器之间的网络连接。

在此节中，我们首先提供了高层次的 ZooKeeper 服务。我们讨论客户端使用的 API 与 ZooKeeper 进行互动。

术语。本文用“客户端”指使用 ZooKeeper 服务的一方，以“服务器”指提供 ZooKeeper 服务的进程，以 `znode` 指内存中的一个数据节点。这些节点组织在分层的命名空间中，称为数据树。我们还使用更新和写入来指任何修改数据树状态的操作。客户端在连接到 ZooKeeper 时建立一个会议，并获得一个通过该会议处理器发出请求。

<a id="s-4-27"></a>

### 2.1 服务概览

ZooKeeper 向客户端提供一组按层次化命名空间组织的数据节点（znode）。层次结构中的每个 znode 都是一个数据对象，客户端通过 ZooKeeper API 操作它。文件系统普遍采用这种命名空间。用户熟悉这套抽象，用它也能更好地组织应用元数据。我们采用标准的 UNIX 文件路径写法来指代某个 znode。例如，`/A/B/C` 表示节点 C 的路径，其中 B 是 C 的父节点，A 是 B 的父节点。所有 znode 都能存储数据；除临时节点外，所有 znode 都可以拥有子节点。

![ZooKeeper · 图 1](assets/zookeeper/p03-031.png)

**图 1**　ZooKeeper 层次化命名空间示意图。

客户端可以创建两种 znode：

- **普通节点（regular）**：由客户端显式创建并显式删除。

- **临时节点（ephemeral）**：客户端可以主动删除它，也可以让系统在创建它的会话结束时自动删除。无论会话是主动结束还是因故障终止，都适用这条规则。

此外，客户端创建 znode 时还可以设置顺序标志（sequential）。如果设置了该标志，ZooKeeper 就把一个单调递增计数器的值追加到节点名末尾。设新节点为 n，父节点为 p，那么 n 的序号绝不会小于此前在 p 下创建过的任何顺序节点名称中的序号。

ZooKeeper 实现了监听（`watch`）机制，让客户端无须轮询就能及时收到变更通知。设置 `watch` 标志的读操作和普通读操作一样完成，只是服务器还承诺：一旦本次读取所返回的信息发生变化，就通知客户端。监听是与会话关联的**一次性触发器**，触发一次或会话关闭后即被注销。监听只说明发生了变化，不携带变化的具体内容。例如，客户端先发出 `getData("/foo", true)`，随后 `/foo` 被连续修改两次。客户端只会收到一个监听事件，告知它 `/foo` 的数据已经变化。连接丢失等会话事件也会传递给监听回调，让客户端知道监听事件可能延迟到达。

**数据模型。** 可以把 ZooKeeper 看作一个接口精简、每次只能整体读写数据的文件系统，也可以看作一张键具有层次结构的键值表。层次化命名空间方便我们给不同应用分配各自的子树，并分别设置访问权限。我们还利用目录的概念在客户端构建更高级的原语，详见 §2.4。

不同于文件系统中的文件，znode 并非为了存放一般数据而设计。它们与客户端应用中的抽象对象相对应，通常保存协调所需的元数据。例如图 1 中有两棵子树，一棵属于应用 1（`/app1`），另一棵属于应用 2（`/app2`）。应用 1 的子树实现了一个简单的群组成员管理协议：每个客户端进程 pᵢ 都在 `/app1` 下创建一个节点 `p_i`。只要进程还在运行，该节点就会一直存在。

虽然 znode 不面向通用数据存储，ZooKeeper 仍允许客户端存放少量信息，作为分布式计算中的元数据或配置。例如，在使用领导者的应用中，刚启动的应用服务器需要知道哪台服务器是当前领导者。为此，可以让现任领导者把这一信息写入 znode 命名空间中一个约定好的位置。每个 znode 还带有时间戳和版本计数器等元数据，客户端可以用它们跟踪节点变化，或者依据版本号执行条件更新。

**会话（session）。** 客户端连接到 ZooKeeper 后发起会话。每个会话都设有超时时间。如果超过这段时间仍没有从某个会话收到任何消息，ZooKeeper 就判定相应客户端发生了故障。客户端显式关闭会话句柄，或 ZooKeeper 判定客户端失效，都会结束会话。在会话内，客户端会观察到一系列反映其操作执行情况的状态变化。会话机制使客户端能够在同一组 ZooKeeper 服务器之间透明地切换，换一台服务器并不意味着原来的会话就结束了。

<a id="s-4-42"></a>

### 2.2 客户端 API

下面列出与本文有关的部分 ZooKeeper API，并简要说明每种请求的语义。

- `create(path, data, flags)`：创建路径名为 `path` 的 znode，把 `data[]` 存入其中，返回新 znode 的名称。客户端可以通过 `flags` 选择普通节点或临时节点，也可以设置顺序标志。

- `delete(path, version)`：仅当 `path` 所指的 znode 版本符合预期时，才将其删除。

- `exists(path, watch)`：若路径名为 `path` 的 znode 存在，返回 `true`；否则返回 `false`。客户端可以通过 `watch` 标志在该 znode 上设置监听。

- `getData(path, watch)`：返回 znode 的数据与元数据，例如版本信息。和 `exists` 一样，客户端也可以设置监听。与 `exists` 不同，如果 znode 不存在，ZooKeeper 不会为它设置监听。

- `setData(path, data, version)`：只有当给定的版本号与 znode 当前版本一致时，才把 `data[]` 写入 `path` 对应的 znode。

- `getChildren(path, watch)`：返回该 znode 所有子节点的名称集合。

- `sync(path)`：等待操作开始时尚未完成的所有更新都传播到客户端所连接的服务器。当前实现忽略 `path` 参数。

所有方法均通过 API 可获得同步和异步版本。应用程序需要执行一个 ZooKeeper 操作时使用同步 API，并且没有同时执行任务，因此它会进行必要的 ZooKeeper 调用和阻止。然而，异步 API 使应用程序可以同时执行多个出色的 ZooKeeper 操作和其他任务。ZooKeeper 客户端保证，每个操作的相应回调是按顺序调用的。

请注意，ZooKeeper 没有使用手柄访问 `znode`。每个请求都包含运行的 `znode` 的全部路径。这种选择不仅简化了 API（没有开放或关闭的方法）并且还消除了服务器需要维护的额外状态。

每种更新方法都采用预期版本号码，从而可实现条件更新。如果 `znode` 的实际版本号码不符合预期版本号码，则更新失败，出现了意外的版本错误。如果版本号为 −1，它不会进行版本检查。

<a id="s-4-57"></a>

### 2.3 ZooKeeper 提供的保证

ZooKeeper 提供两项基本的顺序保证：

- **写操作具有线性一致性**：所有更新 ZooKeeper 状态的请求均可串行化，并且保持实际发生的先后关系。

- **同一客户端按 FIFO 顺序执行**：给定客户端发出的所有请求，都按该客户端的发送顺序执行。

这里的线性一致性与 Herlihy [15] 最初给出的定义略有不同，我们称之为 A-linearizability（异步线性一致性）。在 Herlihy 原来的定义中，一个客户端就是一个线程，同一时刻只能有一个尚未完成的操作。我们的定义允许一个客户端同时发出多个操作。因此，我们既可以不保证这些未完成操作之间的顺序，也可以保证先进先出。我们选择后者。值得注意的是，满足异步线性一致性的系统也满足线性一致性，所以适用于线性一致对象的结论同样适用于异步线性一致对象。由于只有更新请求需要满足异步线性一致性，ZooKeeper 可以让每个副本在本地处理读请求。这样，随着服务器数量增加，服务的读处理能力就能线性扩展。

为了说明这两项保证如何配合，设想这样一个场景：系统里有多个进程，它们选出一个领导者来指挥工作进程。新领导者接管系统后，需要修改大量配置参数，全部改完再通知其他进程。这里有两个重要要求：

- 当新领导者开始修改配置时，其他进程不能开始使用正在修改的配置。

- 如果新领导者在完成全部更新前就崩溃了，其他进程也不能使用只改了一部分的配置。

请注意，像 Chubby 提供的分布式锁可以帮助满足第一项要求，却不足以满足第二项。使用 ZooKeeper 时，新领导者可以指定一个路径作为 `ready` 节点，其他进程只有在该节点存在时才使用配置。修改配置的顺序是：删除 `ready`、更新各个配置节点、重新创建 `ready`。这些请求可以异步发出，形成流水线。单次修改的延迟约为 2 毫秒，如果逐一发出请求，更新 5,000 个不同的 znode 要花 10 秒；异步发出则不到 1 秒。根据顺序保证，一个进程如果看到了重新创建的 `ready`，就必然也能看到新领导者对配置所做的全部修改。如果新领导者在创建 `ready` 前崩溃，其他进程就知道配置尚未就绪，因而不会使用它。

上面的方案还有一个问题：某个进程在新领导者开始修改之前就看见 `ready` 存在，等它开始读取配置时，修改已经在进行了，怎么办？这要靠通知的顺序保证来解决。如果客户端正在监听某项变化，它会先看到通知事件，然后才会看到变化后的系统状态。因此，只要进程读取 `ready` 时同时请求监听该节点的变化，就一定能在读到任何新配置之前，先收到 `ready` 发生变化的通知。

客户端在 ZooKeeper 之外另有通信渠道时，还可能碰到一个问题。假设 A、B 两个客户端在 ZooKeeper 中共享一份配置，彼此还有一条通信通道。A 修改了 ZooKeeper 里的配置，再通过这条通道通知 B。B 自然会期望重新读取配置时能看到修改。但如果 B 连接的副本比 A 的稍有滞后，B 就有可能读不到新配置。根据前面的保证，B 在重新读取前可以先发出一次写请求，确保自己看到最新信息。为了更高效地处理这种情况，ZooKeeper 提供了 `sync` 请求。先执行 `sync` 再读取，就构成一次“慢读”。`sync` 使服务器在处理读请求前先应用所有待处理的写请求，却不必付出一次完整写操作的代价。其思路类似于 ISIS 的 `flush` 原语 [5]。

ZooKeeper 还提供以下两项活性和持久性保证。第一，只要多数服务器处于运行状态且彼此能够通信，服务就可用。第二，只要 ZooKeeper 已对某项修改请求返回成功，那么无论随后发生多少次故障，只要最终能恢复到法定数量的服务器，该修改就会一直保留。

<a id="s-4-72"></a>

### 2.4 协调原语示例

在这个节中，我们展示如何使用 ZooKeeper API 实现更强大的原语。对于这些更强大的原语，ZooKeeper 服务什么都不知道，因为它们完全在客户端上使用了 ZooKeeper 客户端 API。一些常见的原语概念，如组成员和配置管理，也可以免受等待。其他情况下，如约会，客户端需要等待事件。尽管 ZooKeeper 是无需等待的，但我们可以使用 ZooKeeper 实现有效的阻断原语。ZooKeeper 的顺序保证便于推断系统状态，监听则让客户端能高效地等待。

配置管理 ZooKeeper 可用于在分布式应用程序中实现动态配置。在最简单的形式中，配置存储在 `znode`，zc 中。过程始于 zc 的全路径名称。启动过程通过读取 zc，监听标志设置为 `true`，来获得其配置。如果 zc 中的配置更新，将通知进程并读取新的配置，再次将监听标志设置为 `true`。

需要注意的是，在这个方案中，就像大多数使用监听的其他方案一样，监听都用于确保一个过程具有最新的信息。例如，如果一个观察 zc 的过程被通知 zc 的变化，然后它才能发出 zc 的读操作之前，zc 还有三个更改，则该过程不会接收三个更大的通知事件。这不会影响过程的行为，因为这三件事只会让过程知道它已经知道的东西：它对 zc 的信息是过时的。

有时在分布式系统中会聚，最终系统配置的外观并不总能先验地清楚。例如，客户端可能想启动一个主流程和几个工人流程，但启动流程由一个安排器完成，因此客户端无法提前知道地址和端口等信息，它可以给工人流程连接到主流程。我们用 ZooKeeper 来处理这个情况，使用一个约会节点，zr，这是客户端创建的节点。客户端通过 zr 的全路径名称作为主和工人进程的启动参数。机器启动时，它将 zr 填写以其使用的地址和端口的信息。工人开始时，他们会用监听来读取 ZR。如果 zr 尚未填写，员工等待在 zr 更新时得到通知。如果 zr 是一个短暂的节点，主管和工作者进程可以观察到 zr 删除并在客户端结束时自行清理。

群组成员管理。我们利用临时节点实现群组成员管理。具体来说，我们使用的是，短暂的节点允许我们看到创建节点的会议状态。我们首先指定一个 `znode`，zg 来代表组。当一个过程组成员开始时，它在 zg 下创建一个短暂的儿童 `znode`。如果每个进程具有独特的名称或标识符，那么该名称将被使用为子 `znode` 的名称；否则，该过程会创建一个具有 `SEQUENTIAL` 标志的 `znode`，以获得独特的名称分配。过程可能将过程信息放入儿童的数据中，例如，该过程所使用的地址和端口。

在 zg 下的儿童 `znode` 之后，过程正常开始。它不需要做任何其他事情。如果过程失败或结束，则在 zg 下表示的 `znode` 将自动删除。

过程可以通过简单地列出 zg 的孩子来获取群体信息。如果一个进程希望监测组成员的变化，该进程可以设置观察标志为 `true`，并在收到变化通知时更新组信息（总是设置观察标志为 truth）。

简单的锁虽然 ZooKeeper 不是锁服务，但可以用于实现锁。使用 ZooKeeper 的应用程序通常使用根据其需求的同步原语化，例如上述。在这里，我们展示了如何使用 ZooKeeper 实现锁，以证明它可以实现各种一般同步原语。

最简单的锁定实现使用了锁定文件。锁由一个 `znode` 代表。为了获得锁，客户端试图使用 `EPHEMERAL` 标志创建指定的 `znode`。如果创建成功，客户端将锁定。否则，客户端可以读取 `znode`，并使用当届领导者死亡时通知的监听旗帜。客户端将锁释放，当它死亡或明确删除 `znode`。其他客户端在等待锁的尝试再次获得锁，一旦他们观察到 `znode` 被删除。

虽然这个简单的锁定协议是有效的，但它确实存在一些问题。首先，它受到群体影响。如果有很多客户端等待购买锁，他们都会争夺锁，即使只有一个客户端可以购买锁。另外，它只能实现独家锁定。下面的两个原语方法表明，如何克服这两个问题。

简单的锁，没有惊群效应. 我们定义了一个锁号，以实现这样的锁。直觉上我们安排了所有要求锁的客户端每个客户端都按到门的要求拿到锁。因此，希望获得锁的客户端做以下事情：

**加锁**

```text
1 n = create(l + "/lock-", EPHEMERAL|SEQUENTIAL)
2 C = getChildren(l, false)
3 if n is lowest znode in C, exit
4 p = znode in C ordered just before n
5 if exists(p, true) wait for watch event
6 goto 2
```

**解锁**

```text
1 delete(n)
```

在锁定的第 1 行中使用 `SEQUENTIAL` 标志，指令客户端试图获得锁在所有其他尝试上。如果客户端的 `znode` 在线 3 上有最低序列号，客户端将锁定。否则，客户端等待在客户端的 `znode` 之前删除了锁定的 `znode`，或者将收到锁定。通过只观察客户端的 `znode` 之前的 `znode`，我们避免惊群效应，只唤醒一个过程当锁释放或锁请求被放弃。客户端看到的线路一旦消失，客户端必须检查它是否现在持有锁。（前一次锁定请求可能已被放弃，并且有一个小序列号的 `znode` 还在等待或持有锁。

释放锁是删除代表锁请求的 `znode` n 的简单。通过使用创建时的 `EPHEMERAL` 标志，故障过程会自动清理任何锁定请求或释放可能存在的锁。

总结来说，这种锁定制度具有以下优势：

**1.** 移除一个 `znode` 只会使一个客户端醒来，因为每个 `znode` 正是另一个客户端观察，所以我们没有惊群效应；

**2.** 没有投票或时间限制；

**3.** 由于采用了这种锁实现，只要浏览 ZooKeeper 中的数据，就能了解锁的争用程度、强制解除锁，以及排查与加锁有关的问题。

读写锁为了实现读写锁，我们稍微改变锁定程序，并设置单独的读写锁和写写锁程序。释放锁的步骤与全局锁的做法相同。

**写锁**

```text
1 n = create(l + "/write-", EPHEMERAL|SEQUENTIAL)
2 C = getChildren(l, false)
3 if n is lowest znode in C, exit
4 p = znode in C ordered just before n
5 if exists(p, true) wait for event
6 goto 2
```

**读锁**

```text
1 n = create(l + "/read-", EPHEMERAL|SEQUENTIAL)
2 C = getChildren(l, false)
3 if no write znodes lower than n in C, exit
4 p = write znode in C ordered just before n
5 if exists(p, true) wait for event
6 goto 3
```

这种锁定程序与之前的锁定略有不同。字锁只在命名上不同。由于读锁可以被共享，所以 3 和 4 行略有不同，因为只有早期的写锁 `znode` 阻止客户端获得读锁。我们可能会出现一个惊群效应，当有几个客户端在等待读取锁时，并被通知当删除了下列序号的写入- `znode`；实际上，这是一个理想的行为，所有这些读取客户端都应该释放，因为他们现在可能拥有锁。

双屏障双屏障使客户端能够同步计算的开始和结束。加入屏障的进程数达到规定阈值后，各进程就开始计算，并在完成计算后离开屏障。在 ZooKeeper 中，我们用一个记为 b 的 `znode` 表示屏障。每个过程 p 通过创建一个 `znode` 作为 b 的孩子登录时注册 b，而不注册删除了孩子时准备离开。当 b 的子节点数超过屏障阈值时，进程就可以进入屏障。过程可以离开障碍，当所有过程都将其孩子移除。我们使用监听有效地等待进入和出口条件满足。为了进入屏障，各进程监听 b 下名为 ready 的子节点是否存在。使子节点数超过阈值的那个进程负责创建 ready。为了离开，过程观察一个特定的孩子消失，检查出口条件只有在此时，`znode` 已被移除。

<a id="s-4-120"></a>

## 3 ZooKeeper 的应用

下面介绍几个使用 ZooKeeper 的应用，并简要说明它们如何使用这一服务。我们将每一个例子的原语用大写。

搜索引擎的重要组成部分是搜索服务搜索，雅虎搜索数十亿份网页文件。随机服务（FS）是雅虎爬虫的一部分，目前正在生产中。基本上，它具有指挥页面搜索过程的主流程。母版主提供取货器配置，并写回信息告知他们的状况和健康。对 FS 来说，使用 ZooKeeper 的主要好处是能够从主节点故障中恢复，在出现故障时仍能保证可用，并让客户端与服务器解耦。客户端只需从 ZooKeeper 读取状态，就可以把请求发给健康的服务器。因此，FS 主要使用 ZooKeeper 来管理配置元数据，尽管它还使用 ZooKeeper 来选举主任（领导选举）。

![ZooKeeper · 图 2](assets/zookeeper/p07-123.png)

**图 2**　接送服务器的一个 ZK 服务器的工作量。每个点都代表一个秒钟的样本。

图 2 显示了 FS 使用的 ZooKeeper 服务器在三天的时间内进行读写流量。为了生成这个图表，我们计算了该时期每秒的操作数，每个点都与该秒中的操作数相匹配。我们发现，读取流量比写入流量要高得多。在速度超过每秒 1000 次时，读操作：写成比率在 10:1 至 100:1 之间。在此工作负载中，读操作是 `getData`（），`getChildren`（），并且存在（），在越来越多的顺序中。

卡塔卡塔是分布式索引器，用于协调的 ZooKeeper，它是一个非 Yahoo！应用程序的例子。卡塔使用碎片分开索引工作。一个主服务器将碎片分配给仆人们并跟踪进度。作为一个服务器，它必须重新分配负载。服务器的管理者也可能会失败，所以其他服务器必须准备好接管。卡塔使用 ZooKeeper 追踪了服役服务器和主机的状态（组成员），并处理主机故障（领导选举）。卡塔还使用 ZooKeeper 追踪和传播碎片的分配给奴隷（配置管理）。 〔原文引注：[17]〕

雅虎！消息经纪人雅虎！消息经纪者（YMB）是一个分布式发布订阅系统。系统管理了客户端可以发布和接收消息的数千个主题。专题分布在一组服务器中，以提供可扩展性。每个主题都使用一个主要备份方案来复制，确保消息被复制到两个机器，以确保可靠的消息传输。构成 YMB 的服务器使用共享无处分布架构，这使得协调对于正确运行至关重要。YMB 使用 ZooKeeper 来管理主题的分布（配置元数据），处理系统中的机器故障（故障检测和组成员），以及控制系统运行。

![ZooKeeper · 图 3](assets/zookeeper/p07-128.png)

**图 3**　在 ZooKeeper 中，Yahoo！消息经纪人（YMB）结构的布局。

图 3 显示了 YMB 的 `znode` 数据布局的一部分。每个经纪人域名都有一个名为节点的 `znode`，为构成 YMB 服务的每个活跃服务器有一个短暂的 `znode`。每个 YMB 服务器都通过 ZooKeeper 创建了一个短暂的节点下载和状态信息提供组成员和状态信息。关闭和迁移禁止等节点由服务器组成的所有服务器监控，并允许 YMB 的集中控制。的主题目录为 YMB 管理的每个主题设有儿童 `znode`。这些主题 `znode` 有小 `znode`，指明每个主题的首要和备份服务器以及该主题的订阅者。主要和备份服务器 `znode` 不仅允许服务器发现负责主题的服务器，而且还管理领导者选项和服务器崩溃。

![ZooKeeper · 图 4](assets/zookeeper/p08-133.png)

**图 4**　ZooKeeper 服务的组成部分。

<a id="s-4-135"></a>

## 4 ZooKeeper 的实现

通过在构建服务的每个服务器上复制 ZooKeeper 数据，ZooKeeper 提供了高可用性。我们假设服务器故障，后者可能会恢复。图 4 显示了 ZooKeeper 服务的高级组件。在接收请求时，服务器将其准备执行（请求处理器）。如果这样的请求需要服务器之间的协调（写请求），那么它们使用共识协议（实现原子广播），最后服务器将对 ZooKeeper 数据库进行更改，在组的所有服务器中完全复制。在读请求的情况下，服务器只会读取本地数据库的状态并生成对请求的响应。

复制数据库是一个内存数据库，包含整个数据树。树中的每个 `znode` 默认存储最大 1MB 的数据，但这个最大值是特定情况下可更改的配置参数。为了恢复，我们有效地将更新记录在磁盘上，然后在它们被应用到内存数据库之前，强迫写入磁盘媒体。事实上，作为 Chubby，我们保留了执行的操作的重播日志（在我们的情况下写操作前日志）并生成内存数据库的定期快照。 〔原文引注：[8]〕

每个 ZooKeeper 服务器服务客户端。客户端连接到一个服务器以提交请求。像我们之前提到的，读请求是从每个服务器数据库的本地副本中服务。通过共识协议处理改变服务状态的请求，写请求。

共识协议的一部分，写请求被转发到一个服务器，称为领导 1。其他 ZooKeeper 服务器，称为跟随者，接收了来自领导者的状态变化信息，并同意状态变化。

<a id="s-4-141"></a>

### 4.1 请求处理器

因为在信息层是原子，我们保证当地副本不会出现差异，尽管在任何时间，有些服务器可能比其他服务器使用的事务量更多。与客户端发送的请求不同，事务是无效的。当领导者收到写请求时，它计算了写操作应用时系统的状态，并将其转化为捕获这个新状态的事务。未来的状态必须计算，因为可能会有未完成的事务，尚未被应用到数据库中。例如，如果客户端执行了条件设置 Data，请求中的版本号码与更新的 `znode` 的未来版本号码匹配，服务会生成一个包含新数据，新版本号码和更新时间标签的 `setDataTXN`。如果出现错误，例如不匹配的版本号码或要更新的 `znode` 不存在，则生成错误 TXN。

<a id="s-4-143"></a>

### 4.2 原子广播

所有更新 ZooKeeper 状态的请求都被转发给领导者。领导者执行请求，并通过原子广播协议 Zab24 向 ZooKeeper 状态发送变更。接收客户端请求的服务器在交付相应状态变化时响应客户端。由于 Zab 使用默认的简单多数决策组来决定一个提案，因此 Zab，因此 ZooKeeper 只能在大多数服务器正确的情况下工作（即，在 2f+1 服务器下，我们可以容忍 f 失败）。 〔原文引注：[24]〕

为了实现高吞吐量，ZooKeeper 试图保持请求处理管道的满分。处理管道的不同部分可能有数千个请求。由于状态变化取决于以前的状态变化的应用，所以 Zab 提供了比普通原子广播更强的订单保证。具体来说，Zab 保证领导者发射的变化按照发送的顺序进行交付，并且在领导者发射自己的变化之前，以前的领导者的所有变化都会传递给已建立的领导者。

有几个实施细节，使我们的实施变得简单，并为我们提供了卓越的性能。我们用 TCP 来运输信息系统维持着信息，这使得我们可以简化我们的执行工作。我们让 Zab 选出的领导者同时担任 ZooKeeper 的领导者，这样，创建事务和提出事务提案的就是同一个进程。我们用日志来追踪提案作为模拟数据库的写操作头日志，以便我们不必两次将信息写入磁盘。

在正常运行期间，Zab 确实将所有消息交付顺序和一次，但由于 Zab 不持续记录传递的每个消息的 ID，因此 Zab 可能会在恢复过程中重新交付消息。由于我们使用无效的事务，只要它们按顺序交付，多次交付是可接受的。实际上，ZooKeeper 要求 Zab 至少重新传递最后一张快照开始后传递的所有消息。

> **原注**　作为共识协议的一部分，领导者和跟随者的细节不属于本文的范围。

<a id="s-4-151"></a>

### 4.3 复制数据库

每个副本都在内存中保存一份 ZooKeeper 状态。当一个 ZooKeeper 服务器从崩溃中恢复时，它需要恢复这种内部状态。恢复状态后，将需要大量时间重播所有传输的消息，所以 ZooKeeper 使用定期快照，只需要从快照开始后重新传输消息。我们把 ZooKeeper 的快照称为模糊快照（fuzzy snapshot），因为拍摄快照时不对 ZooKeeper 状态整体加锁，而是深度优先地遍历数据树，逐个原子地读取每个 `znode` 的数据与元数据，并将其写入磁盘。由于产生的模糊快照可能已经应用了在快照生成过程中传递的状态变化的部分组，因此结果可能不符合 ZooKeeper 的状态。由于状态变化是无效的，所以我们可以将它们应用到两倍，只要我们按照状态变化进行应用。

例如，假设开始拍摄模糊快照时，ZooKeeper 数据树中两个节点 `/foo` 和 `/goo` 的值分别是 f1、g1，版本都是 1。随后到达以下状态变更流，格式为 ⟨transactionType, path, value, new-version⟩：

```text
⟨SetDataTXN, /foo, f2, 2⟩
⟨SetDataTXN, /goo, g2, 2⟩
⟨SetDataTXN, /foo, f3, 3⟩
```

处理后，`/foo` 和 `/goo` 分别具有 f3 和 g2 的值，版本 3 和 2。然而，模糊的快照可能记录了`/foo` 和`/goo` 分别具有 f3 和 g1 值，与版本 3 和 1，这是 ZooKeeper 数据树的有效状态。如果服务器崩溃，并通过此快照恢复，并且 Zab 重新提供状态变化，结果状态与崩溃前的服务状态相匹配。

<a id="s-4-158"></a>

### 4.4 客户端与服务器的交互

当服务器处理写请求时，它还发送和清除与该更新相应的任何监听的通知。服务器处理顺序写入，而不是同时处理其他写入或读取。这确保了严格的通知连续。请注意，服务器在本地处理通知。只有一个客户端连接到的服务器，才能跟踪并触发该客户端的通知。

每个服务器都会本地处理读请求。每个读请求都会被处理并标记为 zxid，与服务器看到的最后事务相符。本文定义了读请求与写请求的部分顺序。处理方式为本地语言，我们获得了出色的读取性能因为它只是本地服务器上的模拟操作，并且没有磁盘活动或共识协议协议要运行。这种设计选择是实现我们在读取主导工作负载上表现优秀的目标的关键。

快速读取的一个缺点是无法确保读操作的优先顺序。也就是说，读操作可能会返回旧值，即使已提交对相同的 `znode` 进行了更近的更新。我们的应用程序并不需要优先顺序，但对于需要优先顺序的应用程序，我们已经实现了同步。这种原语执行异步，并且在所有待定写操作后，由领导下令到本地复制。为了确保给定的读操作返回最新更新值，客户端调用同步，然后是读操作。客户端操作的 FIFO 订单保证以及全球同步保证使读操作结果能够反映在同步发布之前发生的任何变化。在我们实现中，我们不需要使用领导者基于的算法进行原子广播同步，我们只是将同步操作放置在领导者和执行调用同步的服务器之间的请求队列的最后。为了使这个工作，跟随者必须确定领导者仍然是领导者。如果有待执行的事务，服务器不会怀疑领导者。如果待定的队列空，领导者需要发出零事务，以提交并命令该事务后同步。这种特征是，当领导者负载下，没有额外的广播流量产生。执行中，规定时限，使领导者认识到在跟随者抛弃他们之前，他们不是领导者，因此我们不签发无效事务。

ZooKeeper 服务器以 FIFO 顺序处理客户端的请求。反应包括反应相对的 zxid。即使在无活动间隔的心跳消息，也包括客户端连接到的服务器看到的最后一个 zxid。如果客户端连接到新服务器，那个新服务器通过对客户端最后一次访问量进行检查，确保其对 ZooKeeper 数据的视图至少与客户端的视图一样近期。如果客户端的视图比服务器更近，服务器不会恢复与客户端的会议，直到服务器赶上。客户端可以保证能够找到一个最近对系统的服务器，因为客户端只能看到已被大多数 ZooKeeper 服务器复制的变化。这种行为是保证耐用性的重要。

为了检测客户端会议失败，ZooKeeper 使用时间停止。领导确定如果在会议时间内没有其他服务器接收客户端会议的任何东西，则出现故障。如果客户端经常发送请求，则不需要发送任何其他信息。否则，客户端在低活动期间发送心跳信息。如果客户端无法与服务器通信，以发送请求或心跳，则将连接到另一个 ZooKeeper 服务器，重新建立其会议。为了防止会议时间停止，ZooKeeper 客户端库在会议停机后发送一个心跳，如果没有从服务器中听到 2s/3ms，则转换到新服务器，其中 s 是会议时间在毫秒。

<a id="s-4-167"></a>

## 5 评估

我们在 50 个服务器上进行了所有评估。每个服务器都有一个 Xeon 双核 2.1GHz 处理器，4GB 内存，千兆网和两个 SATA 硬盘。我们将下面的讨论分为两个部分：请求的吞吐量和延迟。

<a id="s-4-169"></a>

### 5.1 吞吐量

为了评估我们的系统，我们将系统充满时的吞吐量和各种注射故障的吞吐量变化进行比较。我们改变了组成 ZooKeeper 服务的服务器数量，但始终保持客户端数量不变。为了模拟大量客户端，我们使用 35 台机器模拟 250 个同时客户端。

我们有一个 Java 实现的 ZooKeeper 服务器，以及 Java 和 C 客户端 2。我们使用了 Java 服务器配置，登录到一个专用磁盘并拍摄另一个快照。我们的基准客户端使用异步 Java 客户端 API，每个客户端至少有 100 个请求。每个请求都包括 1K 数据的读取或写操作。我们不显示其他操作的基准值，因为所有修改状态的操作的性能大约相同，而非修改状态的操作的执行，不包括同步，大约相同。（同步的性能接近轻量级的写入，因为请求必须向领导者，但不会得到广播。客户端每 300 秒发送完成操作数量计数，我们每 6 秒都样品。为了防止内存过剩，服务器会限制系统中的同时请求数量。ZooKeeper 使用请求压缩，以防止服务器被压倒。为了这些实验，我们配置了 ZooKeeper 服务器，让最高可处理 2000 个请求。

![ZooKeeper · 图 5](assets/zookeeper/p10-173.png)

**图 5**　由于读写比率的差异，充满系统的吞吐量性能不同。

![ZooKeeper · 表 1](assets/zookeeper/p10-175.png)

**表 1**　系统饱和时，两种极端负载下的吞吐量。

在图 5 中，我们显示了吞吐量，因为我们改变了读到写请求的比例，每个曲线都与提供 ZooKeeper 服务的不同数量的服务器相匹配。表 1 显示读量负载极端的数字。读量比写量更高，因为读量不使用原子传输。该图还显示，服务器数量对广播协议的性能也有负面影响。从这些图表中，我们观察到，系统中服务器的数量不仅影响服务处理的故障数量，以及服务机构能够处理的工作量。注意，三个服务器的曲线在 60% 左右的其他服务器。这种情况不仅限于三服务器配置，而且由于平行性本地读操作实现，所有配置都会发生。然而，我们无法观察到图中的其他配置，因为我们已经限制了可读性最大的 y 轴吞吐量。

写请求需要时间比读请求更久的两个原因。首先，书面请求必须通过原子广播，需要额外处理，并给请求增加延时时间。另一个原因是，服务器必须确保在向领导者发送确认之前，事务被登录到非波动的存储器中。基本上，这种要求是过分的，但对于我们的生产系统，我们以可靠性来交易性能，因为 ZooKeeper 是应用基础上的真相。我们使用更多的服务器，以容忍更多的故障。我们通过将 ZooKeeper 数据分为多个 ZooKeeper 组件来增加写入吞吐量。此次重复和分区之间的表现交易之前已经被 Gray 等人观察到。 〔原文引注：[12]〕

![ZooKeeper · 图 6](assets/zookeeper/p11-182.png)

**图 6**　饱和系统通量，当所有客户端与领导者连通时，读数比例会有所不同。

ZooKeeper 能达到这么高的吞吐量，原因是负载被分散到提供服务的各台服务器上。我们可以分配货物，因为我们放松的保证一致性。而是，这些客户端向领导者发出所有请求。图 6 显示，如果我们不利用这种放松措施，迫使客户端只与领导者联系，会发生什么情况。预计读取主导工作负载的吞吐量要低得多，但即使是写入主导工作负载的吞吐量也较低。服务客户端所造成的额外的 CPU 和网络负载影响了领导者协调提案的广播的能力，这反过来对整体写入性能产生了负面影响。

原子广播协议完成了系统的大部分工作，因此限制了 ZooKeeper 的性能比其他任何组件。图 7 显示了原子发射组件的吞吐量。为了衡量其业绩，我们通过直接向领导者提出事务来模拟客户端，因此，没有客户端联系或客户端要求和答复。在最大吞吐量时，原子发射组件会被 CPU 绑定。理论上，图 7 的性能应与 ZooKeeper 在 100% 写负载下的性能一致。然而，ZooKeeper 客户端通信，ACL 检查和请求转换事务都需要 CPU。对于 CPU 的争议使 ZooKeeper 的吞吐量降低到远远低于原子广播组件的分离。由于 ZooKeeper 是一个关键的生产组件，到目前为止，我们的开发重点是正确性和强度。有很多机会通过消除额外副本等做法来显著改善业绩，同一对象的多个序列，提高内部数据结构的效率等。

![ZooKeeper · 图 7](assets/zookeeper/p11-186.png)

**图 7**　单独的原子发射组件平均吞吐量。错误条标志着最低和最高值。

![ZooKeeper · 图 8](assets/zookeeper/p11-189.png)

**图 8**　在失败时的吞吐量。

我们运行了一个由 5 台机器组成的 ZooKeeper 服务，以显示系统随时间的行为。我们的饱和基准与以前一样，但这次我们保持了写操作的百分比不变的 30%，是我们预期工作量的保守比例。我们定期杀死一些服务器进程。图 8 显示系统的吞吐量随着时间的推移而变化。图中所标记的事件如下：

**1.** 一个跟随者的失败和恢复；

**2.** 其他跟随者的失败和恢复；

**3.** 领导者失败；

**4.** 在前两个标记中，两个跟随者（a，b）失败，并在第三个标记中恢复。（c）；

**5.** 领导的失败。

**6.** 领导者恢复。

从这个图中可以发现一些重要的观察。第一，如果跟随者在故障后能很快恢复，ZooKeeper 即使遇到此类故障也能维持很高的吞吐量。单个跟随者的失败不会阻止服务器形成定数，只会大约减少服务器在失败之前处理的读请求的份额。第二，我们选择领先算法能够恢复速度足以防止吞吐量大幅下降。在我们的观察中，ZooKeeper 需要不到 200ms 才能选出新领导者。因此，尽管服务器停止交付请求的秒数分之一，但由于我们的样本采集时间，我们没有观察到零的吞吐量。第三，即使跟随者需要更多时间恢复，ZooKeeper 能够在开始处理请求后再次提高吞吐量。1，2，和 4 事件后，我们无法恢复到完整的吞吐量水平的一个原因是，客户端只会在连接到跟随者服务器时切换追随器服务器。因此，在 4 场比赛之后，客户端不会再分配自己，直到领导者在 3 场比赛和 5 场比赛中失败。实际上，随着客户端的到来和离开，这种不平衡会随着时间的推移而得到解决。

> **原注**　2 实施可公开使用 http://hadoop。其他地方：APACH.org/zookeeper。

<a id="s-4-200"></a>

### 5.2 请求延迟

为了评估请求延迟，我们创建了一个基于 Chubby 的基准标准。我们创造工人过程简单地发送一个创造，等待它完成，发送新节点的同步删除，然后开始下一个创建。我们相应地调整工作进程数，每次运行时都让每个工作进程创建 50,000 个节点。我们通过将完成的创建请求数量与所有工人完成所需的总时间来计算吞吐量。 〔原文引注：[6]〕

![ZooKeeper · 表 2](assets/zookeeper/p12-202.png)

**表 2**　创建每秒处理的请求。

表 2 显示了我们的基准指数的结果。创建请求包括 1K 数据，而不是丘比基准中的 5 字节，更符合我们的预期使用。尽管有这些更大的请求，ZooKeeper 的吞吐量也超过了 Chubby 的发布吞吐量。单个 ZooKeeper 工作者基准的吞吐量表明，三台服务器的平均请求延迟为 1.2ms，9 台服务器的平均延迟为 1.4ms。

![ZooKeeper · 表 3](assets/zookeeper/p12-205.png)

**表 3**　时间的限制实验在几秒钟内。每个点是每个客户端完成五次以上的平均时间。

<a id="s-4-207"></a>

### 5.3 屏障的性能

在这个实验中，我们执行了数个障碍，顺序评估了 ZooKeeper 实现的原语质的性能。对于给定的数量 b 障碍，每个客户端首先进入 b 障碍，然后连续离开 b 障碍。由于我们使用了 2.4 节的双屏障算法，客户端首先等待其他客户端执行进入（）程序，然后转到下一次通话（类似于休息（）。

我们将报告我们的实验结果在表 3 中。实验中，我们分别让 50、100 和 200 个客户端依次进入 b 个屏障，其中 b ∈ {200, 400, 800, 1600}。虽然应用程序可以拥有数千个 ZooKeeper 客户端，但通常一个更小的子集参与每个协调操作，因为客户端通常根据应用程序的具体情况进行组合。

这项实验的两个有趣的观察是，处理所有障碍的时间与障碍数量大致上线性增加，表明同时访问数据树的同一部分不会产生任何意外延迟，并且延迟与客户端数量相对比例增加。这就是因为没有满足了 ZooKeeper 服务。事实上，我们观察到，即使客户端在锁定阶段进行，障碍操作的吞吐量（进入和离开）在所有情况下都在每秒 1,950 到 3,100 次之间。在 ZooKeeper 运营中，这与每秒 10,700 到 17,000 运营之间的吞吐值相符。由于我们在实施中读写比率为 4:1（80% 的读操作），我们使用的基准代码的吞吐量与 ZooKeeper 可以达到的原始吞吐量相比要低得多（根据图 5 显示，超过 40,000）。这是因为客户端等待其他客户端。

<a id="s-4-211"></a>

## 6 相关工作

为了实现这些目标，ZooKeeper 提供了一个可以缓解分布式应用程序中协调过程的问题的服务。为了实现这一目标，它的设计使用了以前的协调服务，耐故障系统，分布式算法和文件系统的想法。

我们不是第一个提出一个协调分布式应用程序的系统。一些早期系统建议用于事务应用程序的分布式锁定服务 13 以及在计算机集群中共享信息 19。最近，Chubby 提出了一种用于管理分布式应用程序的咨询锁的系统。查比分享了许多 ZooKeeper 的目标。它还具有类似文件系统的界面，并且使用共识协议来保证副本的一致性。ZooKeeper 不是一个锁定服务。它可以被客户端使用来实现锁，但其 API 没有锁操作。与 Chubby 不同，ZooKeeper 允许客户端连接任意一台 ZooKeeper 服务器，而不只是领导者。ZooKeeper 客户端可以使用本地副本来服务数据和管理监听，因为它的一致性模型比 Chubby 更松散。这使得 ZooKeeper 比 Chubby 提供更高的性能，使应用程序更广泛地使用 ZooKeeper。 〔原文引注：[13]、[19]、[6]〕

在文献中提出了耐缺陷系统，目的是减轻构建耐缺陷分布式应用程序的问题。一个早期的系统是 ISIS。伊斯兰国系统将抽象类型规格转化为耐故障分布式物体，从而使故障耐心机制对用户透明。霍鲁斯和集团是从 ISIS 进化的系统。ZooKeeper 接受了伊斯兰国虚拟同步的概念。最后，Totem 在利用本地网络的硬件广播的架构中保证了信息传输的总顺序。ZooKeeper 适用于多种网络拓扑。因此，我们选择在服务器进程之间使用 TCP 连接，不依赖特定的拓扑结构或专用硬件功能。我们也没有暴露在 ZooKeeper 内部使用的集体通信。 〔原文引注：[5]、[30]、[31]、[22]〕

构建耐故障服务的一个重要技术是状态机复制，Paxos 是一个使得异步系统实现复制状态机的高效实现的算法。我们使用一种算法，共享 Paxos 的一些特征，但它结合了共识所需的事务记录与数据树恢复所需的预期记录，以实现有效的实现。已经提出了对拜占庭耐受性复制状态机的实际实施协议的建议。ZooKeeper 不认为服务器可以是拜占庭的，但我们确实使用检查和智力检查等机制来捕获非恶意的拜占庭的故障。克莱门特等人讨论了如何使 ZooKeeper 完全耐受拜占庭错误，而不需要修改当前的服务器代码基础。迄今为止，我们没有观察到使用完全拜占庭的容忍过失协议本来可以防止的生产失误。其他国家。 〔原文引注：[26]、[20]、[7, 10, 18, 1, 28]、[9]、[29]〕

Boxwood 是使用分布式锁服务器的系统。Boxwood 为应用提供更高层次的抽象，它依赖于基于 Paxos 的分布式锁定服务。像 Boxwood 一样，ZooKeeper 是一个用于构建分布式系统的组件。然而，ZooKeeper 具有高性能要求，并且在客户端应用中更广泛使用。ZooKeeper 揭示了应用程序用于实现更高层次的原语质的低层次原语质。 〔原文引注：[21]〕

ZooKeeper 类似于一个小文件系统，但它只提供了文件系统操作的小小子集，并添加了大多数文件系统中没有的功能，如订购保证和条件写。然而，ZooKeeper 腕表的精神与 AFS 的缓存回调类似。 〔原文引注：[16]〕

辛福尼亚（Sinfonia）引入了迷你事务，这是建立可扩展分布式系统的新范式。辛福尼亚是为了存储应用数据而设计的，而 ZooKeeper 则存储应用程序的元数据。为了高性能和一致的延迟，ZooKeeper 保持其状态完全复制和存储。我们使用文件系统，如运算和订单，实现类似于小型事务的功能。`znode` 是一个方便的抽象，我们加了监听，缺少 Sinfonia 的功能。迪纳莫（Dynamo）允许客户端在分布式关键值存储中获取和放入相对较小的数据量（不到 1M）。与 ZooKeeper 不同，迪纳摩的关键空间不是层次的。迪纳莫也没有为写入提供强大的耐用性和一致性保证，而是解决在读作上发生的冲突。 〔原文引注：[2]、[11]〕

借助 DepSpace 的技术，DepSpace 提供了双重空间，以提供拜占庭耐故障服务。像 ZooKeeper 一样，DepSpace 使用简单的服务器接口来实现强大的同步基础操作。虽然 DepSpace 的性能远低于 ZooKeeper，但它提供了更强大的容错性和保密性保证。 〔原文引注：[4]〕

<a id="s-4-221"></a>

## 7 结论

ZooKeeper 通过向客户端展示无等待对象来解决分布式系统中的进程协调问题。我们发现，ZooKeeper 是在 Yahoo！中和 Yahoo！外的多个应用程序中有用的。ZooKeeper 通过使用快速读取和监听来实现每秒数十万次操作的吞吐值，这两者都由本地副本提供。虽然我们对于读取和监听的一贯保障似乎薄弱，我们用使用案例表明，这种组合使我们能够在客户端执行高效和复杂的协调协议，尽管读取不是优先顺序排列的，数据对象的执行是无等待的。无需等待的房产是高性能的必不可少。

虽然我们只描述了几个应用程序，但还有很多应用程序使用 ZooKeeper。我们认为这种成功是由于其简单的接口和通过这个接口实现的强大的抽象。由于 ZooKeeper 的吞吐量很高，应用程序可以广泛使用它，而不仅仅是课程的锁定。

<a id="s-4-225"></a>

## 致谢

感谢 Andrew Kornev 和 Runping Qi 为 ZooKeeper 所做的贡献，感谢 Zeke Huang 和 Mark Marchukov 提供的宝贵反馈，也感谢 Brian Cooper 和 Laurence Ramontianu 在 ZooKeeper 早期的贡献。Brian Bershad 和 Geoff Voelker 对本文的表达提出了重要建议。

<a id="s-4-227"></a>

## 参考文献

\[1] M. Abd-El-Malek, G. R. Ganger, G. R. Goodson, M. K. Reiter, and J. J. Wylie. Fault-scalable byzantine fault-tolerant services. In SOSP ’05: Proceedings of the twentieth ACM symposium on Operating systems principles, pages 59–74, New York, NY, USA, 2005. ACM.

\[2] M. Aguilera, A. Merchant, M. Shah, A. Veitch, and C. Karamanolis. Sinfonia: A new paradigm for building scalable distributed systems. In SOSP ’07: Proceedings of the 21st ACM symposium on Operating systems principles, New York, NY, 2007.

\[3] Amazon. Amazon simple queue service. http://aws. amazon.com/sqs/, 2008.

\[4] A. N. Bessani, E. P. Alchieri, M. Correia, and J. da Silva Fraga. Depspace: A byzantine fault-tolerant coordination service. In Proceedings of the 3rd ACM SIGOPS/EuroSys European Systems Conference - EuroSys 2008, Apr. 2008.

\[5] K. P. Birman. Replication and fault-tolerance in the ISIS system. In SOSP ’85: Proceedings of the 10th ACM symposium on Operating systems principles, New York, USA, 1985. ACM Press.

\[6] M. Burrows. The Chubby lock service for loosely-coupled distributed systems. In Proceedings of the 7th ACM/USENIX Symposium on Operating Systems Design and Implementation (OSDI), 2006.

\[7] M. Castro and B. Liskov. Practical byzantine fault tolerance and proactive recovery. ACM Transactions on Computer Systems, 20(4), 2002.

\[8] T. Chandra, R. Griesemer, and J. Redstone. Paxos made live: An engineering perspective. In Proceedings of the 26th annual ACM symposium on Principles of distributed computing (PODC), Aug. 2007.

\[9] A. Clement, M. Kapritsos, S. Lee, Y. Wang, L. Alvisi, M. Dahlin, and T. Riche. UpRight cluster services. In Proceedings of the 22 nd ACM Symposium on Operating Systems Principles (SOSP), Oct. 2009.

\[10] J. Cowling, D. Myers, B. Liskov, R. Rodrigues, and L. Shira. Hq replication: A hybrid quorum protocol for byzantine fault tolerance. In SOSP ’07: Proceedings of the 21st ACM symposium on Operating systems principles, New York, NY, USA, 2007.

\[11] G. DeCandia, D. Hastorun, M. Jampani, G. Kakulapati, A. Lakshman, A. Pilchin, S. Sivasubramanian, P. Vosshall, and W. Vogels. Dynamo: Amazons highly available key-value store. In

SOSP ’07: Proceedings of the 21st ACM symposium on Operating systems principles, New York, NY, USA, 2007. ACM Press.

\[12] J. Gray, P. Helland, P. O’Neil, and D. Shasha. The dangers of replication and a solution. In Proceedings of SIGMOD ’96, pages 173–182, New York, NY, USA, 1996. ACM.

\[13] A. Hastings. Distributed lock management in a transaction processing environment. In Proceedings of IEEE 9th Symposium on Reliable Distributed Systems, Oct. 1990.

\[14] M. Herlihy. Wait-free synchronization. ACM Transactions on Programming Languages and Systems, 13(1), 1991.

\[15] M. Herlihy and J. Wing. Linearizability: A correctness condition for concurrent objects. ACM Transactions on Programming Languages and Systems, 12(3), July 1990.

\[16] J. H. Howard, M. L. Kazar, S. G. Menees, D. A. Nichols, M. Satyanarayanan, R. N. Sidebotham, and M. J. West. Scale and performance in a distributed file system. ACM Trans. Comput. Syst., 6(1), 1988.

\[17] Katta. Katta - distribute lucene indexes in a grid. http:// katta.wiki.sourceforge.net/, 2008.

\[18] R. Kotla, L. Alvisi, M. Dahlin, A. Clement, and E. Wong. Zyzzyva: speculative byzantine fault tolerance. SIGOPS Oper. Syst. Rev., 41(6):45–58, 2007.

\[19] N. P. Kronenberg, H. M. Levy, and W. D. Strecker. Vaxclusters (extended abstract): a closely-coupled distributed system. SIGOPS Oper. Syst. Rev., 19(5), 1985.

\[20] L. Lamport. The part-time parliament. ACM Transactions on Computer Systems, 16(2), May 1998.

\[21] J. MacCormick, N. Murphy, M. Najork, C. A. Thekkath, and L. Zhou. Boxwood: Abstractions as the foundation for storage infrastructure. In Proceedings of the 6th ACM/USENIX Symposium on Operating Systems Design and Implementation (OSDI), 2004.

\[22] L. Moser, P. Melliar-Smith, D. Agarwal, R. Budhia, C. Lingley-Papadopoulos, and T. Archambault. The totem system. In Proceedings of the 25th International Symposium on Fault-Tolerant Computing, June 1995.

\[23] S. Mullender, editor. Distributed Systems, 2nd edition. ACM Press, New York, NY, USA, 1993.

\[24] B. Reed and F. P. Junqueira. A simple totally ordered broadcast protocol. In LADIS ’08: Proceedings of the 2nd Workshop on Large-Scale Distributed Systems and Middleware, pages 1–6, New York, NY, USA, 2008. ACM.

\[25] N. Schiper and S. Toueg. A robust and lightweight stable leader election service for dynamic systems. In DSN, 2008.

\[26] F. B. Schneider. Implementing fault-tolerant services using the state machine approach: A tutorial. ACM Computing Surveys, 22(4), 1990.

\[27] A. Sherman, P. A. Lisiecki, A. Berkheimer, and J. Wein. ACMS: The Akamai configuration management system. In NSDI, 2005.

\[28] A. Singh, P. Fonseca, P. Kuznetsov, R. Rodrigues, and P. Maniatis. Zeno: eventually consistent byzantine-fault tolerance. In NSDI’09: Proceedings of the 6th USENIX symposium on Networked systems design and implementation, pages 169–184, Berkeley, CA, USA, 2009. USENIX Association.

\[29] Y. J. Song, F. Junqueira, and B. Reed. BFT for the skeptics. http://www.net.t-labs.tu-berlin.de/ ̃petr/BFTW3/abstracts/talk-abstract.pdf.

\[30] R. van Renesse and K. Birman. Horus, a flexible group communication systems. Communications of the ACM, 39(16), Apr. 1996.

\[31] R. van Renesse, K. Birman, M. Hayden, A. Vaysburd, and D. Karr. Building adaptive systems using ensemble. Software - Practice and Experience, 28(5), July 1998.
