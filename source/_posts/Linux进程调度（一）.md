---
title: Linux进程调度（一）
toc: true
indent: true
top: false
comments: true
archive: true
cover: false
mathjax: false
pin: false
top_meta: false
bottom_meta: false
sidebar:
  - toc
tags:
  - Linux Kernel 7.1.0
categories: Linux
updated: ''
img: /medias/featureimages/19.webp
date: 2026-11-13 11:26:13
keywords:
summary: 基础知识
---
# Linux内核
## Linux进程调度
### Linux进程调度（一）
#### 基础知识
**①引言**
>**概述**：进程调度负责管理`CPU`**资源**和**任务状态**，并提供**队列管理**、**任务选择**、**时间分配**、**任务切换**和**多核负载均衡**等功能
{%list%}
Linux以线程为基本调度单位，通过进程组织共享资源，并由调度器根据任务状态和调度策略分配CPU执行机会，如下所示
{%endlist%}
>**进程**：程序运行过程中形成的**资源组织与管理实体**，通常拥有**独立的虚拟地址空间**，并管理**文件**和**信号**等相关资源

>**线程**：进程中的**基本执行单元**，通常拥有**独立的执行上下文和调度状态**，可以与同一进程中的其他线程**共享相关资源**
{%right%}
Linux支持多种调度策略与多核负载均衡，能够根据任务需求灵活分配CPU资源，兼顾运行公平性、系统响应速度与处理器利用效率
{%endright%}
{%warning%}
调度器需要在公平性、响应性、吞吐量、实时性及CPU利用率之间权衡，同时控制上下文切换与任务迁移带来的调度开销
{%endwarning%}
{%wrong%}
Linux调度受CPU竞争与负载变化影响，可能产生延迟和抖动，上下文切换与跨核迁移存在开销，普通调度难以保证严格实时性
{%endwrong%}
![进程调度与任务切换](/image/Linux_task_1.png)
**②`task_struct`**
>**概述**：用于**描述和管理任务**的核心数据结构，记录任务的**标识信息**、**运行状态**、**调度属性**、**关联资源**和**执行上下文**等
{%list%}
线程是Linux内核的基本任务单位，可分为用户线程和内核线程，每个线程都对应一个独立的task_struct，均可独立调度
{%endlist%}
>**用户线程**负责执行用户程序，并可通过**系统调用**访问内核服务，**内核线程**由内核创建，专门负责执行**内核内部的管理与后台工作**
{%right%}
Linux通过线程组将一个或多个线程及其共享资源组织为进程，并以线程组组长代表该进程，实现进程与线程的统一标识和管理
{%endright%}
>其中**线程组组长**的`pid`与`tgid`相同，其他线程拥有独立的`pid`但共享相同的`tgid`，可以通过`pid`或`tgid`区分具体线程或进程
{%warning%}
内核线程通常仅在内核态运行，且没有独立的用户地址空间，但仍可通过内核提供的地址映射访问允许使用的内核地址空间
{%endwarning%}
```c
/* 描述 Linux 任务及其调度、资源和执行信息 */
struct task_struct {

    /* 任务标识 */
    pid_t pid;                              // 线程 ID（TID）
    pid_t tgid;                             // 线程组 ID（通常对应进程 ID）
    char comm[TASK_COMM_LEN];               // 任务名称

    /* 任务状态 */
    unsigned int __state;                   // 运行、睡眠、停止等状态
    int exit_state;                         // 任务退出状态
    int on_rq;                              // 运行队列状态
    int on_cpu;                             // 是否正在 CPU 上执行

    /* 调度信息 */
    unsigned int policy;                    // 调度策略
    int prio;                               // 当前有效优先级
    int static_prio;                        // 静态优先级
    int normal_prio;                        // 正常优先级
    const struct sched_class *sched_class;  // 所属调度类
    struct sched_entity se;                 // 公平调度实体
    struct sched_rt_entity rt;              // 实时调度实体
    struct sched_dl_entity dl;              // 截止期调度实体
    const cpumask_t *cpus_ptr;              // 允许任务运行的 CPU 集合

    /* 进程与线程关系 */
    struct task_struct *group_leader;       // 所属线程组的组长
    struct task_struct __rcu *real_parent;  // 实际父任务
    struct list_head children;              // 子任务链表
    struct list_head sibling;               // 兄弟任务链表节点

    /* 资源管理 */
    struct mm_struct *mm;                   // 用户地址空间描述结构
    struct files_struct *files;             // 文件描述符表
    struct fs_struct *fs;                   // 文件系统上下文
    struct signal_struct *signal;           // 线程组共享的信号信息

    /* 执行上下文 */
    void *stack;                            // 内核栈
    struct thread_struct thread;            // 架构相关的线程上下文

    /* 其他成员省略 */
};
```
**③任务状态**
>**概述**：用于描述任务当前的**运行条件与执行阶段**，主要可分为**可运行状态**、**睡眠状态**、**停止状态**和**退出状态**，详细如下图所示
{%list%}
Linux内核通过task_struct中的__state成员记录任务的运行、等待和停止状态，并通过exit_state成员单独记录任务的退出状态
{%endlist%}
>`__state`主要用于判断任务是否具备**运行条件**及**等待状态**，`exit_state`则主要用于判断任务的**退出阶段**及**是否需要回收**
{%right%}
Linux提供可中断、不可中断和可终止三种睡眠状态，以控制任务对信号的响应方式，兼顾等待操作的响应性、完整性与可终止性
{%endright%}
>**可中断睡眠**允许任务被**等待条件**和**外部信号**唤醒，通常用于等待**用户输入**、**网络数据**或**定时器到期**等常规事件

