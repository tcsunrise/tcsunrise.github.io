---
title: Java并发 | 搭建理解Java并发的心智地图
date: 2026-11-27
description: 本文尝试用线程、任务和数据三块“基础地图”构建一个理解Java并发编程的心智模型
categories: 
- Java
tags:
- Concurrency
---

我一直在找一个简单清晰的心智模型去描述并理解一个领域的技术，毕竟这些都是证明论证好的理论事实，
不需要我做知识创新，理论上我只需要理解并组织起来就行。

很多时候我们都会钻到一个技术的细节里面，而忽略了时而也需要从细节里跳出来，去理解这个技术的背景，
建立一个整体的认知。它是一种全图视角，或者说一张基础地图，有点像游戏 Clash of Clans，Stardew Valley
或 Minecraft，从一块小地图开始，不断向外扩展。依据这个简单的心智模型，我可以不断探索和实践所有的
细节，当别人在微信或者工作群里分享一个链接的时候，或者看到一篇文章，看到一段代码，我可以快速定位在
这张地图上所属的位置，并抓到分享者或者文章的背景和关键思想。


## 三块基础地图

以Java并发编程举例，我认为初始的地图只有三块：线程（_Threads_）、任务（_Tasks_）和数据（_Data_），
基本上所有的并发技术都可以从这三点出发，沿着指定的路径定位到。如果没有找到，说明自己的知识点还存在
欠缺，就需要找到合适的叶子节点并挂上，完善现有的知识体系。

```text
            Java Concurrency
                   |
    +--------------+--------------+
    |              |              |
Threads          Tasks           Data
```

那如何理解线程，任务和数据这三者之间的关系？这三者是密不可分的整体，任何一个并发程序，都脱离不开
这三者的合作。**线程是任务的载体，任务运行在线程之内，任务是业务逻辑，而业务逻辑需要操控数据。**


## 线程

线程是理解并发的基础，理解了线程可帮助我们更好地理解任务和数据，所以我们可以先看下理解下什么是线
程？

从已知很早很早之前的穿孔卡片计算机[^1]，那个时候计算机同时只能运行一个程序，同时只能一个人使用，
所以后来人们创造了操作系统，将硬件资源通过进程进行划分，支持多个人多个程序同时使用，极大地提高
了计算机的利用率并降低和分摊了高额的计算机费用。那后来就有了在进程内又划分成了线程，就是所说的
“进程是操作系统资源分配的基本单位，而线程是操作系统调度的基本单位”。

那为什么会有并发程序安全问题呢？是因为线程是通过所处进程进行组织的，一个进程内的线程共享这个进程
内的内存和CPU等硬件资源。由于Java的对象绝大多数情况下是在JVM的堆上分配的，而堆是JVM进程内所有线程
可以共同访问的资源，在不同CPU核心上运行的线程会对堆上的数据并发访问，导致数据竞争。

依据局部性原理，CPU有不同级别的缓存以及缓存一致性协议，由于不同的线程会在不同的核心上同时运行，
如果两个线程同时修改同一个堆内对象，就会导致另一个线程不能及时看到最新的数值，以及丢失更新等一系列
的数据竞争问题。

而Java类库从历史发展线路上来讲，从原始的`Thread`，到任务执行框架`ExecutorService`（JDK 1.5，即线
程池），再到`ForkJoinPool`（JDK 1.7）[^2]，再到虚拟线程（JDK 21，_Virtual Threads_）[^3]，都在
讲怎么使用和管理操作系统有限的线程资源。


## 任务

线程代表了计算机的硬件资源，而我们的任务则运行在线程之类。所谓的任务，就是承载在线程之内的应用逻辑，
所有的Java程序应用逻辑都要运行在线程之上。

在设计整体的程序逻辑时，我们往往需要对程序实现的功能进行模块划分，不同的模块做不同的事情，然后各个
模块通过某种方式协作起来。那这里的任务就是我们怎么去将复杂的业务处理流程拆分成合适的自洽的任务。

以设计Web应用的网络IO模块为例，可以采用目前比较先进的Reactor模式[^4]。依据Doug Lea的分析，对网络
应用的处理流程进行分治（_Divide-and-Conquer_）可以提高程序的可伸缩性（_Scalability_）。

我的理解，因为不同的程序处理流程对操作系统资源的要求不一样，对于网络IO而言，如果增加带宽（网络带宽
资源进行升级或降级，即所谓伸缩资源以调节应用吞吐量），就可以快速地将内存中的数据从网卡中收发出去，
从而释放CPU资源和内存资源供新的请求使用。

以 Doug Lea 中的例子来解释，一个网络应用基本的处理结构包括：

