---
title: Linux内存管理（六）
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
date: 2026-11-18 13:53:36
keywords:
summary: 物理页面分配
---
# Linux内核
## Linux内存管理
### Linux内存管理（六）
#### 物理页面分配
**①引言**
>**概述**：`Linux`通过`alloc_pages`接口，根据**分配标志**和**页面阶数**从符合要求的`Zone`中分配**连续物理页面**，调用流程如下所示
{%list%}
物理页面分配可分为快速路径和慢速路径，前者通过PCP和伙伴系统获取空闲页面，后者在分配失败后尝试内存回收和内存规整等
{%endlist%}
{%right%}
Linux优先从PCP缓存中获取空闲页面，若无法满足请求则访问伙伴系统查找并按需拆分空闲页面块，实现快速分配与高效管理
{%endright%}
{%warning%}
页面分配不仅需要存在满足Order要求的连续物理页面块，还需满足相应Zone的内存水位与预留限制，否则会进入慢速分配路径
{%endwarning%}
{%wrong%}
快速路径失败后通常会进入慢速路径，但内存回收与规整等操作可能增加分配延迟和系统开销，且无法保证最终分配成功
{%endwrong%}
```c
/* Linux 7.1.0 物理页面分配的主要函数调用流程(CONFIG_NUMA = n) */
alloc_pages(gfp, order)                                                                    // 页面分配入口，根据GFP和Order申请连续物理页面
    └── alloc_pages_noprof()                                                               // 页面分配封装，选择当前内存节点
          └── alloc_pages_node_noprof()                                                    // 指定首选NUMA节点
                └── __alloc_pages_node_noprof()                                            // 检查节点参数并进入页面分配器
                      └── __alloc_pages_noprof()                                           // 分配物理页面并设置页面引用计数
                            └── __alloc_frozen_pages_noprof()                              // 核心页面分配入口
                                  │
                                  ├── prepare_alloc_pages()                                // 解析GFP并确定Zone、迁移类型及分配约束
                                  │
                                  ├── get_page_from_freelist()                             // 快速路径，遍历Zone并尝试获取空闲页面
                                  │     ├── zone_watermark_fast()                          // 检查Zone是否满足内存水位要求
                                  │     │     └── __zone_watermark_ok()                    // 完整检查水位、预留及页面阶数
                                  │     │
                                  │     └── rmqueue()                                      // 从PCP或伙伴系统分配物理页面
                                  │           ├── rmqueue_pcplist()                        // 优先尝试每CPU页面缓存
                                  │           │     └── __rmqueue_pcplist()                // 从PCP取页，必要时批量补充
                                  │           │
                                  │           └── rmqueue_buddy()                          // PCP失败或不支持该Order时访问伙伴系统
                                  │                 └── __rmqueue()                        // 查找指定迁移类型或回退类型的空闲页块
                                  │                       └── __rmqueue_smallest()         // 查找满足Order的空闲页块
                                  │                             └── page_del_and_expand()  // 移除空闲块并按需拆分
                                  │                                   └── expand()         // 将剩余页块归还对应空闲链表
                                  │
                                  └── __alloc_pages_slowpath()                             // 首次分配失败后进入慢速分配路径
                                        ├── wake_all_kswapds()                             // 按条件唤醒后台内存回收线程
                                        ├── get_page_from_freelist()                       // 调整分配条件后重新尝试分配
                                        ├── __alloc_pages_direct_reclaim()                 // 根据GFP权限执行直接内存回收
                                        ├── __alloc_pages_direct_compact()                 // 尝试内存规整，获取连续物理页面
                                        └── __alloc_pages_may_oom()                        // 必要时尝试OOM处理
```
**②`__alloc_frozen_pages_noprof`**
>**概述**：`Linux 7.1.0`**通用物理页面分配**的核心入口函数，校验参数并准备上下文后优先走**快速路径分配**，失败则**回退慢速路径**
{%list%}
alloc_pages通过多层函数调用传递分配标志、页面阶数和节点信息，最后进入__alloc_frozen_pages_noprof执行核心分配流程
{%endlist%}
>未启用`CONFIG_NUMA`时，`Linux`仅维护**内存节点**`Node 0`，所有物理页面分配均在该节点内完成，无需考虑**跨节点分配与回退**

