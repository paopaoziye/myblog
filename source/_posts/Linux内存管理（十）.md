---
title: Linux内存管理（十）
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
img: /medias/featureimages/1.webp
date: 2026-12-17 15:05:59
keywords:
summary: Linux内存回收
---
# Linux内核
## Linux内存管理
### Linux内存管理（十）
#### 内存回收
**①引言**
>**概述**：内存回收指`Linux`内核在内存紧张时，**释放可回收物理页面**使其重新参与分配，从而**缓解内存压力**维持系统正常运行
{%list%}
Linux内核主要通过后台和直接两种方式执行内存回收，前者由kswapd内核线程负责，后者由当前发起内存分配请求的任务负责
{%endlist%}
>**可回收内存**指可通过**丢弃缓存**、**回写数据**或**交换换出**等方式释放并复用的内存，如**文件页**、**可换出的匿名页**和**部分内核缓存**等

>**不可回收内存**指无法通过**常规回收机制**释放，通常需等待**使用者释放或解除限制后**才能复用的内存，如**内核栈**和**使用中的页表**等
{%right%}
内存回收允许物理页面在不同用途之间动态复用，使内核能够充分利用有限的物理内存，同时为后续的内存分配请求提供可用页面
{%endright%}
{%warning%}
可回收内存并不意味着能够立即回收，页面访问频率、脏页状态、交换空间、页面引用及锁定状态等因素均会影响实际回收结果
{%endwarning%}
{%wrong%}
内存回收存在性能开销，可能涉及页面扫描、解除映射、回写及换出等操作，频繁回收可能导致系统响应下降，甚至出现内存抖动
{%endwrong%}
>**内存抖动**指在内存极度紧张时页面**刚被回收或换出便因再次访问而重新调入**，导致系统**频繁换页**，进而整体性能急剧下降的现象

![内存回收](/image/Linux_mm_14.png)
**②回收策略**
>**概述**：`Linux`内核会结合页面的**访问历史**与**回收成本**，在尽量保留**活跃页面**的同时，优先回收**近期使用价值较低**的页面
{%list%}
Linux内核结合页面的近期访问情况与频率等信息评估其冷热程度，优先回收冷页，并尽量保留程序当前运行所需的工作集
{%endlist%}
>**热页**通常指**近期被频繁访问**或**短期内再次被访问可能性较高**的页面，**冷页**则指**近期较少访问**或**长时间未被访问**的页面

>**工作集**通常指程序在最近**一定时间窗口内实际访问过的页面集合**，主要用于反映该程序在当前执行阶段的**活跃内存需求**
{%right%}
内核通常优先回收长期未访问的页面，这一策略主要基于程序的访问局部性，即近期访问的内存及其邻近区域短期内更易被访问
{%endright%}
>内核通常依据**页表访问位**与**内核记录的访问状态等信息**近似评估**页面活跃度**，以避免精确记录每次内存访问带来的额外开销
{%warning%}
由于页面的冷热程度无法完全反映其回收价值，Linux内核还需结合历史回收结果及页面回收成本，通过以下机制动态调整回收策略
{%endwarning%}
>**历史回收成本统计**：内核通过统计页面回收产生的`CPU`及`I/O`开销，适当降低回收成本较高的页面类型的**扫描优先级**

>**`Refault`反馈机制**：内核通过分析**已淘汰页面的重新访问情况**，判断页面是否被过早回收，并调整相关页面的**保留优先级**

>**`Swappiness`权重**：内核依据配置的**匿名页**与**文件页**相对回收代价，平衡页面**换出与缓存释放**并调整两类页面的**扫描优先级**
{%wrong%}
访问局部性是统计意义上的程序行为特征，并不能保证近期访问的页面必然被再次访问，也不能保证长期未访问的页面不再被使用
{%endwrong%}