1. `read()`：从TCP协议读取完整分组，因为TCP是顺序字节流协议，而且报文段会因为网络拥塞，线程可能需要
多次读取；
2. `decode()`：请求字节数据解码，将读取的TCP字节数组转换为应用内存数据结构，比如转为Java对象（反序
列化）；
3. `process()`：将解码好的请求对象传给应用逻辑线程，完成业务处理，并生成Java响应对象；
4. `encode()`：将业务逻辑处理好的响应，编码为字节数组，比如将Java序列化为字节（序列化）；
5. `send()`：将编码好的字节数组，通过底层操作系统的TCP发送出去，TCP会进行流量控制，且一个响应在这一
步可能要发送多次。

如下图：分治是主攻任务流程划分，事件驱动为了避免阻塞浪费CPU周期，程序员做的是如何精细划分并解耦，
就构成了Reactor模式。

```text
[ Divide-and-Conquer + Event-Driven -> Reactor Pattern ]

  read() -> decode() -> process() -> encode() -> send()
  +----+    +-------------------------------+    +----+
 Reactor                Handlers                Reactor
Network IO             Application             Network IO
```

分治的核心思想在于将整个处理流程拆分为不会阻塞的步骤，在Reactor模式里，除了Reactor线程必须阻塞等待
读写事件之外，其它的工作都应该解耦，比如通过阻塞队列等。分治之后我们就可以对每一个细分的步骤进行优化，
例如在上图中，`read()` 和 `send()` 属于网络IO，这部分主要依赖网络带宽，提高带宽就可以提高应用网络IO
的效率。

在现代ZooKeeper[^5]的实现中，为了提高网络IO的效率，还采用了主从Reactor[^4][^6]的模式：主Reactor
负责接收新的连接请求并将新连接分发到从Reactor，而从Reactor则负责现存TCP连接的读写（如果只有一个
selector线程，当有大量的并发连接时，selector就会变成性能瓶颈，所以一般会采用多个selector线程，同
时处理高峰并发请求），甚至于将上述第1和第5步的反复读写都又细拆分出来放到单独的线程池，这样做就可以提
高 Event Loop 效率，及时从操作系统或程序中取出新的读写请求。而所有这些拆分的任务最后都是需要依赖线
程来承载。

忽然想到服务化也是分治，可以针对单个应用横向扩充资源，整个链路中哪里最耗时，就优化哪里，就伸缩哪里。

创新设计出Reactor模式的人太牛了，而且这个模式特别灵活，根据Wikipedia，理论来源是Douglas C. Schmidt,
1995[^7][^8]。

Reactor模式也是IO多路复用[^9]，由Reactor线程管理多个连接的网络IO事件，所谓的多路复用/解复用非常易
于理解，没有那么高大上，不知道为什么很多很简单很符合认知直觉的技术概念，被翻译成中文就特别抽象（比如
套接字），Kurose在解释TCP/IP协议栈运输层的时候做出了非常形象的解释[^10]。


## 数据

最后就是数据。Java并发安全的核心根源在于**线程对共享可变数据的访问**，一个简单的用于分析线程安全的
心智模型是[^11]：

1. 线程隔离（_Thread-confined_）：这步即破坏共享这个条件，不去共享数据，自然不会有线程安全问题，
比如 `ThreadLocal`；
2. 共享只读对象（_Shared read-only_）：这步破坏可变数据这个条件，因为不存在修改，只读这一份数据，
不会有线程安全问题；
3. 安全发布（_Safe Publication_）：这点是非常容易被忽略的并发问题，当一个对象的引用对其它线程可见
的那一刻，这个对象所有的状态都必须可见，即新的线程要看到一个构造完整的对象，而不是看到一个不完整的
部分字段还没初始化好的对象；
4. 线程安全类（_Shared thread-safe_）：通过确定类字段（_Variables_），识别不变量（_Invariants_）
以及同步策略（_Synchronization policy_）[^12]，或基于现有JUC类库[^13]实现一个不需要客户端加锁的
线程安全类，类似 `Vector`，Atomic classes，`ConcurrentHashMap` 等等；
5. 由锁保护（_Guarded_）：Java的锁机制有两大类，隐式锁（`synchronized`）和显式锁（`Lock`），用同一
把锁建立隔离区，让线程串行访问共享数据。

在以上1~5点，它们有一个内在的逻辑，即越靠前数据越安全，越往后越会有线程安全问题，需要使用同步来协调
线程对共享可变数据的访问。


## 小结

综上，Java并发就可以从线程、任务、数据这三大块进行梳理和深入研究，不管从代码，还是看到各种网络上的
帖子，基本上都可以划分到这三大块，看看它们主要是为了解决或者分析对应模块的什么问题。

