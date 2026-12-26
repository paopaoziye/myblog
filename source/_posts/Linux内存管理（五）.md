---
title: Linux内存管理（五）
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
date: 2026-11-10 08:59:53
keywords:
summary: 伙伴系统简介
---
# Linux内核
## Linux内存管理
### Linux内存管理（五）
#### 伙伴系统
**①引言**
>**概述**：`Linux`的核心物理页面分配机制，主要负责组织**空闲物理页面**并提供**连续物理页面**的**分配**、**释放**、**拆分**与**合并**等功能
{%list%}
伙伴系统在内存初始化后接管memblock移交的空闲页面，以Zone为单位进行管理，并为SLUB等上层分配器提供基础物理页面
{%endlist%}
{%right%}
伙伴系统通过Order分级管理空闲物理页面，可实现不同大小页面块的快速查找、灵活拆分与高效合并，提高内存分配效率
{%endright%}
>`Order`是`Linux`伙伴系统中用于表示**连续物理页面块大小的阶数**，`Order`为`n`表示该页面块由`2^n`个连续物理页面组成
{%warning%}
伙伴系统可能因分配大小不匹配产生内部碎片，且页面块合并受到伙伴关系及内存使用状态限制，无法完全避免外部碎片
{%endwarning%}
{%wrong%}
伙伴系统无法保证大块连续物理内存始终可用，即使系统空闲页面总量充足，也可能因缺少符合要求的连续页面块而导致分配失败
{%endwrong%}
![伙伴系统页块组织与分配](/image/Linux_mm_12.png)
**②迁移类型**
>**概述**：也称为`Migratetype`，是伙伴系统根据页面的**可迁移性**、**可回收性**及**分配用途**对空闲物理页面块进行分类管理的机制
{%list%}
Linux使用枚举migratetype定义了伙伴系统的页面迁移类型，包含不可迁移、可迁移、可回收及特殊用途等类型，详细如下所示
{%endlist%}
>**不可迁移**：主要用于**无法轻易改变物理位置**的内存页面，如部分**内核数据结构**占用的页面，通常需要**等待对象释放后才能回收**

>**可迁移**：主要用于**能够在运行时改变物理位置**的内存页面，如部分**用户进程**使用的页面，可通过**页面迁移**腾出原有物理内存