![回收策略](/image/Linux_mm_17.png)
**③`scan_control`**
>**概述**：`Linux`内核管理**单次内存回收**的核心数据结构，用于描述**回收目标**、**扫描范围**及**回收权限**，并记录**扫描进度**和**回收结果**等
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}
```c
/* 描述一次内存回收操作的控制及状态信息 */
struct scan_control {

    /* 回收目标管理 */
    unsigned long nr_to_reclaim;            // 目标回收页面数量

    /* 回收范围管理 */
    nodemask_t *nodemask;                   // 允许扫描的NUMA节点掩码
    struct mem_cgroup *target_mem_cgroup;   // 本次回收所针对的内存控制组

    /* 页面回收成本管理 */
    unsigned long anon_cost;                // 匿名类页面的历史回收成本
    unsigned long file_cost;                // 文件类页面的历史回收成本

    /* 主动回收参数 */
    int *proactive_swappiness;              // 主动回收指定的Swappiness参数

    /* 页面降级控制 */
#define DEACTIVATE_ANON 1                   // 允许匿名类页面降级
#define DEACTIVATE_FILE 2                   // 允许文件类页面降级

    unsigned int may_deactivate:2;          // 允许降级的页面类型
    unsigned int force_deactivate:1;        // 是否强制允许页面降级
    unsigned int skipped_deactivate:1;      // 是否跳过页面降级操作

    /* 回收权限管理 */
    unsigned int may_writepage:1;           // 是否允许写出页面
    unsigned int may_unmap:1;               // 是否允许解除页面映射
    unsigned int may_swap:1;                // 是否允许交换换出

    /* 文件缓存回收策略 */
    unsigned int no_cache_trim_mode:1;      // 是否禁止启用缓存裁剪模式
    unsigned int cache_trim_mode_failed:1;  // 缓存裁剪模式是否曾经失败

    /* 主动回收标志 */
    unsigned int proactive:1;               // 是否为用户空间发起的主动回收

    /* 内存控制组回收管理 */
    unsigned int memcg_low_reclaim:1;       // 是否允许突破memory.low软保护
    unsigned int memcg_low_skipped:1;       // 是否因memory.low限制或跳过回收
    unsigned int memcg_full_walk:1;         // 是否完整遍历内存控制组子树

    /* 特殊回收状态 */
    unsigned int hibernation_mode:1;        // 是否处于系统休眠回收模式
    unsigned int compaction_ready:1;        // 是否已有Zone具备规整条件

    /* 当前节点的回收策略状态 */
    unsigned int cache_trim_mode:1;         // 是否启用文件缓存裁剪模式
    unsigned int file_is_tiny:1;            // 当前节点的文件页是否过少

    /* 内存分层管理 */
    unsigned int no_demotion:1;             // 是否禁止向较低层级内存迁移页面

    /* 分配及扫描控制 */
    s8 order;                               // 当前回收所关联的分配阶数
    s8 priority;                            // 当前扫描优先级
    s8 reclaim_idx;                         // 允许回收的最高Zone类型索引
    gfp_t gfp_mask;                         // 当前回收上下文的GFP标志

    /* 页面扫描及回收统计 */
    unsigned long nr_scanned;               // 当前统计范围内已扫描的页面数量
    unsigned long nr_reclaimed;             // 当前累计计入回收进展的页面数量

    /* 页面隔离及回写状态统计 */
    struct {
        unsigned int dirty;                 // 脏页及正在回写的页面数量
        unsigned int unqueued_dirty;        // 尚未处于回写状态的脏页数量
        unsigned int congested;             // 存在回写拥塞的页面数量
        unsigned int writeback;             // 因回写而暂缓处理的页面数量
        unsigned int immediate;             // 需要立即关注回写进展的页面数量
        unsigned int file_taken;            // 从文件类LRU中隔离的页面数量
        unsigned int taken;                 // 从LRU中隔离的页面总数
    } nr;

    /* 非LRU回收状态管理 */
    struct reclaim_state reclaim_state;     // 记录非LRU回收进展及辅助信息
};
```
**④**
>**概述**：
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}
**⑤**
>**概述**：
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}
**⑥**
>**概述**：
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}
**⑦**
>**概述**：
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}
**⑧**
>**概述**：
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}