# Frangipani：可扩展的分布式文件系统

*Frangipani: A Scalable Distributed File System*  
Chandramohan A. Thekkath、Timothy Mann、Edward K. Lee · Digital Equipment Corporation, Systems Research Center

## 目录

[1 引言](#s-7-7) · [2 系统结构](#s-7-26) · [3 磁盘布局](#s-7-59) · [4 日志与恢复](#s-7-73) · [5 同步与缓存一致性](#s-7-89) · [6 锁服务](#s-7-98) · [7 增加与移除服务器](#s-7-120) · [8 备份](#s-7-125) · [9 性能](#s-7-131) · [10 相关工作](#s-7-197) · [11 结论](#s-7-214) · [致谢](#s-7-220) · [参考文献](#s-7-222)

## 摘要

理想的分布式文件系统应当让所有用户共享同一组文件，并向他们提供一致的文件视图。随着用户增加，系统应能按需扩展，提供更大的容量和更高的性能。即使部分组件发生故障，它也应保持高可用。人工管理工作应尽可能少，增加组件不应使管理更复杂。

Frangipani 是一个接近这一理想的新文件系统。得益于分层设计，它构建起来并不困难。下层是我们在先前论文中介绍过的分布式存储服务 Petal，它提供可逐步扩展、高可用且能自动管理的虚拟磁盘。在上层，多台机器基于同一块共享的 Petal 虚拟磁盘运行相同的 Frangipani 文件系统代码，并通过分布式锁服务保持缓存一致。

Frangipani 面向统一管理且能安全通信的机群。由于机器之间相互信任，共享虚拟磁盘的方案在这里切实可行。当然，也可以通过普通的网络文件访问协议把 Frangipani 文件系统提供给不受信任的机器。

我们在一组运行 DIGITAL Unix 4.0 的 Alpha 机器上实现了 Frangipani。初步测量显示，它的单服务器性能出色，增加服务器时也能很好地扩展。

<a id="s-7-7"></a>

## 1 引言

用现有技术构建的大型计算机系统还在不断增长，管理它的文件系统是一件费力的事。为了存放更多文件、服务更多用户，必须给更多机器接入更多磁盘。每一个组件都需要有人管理。人们常常先手工指定一批文件放在哪块磁盘上，等到磁盘用满、部件失效或出现性能热点时，再手工迁移或复制文件。用 RAID 技术把多块磁盘组合成一个单元，只解决了部分问题。一旦系统大到需要多组 RAID 和多台服务器，同样的管理困难就会再次出现。

Frangipani 是一个新的可扩展分布式文件系统，它管理了多台机器上的磁盘集合，作为一个共享存储池。机器被认为是共同管理的，并且能够安全地通信。先前曾多次尝试建立分布式档案系统，其规模在产出和能力方面\[1、11、19、20、21、22、26、31、33、34\]。Frangipani 的一个特点是它有一个非常简单的内部结构. 一组合作机器使用一个共同的商店，并与锁同步进入该商店。这种简单的结构使我们能够用很少的机器处理系统恢复，重组和负载平衡。另一个关键方面是它结合了一系列功能，使得使用和管理 Frangipani 比我们所知的现有文件系统更容易。 〔原文引注：[1, 11, 19, 20, 21, 22, 26, 31, 33, 34]〕

**1.** 所有用户都能看到相同的文件集。

**2.** 为了增加存储容量和吞吐量，可以轻松添加更多服务器到现有的 Frangipani 安装中，而不需要改变现有服务器的配置或中断它们的运行。可以把服务器看作一块块积木，按需逐步添入，就能搭建起所需规模的文件系统。

**3.** 系统管理员可以添加新用户，而不需要担心哪些机器将管理他们的数据或哪些磁盘将存储数据。

**4.** 系统管理员可以完全和一致地备份整个文件系统，而不需要下载。备份可在网上进行备份，允许用户快速访问意外删除的文件。

**5.** 文件系统可以容忍和恢复机器，网络和磁盘故障，而无需操作员的干预。

Frangipani 是 Petal 的顶部层，这是一个易于管理的分布式存储系统，它为客户端提供虚拟磁盘。像物理磁盘一样，Petal 虚拟磁盘提供存储，可以在块中读取或写入。与物理磁盘不同，虚拟磁盘提供稀缺的 264 字节地址空间，物理存储仅按要求分配。为了高可用性，Petal 可选地复制数据。为了支持一致的备份，Petal 还提供了高效的快照。Frangipani 从底层存储系统中继承了其可扩展性，容错性和简单的管理，但需要仔细设计才能将这些属性扩展到文件系统水平。下一节详细描述了 Frangipani 的结构及其与 Petal 的关系。 〔原文引注：[24]、[7, 10]〕

![Frangipani · 图 1](assets/thekkath-frangipani/p02-020.png)

**图 1**　涂层的花粉。几个可交换的 Frangipani 服务器提供了访问一个 Petal 虚拟磁盘上的一组文件。

图 1 说明了 Frangipani 系统中的层次化。通过在共享的 Petal 虚拟磁盘上运行，通过与锁定协调其行动，确保一致性，可访问相同的文件。通过添加 Frangipani 服务器，可以扩大文件系统层。它通过自动恢复服务器故障并继续使用幸存的服务器来实现容错性。它通过分开文件系统负载并将其转移到使用文件的机器来，提供了集中网络文件服务器上的更好的负载平衡。金属和锁服务也用于可缩放、防故障和负载平衡。

Frangipani 服务器相互信任，Petal 服务器和锁服务。Frangipani 设计可以在一个管理域内的工作站集群中运行良好，尽管 Frangipani 文件系统可以出口到其他域。因此，Frangipani 可以被视为一个集群文件系统。

我们已经在 DIGITAL UNIX 4.0 下实现了 Frangipani。由于 Frangipani 在现有的 Petal 服务顶部的清洁层，我们只能在几个月内实现一个工作系统。

Frangipani 是针对项目开发和工程工作负载的环境。我们的测试表明，在这种工作量上，我们发现有这样的情况，Frangipani 的绩效很好，规模达到网络规定的限度。

<a id="s-7-26"></a>

## 2 系统结构

图 2 描述了机器的典型函数分配。在上部显示的机器运行用户程序和 Frangipani 文件服务器模块；它们可以是无盘的。它们的下面是 Petal 和分布式锁服务。

Frangipani 的组件不必按照图 2 所示的方式分配给机器。Petal 和 Frangipani 服务器不需要在单独的机器上运行；每一个 Petal 机器都应该运行 Frangipani，特别是在 Petal 机器不负载的装置中。分配式锁服务独立于系统其他部分，我们在每个 Petal 服务器机上显示一个锁服务器运行状态，但他们也可以在 Frangipani 的东道主或任何其他可用的机器上运行。

<a id="s-7-29"></a>

### 2.1 组件

如图 2 所示，用户程序通过标准操作系统调用界面访问 Frangipani。运行在不同机器上的程序都看到相同的文件，它们的视图是一致的；也就是说，在一个机器上的文件或目录中所做的变化，在其他机器上都立即可见。程序基本上获得与本地 Unix 文件系统相同的语义保障：文件内容的变化通过本地内核缓冲池进行阶段化，并不能保证到下一个适用的 `fsync` 或同步系统调用之前达到非波动性存储，但记录了 metadata1 变化，可在系统调用返回时可保证非波动性。在偏离本地文件系统语义方面，Frangipani 只保留一个最后访问时间的文件大约，以避免每次读取数据都会做一个重数据写。

![Frangipani · 图 2](assets/thekkath-frangipani/p02-031.png)

**图 2**　Frangipani 结构。在一个典型的 Frangipani 配置中，一些机器运行用户程序和 Frangipani 文件服务器模块；其他机器运行 Petal 和分布式锁服务。在其他配置中，相同的机器可能发挥两种作用。

每台机器上的 Frangipani 文件服务器模块都运行在操作系统内核内。它将自己注册到内核文件系统交换器中，作为可用的文件系统实现之一。文件服务器模块使用内核缓冲池来缓存最近使用的文件中的数据。它使用本地 Petal 设备驱动器读取和写入 Petal 虚拟磁盘。所有文件服务器都在共享的 Petal 盘上读取和写出相同的文件系统数据结构，但每个服务器在 Petal 盘的单独部分保留其正在进行的变化重新记录。在 Petal 中存储记录，以便当一个 Frangipani 服务器崩溃时，另一个服务器可以访问日志并运行恢复。Frangipani 服务器无需直接与彼此沟通，只与 Petal 和锁服务通信。这使得服务器的添加，删除和恢复变得简单。

Petal 设备驱动器隐藏了 Petal 的分布性质，使 Petal 看起来像一个普通的本地磁盘。驾驶员负责与正确的 Petal 服务器联系，并在必要时转移到另一个服务器。任何数字联想文件系统都可以运行在 Petal 上，但只有 Frangipani 提供了从多台机器连接的访问。

Petal 服务器合作运行，为 Frangipani 提供大、可缩放的服务器，软盘，在连接到每个服务器的普通物理磁盘上执行。只要大多数 Petal 服务器保持正常通信，并且每个数据块至少有一份副本仍然是物理可访问的，Petal 可以容忍一个或多个磁盘或服务器故障。关于 Petal 的更多细节可以在单独的论文中找到。 〔原文引注：[24]〕

锁服务是一个通用服务，为网络上的客户端提供多读/单笔记本锁。它的实施分布为容错性和可扩展性能。Frangipani 使用锁服务来协调访问虚拟磁盘，并保持缓冲缓存在多个服务器中一致。

> **原注**　1 我们定义了元数据为任何在磁盘上的数据结构，而不是普通文件的内容。

<a id="s-7-40"></a>

### 2.2 安全性与客户端／服务器配置

在图 2 中所示的配置中，每个托管用户程序的机器也托管一个 Frangipani 文件服务器模块。这种配置具有良好的负载平衡和扩展潜力，但也带来了安全问题。任何 Frangipani 机器都可以读取或写出共享的 Petal 虚拟磁盘的任何块，因此 Frangipani 只必须在具有可靠操作系统的机器上运行；如果一个 Frangipani 机机器能够通过 NFS 这样的远程文件访问协议来证明自己是 Petal 代表特定用户的，就不够了。全面安全还需要 Petal 服务器和锁服务器才能运行在可信赖的操作系统上，以及所有三种类型的部件相互认证。最后，为了确保文件数据保持私密性，应防止用户在互连 Petal 和 Frangipani 机器的网络上窃听。

可以通过将机器置于一个防止用户在它们身上启动经修改的操作系统内核的环境，充分解决这些问题，并连接到一个私人网络用户程序不能进入。这并不意味着机器必须锁定在一个拥有私有物理网络的房间里；可使用已知加密技术来安全启动，身份验证和加密链接。许多应用程序中，部分解决方案可能是可接受的；典型的现有 NFS 安装无法防止用户在工作站上启动修改的内核窃听网络或甚至数据修改。我们目前还没有实施任何这些安全措施，但我们可以通过让 Petal 服务器只接受来自可信的 Frangipani 服务器机器的网络地址列表的请求来达到 NFS 安全水平。 〔原文引注：[13, 37]〕

通过图 3 中的配置，可以将 Frangipani 文件系统导出到管理域外的不值得信赖的机器。在此，我们区分了 Frangipani 客户端和服务器机器。只有可信的 Frangipani 服务器与 Petal 和锁服务通信。它们可以在有限的环境中位置，并通过上述私人网络相互连接。客户端通过单独的网络与 Frangipani 服务器交谈，无法直接进入 Petal 服务器。

客户端可以使用主机操作系统支持的任何文件访问协议，例如 DCE/DFS，NFS 或 SMB，与 Frangipani 服务器交谈，因为 Frangipani 就像运行 Frangipani 服务器的机器上的本地文件系统。当然，支持连贯访问的协议（如 DCE/DFS）是最好的，以便在多个服务器中的 Frangipani 一致性不会被扔掉下来。理想情况下，该协议还应该支持从一个 Frangipani 服务器到另一个服务器的故障切换。刚才提到的协议并不直接支持故障切换，但在其他系统中使用了让新机器接管故障机器的 IP 地址的技术，并且可以在这里应用。 〔原文引注：[3, 25]〕

![Frangipani · 图 3](assets/thekkath-frangipani/p03-045.png)

**图 3**　客户端/服务器配置。Frangipani 服务器不仅可以为本地机器提供文件访问，而且可以通过标准网络文件系统协议连接的远程客户端机器。

除了安全之外，使用此客户端/服务器配置还有第二个原因。由于 Frangipani 运行在内核中，它不会快速移植到不同的操作系统或甚至不同的 Unix 版本。客户端可以从未支持的系统中使用 Frangipani，通过远程访问支持的系统。

<a id="s-7-49"></a>

### 2.3 讨论

将文件系统分为两层的想法——低层提供储存库和更高层次提供名称和目录，和文件——不是 Frangipani 独有的。我们所知道的最早的例子是通用文件服务器。然而，Petal 提供的存储设施与以前的系统相差异很大，也导致了不同的更高层次结构。第 10 节与以前的系统进行了详细的比较。 〔原文引注：[4]〕

Frangipani 设计以使用 Petal 提供的存储抽象。我们还没有充分考虑利用 NASD 等替代存储抽象的设计变化 13。 〔原文引注：[13]〕

石油提供可用储存，随着资源的增加，可扩大吞吐量和容量。然而，Petal 没有规定协调或在多个客户端之间共享存储。此外，大多数应用程序无法直接使用 Petal 客户端界面，因为它类似于磁盘而不是像文件。Frangipani 提供了一个文件系统层，使得 Petal 在保持和扩展其良好的特性时，对应用程序有用。

Frangipani 的优势在于它允许透明的服务器添加，删除和故障恢复。它可以通过将预先日记和锁定与一个可访问的，可供的商店相结合，轻松地做到这一点。

Frangipani 的另一个优势是，在系统运行期间，它能够创建一致的备份。Frangipani 的备份机制在第 8 节讨论。

![Frangipani · 图 4](assets/thekkath-frangipani/p04-055.png)

**图 4**　磁盘布局。为了简化数据结构，Frangipani 利用 Petal 的大小，稀缺的磁盘地址空间。每个服务器都有自己的日志和分配位图空间的区块。

Frangipani 设计的三个方面可能是有问题的。使用 Frangipani 与复制的 Petal 虚拟磁盘意味着记录有时发生两次，一次到 Frangipani 日志，一次在 Petal 本身。其次，Frangipani 在数据放置时不使用磁盘位置信息，因为 Petal 虚拟化了磁盘。最后，Frangipani 锁定了整个文件和目录，而不是单个块。我们没有足够的使用经验来在一般环境中评估我们的设计这些方面，但尽管如此，我们测试的工程工作负载的测量性能很好。

<a id="s-7-59"></a>

## 3 磁盘布局

Frangipani 利用 Petal 的大，稀疏的磁盘地址空间来简化其数据结构。这种想法提醒了过去对具有较大的内存地址空间的计算机编程工作。这里有太多地址空间，可以慷慨地分配。 〔原文引注：[8]〕

一个 Petal 虚拟磁盘有 264 字节的地址空间。只有在它们被写入时，Petal 只会将物理磁盘空间提交到虚拟地址。Petal 还提供了一个解约原语，释放了支持各种虚拟磁盘地址的物理空间。

为了保持内部数据结构的小，Petal 将相当大的数据块的空间投入和解除，目前为 64KB。也就是说，每一个 64 KB 的地址范围 132 216 465 137 1 2 216 8 中，一些数据已被写入并未被解约，都分配给它 64 KB 的物理磁盘空间。因此，Petal 客户端不能让他们的数据结构太稀少，或者太多的物理磁盘空间将会被浪费。图 4 显示了 Frangipani 如何分开虚拟磁盘空间。

第一个区域存储共享配置参数和家政信息。我们允许这个区域的虚拟空间是 1 兆字节，但实际上，目前仅使用了几千字节。

第二个地区存储日志。每个 Frangipani 服务器都获得部分空间以保持其私人日志。我们为这个区域保留了一个 TB（240 字节），分为 256 个日志。这一选择限制了我们目前执行到 256 个服务器，但可以很容易地调整。

第三个区域用于分配位图，描述其余区域中的哪些区块是自由的。每个 Frangipani 服务器都将部分位图空间锁定为其专用使用。当服务器的位图空间填满时，它会找到并锁定另一个未使用的部分。位图区域的时间为 3TB。

第四个区域包含内极。每个文件都需要一个内极来保存其元数据，例如时刻标签和指标显示其数据的位置。符号链接将其数据直接存储在内极中。我们已经制作了 512 字节的内极，大小是磁盘块，从而避免在服务器之间出现不必要的争端（假分享），如果两个服务器需要在同一块中访问不同的内极。我们分配了一个 TB 的内极空间，允许 231 个内极空间。配置位图和内节之间的映射是固定的，因此每个 Frangipani 服务器只将内节分配到新文件中，仅从内节空间的部分中分配位图的部分中分配。但任何 Frangipani 服务器都可以读取，写入或释放任何现有文件内码。

第五区域包含小数据块，每个数据块的尺寸为 4 KB（212 字节）。一个文件的第 64 KB（16 块）存储在小块中。如果一个文件的数量超过 64 KB，其余的文件将存储在一个大块中。我们为小块区分配 247 字节，从而允许其中最多 235 种，是信条数量的最大数的 16 倍。

其他部分的地址空间包含了大量的数据块。每个大区块都保留一个 TB 的地址空间。

我们使用 4KB 块的磁盘布局政策可能会受到更多的碎片化比更仔细地管理磁盘空间的政策。另外，每位因极分配 512 个字节是浪费空间的。我们可以通过将小文件存储在内极本身来缓解这些问题。我们通过设计获得的就是简单性，我们认为这是合理的抵消了额外的物理磁盘空间的成本。 〔原文引注：[29]〕

目前的方案限制了 Frangipani 的规模略低于 224 个大型文件（1600 万），其中一个大型文件是任何 64 KB 以上的文件。另外，任何文件都不能超过 16 个小块加上一个大块（64 KB 加上 1TB）。如果这些限制太小，我们可以轻松减少大块的尺寸，从而使更大的数量可用，并允许大文件跨度超过一个大块，从而增加最大的文件尺寸。如果 264 字节地址空间限制不足，一个 Frangipani 服务器可以支持多个 Frangipani 文件系统在多个虚拟磁盘上。

我们根据我们在以前的文件系统中使用经验来选择这些文件系统参数。我们相信我们的选择会为我们服务，但只有时间和使用才能证实这一点。设计的灵活性足够，我们可以以备份和恢复文件系统的成本实验不同的布局。

<a id="s-7-73"></a>

## 4 日志与恢复

Frangipani 使用预先重复记录元数据，以简化故障恢复和提高性能；用户数据没有记录。

每个 Frangipani 服务器都在 Petal 中有自己的私人日志。当一个 Frangipani 文件服务器需要更新元数据时，它首先创建描述更新的记录，并将其添加到其内存日志中。这些日志记录定期向 Petal 写出，按照他们描述的更新要求的顺序。（可选的是，我们允许记录记录进行同步编写. 这为高效的延迟提供了稍微更好的故障语义。只有在一个日志记录被写给 Petal 之后，服务器才会修改其永久位置的实际元数据。永久位置由 Unix 更新守护进程定期更新（大约每 30 秒）。

目前的实现中，日志的尺寸为 128 KB。鉴于 Petal 分配政策，日志将由两个不同的物理磁盘上的 64 KB 碎片组成。每日记所分配的空间作为循环缓冲器进行管理。随着日志的填充，Frangipani 将重新获得最古老的 25% 的日志空间，以获得新的日志。通常，所有回收区域的输入都会指向已向 Petal 写的元数据块（在之前的同步操作中），在这种情况下，不需要进行任何额外的 Petal 写的。如果还没有写出的元数据块，则在恢复日志之前完成该工作。鉴于日志的规模和 Frangipani 日志记录的典型尺寸（80 至 128 字节），如果在该间隔中修改元数据的约 1000 至 1600 次操作，则日志可以填充两个周期性同步操作之间。

如果一个 Frangipani 服务器崩溃，系统最终会检测到故障并运行恢复该服务器日志。失败可能会被失败服务器的客户端检测到，或者锁服务器要求失败服务器返回它持有的锁，但没有得到回复。恢复守护进程被暗示地授予了失败服务器日志和锁的所有权。守护进程发现日志的开始和结束，然后，你们检查每一记录，执行尚未完成的每份所述更新。日志处理完成后，恢复守护进程释放了所有的锁并释放了日志。其他 Frangipani 服务器可以由失败服务器进行无阻，而失败服务器本身也可以选择重启（随着空洞日志）。只要底层的 Petal 体积仍然可用，系统可以容忍无限数量的 Frangipani 服务器故障。

为了确保恢复可以找到日志的终点（即使磁盘控制器写出数据时也会失序），我们将一个单调的日志序列数量添加到每一个 512 字节的日志块。通过找到比前一个低的序列号，可以可靠地检测日志的结尾。

Frangipani 确保在多个日志存在的情况下，伐林和恢复工作正常。这需要注意几个细节。

首先，Frangipani 锁定协议，在下一节中描述，确保不同服务器请求相同数据的更新进行序列化。封闭污染数据的写入锁只能在原始锁定者或代表其运行的恢复守护进程给 Petal 写了污染数据后，改变所有者。这意味着最多一个日志可以为任何一个块保存未完成的更新。

第二，Frangipani 确保恢复仅适用于服务器收购了覆盖它们的锁后记录的更新，并且它仍然持有锁。为了确保锁定协议所强加的串行性不会被违反，这需要。我们通过强制执行一个更强的条件来保证：恢复永远不会取代描述已经完成的更新日志记录。为了实现后者，我们将每个 512 字节的元数据块都保留一个版本号码。包含多个区块的类目录等元数据，具有多个版本号码。记录记录更新的每个区块，记录包含了变更的描述和新版本号码。在恢复过程中，如果区块版本号比记录版本号小，则对区块的变更只应运行。

由于用户数据更新没有记录，只有元数据块为版本号码保留空间。这会造成复杂性。如果一个区块用于元数据，然后被释放，然后再用于用户数据，则在版本号码被任意用户数据覆盖后，可能不会适当跳过引用区块的旧日志记录。Frangipani 通过重复使用释放的元数据块来避免这一问题，而只是为了持有新的元数据。

最后，Frangipani 确保任何时候只有一个恢复守护进程试图重播特定服务器的日志区域。锁服务保证了这一点，通过授予活跃恢复守护进程专属锁定日志。

Frangipani 的记录和恢复方案假设磁盘写操作失败将单个部门的内容留在旧状态或新状态下，但从来都不会在两者结合中。如果一个部门受损，以至于读取它会返回 CRC 错误，Petal 内置复制通常可以恢复它。如果一个部门的两个副本都丢失，或者如果 Frangipani 的数据结构被软件漏洞破坏，则需要一个检查和维修元数据一致性工具（如 Unix fsck）。我们到目前为止还没有实施过这样的工具。

Frangipani 伐林不为其用户提供高层次的语义保证。它的目的是提高元数据更新的性能，并通过避免每次服务器故障时运行 FSC 等程序来加速故障恢复。只有元数据被记录，而不是用户数据，因此用户无法保证文件系统状态在故障后从他的角度来看是一致的。我们不认为这些语义是理想的，但它们与标准的本地 Unix 文件系统提供相同。在本地 Unix 文件系统和 Frangipani 中，用户可以通过在适当的检查点调用 `fsync` 来获得更好的语义一致性。

Frangipani 记录是应用技术的应用，首先为数据库开发，并后来用于其他几种基于日志的文件系统。Frangipani 不是一个日志结构文件系统；它不会把所有数据都保存在日志中，而是保持传统的磁盘数据结构，以一个小日志作为补充物来提供更好的性能和故障原子性。与上述其他基于日志的文件系统不同，但与日志结构的文件系统 Zebra 和 xFS 一样，Frangipani 保留多个日志。 〔原文引注：[2]、[9, 11, 16, 18]、[32]、[17]、[1]〕

> **原注**　2 本节中，字档包括目录，象征链接等。

<a id="s-7-89"></a>

## 5 同步与缓存一致性

由于多个 Frangipani 服务器都修改了共享的磁盘数据结构，需要仔细同步，以给每个服务器提供一致的数据视图，但随着负载增加或服务器添加，允许足够的同时扩展性能。为了实现必要的同步，Frangipani 使用多读者/单笔记本锁。当锁服务检测到冲突的锁定请求时，要求当前锁定者释放或降级锁定以消除冲突。

读取锁允许服务器从磁盘读取相关数据并缓存它。如果要求服务器释放其读取锁，它必须在遵守之前无效地撤销其缓存输入。写锁允许服务器读取或写入相关数据并缓存它们。服务器缓存的磁盘块副本只能与磁盘版本不同，只要它持有相关的写锁。因此，如果要求服务器释放其写锁或降级到读锁，它必须在遵守之前将污染数据写入磁盘。如果下调锁，它可以保留其缓存输入，但如果释放锁，必须无效。

而不是在打开或降级写锁时将脏数据冲到磁盘上，我们可以选择绕过磁盘直接将肮脏的数据传送给请求者。我们没有这样做是为了简单。首先，在我们的设计中，Frangipani 服务器不需要相互通信。他们只与 Petal 和锁服务器进行通信。其次，我们的设计保证，当服务器崩溃时，我们只需要处理该服务器使用的日志。如果直接转发污水缓冲器，并且有污水缓冲器的目的地服务器崩溃，则可在几台机器中传播指的是污水缓冲器日志的输入。这将对回收和在填充时收回日志空间造成问题。

我们将磁盘结构分为逻辑部分，每个部分都有锁。为了避免错误共享，我们确保一个单个磁盘部门不会包含多于一个可以共享的数据结构。我们把机载数据结构分为可锁定部分，目的是保持锁的数量相当小，避免在普通案件中出现锁定争议，锁服务不是系统中的瓶颈。

每个日志都是一个可以锁定的段子，因为日志是私人。位图空间也被划分为被锁定的部分，以便在分配新文件时没有争议。现在未分配给文件的数据块或内码由分配位图段的锁定保护，该区块将位标记为自由。最后，每个文件，目录或符号链接都是一个段子；也就是说，一个锁保护了内码和它指向的任何文件数据。这种每文件锁的细分性适用于工程工作负载，文件很少同时共享。其他工作负载可能需要更细颗粒式锁定。

一些操作需要原子更新多个包含不同锁的磁盘数据结构。我们通过全球范围内订购这些锁并以两个阶段购买它们来避免停滞。首先，服务器决定它需要什么锁。这可能包括获取和释放一些锁，例如在目录中查找名字。第二，它通过无线地址来分解锁，并逐个获得每个锁。服务器检查了它在第一阶段检查的任何物体是否在释放锁时被修改。如果是这样，它会释放锁和循环来重复第一阶段。否则，它执行操作，盗版了暗藏中的一些街区并写了一份日志记录。它保留每一个锁，直到它覆盖的污块被写回磁盘。

我们刚才描述的缓存一致性协议与 Echo，安德鲁文件系统，DCE/DFS 和 Sprite 中使用的客户端文件缓存协议相似。避免停滞的技术类似于 Echo。像 Frangipani 一样，Oracle 数据库（Oracle 平行服务器）也会把污染的数据写到磁盘上，而不是使用缓存到缓存传输。 〔原文引注：[26]、[19]、[21]、[30]〕

<a id="s-7-98"></a>

## 6 锁服务

Frangipani 从其锁服务中只需要一个小的，通用的功能集，我们不希望该服务在正常运行中成为性能瓶頸，所以许多不同的实现可以满足其需求。在 Frangipani 项目期间，我们使用了三种不同的锁服务实施，以及其他现有的锁服务可提供必要的功能，上面也许有一层薄的代码。

锁服务提供多读/单笔记锁。锁是粘性的；也就是说，一个客户端通常会保留一个锁直到另一个客户端需要一个矛盾的锁。（请记住，锁服务的客户端是 Frangipani 服务器。

锁服务处理使用租约的客户端失败情况 15，26。当客户端第一次联系锁服务时，它获得租约。所有客户端收购的锁都与租约有关。每个租约都有期限，目前在创建或最后续订后设定为 30 秒。客户端必须在期限前续签租约，否则服务部门将认为它失败。 〔原文引注：[15, 26]〕

网络故障可以阻止 Frangipani 服务器在未发生故障的情况下更新租约。当此发生时，服务器会丢弃其所有的锁和存储器内数据。如果暗藏处有脏东西，Frangipani 打开内部旗帜，导致用户程序随后所有要求返回错误的请求。文件系统必须拆除，以清除此错误条件。我们选择了这种严厉的报道方式，使得不知不觉的忽视是困难的。

我们最初的锁服务实施是单一的，将所有锁定状态保存在波动内存中的中央服务器。这种服务器对 Frangipani 来说是足够的，因为 Frangipani 服务器及其日志存储了足够的状态信息，即使锁服务在崩溃中失去全部状态。然而，锁服务故障会导致大规模的性能故障。

我们的第二个实现存储了锁状态在 Petal 虚拟磁盘，在返回客户端之前，将每个锁状态变化记录到 Petal。如果主要锁服务器崩溃，备份服务器会读取 Petal 的当前状态并接管继续提供服务。由于这种方案，故障恢复更透明，但普通案例的效果比集中式，内存方法更差。我们没有在进行下一次之前，完全执行从所有失败模式中自动收回的这一实施方法。

我们的第三个和最后的锁服务实现是完全分布式容错性和可扩展性能。它由一个集团相互合作的锁服务器和一个连接到每个 Frangipani 服务器的客户端模块组成。

锁服务将锁定为由 ASCII 字符串命名的表。表中的单个锁由 64 位整数命名。记住，单个 Frangipani 文件系统只使用一个 Petal 虚拟磁盘，尽管可以安装多个 Frangipani 文件体系在同一机器上。每个文件系统都有一个与其相关的表格。当安装 Frangipani 文件系统时，Frangipani 服务器会调用秘书，该服务器打开与该文件系统相关的锁表。锁服务器将在成功开放时给客户端提供租约标识符，该标识符用于他们之间的所有随后的通信。文件系统被拆除后，客户端关闭锁桌。

客户端和锁服务器通过非同步消息而不是 RPC 来通信，以尽量减少使用的内存量，并实现良好的灵活性和性能。锁定的基本消息类型是请求，授予，撤销和释放。请求和释放信息类型由管理员发送到锁服务器，而授权和撤销信息类型则从锁服务器发送到管理员。锁升级和降级操作也通过使用这些四种信息类型进行。

锁服务器使用耐故障分布式故障检测机制来检测锁服务器崩溃。这就是 Petal 使用的同样的机制。它基于服务器组之间及时交换心跳信息。它使用多数共识来容忍网络分区。

锁在服务器和每个客户端的内存。在我们目前的执行中，服务器每锁分配 112 字节的区块，此外，每个有未决或获准的锁定请求书的办事员每人可多出 104 字节。每个客户端每锁都使用了 232 个字节。为了避免由于粘性锁，不用太多的记忆，工作人员会丢弃已久不使用的锁（1 小时）。

在所有锁服务器上，使用 Lamport Paxos 算法经常复制不变的少量全球状态信息。锁服务使用了原本为 Petal 编写的 Paxos 的实现。全球状态信息包括锁服务器列表，每个锁负责服务的锁名单以及已经打开但尚未关闭每个锁表的秘书列表。这种信息用于达成共识，重新分配锁在锁服务器之间，恢复锁状态后的客户端锁服务器崩溃，并促进 Frangipani 服务器的恢复。为了提高效率，锁被分为大约一百个不同的锁组，并按组分配给服务器，而不是单独。 〔原文引注：[23]〕

锁有时会在锁服务器中重新分配，以补偿故障的锁服务器或利用新恢复的锁服务器。系统中永久增加或删除锁服务器时，类似的转让发生。在这种情况下，锁定总是重新分配，使每个服务器提供的锁定数量平衡，重新分配数量最小化，每个锁服务器都由一个锁服务器提供。转让过程发生在两个阶段。在第一阶段，失去锁的锁服务器将它们从内部状态中丢弃。在第二阶段，获得锁的锁服务器与开放相关锁表的客户端联系。服务器从服务器那里恢复了它们的新锁状态，并且服务器被通知它们的新服务器。

在 Frangipani 服务器崩溃时，它拥有的锁将无法释放，直到执行适当的恢复操作。具体来说，坠毁的 Frangipani 服务器日志必须处理，任何尚未更新的日志都必须写给 Petal。锁服务器将要求另一台 Frangipani 机器的客户端进行恢复，然后释放所有属于故障的 Frangipani 服务器的锁。为了确保专属访问日志，该秘书获得锁。这个锁本身就由租约所覆盖，这样锁服务将启动另一个回收过程，如果这一过程失败的话。

总体而言，Frangipani 能容忍网络分区。它会尽可能继续工作，无法继续时则有序停止。在多数 Petal 服务器仍在运行且能够相互通信时，Petal 可以继续工作；但如果虚拟磁盘的某些部分在多数派所在的分区中没有副本，那些部分就不可访问。只要大多数锁服务器仍在运行且彼此连通，锁服务就能继续工作。若某台 Frangipani 服务器与锁服务隔离，就无法续租。锁服务会判定该服务器已经失效，并利用它在 Petal 上的日志启动恢复。若服务器与 Petal 隔离，它就无法读写虚拟磁盘。不论哪种情况，服务器都会禁止用户继续访问受影响的文件系统，直到网络分区消失、文件系统重新挂载为止。

Frangipani 服务器的租约到期时存在一个小隐患。如果服务器其实并没有崩溃，只是因网络问题和锁服务失去联系，它就可能在租约过期之后仍尝试访问 Petal。Frangipani 服务器每次向 Petal 写入前，都会检查自己的租约是否仍然有效，以及接下来至少 `Δmargin` 秒内是否仍然有效。可是，Petal 收到写请求时并不做这种检查。如果从 Frangipani 检查租约到写请求抵达 Petal 之间隔了足够长的时间，租约就可能已经过期，锁也可能已经交给了其他服务器。我们将安全余量 `Δmargin` 设得足够大（15 秒），使这一问题在正常情况下不会发生，但仍然无法彻底排除这种可能。

今后我们希望消除这一隐患。一种可行的办法是给发往 Petal 的每个写请求加上过期时间戳，取值为生成写请求时的租约到期时间减去 `Δmargin`。然后，让 Petal 忽略一切时间戳早于当前时刻的写请求。只要 Petal 与 Frangipani 服务器之间的时钟偏差不超过 `Δmargin`，这种方法就能可靠地拒绝租约已经过期的写入。

另一种方法不要求时钟同步：将锁服务器与 Petal 集成，让每个发往 Petal 的写请求都带上从锁服务器取得的租约标识符。这样，Petal 就可以拒绝任何携带已过期租约标识符的写请求。

<a id="s-7-120"></a>

## 7 增加与移除服务器

随着 Frangipani 安装的增長和变化，系统管理员偶尔需要添加或移除服务器机器。Frangipani 设计使这项任务变得简单。

增加另一个 Frangipani 服务器到运行系统需要最小的管理工作。新的服务器只需要被告知使用哪个 Petal 虚拟磁盘以及在哪里找到锁服务。新服务器与锁服务联系以获得租约，从租约标识器确定使用的日志空间的一部分，并开始运行。管理员不需要触摸其他服务器，它们自动适应新服务器的存在。

移除一个 Frangipani 服务器更容易。仅仅关闭服务器就足够了。服务器在停止之前最好把所有污染数据都冲出去，并释放锁，但这并不完全必要。如果服务器突然停下来，下次需要其锁的时间恢复将在其日志上运行，将共享磁盘进入一致状态。管理员不需要触及其他服务器。

像 Petal 论文中描述的那样，可通过透明的方式添加和删除叶片服务器。锁服务器以类似的方式添加和删除。 〔原文引注：[24]〕

<a id="s-7-125"></a>

## 8 备份

让我们能够使用一个 Frangipani 文件系统的完整排放方式。任何时候，Petal 允许客户端创建虚拟磁盘的精确副本。快速快照副本与普通虚拟磁盘相同，但不能修改。实现使用复制技术以提高效率。快照是崩溃一致的；即，快照反映了连贯状态，如果所有 Frangipani 服务器崩溃，Petal 虚拟磁盘可能会被留下。

因此我们可以备份 Frangipani 文件系统只需拍个 Petal 快照然后复制到磁带。快照将包含所有日志，所以可以通过复制到新的 Petal 虚拟磁盘并运行恢复在每个日志上恢复。由于崩溃一致性，从快照恢复降低到恢复系统范围内的电源故障的问题。

我们可以改进这个计划稍微改变一下 Frangipani，创建快照，以在文件系统一级保持一致，无需恢复。我们能做到这一点，通过把所有 Frangipani 服务器都变成屏障的备份程序，使用由锁服务提供的普通全局锁实施。Frangipani 服务器在共享模式下获得此锁，以便进行任何修改操作，而备份过程则要求在独家模式下进行。当一个 Frangipani 服务器收到释放屏障锁的请求时，它将通过屏蔽所有修改数据的新文件系统呼叫进入屏障，清理了它储藏处里所有肮脏的数据然后释放了锁。当所有 Frangipani 服务器进入屏障时，备份程序可以获得独家锁；然后它会拍出 Petal 快照，释放锁。在此时，服务器将在共享模式中重新获得锁，正常运行恢复。

通过后者方案，新的快照可以作为一个 Frangipani 体积安装，而无需恢复。通过网上访问新卷可检索单个文件，或者可以在传统备份格式中将其放入磁带，而不会需要 Frangipani 进行恢复。然而，新卷必须是仅读的，因为目前的 Petal 快照仅读的。未来我们可能会扩展 Petal 来支持可写的快照，或者我们可能会在 Petal 上部署一个薄层来模拟它们。

<a id="s-7-131"></a>

## 9 性能

Frangipani 层结构使得比单层系统更容易构建，但人们可能会预计层层的性能会产生成本。在此节中，我们展示了 Frangipani 的表现不过是好的。

与其他文件系统一样，在 Frangipani 中延迟问题可以通过在磁盘前添加一个非挥发性内存缓冲器（NVRAM）直接解决。最有效的地方将 NVRAM 放在我们的系统是直接在物理磁盘和 Petal 服务器软件之间。为了此，普通的 PrestoServe 卡和司机足够，而不需要对 Petal 或 Frangipani 进行任何更改。Petal 服务器的 NVRAM 故障被 Petal 视为服务器故障的等价。

Frangipani 和 Petal 公司的若干方面相结合，提供了良好的产出规模。系统的两层都有相对性：多个 Frangipani 服务器，多个 Petal 服务器和多个磁盘臂，所有这些都在平行工作。当许多客户端使用系统时，这种平行性增加了总吞吐量。与一个集中网络文件服务器相比，Frangipani 应对热点更少的困难，因为文件系统处理被分开，转移到使用文件的机器。Frangipani 和 Petal 日志可以在一个日志中提交许多不同的客户端的更新（组提交），从而在负载下提供更好的日志吞吐量。执行大型写操作的单个客户端也受益于平行性，因为 Petal 在多个磁盘和服务器上将数据带。

<a id="s-7-135"></a>

### 9.1 实验环境

我们计划建造一个大型的存储试验床，其中将有 100 个 Petal 节点连接到数百个磁盘和 50 个 Frangipani 服务器。叶片节点将是连接到现货磁盘和网络的小型阵列控制器。Frangipani 服务器将是典型的工作站。这种试验床可以让我们在大型配置中研究 Frangipani 的性能。因为这还不是准备就绪，我们报告的数字来自一个较小的配置。

在下面报告的测量中，我们使用了 7 台 333 MHz DEC Alpha 500 5/333 机作为 Petal 服务器。每台机器都存储 9 个数字 RZ29 磁盘上的数据，这些磁盘是 3.5 英寸快速的 SCSI 驱动器，每个存储 4.3GB，平均搜索时间 9ms，持续传输速度 6MB/s。每台机器通过自己的 155Mbit/s 点到点连接连接连接到 24 端口的 ATM 开关。在下列指定的情况下，这些服务器上使用了含有 8MB 的 NVRAM 的 PrestoServe 卡。七个 Petal 服务器可以以总速率 100MB/s 提供数据。通过复制虚拟磁盘，Petal 服务器可以以 43MB/s 的总速度将数据沉没。

<a id="s-7-139"></a>

### 9.2 单机性能

本小部分将 Frangipani 代码路径与另一个 Unix vnode 文件系统，即 DIGITAL 高级文件系统（AdvFS）相比较。

我们使用 AdvFS 进行比较，而不是更熟悉的 BSD 衍生的 UFS 文件系统，因为 AdvFS 比 UFS 快得多。特别是在多个磁盘上，AdvFS 可以将文件分类，从而实现了我们的测试机器的 UFS 吞吐量几乎翻了一番。另外，与 UFS 不一样，AdvFS 使用像 Frangipani 这样的写操作前进日志。这显著降低了像文件创建这样的操作的延迟。无论是 AdvFS 还是 UFS 都在读取小文件和目录时具有类似的性能。 〔原文引注：[27]〕

我们用两台相同的机器对 AdvFS 和 Frangipani 档案系统进行了运行，其储存子系统具有类似的 I/O 性能。每台机器都有 225 MHz DEC Alpha 3000/700 CPU，拥有 192MB 的 RAM，由统一缓存缓存（UBC）管理。每个机器都通过自己的点到点连接连接到 ATM 开关。

Frangipani 文件系统不使用本地磁盘，而是通过 Petal 设备驱动程序访问复制的 Petal 虚拟磁盘。当通过 64 KB 的块大小使用原始设备界面访问时，Petal 驱动程序可以以大约 16MB/s 的速度读取和写入数据，从而满足了 ATM 链接到 Petal 服务器。处理器使用率约为 4%。Petal 磁盘的读取延迟约为 11ms。

文件系统使用存储子系统，性能相当于我们使用的 Petal 配置。它由 8 个数字 RZ29 磁盘组成，通过两个 10MB/s 快速 SCSI 字符串连接到两个后台控制器。当通过原始设备界面访问时，控制器和磁盘可以以大约 17MB/s 的速度提供数据，使用 4%。读取延迟约为 10ms.（我们可以将 AdvFS 文件系统连接到 Petal 虚拟磁盘，以确保两个文件系统都使用相同的存储子系统。之前的实验表明，如果在 Petal 上运行，AdvFS 将会约 4% 慢。为了以最佳的光线呈现 AdvFS，我们选择不这样做。 〔原文引注：[24]〕

我们不打算比较 Petal 的成本/性能与本地连接的磁盘。显然，提供 Frangipani 和 AdvFS 的存储子系统所需的硬件资源是非常不同的。我们的目标是表明，与现有的守则相比，Frangipani 的编码路径是有效的，商业档案系统良好运转。我们使用的硬件资源是非微不足道的，但这些资源在多个 Frangipani 服务器中被折扣。

表 1 和表 2 对标准基准标准的两个系统的性能进行比较。每张桌子有四个列。在 AdvFS Raw 列中，该基准是通过 AdvFS 直接访问本地磁盘运行的。在 AdvFS NVR 列中，基准值被重复运行，NVRAM 在本地磁盘前面插入。在 Frangipani Raw 列中，该基准是通过设备界面访问 Petal 的 Frangipani。在 Frangipani NVR 列中，Frangipani 配置通过添加 Petal 和磁盘之间 NVRAM 缓冲器进行了重新测试。所有数字均为指标的 10 个比分以上。标准偏差在所有情况下都不到平均值的 12%。

![Frangipani · 表 1](assets/thekkath-frangipani/p09-148.png)

**表 1**　修改安德鲁基准，取消运行。我们将两个文件系统配置的性能进行比较：在 Petal 和磁盘之间添加了一个 NVRAM 缓冲器，将 DIGITAL Unix 高级文件系统（AdvFS），Frangipani 和 Frangipani（NVRAM）进行本地访问（NVRAM 和无 NVRAM）。我们在每个阶段结束时将文件系统拆除。每个表格输入均为几秒钟的时间；较小的数字更好。

表 1 显示了修改安德鲁基准，这是一个广泛使用的文件系统基准。基准指标的第一阶段创造了目录的树。第二阶段将 350 KB 的 C 源文件复制到树上。第三阶段通过新树，检查每个文件和目录的状态。第四阶段是读取新树中的每一个文件。第五阶段将文件编译和链接。

不幸的是，使用修改的安德鲁基准标在标准形式进行比较测量很难。这是因为基准指标不考虑文件系统实施延迟的工作。根据标准的规定，在标准的某个阶段推迟的工作可以在后期阶段进行，因此不适当地对该阶段进行收费，而某些工作可以在标准的结束后推迟，因此从未被计算。

与传统的 Unix 文件系统一样，AdvFS 和 Frangipani 都将写出污染文件数据的成本推迟到下一次同步操作，用户可能明确要求或定期更新的守护进程在后台触发。然而，与传统的 Unix 文件系统不同，AdvFS 和 Frangipani 都是基于日志的，并且不会同步地将元数据更新写入磁盘。而是延迟到下一次同步，或者至少直到日志完成。

为了正确计算所有延期工作的来源，我们改变了基准，以便在每个阶段结束后拆除文件系统。我们选择卸载而不是使用同步调用，因为在数字 Unix 上，同步排队用于写入的肮脏数据，但不能保证在返回前已到达磁盘。表 1 显示的结果表明，在所有阶段，Frangipani 与 AdvFS 可比较。

表 2 显示了运行 Connectthon 基准结果。连接网基准测试个别业务或小型相关业务组，更深入地了解安德鲁基准中可见的差异的来源。像安德鲁基准一样，这个基准也不考虑延迟工作，所以我们再次在每个阶段结束时拆除了文件系统。

随着 NVRAM 的延迟，Frangipani 的延迟与 AdvFS 的延迟大致可比较，除了四项显著例外。测试 1，4，和 6 显示，创建文件，设置属性和读取目录需要更久的时间。但实际上，这些延迟是足够小的，用户无法忽视，因此我们没有尽力优化它们。

![Frangipani · 表 2](assets/thekkath-frangipani/p09-156.png)

**表 2**　连接与卸载操作的基准。我们运行 Connectathon 基准，每个测试结束时都包含一个未安装的操作。每个表格的输入均为几秒钟的时间，较小的数字更好。由于 AdvFS 中的错误，测试 5b 是异常的。

部分原因是，在此测试中，128 KB 日志会多次填写。如果我们翻倍的日志大小，时间减少到 0.89 和 0.86 秒。

文件读取测试（5b）速度更慢。由于其实施的特殊特征，AdvFS 在文件读取测试上表现得很好。在读操作测试的每次反复，基准标志在读取之前将系统调用到缓冲缓存中无效的文件。目前的 AdvFS 实施似乎忽略了这一无效性指令。因此，读操作测试测量了 AdvFS 读取的性能，而不是从磁盘。当我们使用冷的 AdvFS 文件缓存重新测试时，性能与 Frangipani（1.80 秒，无论是带或没有 NVRAM）相似。

我们将进一步报告一个 Frangipani 服务器在读取和写入大型文件时所实现的吞吐量。文件读者坐在循环中读取 10 个文件。在循环的每次回复之前，它将文件的内容从缓冲缓存中清除。文件编写器坐在循环中重复写一个大型（350 MB）的私有文件。文件足够大，以使磁盘上有稳定的写流量。读写测试都进行了几分钟，我们注意到，产出没有显著变化。时间平均稳定状态的结果在表 3 中概括。存在或缺少 NVRAM 对时间的影响很小。

一台 Frangipani 机器可以以大约 15.3MB/s 的速度写数据，这大约是我们机器上 ATM 链接和 UDP/IP 软件所设定的 96% 的限制。Frangipani 通过将笔记集成到自然排列的 64 KB 块来实现了很好的表现。由于 Frangipani 偶尔（例如，在同步过程中）必须将部分数据写成较小的块，因此最后 4% 很难占据。使用较小的块大小减少了 UDP/IP 堆积中可用的最大吞吐量。Frangipani 服务器 CPU 使用率约为 42%，而 Petal 服务器 CPU 并不是瓶頸。

![Frangipani · 表 3](assets/thekkath-frangipani/p10-163.png)

**表 3**　通过 Frangipani 和 CPU 使用。我们展示了 Frangipani 在读取和写大文件的表现。

一台 Frangipani 机器可以以 10.3MB/s 的速度读取数据，使用 25% 的 CPU。我们认为，改变 Frangipani 使用的读操作头算法可以改进这一表现。Frangipani 目前使用了从 BSD 衍生文件系统 UFS 借来的读操作前进算法，它比 AdvFS 使用的算法更有效。

为了比较，AdvFS 可以在访问两个控制器连接的八个 RZ29 磁盘上条纹的大型文件时以大约 13.3MB/s 的速度写数据。处理器使用率约为 80%。读取性能为大约 13.2MB/s，CPU 使用率为 50%。我们认为 AdvFS 的性能可以通过更多调节来改善. 它们的功能是很好的。值得注意的是，尽管 Frangipani 使用简单的政策来阐述数据，但其延迟和写入吞吐量与使用更精密的传统文件系统相比。

由于延迟关键的元数据更新是非同步记录的，而不是在现场进行同步的，因此 Frangipani 具有良好的写入延迟。文件系统如 UFS，同时更新元数据，必须更加谨慎地处理数据的配置。单独实验中，这里没有说明，即使在 Frangipani 同步更新日志时我们发现，性能仍然相当好，因为日志分布在大型毗连区块中，而且由于内核记录和档案记录系统吸收了大部分写时的延滞。

Frangipani 实现了良好的写入完成量，因为大型文件在许多磁盘和机器上相毗的 64 千兆 B 单位中被分光，Frangipani 可以利用这一结构固有的平行主义。由于同样的原因，Frangipani 对大型文件的读量也很好。

提醒从第 3 节，64 KB 小于文件的单个 4 KB 块不能连续分配在磁盘上。另外，Frangipani 不为小文件进行预读，所以它不能总是隐藏磁盘寻找访问时间。因此，Frangipani 可能在小文件上读数性能不佳。为了量化小读数性能，我们运行了一项实验，其中一个 Frangipani 机器上的 30 个过程试图在无效的缓存后读取独立的 8KB 文件。Frangipani 的吞吐量为 6.3MB/s，CPU 是瓶頸。通过使用 4 KB 块的原始设备接口访问的 Petal 可提供 8 MB/s。因此，在此情况下，Frangipani 获得了可实现的最大吞吐量的约 80%。

<a id="s-7-171"></a>

### 9.3 扩展性

本节研究了 Frangipani 的扩展特性。理想的情况是，我们希望看到业务上的拖延保持不变，并且看到将服务机线性地按比例增加的吞吐量。

![Frangipani · 图 5](assets/thekkath-frangipani/p10-173.png)

**图 5**　在修改的安德鲁基准上进行了 Frangipani 规模化。几个 Frangipani 服务器同时在独立的数据集上运行了修改的安德鲁基准。对于一个 Frangipani 机器完成基准时，x 轴显示了平均时间。

图 5 显示了扩展对运行修改安德鲁基准的效果。在这个实验中，我们测量了一个 Frangipani 机器完成基准的平均时间。这项实验模拟了一些用户在共享数据库上进行程序开发的行为。我们注意到，随着 Frangipani 机器的添加，对潜伏期的负面影响最小。事实上，在单机和六台机器实验之间，平均延迟仅增加了 8%。这并不奇怪，因为基准表现出很少的写入共享，我们预计随着服务器增加，延迟不会受到影响。

![Frangipani · 图 6](assets/thekkath-frangipani/p10-176.png)

**图 6**　在未保存的读数上进行 Frangipani Scaling。几个 Frangipani 服务器同时读取相同的文件。点线显示了线性加速曲线进行比较。

图 6 说明了 Frangipani 在未存储数据上的读量。在这个测试中，我们将读者复制在多个服务器上进行单服务器实验。测试持续了几分钟，我们观察到稳定状态的吞吐量变化很小。根据图表，Frangipani 在此测试中表现出了卓越的规模化。我们正在安装更多的机器上的 Frangipani，并且我们期望读取总性能会增加直到它能让 Petal 服务器的能力饱和。

图 7 说明了 Frangipani 的写入吞吐量。在此，单服务器实验的作者被复制在多个服务器上。每个服务器都会有不同的文件。实验持续了几分钟，我们在此间隔中观察到稳定状态的吞吐量很少变化。由于实验中没有锁定纠纷，因此性能可以很好地扩大，直到 ATM 链接到 Petal 服务器都充满了。由于虚拟磁盘被复制，因此从 Frangipani 服务器的每一个写操作都变成了两个写操作。

![Frangipani · 图 7](assets/thekkath-frangipani/p11-180.png)

**图 7**　Frangipani 在写入上进行扩展。每个 Frangipani 服务器都会写一个大型的私人文件。点线显示了线性加速曲线进行比较。由于 Petal 服务器的 ATM 链接变得充满。

<a id="s-7-183"></a>

### 9.4 锁争用的影响

由于 Frangipani 使用粗粒度的锁定整个文件，因此研究锁定争端对性能的影响很重要。我们报告了三个实验。

第一个实验测量了读取/写入共享对文件的影响。一个或多个读者对抗一个写入者争取相同的大文件。文件最初不会被读者或作者缓存。读者读取文件顺序，而作者则重写整个文件。结果，作者会多次获得写入锁，然后再调用来降级，以便读者可以获得读字锁。这种回调导致编写者将数据抛入磁盘。同时，每个读者反复获得读取锁，然后得到回调释放它这样写入者就可以得到写入锁。这种回调使读者无效其缓存，所以在重新获取锁后的下一次读取必须从磁盘中获取数据。

![Frangipani · 图 8](assets/thekkath-frangipani/p11-186.png)

**图 8**　Frangipani 读者/写入者争端。一个或多个 Frangipani 服务器读取共享文件，而一个 Frangipani 服务器则写出相同的文件。我们展示了读取前进对性能的影响。

我们在实验中观察到的第一结果是意想不到的。我们的分布式锁经理设计公平发放锁，模拟表明，执行过程就是这样。如果单独的写入者和读者以统一的速度提出锁定请求，它们将以圆形方式提供服务，因此连续的写入锁的赠款将由读取锁的赠款分开给读操作人员。在两次降级回调之间的间隔中，人们预计随着读者增加，读请求数量和总读量量将增加。在极限时大，规模将是线性。但我们在实验中没有观察到这种行为。读数吞吐量在两个读数运行后，就会以 2MB/s 左右的速度平坦化，如图 8 中的线条所示。像图 6 所示，当没有锁定纠纷时，这仅仅是两个 Frangipani 服务器所能实现的 10% 左右。

我们猜测这种异常行为是由读取先造成的，所以我们重复了没有读取先检查的实验。在存在大量读取/写入纠纷的情况下，读取前面是不利的，因为当一个读者被召回来释放锁时，它必须无效地删除其缓存。如果在缓存中存在未被传递给客户端的读操作前数据，则必须丢弃，读取工作被证明是浪费的。读者做了额外的工作，所以他们不能像写入者一样快速地请求锁定。通过重新进行读取前进残疾人试验，得到了预期的扩展结果，如图 8 中的固体线所示。

我们可以让用户明确禁用特定文件的前阅，或者设计一个能够识别这种情况并自动禁用前阅. 我们可以让用户使用。首先，实现的方法很简单，但会影响 Frangipani 本身以外的操作系统内核部分，使其在未来的内核版本中无法支持。这种方法似乎更好，但我们还没有设计或测试适当的精灵学。

![Frangipani · 图 9](assets/thekkath-frangipani/p11-192.png)

**图 9**　数据大小对读者/写入者的争端的影响。一个或多个 Frangipani 读者与一个 Frangipani 写入者分享不同的数据。在这个实验中，雷达头被禁用了。

第二次实验是第一次的变化。在这里，读者像以前一样运行，但编写者修改了不同的文件数据量。由于 Frangipani 对整个文件加锁，无论写入者采用什么方式写入，读取者都得让自己对该文件的全部缓存失效。然而，当作者更新少量的数据块时，读者将能够更快地获得锁，因为作者只需要将更小的数据量流入磁盘。图 9 显示了 Frangipani（读取前进障碍者）的表现，当读者和写入者同时共享不同数量的数据时。像预期的那样，当共享数据较小时，我们得到更好的性能。第三次实验测量了写/写共享文件的影响。作为一个基本案例，一个 Frangipani 服务器会单独编写一个文件。然后我们添加了 Frangipani 服务器来写同一份文件并测量性能的退化。编写者将文件数据修改成 64 KB 的块。由于 Frangipani 完成了整个文件锁定，作者使用的抵消对本测试无关。我们发现，所有作者看到的总带宽从单机写入器的 15MB/s 下降到两个或更多的写入器的 1MB/s。这并不奇怪，因为多个编写者试图修改文件，几乎每次写系统调用都会导致锁撤销请求。这种撤销请求导致锁持有人将其污染数据流向 Petal。每次发起写系统调用都要撤销锁，而每次调用只会把 64 KB 数据标记为脏，因此吞吐量相当有限。面积较小的街区，吞吐量甚至更小。

我们没有很多经验，工作负载显示同时写操作共享。如果需要，我们认为将 Frangipani 延伸到实施字节范围锁定（6）或阻塞锁定是最简单的。这将提高读写同一个文件的不同部分工作负载的性能，使其与当前系统中写不同的文件的性能相似。在多台机器同时读取和写出相同文件块的工作负载中，在使用文件系统作为进程间通信通道时，将执行如上所示。Frangipani 只是没有针对此类工作负载。 〔原文引注：[6]〕

<a id="s-7-197"></a>

## 10 相关工作

像 Frangipani 一样，剑桥（或通用）文件服务器采用了两层方法来构建文件系统。然而，不同层次的分离与我们的分离完全不同。文件和指数，这是其客户端提供两个抽象的。基于 CFS 的文件系统可以使用这些抽象来实现文件和目录。在 CFS 和 Petal 之间有一个主要的区别是，在 CFS 中，一个机器管理所有存储。 〔原文引注：[4, 28]〕

NFS（31，33）不是文件系统本身，只是一个远程文件访问协议。基于 NFS 协议，缓存一致性概念很弱，其无状态设计要求客户端经常访问服务器，以保持即使是这种水平的一致性。Frangipani 提供了一个强有力的一致，单一的系统视图，使用一种维护更多状态的协议，但消除了对服务器的不必要访问。 〔原文引注：[31, 33]〕

亚德鲁文件系统（AFS）及其分支 DCE/DFS 提供了比 NFS 更好的缓存性能和一致性。它们的可扩展性与 Frangipani 不同。Frangipani 提供了一个统一的集群文件系统，从一个存储池中获取，并且可以扩展到一个共同的管理下跨越许多机器的磁盘驱动器。相比之下，AFS 拥有全球名称空间和安全架构，允许一个人在一个广泛的区域内连接许多单独的文件服务器和客户端。我们认为 AFS 和 Frangipani 的扩展方法是互补的；如果 Frangipani 服务器将该文件系统导出到广泛客户端，使用 AFS 或 DCE/DFS 名称空间和访问协议，就会有很好的意义。 〔原文引注：[19]、[21]〕

像 Frangipani 一样，Echo 文件系统是基于日志，复制数据以确保可靠性和访问路径以确保可用性，允许数量跨越多个磁盘，并提供一致的缓存。然而，Echo 并没有分享 Frangipani 的可扩展性。每个 Echo 音量可由一次只有一台服务器管理，并将其转移到一个指定备份。音量只能覆盖尽可能多的磁盘，才能连接到一台机器。在磁盘服务上，文件服务的内部层次设置，但 Echo 实现要求两个层都在同一机器上的相同地址空间中运行，与 Echo 的经验表明服务器 CPU 是一个瓶頸。 〔原文引注：[5, 18, 26, 35]〕

像 Frangipani 一样，VMS Cluster 文件系统 14 将文件系统处理卸载到一个集群的单个机器上。每个集群成员都在共享物理磁盘上运行了文件系统代码的自己的实例，并由分布式锁服务提供同步。通过特殊目的集群互联网来访问共享物理磁盘，可以直接连接磁盘控制器，或者通过以太网等普通网络和作为磁盘服务器的机器访问。Frangipani 在设计上以几种方式改进了这一设计，共享的实物磁盘由 Petal 提供的共享可缩放虚拟磁盘取代，Frangipani 文件系统基于日志，用于快速故障恢复，Frangipani 提供了广泛的数据和元数据储存，以便改进业绩。 〔原文引注：[14]〕

文件系统 Spiralog 也将其文件系统处理卸载到单个集群成员上，这些集群成员运行在共享存储系统层以上。在 Spiralog 中，层间接的区别与原始 VMS 集群文件系统和 Petal 不同。下层既不是像文件，也不是像磁盘；相反，它提供了稳定存储的字节阵列，并允许原子行动在阵列内任意分散的字节阵列更新。螺旋式分层简化了文件系统，但相当复杂了存储系统。与此同时，Spiralog 存储系统没有 Petal 的可扩展性或容错性；Spiralog 的容量只能跨越连接到一个机器的磁盘，并且宕机器崩溃时无法使用。 〔原文引注：[20]〕

虽然被设计为集群文件系统，但 Calypso11 与 Echo 相似，而不是 VMS Clusters 或 Frangipani。像 Echo 一样，Calypso 存储文件在多端口的磁盘上。直接连接到每个磁盘的机器之一作为存储在磁盘上的数据的文件服务器；如果该机器失败，另一个机器接管。其他 Calypso 集团成员作为文件系统客户端访问当前服务器。像 Frangipani 和 Echo 一样，客户端都有缓存，保持一致的多读者/单笔记本锁定协议。 〔原文引注：[11]〕

为了比较，Calypso 的作者还建立了一个共享磁盘风格的文件系统，称为 PJFS。卡利普索比 PJFS 更好，导致他们放弃了共享磁盘的方法。在两个主要方面，PJFS 与 Frangipani 不同。首先，它的下层是一个集中式磁盘服务器，而不是像 Petal 这样的分布式虚拟磁盘。第二，PJFS 中的所有文件服务器机器都共享一个共同的日志。共有日志证明是性能瓶頸。像 Frangipani 一样，PJFS 将共享的磁盘锁定到整个文件的细度。这种细分性导致了大量文件同时在多个节点之间共享的工作负载的性能问题。我们预计目前的 Frangipani 实现将会遇到类似的工作负载问题，但如上述 9.4 节所述，我们可以采用字节范围锁定。 〔原文引注：[12]〕

在共享逻辑磁盘上，Shillner 和 Felten 建立了一个分布式文件系统。在它们的系统中，层次的结构类似于我们的：在下层，多个机器合作实现一个逻辑磁盘。在上层，多个独立机器在一个逻辑磁盘上运行相同的文件系统代码，所有这些都提供访问相同的文件。与彼塔尔不同，他们的逻辑磁盘层不会提供冗余。系统可以恢复一个节点失败和重启时，但它不能动态配置失败节点或配置在额外的节点。他们的文件系统使用密切排序的元数据，不像 Frangipani 那样记录。与记录一样，他们的技术避免了在服务器崩溃后需要全面元数据扫描（fsck）来恢复一致性，但与记录不同，坠机时会失去自由区块的踪迹，偶尔需要扫描垃圾收集才能再找到。我们无法比较他们的系统的性能与我们目前的性能，因为他们的文件系统层的性能数字不存在。 〔原文引注：[34]〕

在精神上，xFS 文件系统最接近 Frangipani。实际上，这两种系统的目标基本上是一样的。两者都试图将文件管理责任分配到多台机器上，并提供良好的可用性和性能。Frangipani 实际上是无服务器的，就像 xFS 一样。服务分布在所有机器上，并且可以在每个机器上配置 FranjiPani 服务器和 Petal 服务器。封锁的质量比 xFS 更大，它支持区块级锁定。 〔原文引注：[1, 36]〕

我们的工作与 xFS 有两个主要的不同：

首先，我们文件系统的内部组织和与存储系统的接口与 xFS 显著不同。与 Frangipani 不同，xFS 为每个文件都有预先设计的管理器，其存储服务器是日志结构的。相反，Frangipani 是作为使用 Petal 的一组合作机器组成的，作为共用商店，有单独的锁服务，用于货币汇兑控制。我们的模型更简单，提醒多线程共享内存程序通过一个共同的存储器进行通信并使用锁来同步。这种模型允许我们处理文件系统恢复和服务器添加和删除的机器的数量远低于 xFS 所需，这使得我们的系统更容易实现和测试。

首先，我们解决了文件系统恢复和重组问题。迄今为止，xFS 工作已将这些问题作为开放的问题。

我们希望将 Frangipani 的性能与 xFS 的性能进行比较，但目前的 xFS 原型还需要完成相当大的性能工作。现在的系统之间的比较将是过早的，对 xFS 不公平的。 〔原文引注：[1]〕

<a id="s-7-214"></a>

## 11 结论

Frangipani 文件系统为所有用户提供了一致的，共享的访问，同时可扩展，随着用户社区的增長，提供更多的存储空间，更高的性能和负载平衡。尽管部件故障，但它仍然可用。它需要很少的人类管理，随着增加的设备的增加，管理不会变得更加复杂。

由于它的双层结构，由多个文件服务器组成，在共享的 Petal 虚拟磁盘上运行相同的简单的文件系统代码。采用 Petal 作为下层提供了几个好处。为了实现高可用性，Petal 实现了数据复制，而 Frangipani 不需要这样做。任何服务器都可以服务于任何文件，任何机器都可以在服务器故障时运行恢复。我们可以简化 Frangipani 在磁盘上的数据结构。

也尽管 Frangipani 的简单数据布局和分配政策，我们对其表现感到很高兴。初步的性能测量，Frangipani 已经与 DIGITAL Unix 文件系统的生产系统相似，我们期待随着进一步的调整而得到改善。Frangipani 已经表现出到我们测试床配置尺寸（七个 Petal 节点和六个 Frangipani 节点）的良好扩展性能。结果让我们对系统的扩展继续保持乐观态度。

我们的未来计划包括将 Frangipani 部署用于日常使用。我们希望在正在装货的原型方面获得更多的经验，以较大的配置测试其可缩放性，实验细粒的锁住，完成备份工作。最后，我们希望 Frangipani 的想法能够成为商业产品。

<a id="s-7-220"></a>

## 致谢

我们感谢迈克伯罗斯，迈克施罗德和普尼特库马对 Frangipani 设计的有用建议以及对这篇论文的评论。费 Chang 作为一个夏季项目实施了早期的 Frangipani 原型。匿名的裁判和我们的牧人约翰威尔克斯建议改进报纸。辛蒂亚希巴德提供了编辑帮助。

<a id="s-7-222"></a>

## 参考文献

\[1] Thomas E. Anderson, Michael D. Dahlin, Jeanna M. Neefe, David A. Patterson, Drew S. Roselli, and Randolph Y. Wang. Serverless network file systems. ACM Transactions on Computer Systems, 14(1):41–79, February 1996.

\[2] Philip A. Bernstein, Vassos Hadzilacos, and Nathan Goodman. Concurrency Control and Recovery in Database Systems. Addison-Wesley, 1987.

\[3] Anupam Bhide, Elmootazbellah N. Elnozahy, and Stephen P. Morgan. A highly available network file server. In Proceedings of the Winter USENIX Conference, pages 199–205, January 1991.

\[4] A. D. Birrell and R. M. Needham. A universal file server. IEEE Transactions on Software Engineering, SE-6(5):450– 453, September 1980.

\[5] Andrew D. Birrell, Andy Hisgen, Charles Jerian, Timothy Mann, and Garret Swart. The Echo distributed file system. Research Report 111, Systems Research Center, Digital Equipment Corporation, September 1993.

\[6] Michael Burrows. Efficient Data Sharing. PhD thesis, University of Cambridge, September 1988.

\[7] C. Chao, R. English, D. Jacobson, A. Stepanov, and J. Wilkes. Mime: A high performance parallel storage device with strong recovery guarantees. Technical Report HPL-CSP-92- 9, Hewlett-Packard Laboratories, November 1992.

\[8] Jeffrey S. Chase, Henry M. Levy, Michael J. Feeley, and Edward D. Lazowska. Sharing and protection in a single-address-space operating system. ACM Transactions on Computer Systems, 12(4):271–307, November 1994.

\[9] Sailesh Chutani, Owen T. Anderson, Michael L. Kazar, Bruce W. Leverett, W. Anthony Mason, and Robert N. Sidebotham. The Episode file system. In Proceedings of the Winter USENIX Conference, pages 43–60, January 1992.

\[10] Wiebren de Jonge, M. Frans Kaashoek, and Wilson C. Hsieh. The logical disk: A new approach to improving file systems. In Proc. 14th Symp. on Operating Systems Principles, pages 15–28, December 1989.

\[11] Murthy Devarakonda, Bill Kish, and Ajay Mohindra. Re-covery in the Calypso file system. ACM Transactions on Computer Systems, 14(3):287–310, August 1996.

\[12] Murthy Devarakonda, Ajay Mohindra, Jill Simoneaux, and William H. Tetzlaff. Evaluation of design alternatives for a cluster file system. In Proceedings of the Winter USENIX Conference, pages 35–46, January 1995.

\[13] Garth A. Gibson, David F. Nagle, Khalil Amiri, Fay W. Chang, Eugene M. Feinberg, Howard Gobioff, Chen Lee, Berend Ozceri, Erik Riedel, David Rochberg, and Jim Zelenka. File server scaling with network-attached secure disks. In Proceedings of the ACM International Conference on Measurements and Modeling of Computer Systems (Sigmetrics ’97), pages 272–284, June 1997.

\[14] Andrew C. Goldstein. The design and implementation of a distributed file system. Digital Technical Journal, 1(5):45– 55, September 1987. Digital Equipment Corporation, 50 Nagog Park, AK02-3/B3, Acton, MA 01720-9843.

\[15] Cary Gray and David Cheriton. Leases: An efficient fault-tolerant mechanism for distributed file cache consistency. In Proc. 12th Symp. on Operating Systems Principles, pages 202–210, December 1989.

\[16] Robert Hagmann. Reimplementing the Cedar file system using logging and group commit. In Proc. 11th Symp. on Operating Systems Principles, pages 155–162, November 1987.

\[17] John H. Hartman and John K. Ousterhout. The Zebra striped network file system. ACM Transactions on Computer Systems, 13(3):274–310, August 1995.

\[18] Andy Hisgen, Andrew Birrell, Charles Jerian, Timothy Mann, and Garret Swart. New-value logging in the Echo replicated file system. Research Report 104, Systems Re-search Center, Digital Equipment Corporation, June 1993.

\[19] John H. Howard, Michael L. Kazar, Sherri G. Menees, David A. Nichols, M. Satyanarayanan, Robert N. Sidebotham, and Michael J. West. Scale and performance in a distributed file system. ACM Transactions on Computer Systems, 6(1):51–81, February 1988.

\[20] James E. Johnson and William A. Laing. Overview of the Spiralog file system. Digital Technical Journal, 8(2):5–14, 1996. Digital Equipment Corporation, 50 Nagog Park, AK02- 3/B3, Acton, MA 01720-9843.

\[21] Michael L. Kazar, Bruce W. Leverett, Owen T. Anderson, Vasilis Apostolides, Ben A. Bottos, Sailesh Chutani, Craig F. Everhart, W. Antony Mason, Shu-Tsui Tu, and Edward R. Zayas. DEcorum file system architectural overview. In Proceedings of the Summer USENIX Conference, pages 151–164, June 1990.

\[22] Nancy P. Kronenberg, Henry M. Levy, and William D. Strecker. VAXclusters: A closely-coupled distributed system. ACM Transactions on Computer Systems, 4(2):130–146, May 1986.

\[23] Leslie Lamport. The part-time parliament. Research Re-port 49, Systems Research Center, Digital Equipment Corporation, September 1989.

\[24] Edward K. Lee and Chandramohan A. Thekkath. Petal: Distributed virtual disks. In Proc. 7th Intl. Conf. on Architectural Support for Programming Languages and Operating Systems, pages 84–92, October 1996.

\[25] Barbara Liskov, Sanjay Ghemawat, Robert Gruber, Paul Johnson, Liuba Shrira, and Michael Williams. Replication in the Harp file system. In Proc. 13th Symp. on Operating Systems Principles, pages 226–238, October 1991.

\[26] Timothy Mann, Andrew Birrell, Andy Hisgen, Charles Jerian, and Garret Swart. A coherent distributed file cache with directory write-behind. ACM Transactions on Computer Systems, 12(2):123–164, May 1994.

\[27] Marshal Kirk McKusick, William N. Joy, Samuel J. Leffler, and Robert S. Fabry. A fast file system for UNIX. ACM Transactions on Computer Systems, 2(3):181–197, August 1984.

\[28] James G. Mitchell and Jeremy Dion. A comparison of two network-based file servers. Communications of the ACM, 25(4):233–245, April 1982.

\[29] Sape J. Mullender and Andrew S. Tanenbaum. Immediate files. Software—Practice and Experience, 14(4):365–368, April 1984.

\[30] Michael N. Nelson, Brent B. Welch, and John K. Ousterhout. Caching in the Sprite network file system. ACM Transactions on Computer Systems, 6(1):134–154, February 1988.

\[31] Brian Pawlowski, Chet Juszczak, Peter Staubach, Carl Smith, Diane Lebel, and David Hitz. NFS version 3 design and implementation. In Proceedings of the Summer USENIX Conference, pages 137–152, June 1994.

\[32] Mendel Rosenblum and John K. Ousterhout. The design and implementation of a log-structured file system. ACM Transactions on Computer Systems, 10(1):26–52, February 1992.

\[33] Russel Sandberg, David Goldberg, Steve Kleiman, Dan Walsh, and Bob Lyon. Design and implemention of the Sun network filesystem. In Proceedings of the Summer USENIX Conference, pages 119–130, June 1985.

\[34] Robert A. Shillner and Edward W. Felten. Simplifying distributed file systems using a shared logical disk. Technical Report TR-524-96, Dept. of Computer Science, Princeton University, 1996.

\[35] Garret Swart, Andrew Birrell, Andy Hisgen, Charles Jerian, and Timothy Mann. Availability in the Echo file system. Re-search Report 112, Systems Research Center, Digital Equipment Corporation, September 1993.

\[36] Randy Wang, Tom Anderson, and Mike Dahlin. Experience with a distributed file system implementation. Technical report, University of California, Berkeley, Computer Science Division, June 1997.

\[37] Edward Wobber, Martin Abadi, Michael Burrows, and Butler Lampson. Authentication in the Taos operating system. ACM Transactions on Computer Systems, 12(1):3–32, February 1994.
