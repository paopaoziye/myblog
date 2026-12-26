---
title: Linux内存管理（三）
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
date: 2026-11-09 13:58:46
keywords:
summary: 物理内存管理
---
# Linux内核
## Linux内存管理
### Linux内存管理（三）
#### 物理内存管理
**①引言**
>**概述**：**物理地址空间**指处理器通过物理地址能够寻址的地址范围，这些地址可用于访问**物理内存**、**外设寄存器**及**其他硬件资源**
{%list%}
物理内存管理是指Linux内核以物理页帧为基本单位，对系统物理内存及其分配状态进行组织、描述、分配与回收的管理机制
{%endlist%}
{%right%}
Linux启动时由memblock管理物理内存及保留区域，运行时由通用页面分配器管理物理页帧，并由SLUB等对象分配器分配小块内存
{%endright%}
>**页分配器**是`Linux`内核中以**物理页面**为基本分配单位的负责**物理页帧分配与释放**的内存管理机制，主要有**伙伴系统**和`PCP`等

>**对象分配器**是`Linux`内核中以**内存对象**为基本分配单位的负责**小块内核内存分配与释放**的内存管理机制，主要采用`Slab`机制
{%warning%}
Linux管理的不是一块完全均匀、可以任意使用的连续内存，而是具有不同地址范围、访问限制和使用状态的物理页面
{%endwarning%}
{%wrong%}
物理地址空间不等于物理内存，外设寄存器、未映射地址及部分保留内存不属于普通内存分配范围，不能作为物理页面分配使用
{%endwrong%}
![物理地址空间与分配](/image/Linux_mm_10.png)
**②内存组织**
>**概述**：`Linux`以**物理页帧**为基本管理单位，通过**内存节点**和**内存区域**构建分层组织体系以实现**对系统物理内存的统一管理**
{%list%}
为了统一管理UMA和NUMA两种内存访问架构，Linux引入了物理内存节点抽象以适应不同系统的内存访问特性与管理需求
{%endlist%}
>`UMA`架构下**多个`CPU`共享统一的物理内存**，各`CPU`**访问内存的延迟**不会因为处理器位置不同而产生**明显差异**