>**可回收**：主要用于能够**通过内存回收机制释放**的内存页面，如部分**内核缓存**占用的页面，可在满足回收条件时**释放并重新分配**
{%right%}
通过集中管理具有相似迁移与回收特性的页面，减少不同类型页面的混杂以缓解外部碎片问题，提高连续物理内存的可用性
{%endright%}
>`Linux`将物理内存划分为多个**大小固定且物理连续**的`Pageblock`并为其标记**迁移类型**，为**内存规整**和**碎片控制**提供管理单位
{%warning%}
迁移类型并非严格的物理内存隔离机制，内核可能通过跨类型回退满足分配请求，因此无法完全避免页面混杂和外部碎片
{%endwarning%}
>当指定迁移类型**缺少合适的空闲页面块时**，伙伴系统可通过`Fallback`机制从**其他普通迁移类型**获取页面块，如下所示
```c
/* 按页面迁移能力和特殊用途分类，供页面分配器组织空闲页块 */
enum migratetype {

    /* 常规迁移类型 */
    MIGRATE_UNMOVABLE,                               // 不可迁移类型，用于普通不可迁移的内核内存分配
    MIGRATE_MOVABLE,                                 // 可迁移类型，页面可通过迁移或回收腾出空间
    MIGRATE_RECLAIMABLE,                             // 可回收类型，典型是可通过 shrinker 回收的 slab 页

    /* PCP 类别计数与高阶原子分配预留类型 */
    MIGRATE_PCPTYPES,                                // 每 CPU 空闲页缓存使用的常规迁移类别数，覆盖上面三类
    MIGRATE_HIGHATOMIC = MIGRATE_PCPTYPES,           // 为高阶原子分配预留的类型，复用 MIGRATE_PCPTYPES 的数值

/* 定义 CONFIG_CMA 时，加入连续内存分配器使用的迁移类型 */
#ifdef CONFIG_CMA
    MIGRATE_CMA,                                     // CMA 页块类型，普通页面分配仅允许可迁移请求使用
    __MIGRATE_TYPE_END = MIGRATE_CMA,                // 启用 CMA 时非隔离迁移类型的最大值，用于位域容量检查
/* 未定义 CONFIG_CMA 时，非隔离迁移类型以 MIGRATE_HIGHATOMIC 结束 */
#else
    __MIGRATE_TYPE_END = MIGRATE_HIGHATOMIC,         // 未启用 CMA 时非隔离迁移类型的最大值
#endif

/* 定义 CONFIG_MEMORY_ISOLATION 时，加入页块隔离类型 */
#ifdef CONFIG_MEMORY_ISOLATION
    MIGRATE_ISOLATE,                                 // 隔离类型，禁止普通页面分配从这些页块中取页
#endif

    /* 迁移类型索引范围 */
    MIGRATE_TYPES                                    // 迁移类型索引空间的大小，用于数组长度和遍历上界
};
```
```c
/*
 * 目标迁移类型缺少合适的空闲页块时，用于查找其他迁移类型的回退顺序表
 * 第一维：请求的迁移类型，共 MIGRATE_PCPTYPES 种常规类型，即 3 种
 * 第二维：每种请求类型的回退候选，共 MIGRATE_PCPTYPES - 1 个，即 2 个
 */
static int fallbacks
    [MIGRATE_PCPTYPES][MIGRATE_PCPTYPES - 1] = {

    /* 不可迁移类型的回退顺序 */
    [MIGRATE_UNMOVABLE] = {
        MIGRATE_RECLAIMABLE,     // 第一候选：可回收类型的空闲页块
        MIGRATE_MOVABLE          // 第二候选：可迁移类型的空闲页块
    },

    /* 可迁移类型的回退顺序 */
    [MIGRATE_MOVABLE] = {
        MIGRATE_RECLAIMABLE,     // 第一候选：可回收类型的空闲页块
        MIGRATE_UNMOVABLE        // 第二候选：不可迁移类型的空闲页块
    },

    /* 可回收类型的回退顺序 */
    [MIGRATE_RECLAIMABLE] = {
        MIGRATE_UNMOVABLE,       // 第一候选：不可迁移类型的空闲页块
        MIGRATE_MOVABLE          // 第二候选：可迁移类型的空闲页块
    },
};
```
**③`free_area`**
>**概述**：`free_area`是伙伴系统中用于组织和管理指定`Order`的**空闲物理页面块**的核心数据结构，相关数据结构如下所示
{%list%}
Linux在每个Zone中维护一个free_area数组，每个free_area管理相同Order的空闲内存块，并按迁移类型对其进行分类
{%endlist%}
>`NR_PAGE_ORDERS`默认采用`11`，这意味着一个`Zone`具有`0-10`的`Order`，最大的空闲内存块大小为`1024`个页
{%right%}
伙伴系统通过空闲页面块首页的struct page统一管理整个页面块，并利用buddy_list将其挂入free_area对应的空闲链表中
{%endright%}
>此外，空闲页面块首页的`struct page`的`private`用于记录页面块的`Order`，`page_type`也被置为`PGTY_buddy`对应的**类型编码**
{%warning%}
nr_free记录的是当前Order下的空闲页面块数量，而非物理页面总数，且PCP缓存中的空闲页面不计入free_area的统计
{%endwarning%}
```c
/* 描述物理内存区域及其页面管理信息 */
struct zone {

    /* 伙伴系统管理 */
    struct free_area free_area[NR_PAGE_ORDERS];  // 不同阶数的空闲页块
    spinlock_t lock;                             // 保护伙伴系统空闲页块的自旋锁

    /* 其他成员省略 */
} ____cacheline_internodealigned_in_smp;
```
```c
/* 描述伙伴系统中指定Order的空闲物理页面块 */
struct free_area {

    /* 空闲页面块链表 */
    struct list_head free_list[MIGRATE_TYPES];   // 按迁移类型组织当前 Order 的空闲页面块

    /* 空闲页面块统计 */
    unsigned long nr_free;                       // 当前 Order 下所有迁移类型的空闲页面块总数
};
```
```c
/* 描述物理页面的状态及管理信息 */
struct page {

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

    /* 其他成员省略 */
} _struct_page_alignment;
```
**④页面缓存**
>**概述**：也称为`PCP`，是`Linux`在各个`Zone`中为每个`CPU`维护的**空闲物理页面缓存机制**，其核心数据结构为`struct per_cpu_pages`
{%list%}
一个Zone的空闲页面可以保存在PCP或者伙伴系统的free_area中，当PCP需要补充或归还页面时，会与伙伴系统进行批量交换
{%endlist%}
>`per_cpu_pages`中的`lists`成员按`Order`和**迁移类型**组织空闲页面块，通常支持`Order 0-3`的**三种常见迁移类型**页面块

