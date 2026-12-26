---
title: Linux内存管理（八）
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
date: 2026-12-03 17:47:40
keywords:
summary: PCP缓存的分配与释放
---
# Linux内核
## Linux内存管理
### Linux内存管理（八）
#### PCP缓存分配与释放
**①引言**
>**概述**：`Linux`通过`struct per_cpu_pages`管理各`Zone`的每`CPU`空闲页面缓存，按照**页面阶数**和**迁移类型**组织空闲页块，如下所示
{%list%}
PCP针对Order 0-PAGE_ALLOC_COSTLY_ORDER的每个阶数，分别设置UNMOVABLE、MOVABLE、RECLAIMABLE三条空闲链表
{%endlist%}
>`PAGE_ALLOC_COSTLY_ORDER`通常为`3`，则一个`struct per_cpu_pages`实例通常有`(PAGE_ALLOC_COSTLY_ORDER + 1) x 3`即`12`条链表

>`PCP`通过`order_to_pindex`，按照`3 × Order + MigrateType`计算普通页的`lists[]`索引，实现不同**页面阶数**与**迁移类型**的快速定位

>启用`CONFIG_TRANSPARENT_HUGEPAGE`时回额外增加两条**透明大页**专用链表，分别缓存`MOVABLE`与非`MOVABLE`类型的页块
{%right%}
Linux为每个Zone维护独立的Per-CPU页面缓存，以Zone划分保障物理页面归属，并以每CPU独立缓存降低多核并发访问时的锁竞争
{%endright%}
{%warning%}
PCP缓存中的页面仍归属原Zone，与伙伴系统的空闲链表相互独立，缓存不足时从伙伴系统批量补充，缓存过多时则批量归还
{%endwarning%}
{%wrong%}
PCP并非所有页面分配与释放的必经路径，当页面阶数不受支持或PCP缓存操作失败时，内核可绕过PCP，直接访问伙伴系统
{%endwrong%}
```c
/* 描述物理内存区域及其页面管理信息 */
struct zone {

    /* 所属节点与每CPU页面缓存 */
    struct per_cpu_pages __percpu *per_cpu_pageset;   // 每CPU页面缓存（PCP）

    /* 伙伴系统管理 */
    struct free_area free_area[NR_PAGE_ORDERS];       // 不同阶数的空闲页块
    spinlock_t lock;                                  // 保护伙伴系统的空闲页组织

} ____cacheline_internodealigned_in_smp;
```