>开启`CONFIG_NUMA`时，`Linux`优先从**当前`CPU`所属或策略指定的节点**分配，必要时按照`Zonelist`的优先级顺序**尝试其他节点**
{%right%}
函数内部会使用alloc_gfp和alloc_flags，分别用于描述当前实际使用的GFP标志和内部分配策略，便于在不同路径中调整分配行为
{%endright%}
{%warning%}
实际使用的GFP标志不仅受系统当前允许的分配权限限制，还需遵守当前任务的执行上下文如内存回收、文件系统及I/O访问等限制
{%endwarning%}
```c
/* Linux 7.1.0 物理页面分配调用流程（CONFIG_NUMA=n） */
alloc_pages()                                                   // 通用页面分配入口
    └── alloc_pages_noprof()                                    // 以当前CPU所属内存节点为首选
          └── alloc_pages_node_noprof()                         // 处理默认节点编号，确定首选Node
                └── __alloc_pages_node_noprof()                 // 检查节点编号并转发分配请求
                      └── __alloc_pages_noprof()                // 协调页面分配及初始引用计数
                            ├── __alloc_frozen_pages_noprof()   // 执行核心物理页面分配流程
                            │     ├── prepare_alloc_pages()     // 准备Zone列表、迁移类型及分配约束
                            │     ├── get_page_from_freelist()  // 快速路径：检查水位并尝试分配
                            │     ├── __alloc_pages_slowpath()  // 慢速路径：按条件回收、规整和重试
                            │     └── out:                      // 完成内存记账、跟踪及结果处理
                            └── set_page_refcounted()           // 成功后将页块首页引用计数设为1
```
```c
/*
 * 函数功能：
 * 根据GFP标志、首选节点及节点掩码组织物理页面分配，
 * 优先尝试快速路径，失败后进入慢速路径，并完成分配结果处理
 * 成功返回时，页块首页引用计数仍为0，由上层函数建立初始引用
 *
 * 参数：
 * gfp            输入，分配标志，控制内存区域、回收及记账等行为
 * order          输入，分配阶数，申请2^order个连续物理页面
 * preferred_nid  输入，首选内存节点编号
 * nodemask       输入，允许使用的节点掩码，NULL表示不附加节点掩码约束
 *
 * 返回值：
 * 非NULL         分配成功，返回引用计数为0的页块首页描述符
 * NULL           分配失败，包括参数非法、分配失败或内存记账失败
 */
struct page *__alloc_frozen_pages_noprof(gfp_t gfp, unsigned int order,
                                         int preferred_nid, nodemask_t *nodemask)
{
    // 保存分配得到的页块首页描述符
    struct page *page;

    // 初始化内部分配控制标志，默认使用LOW水位
    unsigned int alloc_flags = ALLOC_WMARK_LOW;

    // 保存当前分配路径实际使用的GFP标志
    gfp_t alloc_gfp;

    // 保存候选Zone、首选Zone、节点约束及迁移类型等分配上下文
    struct alloc_context ac = { };

    // 检查Order是否超过允许范围，非法请求直接返回NULL
    // 未设置__GFP_NOWARN时，对越界请求最多告警一次
    if (WARN_ON_ONCE_GFP(order > MAX_PAGE_ORDER, gfp))
        return NULL;

    // 根据系统当前允许的GFP标志集合过滤分配权限
    gfp &= gfp_allowed_mask;

    // 应用当前任务的NOIO、NOFS及PIN等分配上下文约束
    gfp = current_gfp_context(gfp);

    // 将约束后的GFP标志作为当前分配标志的初始值
    alloc_gfp = gfp;

    // 准备候选Zone、迁移类型及节点约束，并调整相关分配标志
    // 分配上下文准备失败时直接终止
    if (!prepare_alloc_pages(gfp, order, preferred_nid, nodemask, &ac,
                             &alloc_gfp, &alloc_flags))
        return NULL;

    // 根据GFP设置后台回收权限，并按条件限制易产生碎片的分配回退
    alloc_flags |= alloc_flags_nofragment(zonelist_zone(ac.preferred_zoneref), gfp);

    // 快速路径：遍历候选Zone，检查内存水位并尝试获取空闲页块
    page = get_page_from_freelist(alloc_gfp, order, alloc_flags, &ac);

    // 分配成功则跳转统一收尾，likely提示该分支通常更常见
    if (likely(page))
        goto out;

    // 快速路径失败后，恢复经过上下文约束处理的基础GFP标志
    alloc_gfp = gfp;

    // 取消快速路径的节点脏页限额筛选，放宽后续分配条件
    ac.spread_dirty_pages = false;

    // 恢复调用者提供的节点掩码，供慢速路径重新处理节点约束
    ac.nodemask = nodemask;

    // 慢速路径：根据GFP权限尝试内存回收、规整及分配重试
    page = __alloc_pages_slowpath(alloc_gfp, order, &ac);

out:
    // 按条件执行内存控制组记账，记账失败则撤销本次分配
    if (memcg_kmem_online() && (gfp & __GFP_ACCOUNT) && page &&
        unlikely(__memcg_kmem_charge_page(page, gfp, order) != 0)) {

        // 归还尚未建立初始引用的页块
        free_frozen_pages(page, order);

        // 将记账失败转换为分配失败
        page = NULL;
    }

    // 记录页面分配结果、Order、GFP标志及迁移类型
    trace_mm_page_alloc(page, order, alloc_gfp, ac.migratetype);

    // 更新KMSAN页面初始化状态，辅助检测未初始化内存访问
    kmsan_alloc_page(page, order, alloc_gfp);

    // 返回引用计数仍为0的页块首页，失败时返回NULL
    return page;
}

// 导出函数符号，供其他内核模块使用
EXPORT_SYMBOL(__alloc_frozen_pages_noprof);
```
**③`prepare_alloc_pages`**
>**概述**：`Linux 7.1.0`物理页面分配流程中的准备函数，用于填充**分配上下文**`alloc_context`，并调整本次使用的`GFP`与**内部标志**
{%list%}
alloc_context用于保存单次物理页面分配的上下文，记录候选Zone范围与遍历起点、节点掩码、迁移类型及脏页筛选标记
{%endlist%}
>`zonelist`是一个按**回退顺序**排列的`zoneref`数组，每项指向一个具体`Zone`，方便内核在当前`Zone`分配失败时**依次尝试后续**`Zone`

>`nodemask`是标识允许访问的内存节点的**位掩码**，每个位对应一个`Node`，用于在遍历`Zonelist`时过滤**不符合节点约束**的`Zone`

>`preferred_zoneref`指向`Zonelist`中**首个满足`Zone`类型约束及节点约束**的`Zone`引用，作为后续物理页面分配的**遍历起点**

>`migratetype`表示本次请求的**页面迁移类型**，用于指导分配器优先从**对应迁移类型的空闲页链表**中分配页面，以减少**外部碎片**

>`highest_zoneidx`表示本次分配允许访问的**最高`Zone`类型索引**，用于限制候选`Zone`范围，并参与**内存水位及低端内存保护**

>`spread_dirty_pages`表示是否启用**节点脏页限额检查**，用于在**快速分配路径**中跳过**脏页超限的内存节点**，避免脏页过度集中
{%right%}
启用CMA且页面迁移类型为MIGRATE_MOVABLE时，内核允许从CMA区域分配物理页面，提高可迁移页面的分配灵活性
{%endright%}
>`CMA`是`Linux`用于**连续物理内存分配**的管理机制，系统启动时会为其预留**专门的连续区域**，空闲时允许**普通可迁移页面**暂用
{%warning%}
启用cpuset时，内核会先开启硬边界限制，并视情况直接采用当前任务的内存节点掩码，或留到后续遍历取页时逐Zone检查
{%endwarning%}
>`cpuset`是`Linux`基于控制组提供的**资源管理机制**，用于限制任务**允许运行的`CPU`集合**及**允许分配内存的`Node`集合**

