---
title: Linux内存管理（十一）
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
date: 2026-12-18 10:09:21
keywords:
summary: Linux内存迁移
---
# Linux内核
## Linux内存管理
### Linux内存管理（十一）
#### 内存规整
**①引言**
>**概述**：内存规整指`Linux`内核通过**迁移可迁移页面**将零散空闲页整合为连续物理页块，缓解**外部碎片**并提升**高阶页**分配成功率
{%list%}
物理内存经反复分配与释放后，空闲页分散在不连续的物理地址区域，会导致空闲内存总量充足却无法满足连续物理内存分配需求
{%endlist%}
>尽管内核可将**离散物理页**映射为**连续虚拟地址**，但在`DMA`**传输**、**大页分配**及`kmalloc`**高阶分配**等场景下仍需申请连续物理内存

>类似地，`Linux`内存规整可分为**后台规整**和**直接规整**，前者由`kcompactd`内核线程负责，后者由**发起内存分配请求的任务**负责
{%right%}
内存规整的基本思想是将某区域在用可迁移页迁至他处空闲页并释放原页，使零散空闲页聚集，再经伙伴系统合并为较大连续页块
{%endright%}
{%warning%}
单纯的页面迁移通常不会增加系统空闲内存总量，还会引入页面扫描、数据复制及映射更新等额外开销，且受限于不可迁移页面
{%endwarning%}
{%wrong%}
即使系统拥有充足的空闲内存，若目标区域内存在无法迁移的在用页面，内存规整仍可能无法形成满足分配需求的连续物理页块
{%endwrong%}
![内存规整](/image/Linux_mm_15.png)
**②规整策略**
>**概述**：`Linux`内核会结合**空闲页数**、**碎片指数**及**历史规整结果**，综合评估执行内存规整的**可行性与必要性**，减少无效规整开销
{%list%}
由于页面迁移需预先隔离空闲页作为迁移目标，内核结合内存水位线与规整所需的额外空闲页余量，判断空闲内存是否充足
{%endlist%}
>内核通过函数`compact_gap`计算规整所需的**额外空闲页面余量**，其大小为**目标页块所含基础页面数量的两倍**即`2 × 2 ^ Order`

>当空闲页面数量**满足规整要求时**，内核还会针对**高成本分配**进一步评估**碎片指数**，判断当前`Zone`是否值得执行内存规整

>**非高成本分配**多涉及**系统基础功能**，持续分配失败可能增加`OOM`风险，因此内核跳过碎片指数检查**尽量保留内存规整机会**

>**高成本分配**通常**允许失败或具有替代方案**，且**规整开销相对较大**，因此内核通过碎片指数检查避免执行**收益较低的内存规整**
{%right%}
碎片指数FI用于辅助判断此次分配失败源于内存不足还是外部碎片，依据指定Zone空闲页数F、空闲页块数B及目标阶数R计算得出
{%endright%}
>`Linux`内核可通过函数`fragmentation_index`动态计算碎片指数，其核心公式可近似表示为`FI = 1000 x (1 - (1 + F / 2 ^ R) / B)`

>**目标阶数**不变时，空闲页块越多而空闲页数越少，表明**平均页块尺寸越小且空闲页分布越零散**，外部碎片程度通常越高

>当`Zone`中**不存在空闲页块时**，碎片指数返回`0`，若存在**可直接分配或通过拆分满足目标阶数的空闲页块**，则返回`-1000`

>对于高成本即`Order > 3`的分配，若碎片指数**非负且不超过预设阈值**，则跳过当前`Zone`的内存规整，预设阈值通常为`500`

>对于非高成本即`Order 1-3`的分配，内核会跳过**碎片指数检查**，只要满足**其他规整条件**，即使碎片指数较低仍可尝试内存规整
{%warning%}
内存规整需要扫描物理页面、复制页面数据及更新映射关系，频繁执行无效的内存规整会消耗大量系统资源，增加内存分配延迟
{%endwarning%}
{%wrong%}
即使当前Zone具备内存规整条件，若此前多次规整失败，短期内重复执行规整仍可能产生大量无效扫描及额外的页面迁移开销
{%endwrong%}
>`Linux`内核通过**规整延迟机制**记录历史规整失败情况，在满足退避条件时采用**指数退避策略**，逐步增加**后续规整的跳过次数**

![规整策略](/image/Linux_mm_16.png)
**③`compact_control`**
>**概述**：`Linux`内核管理**单次内存规整**的核心数据结构，用于组织**待迁移页面**和**空闲页面**，并记录**扫描位置**和**分配参数**等信息
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}
```c
/*
 * 数据结构功能：
 * 管理单次内存规整操作所需的页面链表、
 * 扫描位置、分配参数、控制信息及运行状态
 */
struct compact_control {

    // 按Order组织的已隔离空闲页块链表数组
    struct list_head freepages[NR_PAGE_ORDERS];

    // 已隔离的待迁移页面链表
    struct list_head migratepages;

    // 当前已隔离的空闲基础页面数量
    unsigned int nr_freepages;

    // 当前待迁移的基础页面数量
    unsigned int nr_migratepages;

    // 空闲页面扫描器的搜索位置
    unsigned long free_pfn;

    // 迁移页面扫描器的搜索位置
    unsigned long migrate_pfn;

    // 快速搜索后用于线性扫描的参考起始位置
    unsigned long fast_start_pfn;

    // 当前正在执行内存规整的Zone
    struct zone *zone;

    // 迁移扫描器累计扫描的页面数量
    unsigned long total_migrate_scanned;

    // 空闲扫描器累计扫描的页面数量
    unsigned long total_free_scanned;

    // 快速搜索失败次数
    unsigned short fast_search_fail;

    // 快速搜索空闲页块时的起始阶数
    short search_order;

    // 当前分配请求的GFP标志
    const gfp_t gfp_mask;

    // 本次内存规整的目标分配阶数
    int order;

    // 目标分配请求对应的迁移类型
    int migratetype;

    // 页面分配器内部使用的分配标志
    const unsigned int alloc_flags;

    // 当前分配请求允许使用的最高Zone索引
    const int highest_zoneidx;

    // 页面迁移模式
    enum migrate_mode mode;

    // 是否忽略已有的Pageblock扫描跳过提示
    bool ignore_skip_hint;

    // 是否禁止设置新的Pageblock扫描跳过提示
    bool no_set_skip_hint;

    // 是否忽略部分Pageblock适用性限制
    bool ignore_block_suitable;

    // 是否属于直接内存规整
    bool direct_compaction;

    // 是否属于主动内存规整
    bool proactive_compaction;

    // 是否按照整个Zone的范围进行扫描
    bool whole_zone;

    // 是否发生资源竞争等需要中止规整的情况
    bool contended;

    // 是否继续扫描当前Pageblock的剩余部分
    bool finish_pageblock;

    // 是否用于指定物理地址范围的连续内存分配
    bool alloc_contig;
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