```c
/* 描述一个Zone在指定CPU上的空闲页面缓存 */
struct per_cpu_pages {

    /* 并发保护 */
    spinlock_t lock;        // 保护PCP链表等缓存状态

    /* 缓存容量管理 */
    int count;              // 当前缓存的基础页面总数
    int high;               // 当前动态缓存上限
    int high_min;           // 缓存上限的最小边界
    int high_max;           // 缓存上限的最大边界
    int batch;              // 与伙伴系统批量交换页面的基础数量

    /* 缓存策略 */
    u8 flags;               // PCP内部状态标志
    u8 alloc_factor;        // 连续分配时的批量调整系数

#ifdef CONFIG_NUMA
    u8 expire;              // 远程节点PCP的排空控制
#endif

    short free_count;       // 连续释放行为计数

    /* 空闲页块链表 */
    struct list_head lists[NR_PCP_LISTS];

} ____cacheline_aligned_in_smp;
```
```c
/* 根据页面阶数及迁移类型计算PCP链表索引 */
static inline unsigned int order_to_pindex(
    int migratetype, int order)
{
#ifdef CONFIG_TRANSPARENT_HUGEPAGE
    bool movable;

    // 高于普通PCP阶数时，使用PMD阶专用链表
    if (order > PAGE_ALLOC_COSTLY_ORDER) {
        VM_BUG_ON(!is_pmd_order(order));

        movable = migratetype == MIGRATE_MOVABLE;

        return NR_LOWORDER_PCP_LISTS + movable;
    }
#else
    VM_BUG_ON(order > PAGE_ALLOC_COSTLY_ORDER);
#endif

    // 普通阶数按Order和迁移类型计算链表索引
    return (MIGRATE_PCPTYPES * order) + migratetype;
}
```
**②`rmqueue_pcplist`**
>**概述**：`Linux 7.1.0`中`PCP`页面分配的核心函数，在`PCP`锁保护下定位目标链表，为空时**按需补页**并在取出页块后更新统计
{%list%}
大量页面连续释放到PCP时，free_count会逐步增大，后续PCP触发回流时，内核据此决定单次向伙伴系统归还的页面数量
{%endlist%}
{%right%}
若当前请求对应的PCP链表为空，内核回调用rmqueue_bulk从伙伴系统获取空闲页块并加入目标链表，随后重新尝试分配
{%endright%}
{%warning%}
PCP按页面阶数和迁移类型独立管理空闲链表，目标链表为空时，不会直接拆分或借用其他链表的页块，而是尝试从伙伴系统补充
{%endwarning%}
>未启用`CONFIG_SMP`时，内核使`pcp_spin_trylock`返回`NULL`以跳过`PCP`缓存路径，因为单`CPU`无需通过`PCP`减少**多核锁竞争**
{%wrong%}
当PCP锁获取失败、目标链表无法补充、特殊分配标志限制补充或页块状态检查异常时，PCP页面分配操作可能失败
{%endwrong%}
```c
rmqueue_pcplist()                 // 获取当前 CPU 的 PCP 缓存及锁
    ├── pcp_spin_trylock()        // 固定 CPU 并尝试获取 PCP 锁
    ├── order_to_pindex()         // 根据 Order 和迁移类型定位链表
    └── __rmqueue_pcplist()       // 从指定 PCP 链表获取空闲页块
          ├── list_empty()        // 检查目标链表是否为空
          ├── nr_pcp_alloc()      // 缓存为空时计算批量补充数量
          ├── rmqueue_bulk()      // 从伙伴系统批量获取页块
          ├── list_first_entry()  // 获取链表中的首个页块
          ├── list_del()          // 将页块移出 PCP 链表
          └── check_new_pages()   // 检查取出的页块状态
```
```c
/*
 * 函数功能：
 * 访问指定 Zone 在当前 CPU 上的 PCP 缓存，
 * 根据页面阶数和迁移类型获取空闲页块
 *
 * 参数：
 * preferred_zone  输入，首选Zone，用于NUMA分配统计
 * zone            输入，当前尝试分配的Zone
 * order           输入，申请的页面阶数
 * migratetype     输入，页面迁移类型
 * alloc_flags     输入，页面分配器内部控制标志
 *
 * 返回值：
 * 非NULL          成功取得页块，返回首页描述符
 * NULL            PCP缓存无法满足请求
 */
static struct page *rmqueue_pcplist(
                                    struct zone *preferred_zone,
                                    struct zone *zone,
                                    unsigned int order,
                                    int migratetype,
                                    unsigned int alloc_flags)
{
    // 保存当前 CPU 对应的 PCP 缓存
    struct per_cpu_pages *pcp;

    // 保存目标空闲页块链表
    struct list_head *list;

    // 保存页面分配结果
    struct page *page;

    // 获取当前 CPU 的 PCP 并尝试加锁，期间禁止任务迁移到其他CPU
    pcp = pcp_spin_trylock(zone->per_cpu_pageset);

    // 获取失败时退出PCP路径
    if (!pcp)
        return NULL;

    // 分配操作发生后，衰减之前的连续释放计数
    pcp->free_count >>= 1;

    // 根据Order和迁移类型确定目标链表
    list = &pcp->lists[order_to_pindex(migratetype, order)];

    // 从目标链表取页，必要时尝试批量补充
    page = __rmqueue_pcplist(
        zone, order, migratetype,
        alloc_flags, pcp, list);

    // 释放PCP锁，并解除CPU绑定
    pcp_spin_unlock(pcp);

    // 成功取页后更新分配统计
    if (page) {
        __count_zid_vm_events(
            PGALLOC, page_zonenum(page), 1 << order);

        zone_statistics(preferred_zone, zone, 1);
    }

    // 返回页面或NULL
    return page;
}
```
```c
/*
 * 函数功能：
 * 从指定PCP链表获取物理页块，
 * 链表为空时尝试从伙伴系统批量补充
 *
 * 参数：
 * zone         输入，页面所属Zone
 * order        输入，申请的页面阶数
 * migratetype  输入，页面迁移类型
 * alloc_flags  输入，内部分配控制标志
 * pcp          输入，已受到锁保护的PCP缓存
 * list         输入，当前Order和迁移类型对应的链表
 *
 * 返回值：
 * 非NULL       成功取得页块
 * NULL         缓存及允许的补充操作无法满足请求
 */
static inline struct page *__rmqueue_pcplist(
                                             struct zone *zone,
                                             unsigned int order,
                                             int migratetype,
                                             unsigned int alloc_flags,
                                             struct per_cpu_pages *pcp,
                                             struct list_head *list)
{
    struct page *page;

    do {
        // 检查目标PCP链表是否为空
        if (list_empty(list)) {

            // 根据缓存状态和Order计算批量补充数量
            int batch = nr_pcp_alloc(pcp, zone, order);
            int alloced;

            // HIGHATOMIC分配不在此处补充空链表
            // 返回上层后可直接尝试伙伴系统的保留页
            if (alloc_flags & ALLOC_HIGHATOMIC)
                return NULL;

            // 从伙伴系统批量取得当前Order的空闲页块
            alloced = rmqueue_bulk(
                zone, order, batch, list,
                migratetype, alloc_flags);

            // 将补充的页块数量换算为基础页面数量
            pcp->count += alloced << order;

            // 补充后仍为空，则取页失败
            if (unlikely(list_empty(list)))
                return NULL;
        }

        // 取得目标链表的第一个页块
        page = list_first_entry(
            list, struct page, pcp_list);

        // 将页块首页从PCP链表中移除
        list_del(&page->pcp_list);

        // 减少对应数量的基础页面
        pcp->count -= 1 << order;

    // 检查页面状态，异常时继续尝试取页
    } while (check_new_pages(page, order));

    return page;
}
```
**③`rmqueue_bulk`**
>**概述**：`Linux 7.1.0`中`PCP`批量补充的核心函数，**单次持`Zone`锁**从伙伴系统连续获取页块，加入目标`PCP`链表并返回**实际数量**
{%list%}
调用rmqueue_bulk前，内核会通过nr_pcp_alloc根据PCP当前状态和请求阶数，确定一次批量补充应该从伙伴系统获取多少个页块
{%endlist%}
>`pcp->high`表示`PCP`缓存的**动态容量上限**，`pcp->high_min`和`pcp->high_max`分别限定其下界与上界，用于调控**空闲页面规模**