```c
/* 物理页面分配上下文 */
struct alloc_context {

    // 候选 Zone 列表，规定页面分配时的 Zone 遍历顺序
    struct zonelist *zonelist;

    // 允许访问的内存节点掩码
    nodemask_t *nodemask;

    // 首选 Zone 引用，作为候选 Zone 遍历的起点
    struct zoneref *preferred_zoneref;

    // 页面迁移类型，如UNMOVABLE、MOVABLE、RECLAIMABLE
    int migratetype;

    // 允许访问的最高 Zone 类型索引
    // 较低 Zone 的内存受到 lowmem_reserve[highest_zoneidx] 保护
    // 同时限制内存回收和规整能够使用的目标 Zone 范围
    enum zone_type highest_zoneidx;

    // 是否启用快速路径的节点脏页限额筛选
    bool spread_dirty_pages;
};
```
```c
/*
 * 函数功能：
 * 根据 GFP 标志、首选节点及节点约束，准备物理页面分配上下文
 * 确定候选 Zone、迁移类型及内部控制标志，并执行分配条件检查
 *
 * 参数：
 * gfp_mask       输入，控制内存区域、迁移类型及分配行为的 GFP 标志
 * order          输入，申请的页面阶数，用于分配故障注入检查
 * preferred_nid  输入，首选内存节点编号，用于确定候选 Zone 列表
 * nodemask       输入，可选的节点掩码，NULL 表示未额外指定节点限制
 * ac             输出，保存候选 Zone、节点约束及迁移类型等分配信息
 * alloc_gfp      输入/输出，当前分配路径实际使用的 GFP 标志
 * alloc_flags    输入/输出，页面分配器内部控制标志
 *
 * 返回值：
 * true           分配上下文准备完成，可继续尝试页面分配
 * false          故障注入检查要求分配失败，提前终止准备
 */
static inline bool prepare_alloc_pages(gfp_t gfp_mask, unsigned int order,
                                       int preferred_nid, nodemask_t *nodemask,
                                       struct alloc_context *ac, gfp_t *alloc_gfp,
                                       unsigned int *alloc_flags)
{
    // 根据 GFP 标志确定允许访问的最高Zone类型
    ac->highest_zoneidx = gfp_zone(gfp_mask);

    // 根据首选节点及 GFP 标志获取候选 Zone 列表
    ac->zonelist = node_zonelist(preferred_nid, gfp_mask);

    // 保存调用者指定的内存节点访问约束
    ac->nodemask = nodemask;

    // 根据 GFP 标志确定页面迁移类型
    ac->migratetype = gfp_migratetype(gfp_mask);

    // 启用 cpuset 时，进一步应用当前任务的节点访问限制
    if (cpusets_enabled()) {

        // 在实际 GFP 标志中加入 cpuset 硬边界约束
        *alloc_gfp |= __GFP_HARDWALL;

        // 任务上下文且未指定节点掩码时，直接使用当前任务允许的节点集合
        // 其他情况下，通过内部标志要求后续逐 Zone 检查 cpuset 约束
        if (in_task() && !ac->nodemask)
            ac->nodemask = &cpuset_current_mems_allowed;
        else
            *alloc_flags |= ALLOC_CPUSET;
    }

    // 检查当前执行上下文的分配约束及内存回收锁依赖，提前发现潜在的死锁和非法阻塞问题
    might_alloc(gfp_mask);

    // 非 TRYLOCK 路径执行故障注入检查，要求模拟失败时终止分配
    if (!(*alloc_flags & ALLOC_TRYLOCK) &&
        should_fail_alloc_page(gfp_mask, order))
        return false;

    // 启用 CMA 且请求 MOVABLE 页面时，设置允许使用 CMA 的内部标志
    *alloc_flags = gfp_to_alloc_flags_cma(gfp_mask, *alloc_flags);

    // 根据 __GFP_WRITE 决定是否启用快速路径的节点脏页限额筛选
    ac->spread_dirty_pages = (gfp_mask & __GFP_WRITE);

    // 根据 Zone 类型上限及节点约束确定首选 Zone，作为后续遍历起点
    ac->preferred_zoneref = first_zones_zonelist(
        ac->zonelist, ac->highest_zoneidx, ac->nodemask);

    // 分配上下文准备完成，实际取页由后续分配路径执行
    return true;
}
```
**④`get_page_from_freelist`**
>**概述**：`Linux 7.1.0`物理页面**快速分配路径**的核心函数，遍历候选`Zone`，检查**约束与水位**，通过后调用`rmqueue`获取空闲页块
{%list%}
当order符合PCP要求时，rmqueue优先从PCP中取页，如果order不符合PCP要求或者没有从PCP中取到页，则从伙伴系统中取页
{%endlist%}
{%right%}
遍历候选Zone时，若其通过HIGH水位预检就尝试取页，否则检查本次分配水位，仍不足时再按需补充可用页或尝试同步节点回收
{%endright%}
>按需补充可用页指内核尝试**按平台要求接纳物理内存**或完成**启动阶段延后的页面初始化**，将暂不可用的物理页转为空闲页

>同步节点回收指候选`Zone`水位不足时，**当前申请内存的线程**按策略尝试释放其**所属节点的可回收页**，回收结束后继续分配
{%warning%}
若候选Zone未通过cpuset或节点脏页限额检查，或多节点系统初期扫描时其所属节点的kswapd活跃，内核会直接跳过该Zone
{%endwarning%}
>`kswapd`活跃通常意味着该节点存在**内存回收压力**，因此内核优先尝试**从其他节点取页**，避免进一步加重该节点的**回收负担**