>类似地，`PCP`通过空闲页面块首页的`struct page`管理页面块，利用`pcp_list`将其挂入**对应的空闲链表**，不设置`PageBuddy`标记
{%right%}
PCP主要负责缓存常用的小阶空闲物理页面块，减少页面分配与释放时对Zone伙伴系统的直接访问，提高多核系统的内存分配效率
{%endright%}
>如果没有`PCP`，多核系统中的`CPU`频繁分配和释放页面时会竞争同一`Zone`的自旋锁，导致**锁竞争加剧**和**分配效率下降**
{%warning%}
PCP仅支持部分Order的页面缓存，且对应空闲页面不参与伙伴系统的合并，可能影响大块连续物理内存的可用性并增加管理开销
{%endwarning%}
```c
/* 描述物理内存区域及其页面管理信息 */
struct zone {

    /* 每 CPU 页面缓存 */
    struct per_cpu_pages __percpu *per_cpu_pageset;

    /* 伙伴系统 */
    struct free_area free_area[NR_PAGE_ORDERS];
    spinlock_t lock;

    /* 其他成员省略 */
} ____cacheline_internodealigned_in_smp;
```
```c
/* 描述每 CPU 的空闲物理页面缓存 */
struct per_cpu_pages {

    /* 缓存同步 */
    spinlock_t lock;               // 保护 PCP 空闲页面链表

    /* 缓存页面数量 */
    int count;                     // 当前缓存的基本物理页面总数

    /* 缓存容量控制 */
    int high;                      // 动态缓存上限
    int high_min;                  // 缓存上限的最小值
    int high_max;                  // 缓存上限的最大值
    int batch;                     // 批量获取或归还页面的基础规模

    /* 其他调节成员省略 */

    /* 空闲页面链表 */
    struct list_head lists[NR_PCP_LISTS];

} ____cacheline_aligned_in_smp;
```
**⑤分配标志**
>**概述**：也称为`GFP`，用于描述内存分配要求与行为限制如**内存区域选择**、**页面迁移类型**、**内存回收权限**及**分配失败处理策略**
{%list%}
GFP本质上是以gfp_t表示的无符号整数位掩码，通过不同的二进制位表示内存分配要求，并支持按位运算组合多个标志
{%endlist%}
>`GFP`标志的常见命名形式有`GFP_*`和`__GFP_*`，前者用于描述常用的**分配策略组合**，后者用于**调整具体行为**，两者可以**组合使用**
{%right%}
Linux提供多种GFP策略以满足不同内存分配需求，如GFP_KERNEL、GFP_ATOMIC、GFP_NOWAIT和GFP_HIGHUSER_MOVABLE等
{%endright%}
>`GFP_KERNEL`：**允许线程睡眠和内存回收**，必要时还可以执行物理`I/O`和**文件系统操作**，适用于**普通内核内存分配**

>`GFP_ATOMIC`：**禁止线程睡眠和直接内存回收**，必要时可使用**部分紧急内存预留**，适用于**中断等高优先级分配场景**