>`pcp->batch`表示批量补充与回流的**基础页面数量**，内核会结合**页面阶数**及**连续分配释放行为**动态调整**实际单次批量规模**

>`pcp->alloc_factor`表示**连续分配调整系数**，用于在`Order 0`页面持续分配时**动态扩大批量补充规模**，提高页面分配效率

>**高阶页面**直接补充`pcp->batch`个空闲块，反之通过`pcp->alloc_factor`扩大补充规模，并通过结合`PCP`**缓存容量**限制本次补充数量
{%right%}
Zone未低于HIGH水位时，Linux可适度调高pcp->high，扩大PCP容量以减少频繁补充与回流，但在内存压力大时限制上限增长
{%endright%}
{%warning%}
启动早期PCP尚未初始化完成、PCP被主动禁用或启用特殊内核配置的情况下，可能出现high < base_batch，内核会跳过批量预取
{%endwarning%}
{%wrong%}
rmqueue_bulk在批量取页过程中会获取Zone锁并禁止本地中断，可能增加中断响应延迟与多核锁竞争，需合理控制批量取页规模
{%endwrong%}
```c
/*
 * 函数功能：
 * 在一次Zone锁保护下，从伙伴系统批量获取指定阶数的空闲页块，
 * 并将取得的页块加入调用者指定的链表
 *
 * 参数：
 * zone         输入，目标物理内存区域
 * order        输入，每个页块的页面阶数
 * count        输入，计划获取的Order阶页块数量
 * list         输入输出，用于接收页块的目标链表
 * migratetype  输入，优先使用的页面迁移类型
 * alloc_flags  输入，分配器内部控制标志
 *
 * 返回值：
 * 非负整数     实际取得的Order阶页块数量
 * 0            未取得任何页块
 */
static int rmqueue_bulk(struct zone *zone, unsigned int order,
                        unsigned long count, struct list_head *list,
                        int migratetype, unsigned int alloc_flags)
{
    // 记录本轮的取页模式，初始时为 RMQUEUE_NORMAL 表示优先从指定迁移类型获取页块，后续可能改变
    enum rmqueue_mode rmqm = RMQUEUE_NORMAL;

    // 保存Zone锁操作所需的中断状态
    unsigned long flags;

    // 记录已经取得的页块数量
    int i;

    // 如果设置了 ALLOC_TRYLOCK 只尝试获取锁，获取失败直接返回 0
    // 反之保存当前 CPU 的中断状态、禁止本地中断，并获取 zone->lock
    if (unlikely(alloc_flags & ALLOC_TRYLOCK)) {
        if (!spin_trylock_irqsave(&zone->lock, flags))
            return 0;
    } else {
        spin_lock_irqsave(&zone->lock, flags);
    }

    // 在一次持锁期间连续尝试分配多个页块
    for (i = 0; i < count; ++i) {

        // 从伙伴系统获取一个指定Order的页块
        struct page *page = __rmqueue(
            zone, order, migratetype, alloc_flags, &rmqm);

        // 无法继续获取页块时，提前结束批量分配
        if (unlikely(page == NULL))
            break;

        // 将页块首页加入目标PCP链表尾部
        list_add_tail(&page->pcp_list, list);
    }

    // 完成批量操作，释放Zone锁并恢复中断状态
    spin_unlock_irqrestore(&zone->lock, flags);

    // 返回实际取得的页块数量
    return i;
}
```
```c
/*
 * 函数功能：
 * 根据PCP缓存容量、页面阶数及近期分配行为，
 * 动态计算从伙伴系统批量补充的页块数量
 *
 * 参数：
 * pcp    输入/输出，当前CPU的PCP缓存及动态控制状态
 * zone   输入，页面所属Zone，用于判断内存水位状态
 * order  输入，本次申请的页面阶数
 *
 * 返回值：
 * 正整数，计划补充的Order阶页块数量
 */
static int nr_pcp_alloc(struct per_cpu_pages *pcp,
                        struct zone *zone, int order)
{
    int high, base_batch, batch, max_nr_alloc;
    int high_max, high_min;

    // 读取基础批量大小
    base_batch = READ_ONCE(pcp->batch);

    // 读取PCP动态容量的上下限
    high_min = READ_ONCE(pcp->high_min);
    high_max = READ_ONCE(pcp->high_max);

    // 将当前缓存上限限制在允许范围内
    high = pcp->high = clamp(pcp->high, high_min, high_max);

    // PCP缓存阈值小于基础批量值时，取消批量预取，每次仅补充一个页块
    if (unlikely(high < base_batch))
        return 1;

    // 高阶页块直接使用基础批量值base_batch
    // Order 0根据连续分配趋势扩大批量
    if (order)
        batch = base_batch;
    else
        batch = base_batch << pcp->alloc_factor;

    // 允许动态调整且Zone未低于HIGH水位时，适当提高PCP容量
    if (high_min != high_max && !test_bit(ZONE_BELOW_HIGH, &zone->flags))
        high = pcp->high = min(high + batch, high_max);

    // Order 0使用额外的批量增长控制
    if (!order) {
        // 计算当前缓存阈值下，扣除现有缓存及一份基础批量后的剩余空间
        max_nr_alloc = max(high - pcp->count - base_batch,
                           base_batch);

        // 如果当前批量数量没有超过限制，而且 alloc_factor 尚未达到最大值，就将它增加 1
        // 这样下一次补充时计算出的初始批量就会翻倍
        if (batch <= max_nr_alloc &&
            pcp->alloc_factor < CONFIG_PCP_BATCH_SCALE_MAX)
            pcp->alloc_factor++;

        // 限制本次补充数量，避免一次预取过多页面
        batch = min(batch, max_nr_alloc);
    }

    // 高阶分配按Order换算页块数量，批量大于1时至少取2块
    if (batch > 1)
        batch = max(batch >> order, 2);

    // 返回本次计划补充的Order阶页块数量
    return batch;
}
```
**④`free_frozen_page_commit`**
>**概述**：`Linux 7.1.0`中`PCP`页面释放的核心函数，将页块插入`PCP`链表并更新**缓存计数**，按连续释放情况调整策略并**按需回流**
{%list%}
pcp->free_count用于统计近期释放的基础页面数量，分配页面时则减半，释放页面时按2^Order累加，并通过批量上限限制增长
{%endlist%}
>**连续释放高阶页块**、`pcp->free_count`**达到阈值**且**满足缓存保留条件**时，会将`free_high`置为`true`以触发更积极的**高阶页面回流**

