---
title: Linux内存管理（九）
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
date: 2026-12-03 18:11:18
keywords:
summary: 伙伴系统的分配与释放
---
# Linux内核
## Linux内存管理
### Linux内存管理（九）
#### 伙伴系统分配与释放
**①引言**
>**概述**：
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
 * 函数功能：
 * 直接从指定 Zone 的伙伴系统中分配物理页块，
 * 完成页面状态检查、HIGHATOMIC 保留区域管理及分配统计
 *
 * 参数：
 * preferred_zone  输入/输出，优先分配的 Zone，用于 NUMA 分配统计
 * zone            输入/输出，当前尝试分配页块的 Zone
 * order           输入，请求分配的页块阶数
 * alloc_flags     输入，内部页面分配控制标志
 * migratetype     输入，请求分配的页面迁移类型
 *
 * 返回值：
 * 非 NULL         分配成功，返回页块首页描述符
 * NULL            分配失败
 */
static __always_inline
struct page *rmqueue_buddy(struct zone *preferred_zone, struct zone *zone,
                           unsigned int order, unsigned int alloc_flags,
                           int migratetype)
{
    // 保存所分配页块的首页描述符
    struct page *page;

    // 保存 Zone 锁操作所需的中断状态
    unsigned long flags;

    // 循环分配并检查页面状态，直到获得正常页块或分配失败
    do {
        page = NULL;

        // 根据分配标志选择 Zone 锁的获取方式
        if (unlikely(alloc_flags & ALLOC_TRYLOCK)) {

            // 非阻塞尝试获取 Zone 锁，获取失败时直接返回
            if (!spin_trylock_irqsave(&zone->lock, flags))
                return NULL;
        } else {

            // 获取 Zone 锁并保存本地中断状态
            spin_lock_irqsave(&zone->lock, flags);
        }

        // 高阶原子分配优先从 HIGHATOMIC 保留区域获取页块
        if (alloc_flags & ALLOC_HIGHATOMIC)
            page = __rmqueue_smallest(zone, order, MIGRATE_HIGHATOMIC);

        // 尚未获得页块时，进入常规分配流程
        if (!page) {

            // 初始化伙伴系统分配模式
            enum rmqueue_mode rmqm = RMQUEUE_NORMAL;

            // 根据请求阶数、迁移类型及分配标志尝试分配页块
            page = __rmqueue(zone, order, migratetype, alloc_flags, &rmqm);

            // 常规分配失败且满足 OOM 或非阻塞分配条件时，
            // 允许从 HIGHATOMIC 保留区域获取页块
            if (!page && (alloc_flags & (ALLOC_OOM|ALLOC_NON_BLOCK)))
                page = __rmqueue_smallest(zone, order, MIGRATE_HIGHATOMIC);

            // 仍未获得页块时，释放 Zone 锁并返回分配失败
            if (!page) {
                spin_unlock_irqrestore(&zone->lock, flags);
                return NULL;
            }
        }

        // 释放 Zone 锁并恢复本地中断状态
        spin_unlock_irqrestore(&zone->lock, flags);

    } while (check_new_pages(page, order));

    // 高阶原子分配成功后，判断是否需要扩充 HIGHATOMIC 保留区域
    if (unlikely(alloc_flags & ALLOC_HIGHATOMIC))
        reserve_highatomic_pageblock(page, order, zone);

    // 按基础页面数量更新对应 Zone 类型的分配事件统计
    __count_zid_vm_events(PGALLOC, page_zonenum(page), 1 << order);

    // 更新 NUMA 页面分配统计
    zone_statistics(preferred_zone, zone, 1);

    // 返回所分配页块的首页描述符
    return page;
}
```
**②**
>**概述**：
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}
**③**
>**概述**：
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}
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