>`GFP_NOWAIT`：**禁止线程睡眠和直接内存回收**，无法立即满足请求时**允许分配失败并快速返回**，适用于**不允许阻塞的内存分配**

>`GFP_HIGHUSER_MOVABLE`：分配行为类似于`GFP_KERNEL`，但允许**从高端内存分配可迁移页面**，适用于**用户进程的页面分配**

>`GFP_HIGHUSER_MOVABLE`默认以`ZONE_MOVABLE`为最高允许内存区域，并优先分配`MIGRATE_MOVABLE`类型的空闲物理页面

>`GFP_KERNEL`、`GFP_ATOMIC`和`GFP_NOWAIT`默认以`ZONE_NORMAL`为最高允许内存区域，并优先分配`MIGRATE_UNMOVABLE`类型
{%warning%}
GFP标志规定的是内存分配的约束条件，而非最终分配结果，实际使用的Zone和迁移类型仍可能根据内存状态及回退规则发生变化
{%endwarning%}
>内核通常按`ZONE_MOVABLE → ZONE_HIGHMEM → ZONE_NORMAL → ZONE_DMA32 → ZONE_DMA`的顺序回退，具体取决于系统配置

![GFP分配标志位图布局](/image/Linux_mm_13.png)
**⑥内存水位**
>**概述**：`Linux`为各个`Zone`设置的**空闲页面阈值**，用于控制**页面分配**、**内存预留**及**内存回收**行为防止空闲内存耗尽
{%list%}
zone中的_watermark用于保存内存水位，从小到大依次为WMARK_MIN、WMARK_LOW、WMARK_HIGH和WMARK_PROMO
{%endlist%}
>当空闲页数高于`WMARK_HIGH`时，若未启用`NUMA`**内存分层**，`kswapd`通常**停止后台回收**，反之继续回收至`WMARK_PROMO`

>当空闲页数介于`WMARK_LOW`和`WMARK_HIGH`之间时，`kswapd`若处于休眠则**保持休眠**，若正在回收则继续**回收至目标水位**

>当空闲页数介于`WMARK_MIN`和`WMARK_LOW`之间时，内核会**主动唤醒**`kswapd`执行后台内存回收直到**回收至目标水位**

>当空闲页数低于`WMARK_MIN`时，**普通内存分配**受到严格限制，必要时触发**直接内存回收**，部分紧急分配仍可使用**预留页面**

>`WMARK_PROMO`主要用于`NUMA`**内存分层**，启用该机制时作为`kswapd`的**回收目标水位**，否则通常使用`WMARK_HIGH`
{%right%}
lowmem_reserve用于设置低编号zone的内存保护阈值，防止高编号zone的分配请求在区域回退时过度消耗其空闲页面
{%endright%}
{%warning%}
_watermark保存的是基础水位，内核还会通过watermark_boost动态提高实际水位要求，从而提高内存回收的触发阈值
{%endwarning%}
{%wrong%}
Linux不能等到空闲页面完全耗尽后才启动内存回收，否则内核可能无法获得执行内存回收和I/O处理等关键操作所需的内存
{%endwrong%}
```c
/* 描述物理内存区域及其页面管理信息 */
struct zone {

    /* 内存水位管理 */
    unsigned long _watermark[NR_WMARK];           // 各级内存水位，用于控制页面分配与回收
    unsigned long watermark_boost;                // 动态提高水位阈值，增加内存回收压力

    /* 高优先级原子分配预留 */
    unsigned long nr_reserved_highatomic;         // 为高优先级原子分配预留的页面数量
    unsigned long nr_free_highatomic;             // 原子分配预留区域中的空闲页面数量

    /* 低端内存保护 */
    long lowmem_reserve[MAX_NR_ZONES];            // 限制高端内存分配请求占用低端内存

    /* 其他成员省略 */

    /* 内存区域统计 */
    atomic_long_t vm_stat[NR_VM_ZONE_STAT_ITEMS]; // 区域页面统计，包括空闲页面数量
};
```