>`nr_pcp_high`根据`PCP`**缓存容量**、`Zone`**内存压力**及`free_high`标志，动态调整**缓存上限**并确定本次**有效回流阈值**

>`nr_pcp_free`根据`pcp->free_count`、`pcp->batch`及**有效回流阈值**，动态计算本次**向伙伴系统归还的基础页面数量**

{%right%}
内核将PCP回流拆分为多个小批次，并且每次回流都会先释放PCP锁再重新获取，避免长时间获取Zone锁和PCP锁造成锁竞争
{%endright%}
>`free_pcppages_bulk`内部会获取`Zone`锁并在持锁期间进行**页块释放**和**伙伴合并**，如果一次处理大量页面会增加**单次持锁时间**
{%warning%}
连续释放高阶页块会使大量连续空闲内存滞留于PCP，影响伙伴系统合并，因此内核通过free_high触发积极回流降低碎片化风险
{%endwarning%}
>`Order 0`页面**分配频繁且缓存复用价值高**，沿用`PCP`**常规批量回流**处理即可，无需因连续释放而触发**积极回流**
{%wrong%}
释放PCP锁会解除任务的CPU迁移限制，若重新获取锁后发现CPU已发生变化，内核将终止本次回流，避免继续操作错误的PCP缓存
{%endwrong%}
```c
/*
 * 函数功能：
 * 将指定页块加入当前CPU的PCP缓存，
 * 调整分配释放统计，并根据缓存状态按需批量回流
 *
 * 参数：
 * zone         输入，待释放页面所属Zone
 * pcp          输入/输出，当前已加锁的PCP缓存
 * page         输入，待释放页块首页描述符
 * migratetype  输入，PCP使用的页面迁移类型
 * order        输入，待释放页块阶数
 * fpi_flags    输入，内部释放控制标志
 *
 * 返回值：
 * true         返回时仍持有PCP锁
 * false        返回时已不再持有PCP锁
 */
static bool free_frozen_page_commit(struct zone *zone,
                                    struct per_cpu_pages *pcp,
                                    struct page *page, int migratetype,
                                    unsigned int order, fpi_t fpi_flags)
{
    // PCP 缓存阈值与基础批量大小
    int high, batch;

    // 计划回流数量与单次批量回流数量
    int to_free, to_free_batched;

    // 目标 PCP 链表索引
    int pindex;

    // 记录当前 CPU，供重新获取 PCP 锁后检查
    int cpu = smp_processor_id();

    // 记录返回时是否仍持有PCP锁
    int ret = true;

    // 标识是否需要积极回流普通高阶页块
    bool free_high = false;

    // 释放发生时衰减连续分配调整系数
    pcp->alloc_factor >>= 1;

    // 按基础页面数量更新释放统计
    __count_vm_events(PGFREE, 1 << order);

    // 根据 Order 和迁移类型定位目标 PCP 链表
    pindex = order_to_pindex(migratetype, order);

    // 将页块加入 PCP 链表头部
    list_add(&page->pcp_list, &pcp->lists[pindex]);

    // 更新 PCP 缓存中的基础页面总数
    pcp->count += 1 << order;

    // 获取 PCP 基础批量大小
    batch = READ_ONCE(pcp->batch);

    // 如果本次释放了普通高阶页块，则判断是否需要积极回流并设置 PCPF_PREV_FREE_HIGH_ORDER 标志
    // 反之清除 PCPF_PREV_FREE_HIGH_ORDER 标志，如果之前设置了的话
    if (order && order <= PAGE_ALLOC_COSTLY_ORDER) {

        // 综合累计释放量、上次释放类型和缓存策略决定是否积极回流
        free_high = (pcp->free_count >= batch + pcp->high_min / 2) &&
                    (pcp->flags & PCPF_PREV_FREE_HIGH_ORDER) &&
                    (!(pcp->flags & PCPF_FREE_HIGH_BATCH) ||
                     pcp->count >= batch);

        // 标记本次释放的是普通高阶页块
        pcp->flags |= PCPF_PREV_FREE_HIGH_ORDER;
    } else if (pcp->flags & PCPF_PREV_FREE_HIGH_ORDER) {

        // 非普通高阶页块释放时清除连续高阶释放标记
        pcp->flags &= ~PCPF_PREV_FREE_HIGH_ORDER;
    }

    // 累计近期释放的基础页面数量，限制计数持续增长
    if (pcp->free_count < (batch << CONFIG_PCP_BATCH_SCALE_MAX))
        pcp->free_count += 1 << order;

    // TRYLOCK路径暂不触发批量回流，允许缓存短暂超过阈值
    if (unlikely(fpi_flags & FPI_TRYLOCK))
        return true;

    // 根据 PCP 缓存状态及 Zone 内存压力计算有效缓存阈值
    high = nr_pcp_high(pcp, zone, batch, free_high);

    // 缓存未达到回流阈值，保留当前空闲页块
    if (pcp->count < high)
        return true;

    // 根据连续释放行为计算计划回流数量
    to_free = nr_pcp_free(pcp, batch, high, free_high);

    // 分批将 PCP 空闲页面归还伙伴系统
    while (to_free > 0 && pcp->count > 0) {

        // 限制单次批量回流的目标数量
        to_free_batched = min(to_free, batch);

        // 将指定数量的PCP页面批量归还伙伴系统
        free_pcppages_bulk(zone, to_free_batched, pcp, pindex);

        // 扣除本次计划回流的数量
        to_free -= to_free_batched;

        // 计划完成或缓存为空时结束循环
        if (to_free == 0 || pcp->count == 0)
            break;

        // 释放PCP锁，避免长时间连续持锁
        pcp_spin_unlock(pcp);

        // 重新尝试获取当前CPU对应的PCP锁
        pcp = pcp_spin_trylock(zone->per_cpu_pageset);

        // 如果重新获取 PCP 锁失败，内核会提前终止本次批量回流并将 ret 置为false
        if (!pcp) {
            ret = false;
            break;
        }

        // 因为释放 PCP 锁会解除任务的 CPU 迁移限制，所以在释放锁到重新获得锁的期间任务可能迁移到其他CPU
        // 任务迁移至其他CPU时，不再继续原PCP的回流操作
        if (smp_processor_id() != cpu) {
            pcp_spin_unlock(pcp);
            ret = false;
            break;
        }
    }

    // 如果 Zone 此前水位低于 HIGH 但是现在又重新满足 HIGH 水位要求则更新相关标志
    if (test_bit(ZONE_BELOW_HIGH, &zone->flags) &&
        zone_watermark_ok(zone, 0, high_wmark_pages(zone),ZONE_MOVABLE, 0))
    {

        // 获取当前 Zone 所属内存节点结构体指针
        struct pglist_data *pgdat = zone->zone_pgdat;

        // 清除 Zone 低于 HIGH 水位的状态标记
        clear_bit(ZONE_BELOW_HIGH, &zone->flags);

        // 如果所属内存节点的 kswapd 处于持续回收失败状态且还存在其他内存节点则清除相关失败状态
        if (kswapd_test_hopeless(pgdat) &&
            next_memory_node(pgdat->node_id) < MAX_NUMNODES)
            kswapd_clear_hopeless(pgdat, KSWAPD_CLEAR_HOPELESS_PCP);
    }

    // 返回当前PCP锁的持有状态
    return ret;
}
```
**⑤`free_pcppages_bulk`**
>**概述**：`Linux 7.1.0`中`PCP`批量回流的核心函数，将物理页块从`PCP`链表摘除并将其在`Zone`锁保护下**归还伙伴系统**
{%list%}
free_pcppages_bulk从指定pindex开始循环扫描PCP空闲链表，跳过空链表，并连续归还页块，直到达到计划回流数量
{%endlist%}
{%right%}
free_pcppages_bulk通过list_last_entry优先从PCP链表尾部回流页块，尽量保留近期释放的页面，提高缓存局部性与复用效率
{%endright%}
>`PCP`**页面释放**采用链表头插法，使近期释放的页块通常位于**链表头部**，较早缓存的页块则更可能位于**链表尾部**
{%warning%}
由于PCP链表对应的迁移类型可能与PageBlock实际不符，内核在回流时需重新查询，以确保页块按正确迁移类型归还伙伴系统
{%endwarning%}
>比如`MIGRATE_CMA`和`MIGRATE_HIGHATOMIC`页块可临时存入`PCP`的`MOVABLE`链表，但不改变所属`PageBlock`的**实际迁移类型**
{%wrong%}
free_pcppages_bulk的count以基础页面数量为单位，但实际回流以完整Order页块为单位，因此实际归还数量可能超过计划值
{%endwrong%}
```c
/*
 * 函数功能：
 * 从 PCP 缓存中批量取出空闲页块，
 * 并在一次 Zone 锁保护下将页块归还伙伴系统
 *
 * 参数：
 * zone    输入，待归还页面所属 Zone
 * count   输入，计划回流的基础页面数量
 * pcp     输入/输出，当前已加锁的 PCP 缓存
 * pindex  输入，优先开始回流的 PCP 链表索引
 *
 * 返回值：
 * 无
 */
static void free_pcppages_bulk(struct zone *zone, int count,
                               struct per_cpu_pages *pcp,
                               int pindex)
{
    // 保存 Zone 锁操作所需的中断状态
    unsigned long flags;

    // 保存当前链表对应的页面阶数
    unsigned int order;

    // 保存从 PCP 链表取出的页块首页
    struct page *page;

    // 限制计划回流数量不超过当前 PCP 缓存数量
    count = min(pcp->count, count);

    // 将初始索引减1，使首次递增后优先访问指定链表
    pindex = pindex - 1;

    // 获取 Zone 锁并保存中断状态
    spin_lock_irqsave(&zone->lock, flags);

    // 持续回流，直到计划数量得到满足
    while (count > 0) {

        // 保存当前正在处理的 PCP 链表
        struct list_head *list;

        // 保存当前 Order 页块包含的基础页面数量
        int nr_pages;

        // 从指定索引开始循环扫描 PCP 链表，跳过空链表，直到找到可归还的空闲页块
        do {
            // 索引递增，超出范围时回到第一个链表
            if (++pindex > NR_PCP_LISTS - 1)
                pindex = 0;

            // 获取当前索引对应的 PCP 链表
            list = &pcp->lists[pindex];

        } while (list_empty(list));

        // 根据链表索引确定页面阶数
        order = pindex_to_order(pindex);

        // 计算每个页块包含的基础页面数量
        nr_pages = 1 << order;

        // 优先连续处理当前链表中的页块
        do {
            // 保存当前页块的物理页帧编号及迁移类型
            unsigned long pfn;
            int mt;

            // 获取当前 PCP 链表尾部的页块
            page = list_last_entry(list, struct page, pcp_list);

            // 获取页块首页的物理页帧编号
            pfn = page_to_pfn(page);

            // 重新查询页块所属 PageBlock 的实际迁移类型
            mt = get_pfnblock_migratetype(page, pfn);

            // 将页块从 PCP 链表中移除
            list_del(&page->pcp_list);

            // 扣除本次归还的基础页面数量
            count -= nr_pages;

            // 更新 PCP 当前缓存的基础页面总数
            pcp->count -= nr_pages;

            // 将页块归还伙伴系统，并尝试伙伴合并
            __free_one_page(page, pfn, zone, order, mt, FPI_NONE);

            // 记录 PCP 页面回流跟踪事件
            trace_mm_page_pcpu_drain(page, order, mt);

        } while (count > 0 && !list_empty(list));
    }

    // 完成批量回流，释放 Zone 锁并恢复中断状态
    spin_unlock_irqrestore(&zone->lock, flags);
}
```