>**不可中断睡眠**屏蔽所有**外部信号**且仅允许任务被**等待条件**唤醒，通常用于等待**磁盘**`I/O`或**硬件响应**等不可被打断的事件

>**可终止睡眠**允许任务被**等待条件**或**致命信号**唤醒，在屏蔽**普通信号**的同时避免进程永久卡死，通常用于部分**文件系统操作**
{%warning%}
僵尸进程是指已完成执行并释放了绝大部分资源如地址空间，仅保留PID和退出状态等必要统计信息、等待父进程回收的残留进程
{%endwarning%}
![任务状态与状态转换](/image/Linux_task_2.png)
**④运行队列**
>**概述**：用于组织和管理**可运行任务**的核心调度结构，记录`CPU`的**调度队列**、**运行负载**、**时间统计**和**调度状态**等，如下所示
{%list%}
Linux在每个CPU运行队列中设置cfs_rq、rt_rq和dl_rq等调度类队列，分别用于组织和管理普通、实时及截止期任务
{%endlist%}
>`Linux`提供**可扩展调度类**`Ext`，允许开发者通过`BPF`程序**自定义调度逻辑**，且启用**完全接管模式**后可以完全接管**普通任务的调度**
{%right%}
每个CPU都拥有独立的空闲任务和Stop专用任务，分别用于在无其他可运行任务时维持CPU空闲运行，以及执行特殊内核操作
{%endright%}
>`Stop`专用任务通常为`migration/N`**内核线程**，主要负责**任务强制迁移**、**主动负载均衡**、`CPU`**热插拔**和`CPU`**停止**等
{%warning%}
CPU并不固定采用某一种调度策略，而是由调度器按照优先顺序选择具有执行资格的调度类，再根据对应调度算法选择运行任务
{%endwarning%}
>**调度类**的优先级由高到低依次为`Stop > Deadline > RT > Fair > Ext > Idle`，高优先级调度类任务通常可以**抢占低优先级调度类任务**
```c
/* 描述每个 CPU 的运行队列及其调度管理信息 */
struct rq {

    /* 任务数量与执行状态 */
    unsigned int nr_running;              // 可运行任务数量
    struct task_struct __rcu *curr;       // 当前执行任务
    struct task_struct *idle;             // CPU 空闲任务
    struct task_struct *stop;             // Stop 调度类专用任务

    /* 调度类运行队列 */
    struct cfs_rq cfs;                    // Fair 公平调度队列
    struct rt_rq rt;                      // RT 实时调度队列
    struct dl_rq dl;                      // Deadline 截止期调度队列

#ifdef CONFIG_SCHED_CLASS_EXT
    struct scx_rq scx;                    // Ext 可扩展调度队列
    struct sched_dl_entity ext_server;    // Ext 调度服务实体
#endif

    /* 调度控制 */
    const struct sched_class *next_class; // 后续调度类选择相关信息

    /* 调度时间与统计 */
    u64 clock;                            // 运行队列时钟
    u64 clock_task;                       // 任务执行时间相关时钟
    u64 nr_switches;                      // 上下文切换次数

    /* CPU 与调度拓扑 */
    int cpu;                              // 所属 CPU 编号
    struct root_domain *rd;               // 根调度域
    struct sched_domain __rcu *sd;        // 调度域

    /* 并发保护 */
    raw_spinlock_t __lock;                // 运行队列自旋锁

    /* 其他成员省略 */
};
```
**⑤调度类**
>**概述**：用于封装**不同调度机制**的核心抽象结构，通过统一的操作接口实现**任务选择**、**抢占控制**及**任务迁移**等功能，如下所示
{%list%}
Linux每种调度类仅有一个全局实例，均在内核编译时静态定义，并通过链接脚本按照调度类的优先级顺序组织，供各CPU共享
{%endlist%}
>`DEFINE_SCHED_CLASS`宏定义调度类实例时会将其放入对应的`ELF`段中，随后链接脚本会根据**调度类优先级**组织其**内存地址**
{%right%}
不同调度类分别实现调度算法，核心调度器无需关注具体实现细节，从而降低模块间的耦合，便于调度机制的维护、优化与扩展
{%endright%}
>**核心调度器**负责组织和协调**调度流程**，**调度类**负责实现具体**调度规则**，**运行队列**则负责组织和管理**可运行任务及其调度状态**
{%warning%}
任务所属调度类并非始终固定，内核可能因调度策略调整、优先级继承或sched_ext运行状态变化，重新确定任务对应的调度类
{%endwarning%}
```c
/* 描述调度类提供的任务管理与调度操作接口 */
struct sched_class {

    /* 任务队列管理 */
    void (*enqueue_task)(struct rq *rq,
                         struct task_struct *p,
                         int flags);                         // 任务入队

    bool (*dequeue_task)(struct rq *rq,
                         struct task_struct *p,
                         int flags);                         // 任务出队

    /* 任务选择与抢占 */
    struct task_struct *(*pick_task)(
                         struct rq *rq,
                         struct rq_flags *rf);               // 选择下一运行任务

    struct task_struct *(*pick_next_task)(
                         struct rq *rq,
                         struct task_struct *prev,
                         struct rq_flags *rf);               // 选择并切换调度任务

    void (*wakeup_preempt)(struct rq *rq,
                           struct task_struct *p,
                           int flags);                       // 唤醒抢占处理

    void (*yield_task)(struct rq *rq);                       // 主动让出 CPU

    /* 任务切换管理 */
    void (*put_prev_task)(struct rq *rq,
                          struct task_struct *p,
                          struct task_struct *next);         // 前一任务处理

    void (*set_next_task)(struct rq *rq,
                          struct task_struct *p,
                          bool first);                       // 下一任务设置

    /* CPU 选择与迁移 */
    int (*select_task_rq)(struct task_struct *p,
                          int task_cpu,
                          int flags);                        // 选择运行 CPU

    void (*migrate_task_rq)(struct task_struct *p,
                            int new_cpu);                    // 任务迁移处理

    /* 调度时间与属性管理 */
    void (*task_tick)(struct rq *rq,
                      struct task_struct *p,
                      int queued);                           // 调度时钟处理

    void (*update_curr)(struct rq *rq);                      // 更新运行时间

    void (*prio_changed)(struct rq *rq,
                         struct task_struct *p,
                         u64 oldprio);                       // 优先级变化处理

    /* 其他成员省略 */
};
```