>由于脏页通常**需要写回后才能回收**，节点脏页过多时**回收效率易受写回速度限制**，因此内核优先**从未超限节点分配供写入的页面**
{%wrong%}
即使候选Zone满足约束与水位要求，rmqueue仍可能因其他CPU并发取页或迁移类型回退受限，无法获取指定order的连续页块
{%endwrong%}
>若遍历候选`Zone`后仍分配失败，内核会按条件**取消`kswapd`活跃节点跳过**或**放宽迁移类型回退限制**，并从首选`Zone`重新扫描
```c
/* Linux 7.1.0 get_page_from_freelist() 执行流程 */
get_page_from_freelist()                       // 遍历候选 Zone 并尝试分配物理页块
    │
    ├── retry:                                 // 从首选 Zone 重新开始扫描
    │   └── for_next_zone_zonelist_nodemask()  // 遍历符合 Zone 类型及 Node 约束的候选 Zone
    │       ├── __cpuset_zone_allowed()        // 按条件检查 cpuset 访问权限
    │       ├── node_dirty_ok()                // 按条件检查节点脏页限额
    │       ├── cond_accept_memory()           // 按需接纳尚未接受的物理内存
    │       ├── zone_watermark_fast()          // 预检查 HIGH 水位
    │       │
    │       ├── check_alloc_wmark:             // 检查本次分配要求的水位
    │       │   ├── zone_watermark_fast()      // 判断当前 Zone 是否满足分配水位
    │       │   ├── cond_accept_memory()       // 水位不足时尝试补充内存
    │       │   ├── _deferred_grow_zone()      // 尝试延迟页面初始化
    │       │   └── node_reclaim()             // 按条件执行节点回收
    │       │
    │       └── try_this_zone:                 // 从当前 Zone 尝试获取页块
    │           ├── rmqueue()                  // 从 PCP 缓存或伙伴系统取页
    │           │   ├── rmqueue_pcplist()      // 符合条件时优先尝试 PCP 缓存
    │           │   └── rmqueue_buddy()        // PCP 不适用或失败时使用伙伴系统
    │           └── prep_new_page()            // 成功取页后完成页面初始化并返回
    │
    ├── goto retry                             // 按条件放宽限制并重新扫描
    └── return NULL                            // 所有允许的尝试均失败
```
```c
/*
 * 函数功能：
 * 遍历候选 Zone 列表，按照分配约束和内存水位查找可用物理页块
 * 必要时尝试内存接纳、延迟页面初始化及节点回收，并完成页面初始化
 *
 * 参数：
 * gfp_mask     输入，控制内存区域、回收权限及页面初始化的 GFP 标志
 * order        输入，分配阶数，申请 2^order 个连续物理页面
 * alloc_flags  输入，控制水位检查、保留页访问及分配回退等内部策略
 * ac           输入，保存候选 Zone、节点约束及迁移类型等分配上下文
 *
 * 返回值：
 * 非 NULL      分配成功，返回已完成初始化的页块首页描述符
 * NULL         遍历候选 Zone 并完成允许的重试后，仍未取得页块
 */
static struct page *
get_page_from_freelist(gfp_t gfp_mask, unsigned int order, int alloc_flags,
                       const struct alloc_context *ac)
{
    // 保存候选 Zone 列表的当前遍历位置
    struct zoneref *z;

    // 保存当前正在检查的 Zone
    struct zone *zone;

    // 记录上一次执行节点脏页限额检查的内存节点
    struct pglist_data *last_pgdat = NULL;

    // 缓存上一次节点脏页限额检查结果
    bool last_pgdat_dirty_ok = false;

    // 记录当前是否限制可能增加碎片的分配回退
    bool no_fallback;

    // 多节点系统中，初始允许暂时跳过 kswapd 活跃的节点
    bool skip_kswapd_nodes = nr_online_nodes > 1;

    // 记录是否存在因 kswapd 状态而跳过的节点
    bool skipped_kswapd_nodes = false;

retry:
    // 检查是否禁止迁移类型回退
    no_fallback = alloc_flags & ALLOC_NOFRAGMENT;

    // 每轮扫描均从首选 Zone 开始
    z = ac->preferred_zoneref;

    // 遍历满足 Zone 类型上限及节点掩码约束的候选 Zone
    for_next_zone_zonelist_nodemask(zone, z, ac->highest_zoneidx,
                                    ac->nodemask) {

        // 保存当前 Zone 的页面分配结果
        struct page *page;

        // 保存本次水位检查使用的阈值
        unsigned long mark;

        // 启用 cpuset 逐 Zone 检查时，跳过不允许访问的 Zone
        if (cpusets_enabled() &&
            (alloc_flags & ALLOC_CPUSET) &&
            !__cpuset_zone_allowed(zone, gfp_mask))
            continue;

        // 启用脏页分散策略时，如果当前 Zone 所属节点的脏页超过限额，就跳过该 Zone
        // 因为脏页需要写回才能被回收，而分配之后的页面就很可能变脏
        if (ac->spread_dirty_pages) {

            // 切换内存节点时重新检查，同一节点复用已有结果
            if (last_pgdat != zone->zone_pgdat) {

                // 更新当前检查的内存节点
                last_pgdat = zone->zone_pgdat;

                // 判断当前节点是否满足脏页限额要求
                last_pgdat_dirty_ok = node_dirty_ok(zone->zone_pgdat);
            }

            // 节点超过脏页限额时，跳过当前 Zone
            if (!last_pgdat_dirty_ok)
                continue;
        }

        // no_fallback 表示禁止迁移类型回退
        // defrag_mode 表示更积极地避免内存碎片化
        // nr_online_nodes 表示当前在线的 Node 数量
        // 当分配器即将从首选节点转向其他节点时，它会先放宽防碎片限制，回到首选 Zone 再试一次
        if (no_fallback && !defrag_mode && nr_online_nodes > 1 &&
            zone != zonelist_zone(ac->preferred_zoneref)) {

            // 保存首选 Zone 所属的节点编号
            int local_nid;
            local_nid = zonelist_node_idx(ac->preferred_zoneref);

            // 判断当前 Zone 是否已经位于其他节点
            if (zone_to_nid(zone) != local_nid) {

                // 放宽碎片化回退限制，优先保证内存访问局部性
                alloc_flags &= ~ALLOC_NOFRAGMENT;

                goto retry;
            }
        }

        // 多节点系统中，暂时跳过可能正在执行后台内存回收的节点，优先从内存压力相对较小的节点分配物理页面
        if (skip_kswapd_nodes &&
            !waitqueue_active(&zone->zone_pgdat->kswapd_wait)) {

            // 记录存在暂时跳过的候选节点
            skipped_kswapd_nodes = true;
            continue;
        }

        // 按需接纳尚未接受的物理内存
        cond_accept_memory(zone, order, alloc_flags);

        // Zone 已有低于 HIGH 水位的标记时，跳过高水位预检查
        if (test_bit(ZONE_BELOW_HIGH, &zone->flags))
            goto check_alloc_wmark;

        // 获取当前 Zone 的 HIGH 水位阈值，等于 zone->_watermark[WMARK_HIGH] + zone->watermark_boost
        // 前一项是基础高水位，后一项是内核临时增加的水位值
        mark = high_wmark_pages(zone);

        // 判断当前 Zone 是否满足本次分配的水位要求，如果满足则直接跳转到 try_this_zone 进行分配
        // 如果是单页请求，则需要检查可用空闲页数是否大于指定水位与低端内存保护页数之和
        // 单页快速检查未通过时，内核会根据本次请求使用保留页的权限重新检查水位
        // 如果是高阶请求，在水位检查通过后，还要确认伙伴系统中存在阶数足够的连续空闲块
        if (zone_watermark_fast(zone, order, mark,
                                ac->highest_zoneidx, alloc_flags,
                                gfp_mask))
            goto try_this_zone;
        else
            // 未满足 HIGH 水位时，记录低于高水位的状态
            set_bit(ZONE_BELOW_HIGH, &zone->flags);

check_alloc_wmark:
        // 根据内部标志选择本次分配实际要求的内存水位，通常是 LOW 作为分配水位
        mark = wmark_pages(zone, alloc_flags & ALLOC_WMARK_MASK);

        // 未满足当前分配水位时，尝试补充可用页面或执行节点回收
        if (!zone_watermark_fast(zone, order, mark,
                                 ac->highest_zoneidx, alloc_flags,
                                 gfp_mask)) {

            // 保存节点回收结果
            int ret;

            // 接纳内存后若获得可用页面，则重新尝试当前 Zone
            if (cond_accept_memory(zone, order, alloc_flags))
                goto try_this_zone;

            // 检查启动时是否有尚未完成初始化为可分配页的物理页
            // 仅在启动期间进入，待延迟初始化的 struct page 全部就绪后永久关闭此分支
            if (deferred_pages_enabled()) {
                // 根据请求阶数，尝试批量初始化页描述符，为当前 Zone 补充可用页
                if (_deferred_grow_zone(zone, order))
                    goto try_this_zone;
            }

            // 编译期检查免水位限制标志与水位索引不存在冲突
            BUILD_BUG_ON(ALLOC_NO_WATERMARKS < NR_WMARK);

            // 允许绕过水位限制时，直接尝试当前 Zone
            if (alloc_flags & ALLOC_NO_WATERMARKS)
                goto try_this_zone;

            // 未启用节点回收或不满足回收策略时，检查下一个 Zone
            // 回收策略指首选 Zone 所属节点到当前 Zone 所属节点的 NUMA 距离需要小于一定数值
            if (!node_reclaim_enabled() ||
                !zone_allows_reclaim(zonelist_zone(ac->preferred_zoneref),zone))
                continue;

            // 尝试回收当前 Zone 所属 Node 的内存
            ret = node_reclaim(zone->zone_pgdat, gfp_mask, order);

            // 根据节点回收结果决定是否重新尝试分配
            switch (ret) {

            // 未执行有效回收扫描，继续检查其他 Zone
            case NODE_RECLAIM_NOSCAN:
                continue;

            // 节点可回收页面不足，继续检查其他 Zone
            case NODE_RECLAIM_FULL:
                continue;

            default:
                // 回收后重新检查水位，满足条件则尝试当前 Zone
                if (zone_watermark_ok(zone, order, mark,
                                      ac->highest_zoneidx, alloc_flags))
                    goto try_this_zone;

                continue;
            }
        }

try_this_zone:
        // 按 Order 和迁移类型，从当前 Zone 的 PCP 或伙伴系统获取页块
        page = rmqueue(zonelist_zone(ac->preferred_zoneref), zone, order,
                       gfp_mask, alloc_flags, ac->migratetype);

        // 成功取页后执行分配初始化并返回
        if (page) {

            // 完成页面状态初始化、按需清零及复合页准备等操作
            prep_new_page(page, order, gfp_mask, alloc_flags);

            return page;

        } else {

            // 取页失败后，若内存接纳成功则重新尝试当前 Zone
            if (cond_accept_memory(zone, order, alloc_flags))
                goto try_this_zone;

            // 尝试通过延迟页面初始化补充可用页面，新增可用页面后，重新尝试当前 Zone
            if (deferred_pages_enabled()) {
                if (_deferred_grow_zone(zone, order))
                    goto try_this_zone;
            }
        }
    }

    // 此前曾跳过部分节点时，取消跳过策略并重新扫描
    if (skip_kswapd_nodes && skipped_kswapd_nodes) {
        skip_kswapd_nodes = false;

        goto retry;
    }

    // 仍受碎片化回退限制时，放宽限制并重新尝试分配
    if (no_fallback && !defrag_mode) {
        alloc_flags &= ~ALLOC_NOFRAGMENT;

        goto retry;
    }

    // 遍历候选 Zone 并完成允许的重试后仍未取得页块
    return NULL;
}
```
```c
/*
 * 函数功能：
 * 从指定 Zone 中分配 2^order 个连续物理页面
 * 优先尝试 PCP 缓存，必要时回退伙伴系统，并处理水位提升状态
 *
 * 参数：
 * preferred_zone  输入，首选 Zone，用于分配统计等操作
 * zone            输入，当前实际尝试分配的 Zone
 * order           输入，分配阶数，申请 2^order 个连续物理页面
 * gfp_flags       输入，页面分配使用的 GFP 标志
 * alloc_flags     输入，分配器内部控制标志
 * migratetype     输入，页面迁移类型
 *
 * 返回值：
 * 非 NULL         分配成功，返回页块首页描述符
 * NULL            PCP 和伙伴系统均未取得符合要求的页块
 *
 * 使用 __no_sanitize_memory 禁止 KMSAN 对该函数插桩，
 * 避免插桩代码递归调用 rmqueue()，造成潜在死锁
 */
__no_sanitize_memory
static inline
struct page *rmqueue(struct zone *preferred_zone,
                     struct zone *zone, unsigned int order,
                     gfp_t gfp_flags, unsigned int alloc_flags,
                     int migratetype)
{
    // 保存本次分配取得的页块首页描述符
    struct page *page;

    // 判断当前 Order 是否允许使用 PCP 缓存
    if (likely(pcp_allowed_order(order))) {

        // 优先尝试从 PCP 缓存获取空闲页块
        page = rmqueue_pcplist(preferred_zone, zone, order,
                               migratetype, alloc_flags);

        // PCP 成功取页后，跳转至统一收尾处理
        if (likely(page))
            goto out;
    }

    // PCP 不适用或取页失败时，尝试从伙伴系统获取空闲页块
    page = rmqueue_buddy(preferred_zone, zone, order, alloc_flags,
                         migratetype);

out:
    // 允许唤醒 kswapd 且 Zone 存在水位提升标记时，处理后台回收
    if ((alloc_flags & ALLOC_KSWAPD) &&
        unlikely(test_bit(ZONE_BOOSTED_WATERMARK, &zone->flags))) {

        // 清除当前 Zone 的水位提升标记
        clear_bit(ZONE_BOOSTED_WATERMARK, &zone->flags);

        // 唤醒 kswapd，促使后台执行内存回收
        wakeup_kswapd(zone, 0, 0, zone_idx(zone));
    }

    // 调试检查：确保取得的页面位于当前 Zone 的有效范围
    VM_BUG_ON_PAGE(page && bad_range(zone, page), page);

    // 返回页块首页描述符，分配失败时返回 NULL
    return page;
}
```
**⑤`__alloc_pages_slowpath`**
>**概述**：`Linux 7.1.0`物理页面分配的**慢速路径函数**，快速路径失败后唤醒`kswapd`，并结合**内存规整**、**直接回收**和`OOM`重试取页
{%list%}
进入慢速重试前，restart阶段会初始化回收与规整的重试状态，记录分配环境并调整分配策略，再确定首选Zone并校验候选范围
{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}
OOM指可用内存不足且经回收与重试仍无法满足分配请求的状态，内核可能触发OOM Killer，按策略选择并终止进程以释放内存
{%endwrong%}
```c
/* Linux 7.1.0 __alloc_pages_slowpath() 执行流程 */

__alloc_pages_slowpath()                     // 快速路径失败后执行慢速页面分配
    │
    ├── restart:                             // 初始化分配策略及重试状态
    │   ├── gfp_to_alloc_flags()             // 重新计算内部分配标志
    │   └── first_zones_zonelist()           // 重新确定首选 Zone
    │
    ├── retry:                               // 根据当前策略重新尝试分配
    │   ├── get_page_from_freelist()         // 再次尝试获取空闲页块
    │   ├── __alloc_pages_direct_reclaim()   // 按条件执行直接内存回收
    │   ├── __alloc_pages_direct_compact()   // 按条件执行直接内存规整
    │   └── __alloc_pages_may_oom()          // 必要时尝试 OOM 处理
    │
    ├── nopage:                              // 处理尚未成功的分配请求
    │   └── __alloc_pages_cpuset_fallback()  // NOFAIL 请求尝试使用保留页
    │
    ├── fail:                                // 最终分配失败
    │   └── warn_alloc()                     // 按条件输出失败告警
    │
    └── got_pg:                              // 统一返回出口
        └── return page                      // 返回页块首页或 NULL
```
```c
/*
 * 函数功能：
 * 快速路径分配失败后，根据 GFP 标志和分配上下文执行慢速分配
 * 通过调整分配约束、直接回收、内存规整及 OOM 处理等机制重试取页
 *
 * 参数：
 * gfp_mask  输入，控制内存回收、规整、重试及保留页访问的 GFP 标志
 * order     输入，分配阶数，申请 2^order 个连续物理页面
 * ac        输入/输出，保存候选 Zone、节点约束及迁移类型等分配信息
 *
 * 返回值：
 * 非 NULL   分配成功，返回页块首页描述符
 * NULL      分配失败，未能取得满足要求的物理页块
 */
static inline struct page *
__alloc_pages_slowpath(gfp_t gfp_mask, unsigned int order,
                       struct alloc_context *ac)
{
    // 判断当前请求是否允许执行直接内存回收
    bool can_direct_reclaim = gfp_mask & __GFP_DIRECT_RECLAIM;

    // 判断是否具备直接回收权限及内存规整条件
    bool can_compact = can_direct_reclaim && gfp_compaction_allowed(gfp_mask);

    // 判断当前请求是否设置不允许失败的分配标志
    bool nofail = gfp_mask & __GFP_NOFAIL;

    // 判断是否属于超过常规成本阈值的高阶分配请求
    const bool costly_order = order > PAGE_ALLOC_COSTLY_ORDER;

    // 保存页面分配结果，初始为 NULL
    struct page *page = NULL;

    // 保存慢速路径使用的内部分配控制标志
    unsigned int alloc_flags;

    // 记录直接回收进展或 OOM 路径提供的重试信号
    unsigned long did_some_progress;

    // 保存当前内存规整优先级
    enum compact_priority compact_priority;

    // 保存最近一次内存规整结果
    enum compact_result compact_result;

    // 记录内存规整重试次数
    int compaction_retries;

    // 记录直接回收连续未取得进展的次数
    int no_progress_loops;

    // 保存 cpuset 允许节点集合的变化检测序列
    unsigned int cpuset_mems_cookie;

    // 保存 Zonelist 更新检测序列
    unsigned int zonelist_iter_cookie;

    // 保存当前请求允许使用的内存保留页权限
    int reserve_flags;

    // 控制是否优先执行内存规整
    bool compact_first = false;

    // 控制放宽分配约束后是否允许立即重试一次
    bool can_retry_reserves = true;

    // 对设置 __GFP_NOFAIL 的请求执行合理性检查，__GFP_NOFAIL 要求内核持续重试直至分配成功
    // 若当前请求缺乏有效的内存回收条件，就可能陷入无限等待甚至死锁
    if (unlikely(nofail)) {

        // NOFAIL 请求缺少直接回收权限时告警，避免不合理的无限等待
        WARN_ON_ONCE(!can_direct_reclaim);

        // PF_MEMALLOC 任务不宜执行 NOFAIL 分配，避免递归回收风险
        WARN_ON_ONCE(current->flags & PF_MEMALLOC);
    }

restart:
    // 记录当前规整优先级下的内存规整重试次数
    compaction_retries = 0;

    // 记录内存回收未取得有效进展的重试次数
    no_progress_loops = 0;

    // 保存内存规整的执行结果，COMPACT_SKIPPED 表示内存规整被跳过
    compact_result = COMPACT_SKIPPED;

    // 用于设置默认规整优先级，DEF_COMPACT_PRIORITY 表示内存规整的默认优先级
    compact_priority = DEF_COMPACT_PRIORITY;

    // 检测分配期间节点约束是否发生变化
    cpuset_mems_cookie = read_mems_allowed_begin();

    // 记录当前 Zonelist 的更新序列号，以检测慢速分配期间候选 Zone 列表是否发生变化
    zonelist_iter_cookie = zonelist_iter_begin();

    // 允许规整时，高成本请求或非 MOVABLE 高阶请求优先尝试规整
    // costly_order 表示 order > 3 即至少需要 16 个连续物理页
    // 高成本分配失败很可能是因为外部碎片导致空闲页面不连续，而非空闲页面总量不足
    // 非 MOVABLE 高阶分配，减少迁移类型混用，避免产生持久性外部碎片
    if (can_compact && (costly_order || (order > 0 &&
                        ac->migratetype != MIGRATE_MOVABLE))) {

        // 设置优先规整策略，首次尝试跳过直接回收
        compact_first = true;

        // 使用较低的初始规整优先级，控制首次规整开销
        compact_priority = INIT_COMPACT_PRIORITY;
    }

    // 根据 GFP 标志、Order 及任务状态重新计算内部分配标志
    // 快速路径的分配策略相对保守，进入慢速路径后会采用更激进的策略
    // 比如快速路径通常采用 ALLOC_WMARK_LOW 限制水位，慢速路径则使用 ALLOC_WMARK_MIN
    alloc_flags = gfp_to_alloc_flags(gfp_mask, order);

    // 根据当前 Zone 类型上限及节点约束重新确定首选 Zone
    // 因为节点约束可能发生变化，且 Zonelist 可能更新
    ac->preferred_zoneref = first_zones_zonelist(
        ac->zonelist, ac->highest_zoneidx, ac->nodemask);

    // 当前分配约束下没有符合条件的 Zone，进入失败前处理
    if (!zonelist_zone(ac->preferred_zoneref))
        goto nopage;

    // 特殊 cpuset 配置下，验证硬边界范围内是否存在合适的 Zone
    if (cpusets_insane_config() && (gfp_mask & __GFP_HARDWALL)) {

        // 在当前任务允许的节点集合中查找符合类型要求的 Zone
        struct zoneref *z = first_zones_zonelist(
            ac->zonelist, ac->highest_zoneidx,
            &cpuset_current_mems_allowed);

        // cpuset 范围内不存在合适的 Zone，进入失败前处理
        if (!zonelist_zone(z))
            goto nopage;
    }

retry:
    // 允许后台回收时，按需唤醒相关节点的 kswapd 线程
    if (alloc_flags & ALLOC_KSWAPD)
        wake_all_kswapds(order, gfp_mask, ac);

    // 使用当前分配策略重新尝试从候选 Zone 获取空闲页块
    // 因为此时内核已经重新调整了alloc_flags 和分配上下文，原本分配失败的请求可能再新的分配条件下直接成功
    page = get_page_from_freelist(gfp_mask, order, alloc_flags, ac);

    // 成功取页后进入统一返回出口
    if (page)
        goto got_pg;

    // 根据 GFP 标志和任务状态，判断是否允许降低或绕过水位限制以使用特殊内存保留页
    reserve_flags = __gfp_pfmemalloc_flags(gfp_mask);

    // 获得保留页权限时调整内部标志 alloc_flags 进一步放宽分配限制，并保留后台回收权限
    if (reserve_flags)
        alloc_flags = gfp_to_alloc_flags_cma(gfp_mask, reserve_flags) |
                      (alloc_flags & ALLOC_KSWAPD);

    // 允许忽略部分节点策略或获得保留页权限时，放宽节点掩码约束
    // 因为获得保留页访问权限的任务通常承担着内存回收、系统自救或释放内存资源等重要职责
    // 若仍严格限制其内存分配范围，可能导致任务无法继续执行，进一步加剧内存压力
    if (!(alloc_flags & ALLOC_CPUSET) || reserve_flags) {

        // 清除当前节点掩码，扩大候选节点范围
        ac->nodemask = NULL;

        // 根据调整后的节点约束重新确定首选 Zone
        ac->preferred_zoneref = first_zones_zonelist(
            ac->zonelist, ac->highest_zoneidx, ac->nodemask);

        // 首次放宽分配约束后，立即使用新条件重新取页
        if (can_retry_reserves) {

            // 消耗本次立即重试机会，避免重复进入该分支
            can_retry_reserves = false;

            goto retry;
        }
    }

    // 当前请求不允许直接回收，无法继续通过回收补充空闲页面
    if (!can_direct_reclaim)
        goto nopage;

    // PF_MEMALLOC 任务跳过直接回收，避免递归回收
    if (current->flags & PF_MEMALLOC)
        goto nopage;

    // 未启用优先规整策略时，先执行直接回收并尝试取页
    if (!compact_first) {

        // 执行直接内存回收，记录回收进展并尝试重新分配
        page = __alloc_pages_direct_reclaim(
            gfp_mask, order, alloc_flags, ac, &did_some_progress);

        // 直接回收后成功取得页块，进入统一返回出口
        if (page)
            goto got_pg;
    }

    // 执行直接内存规整，并尝试获取所需的连续物理页块
    page = __alloc_pages_direct_compact(
        gfp_mask, order, alloc_flags, ac,
        compact_priority, &compact_result);

    // 内存规整后成功取得页块，进入统一返回出口
    if (page)
        goto got_pg;

    // 首次采用优先规整策略且分配失败时，调整后续执行顺序
    // 
    if (compact_first) {

        // 同时设置 __GFP_NORETRY 和 __GFP_THISNODE 时，不再执行后续回收
        // 避免仅限本地节点的分配请求产生不必要的直接回收压力
        if (gfp_has_flags(gfp_mask, __GFP_NORETRY | __GFP_THISNODE))
            goto nopage;

        // 允许持续重试时，将规整优先级恢复为默认值
        if (!(gfp_mask & __GFP_NORETRY))
            compact_priority = DEF_COMPACT_PRIORITY;

        // 取消优先规整策略，后续按照先回收再规整的顺序执行
        compact_first = false;

        goto retry;
    }

    // 设置 __GFP_NORETRY 时，不再进入常规回收与规整重试
    if (gfp_mask & __GFP_NORETRY)
        goto nopage;

    // 高成本请求缺少规整能力或 __GFP_RETRY_MAYFAIL 时，停止常规重试
    if (costly_order && (!can_compact ||
                         !(gfp_mask & __GFP_RETRY_MAYFAIL)))
        goto nopage;

    // 检查 cpuset 或 Zonelist 是否变化，必要时重新准备分配状态
    if (check_retry_cpuset(cpuset_mems_cookie, ac) ||
        check_retry_zonelist(zonelist_iter_cookie))
        goto restart;

    // 根据回收进展、可用内存及无进展次数判断是否继续回收重试
    if (should_reclaim_retry(gfp_mask, order, ac, alloc_flags,
                             did_some_progress > 0, &no_progress_loops))
        goto retry;

    // 直接回收有进展且允许规整时，判断是否继续规整重试
    if (did_some_progress > 0 && can_compact &&
        should_compact_retry(ac, order, alloc_flags,
                             compact_result, &compact_priority,
                             &compaction_retries))
        goto retry;

    // defrag_mode 下仍限制碎片化回退时，放宽限制并重新尝试
    if (defrag_mode && (alloc_flags & ALLOC_NOFRAGMENT)) {

        // 取消 ALLOC_NOFRAGMENT，允许更多迁移类型回退
        alloc_flags &= ~ALLOC_NOFRAGMENT;

        goto retry;
    }

    // 进入 OOM 处理前再次检查 cpuset 和 Zonelist 是否发生变化
    if (check_retry_cpuset(cpuset_mems_cookie, ac) ||
        check_retry_zonelist(zonelist_iter_cookie))
        goto restart;

    // 回收与规整未能满足请求，按分配条件尝试 OOM 处理
    page = __alloc_pages_may_oom(
        gfp_mask, order, ac, &did_some_progress);

    // OOM 处理路径成功取得页块，进入统一返回出口
    if (page)
        goto got_pg;

    // 当前任务为 OOM 受害者且满足特殊保留页条件时，停止重试
    // 避免反复使用特殊分配权限而陷入无效循环
    if (tsk_is_oom_victim(current) &&
        (alloc_flags & ALLOC_OOM ||
         (gfp_mask & __GFP_NOMEMALLOC)))
        goto nopage;

    // OOM 路径仍有进展时，重置回收计数并继续尝试分配
    if (did_some_progress) {

        // 清除此前累计的无进展回收次数
        no_progress_loops = 0;

        goto retry;
    }

nopage:
    // 分配失败前再次检查节点约束及 Zonelist 变化
    // 配置发生变化时重新初始化状态，避免沿用过时的分配条件
    if (check_retry_cpuset(cpuset_mems_cookie, ac) ||
        check_retry_zonelist(zonelist_iter_cookie))
        goto restart;

    // 对 __GFP_NOFAIL 请求执行额外处理，尽可能避免直接返回失败
    if (unlikely(nofail)) {

        // 缺少直接回收权限的 NOFAIL 请求不受支持，进入失败出口
        if (!can_direct_reclaim)
            goto fail;

        // 允许 NOFAIL 请求使用部分内存保留页，但不完全绕过水位限制
        page = __alloc_pages_cpuset_fallback(
            gfp_mask, order, ALLOC_MIN_RESERVE, ac);

        // 成功取得页块后进入统一返回出口
        if (page)
            goto got_pg;

        // 主动提供调度机会，避免持续重试长期占用 CPU
        cond_resched();

        // 本次仍未成功，继续尝试获取页面
        goto retry;
    }

fail:
    // 根据 GFP 标志、告警限流及相关条件报告页面分配失败
    warn_alloc(gfp_mask, ac->nodemask,
               "page allocation failure: order:%u", order);

got_pg:
    // 返回成功分配的页块首页，未取得页块时返回 NULL
    return page;
}
```