>`NUMA`架构下多个`CPU`或`CPU`组分别关联不同的**本地内存节点**，各`CPU`**访问本地内存通常比访问其他远程节点内存更快**
{%right%}
Linux根据硬件寻址限制和内存管理需求划分不同的Zone，使页分配器按需选择合适的物理页面，提高特殊内存资源的利用效率
{%endright%}
{%warning%}
不同Zone之间并非完全隔离，页分配器可以在满足分配约束的前提下跨区域分配页面，但不能突破硬件寻址限制
{%endwarning%}
![物理内存组织](/image/Linux_mm_11.png)
**③`pglist_data`**
>**概述**：用于描述和管理**物理内存节点**的核心数据结构，记录其**节点编号**、**内存范围**、**区域信息**、**页面分配顺序**及**内存统计信息**等
{%list%}
pglist_data属于系统级管理结构，典型UMA系统通常只有一个内存节点，而NUMA系统为各内存节点分别维护对应的pglist_data
{%endlist%}
>启用`NUMA`时内核使用**全局指针数组**`node_data`管理各个节点的`pglist_data`，反之采用一个**全局节点结构**`contig_page_data`
{%right%}
node_zones保存本节点的Zone，node_zonelists按优先级组织页面分配时的候选Zone，在分配策略允许时可包含其他节点的Zone
{%endright%}
{%warning%}
node_spanned_pages包含地址空洞，node_present_pages仅统计实际存在的物理页面，并不代表当前可分配的空闲页面数量
{%endwarning%}
```c
/* 描述物理内存节点及其管理信息 */
typedef struct pglist_data {

    /* 内存区域管理 */
    struct zone node_zones[MAX_NR_ZONES];           // 本节点的 Zone 描述结构数组
    struct zonelist node_zonelists[MAX_ZONELISTS];  // 页面分配时的候选 Zone 列表
    int nr_zones;                                   // Zone 数组的有效遍历上界

    /* 物理内存范围 */
    unsigned long node_start_pfn;                   // 节点起始物理页帧号
    unsigned long node_present_pages;               // 实际存在的物理页面数量
    unsigned long node_spanned_pages;               // 物理页帧跨度，包含地址空洞

    /* 节点标识 */
    int node_id;                                    // 内存节点编号

    /* 其他成员省略 */
} pg_data_t;
```
**④`zone`**
>**概述**：用于描述和管理**物理内存区域**的核心数据结构，记录其**所属节点**、**内存范围**、**页面数量**、**内存水位线**及**空闲页块信息**等
{%list%}
Zone主要可分为ZONE_DMA、ZONE_NORMAL和ZONE_MOVABLE等，分别用于DMA寻址、管理普通物理内存及组织可迁移页面
{%endlist%}
{%right%}
通过合理划分不同的Zone，Linux能够根据内存分配需求选择合适的物理页面，并避免特殊用途的物理内存资源被过度占用
{%endright%}
{%warning%}
某些硬件只能访问较低范围的物理地址，因此需要采用lowmem_reserve保护护低地址Zone内存，避免被普通分配请求耗尽
{%endwarning%}
```c
/* 描述物理内存区域及其页面管理信息 */
struct zone {

    /* 内存水位与分配限制 */
    unsigned long _watermark[NR_WMARK];               // 内存水位线，用于控制分配与回收
    long lowmem_reserve[MAX_NR_ZONES];                // 为不同分配请求保留的页面数量

    /* 所属节点与每CPU页面缓存 */
    struct pglist_data *zone_pgdat;                   // 指向所属内存节点
    struct per_cpu_pages __percpu *per_cpu_pageset;   // 每CPU页面缓存（PCP）

    /* 物理内存范围与页面统计 */
    unsigned long zone_start_pfn;                     // 区域起始物理页帧号
    atomic_long_t managed_pages;                      // 纳入页分配器管理的页面数量
    unsigned long spanned_pages;                      // 区域页帧跨度，包含地址空洞
    unsigned long present_pages;                      // 实际存在的物理页面数量

    /* 区域标识 */
    const char *name;                                 // 内存区域名称

    /* 伙伴系统管理 */
    struct free_area free_area[NR_PAGE_ORDERS];       // 不同阶数的空闲页块
    spinlock_t lock;                                  // 保护伙伴系统的空闲页组织

    /* 其他成员省略 */
} ____cacheline_internodealigned_in_smp;
```
**⑤`page`**
>**概述**：用于描述和管理**物理页面**的核心数据结构，记录其**页面状态**、**映射信息**、**页面类型**、**映射计数**及**引用计数**等
{%list%}
物理页面根据使用用途可分为空闲页、匿名页、文件缓存页、Slab页、页表页及设备页等，不同页面采用相应的管理机制
{%endlist%}
{%right%}
物理页面可根据使用状态与管理需求承担不同角色，Linux通过匿名union复用不同用途的管理字段减少页面元数据的内存开销
{%endright%}
>匿名`struct`和`union`是`C11`支持的语言特性，它允许`union`**不定义成员名称**，而是直接通过**外层结构体**访问内部字段
{%warning%}
映射计数与引用计数并不相同，即使物理页面不再被页表映射，也可能仍被内核引用，不能仅凭映射计数判断页面是否可以释放
{%endwarning%}
```c
/* 描述物理页面的状态及管理信息 */
struct page {

    /* 页面状态 */
    memdesc_flags_t flags;                    // 页面状态及Node、Zone等信息

    /* 页面管理与映射信息 */
    union {
        struct {

            /* 页面链表管理 */
            union {
                struct list_head lru;         // 页面回收链表节点
                struct list_head buddy_list;  // 伙伴系统空闲块链表节点
                struct list_head pcp_list;    // 每CPU页面缓存链表节点
                struct llist_node pcp_llist;  // PCP无锁链表节点
            };

            struct address_space *mapping;    // 页面关联的地址空间

            /* 页面索引信息 */
            union {
                pgoff_t __folio_index;        // 页面在映射中的索引
                unsigned long share;          // FS-DAX共享计数
            };

            unsigned long private;            // 页面私有数据
        };

        /* 其他页面用途省略 */
    };

    /* 页面类型与映射计数 */
    union {
        unsigned int page_type;               // 页面类型标记
        atomic_t _mapcount;                   // 页面映射计数
    };

    /* 页面引用计数 */
    atomic_t _refcount;                       // 页面引用计数

    /* 其他成员省略 */
} _struct_page_alignment;
```
**⑥内存分配接口**
>**概述**：`Linux`提供多种**物理内存分配接口**，常用接口包括`alloc_page`、`alloc_pages`、`alloc_pages_node`和`__get_free_pages`等
{%list%}
alloc_page和alloc_pages分别用于分配单个物理页面和连续物理页面，而alloc_pages_node支持指定优先分配节点
{%endlist%}
>`alloc_page`、`alloc_pages`和`alloc_pages_node`均返回`struct page`指针，而`__get_free_pages`返回对应的**内核虚拟地址**
{%right%}
物理页面分配通过order指定分配阶数，通过GFP标志控制内存区域限制及分配行为，底层由伙伴系统和PCP等机制提供支持
{%endright%}
{%warning%}
高阶页面分配要求多个物理页面在地址空间中连续排列，即使系统仍有充足的空闲内存，也可能因内存碎片化导致分配失败
{%endwarning%}
```c
#define alloc_page(gfp_mask) alloc_pages(gfp_mask, 0)


```