其实，任务模块是最能体现程序设计的地方，整体的流程和处理链路，以及职责分离都在这里。市面上大多数的
书籍都在讲Threads和Data，因为这些不涉及具体的程序设计，类库API更好讲，而任务这块则需要看一些程序
设计思想的书籍[^14][^15][^16][^17]。

另外，这三大块里每一块都有非常多的细节，再以数据为例：

- 基本Java并发原语：`synchronized`/`volatile`/`final`/`record`/`Unsafe`/`VarHandle`/`LockSupport`；
- Java类库层面基本组件：atomic classes/`Lock`/synchronized collections/concurrent collections/synchronizers；
- 基本编码模式：pull pattern/push pattern/idioms/patterns，这层主要是常见的编码套路，像 producer-consumer pattern等等；
- 实际使用的应用场景：比如在什么场景下可以直接使用上述现有机制，什么时候需要自己实现线程安全类，对
于读多写少的场景挑选哪一个合适的组件等等。

如果说Java并发是一级主题，线程、任务和数据是二级主题，那么这些基本原语就是数据下的三级主题。看似三
级主题已经很细致了，但是每个三级主题都有非常多的内容可以展开，剩下的都是时间和耐心问题，可以依据这
个基本心智模型，不断向下思考和探索，不断造血。我想这也是很多书籍都会在序言部分介绍整体章节和关系的
原因，在读者大脑里留下一个大概的地图，吸引读者不断去丰富细节。


## 延伸阅读

- [Java NIO: Non-blocking Server](https://jenkov.com/tutorials/java-nio/non-blocking-server.html)
- [Learning Java, 4th Edition](https://www.oreilly.com/library/view/learning-java-4th/9781449372477/ch13s05.html)

<!--
加上英文备注是为了可以直接Google关键词；
为了避免自己无脑空想，必须加上参考文献和他人对概念的定义和理解作为辅助材料；
还可以在下次再遇到的时候，直接定位到之前看过的了解过的文献，而不是从头再找。
-->

[^1]: Ginni Rometty, _Good Power_, 2023, Chapter 2: Expanding My World. <https://ginnirometty.com>, [Goodreads](https://www.goodreads.com/en/book/show/68449976-good-power).
[^2]: Doug Lea, [A Java Fork/Join Framework](https://gee.cs.oswego.edu/dl/papers/fj.pdf).
[^3]: [Difference Between Thread and Virtual Thread in Java](https://www.baeldung.com/java-virtual-thread-vs-thread).
[^4]: Doug Lea, [Scalable IO in Java](https://gee.cs.oswego.edu/dl/cpjslides/nio.pdf).
[^5]: Apache ZooKeeper, [NIOServerCnxnFactory.java](https://github.com/apache/zookeeper/blob/9d27023d8673c990d4a39bd42756f621c0695ae8/zookeeper-server/src/main/java/org/apache/zookeeper/server/NIOServerCnxnFactory.java).
[^6]: [NIO - Multiple Reactors 模型](https://blog.shadowland.cn/java/2018/10/06/NIO-Multiple-Reactors).
[^7]: [Reactor pattern - Wikipedia](https://en.wikipedia.org/wiki/Reactor_pattern).
[^8]: Douglas C. Schmidt, [Reactor, An Object Behavioral Pattern for Demultiplexing and Dispatching Handles for Synchronous Events](https://www.dre.vanderbilt.edu/~schmidt/PDF/reactor-siemens.pdf), 1995.
[^9]: [Understanding I/O Multiplexing: The Key to Scalable Systems](https://medium.com/@umeshcapg/understanding-i-o-multiplexing-the-key-to-scalable-systems-488246852d74).
[^10]: J.F. Kurose, K.W. Ross, _Computer Networking: a Top-Down Approach_, Chapter 3: Transport Layer, PPT V8.2 (7/2023). <https://gaia.cs.umass.edu/kurose_ross/ppt.php>
[^11]: Brian Goetz et al., _Java Concurrency in Practice_, Chapter 3: Sharing Objects. <https://jcip.net>
[^12]: Brian Goetz et al., _Java Concurrency in Practice_, Chapter 4: Composing Objects. <https://jcip.net>
[^13]: Brian Goetz et al., _Java Concurrency in Practice_, Chapter 5: Building Blocks. <https://jcip.net>
[^14]: GoF, [Design Patterns: Elements of Reusable Object-Oriented Software](https://www.amazon.com/dp/0201633612).
[^15]: Robert C. Martin, [Clean Architecture: A Craftsman's Guide to Software Structure and Design](https://www.amazon.com/dp/0134494164).
[^16]: Robert C. Martin, [Agile Software Development, Principles, Patterns, and Practices](https://www.amazon.com/dp/0135974445).
[^17]: Martin Fowler, [Refactoring: Improving the Design of Existing Code](https://www.amazon.com/dp/0134757599).
