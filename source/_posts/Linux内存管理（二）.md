---
title: Linux内存管理（二）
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
date: 2026-11-05 14:47:38
keywords:
summary: 虚拟内存管理
---
# Linux内核
## Linux内存管理
### Linux内存管理（二）
#### 虚拟内存管理
**①引言**
>**概述**：**虚拟地址空间**是操作系统为程序提供的**虚拟地址范围**，程序通过这些地址访问**代码**、**数据**、**堆栈**及其他**内存资源**
{%list%}
Linux将虚拟地址空间分为用户空间和和内核空间，前者用于运行应用程序及存储运行数据，后者用于运行内核代码以提供底层服务
{%endlist%}
{%right%}
不同进程通常拥有各自独立的虚拟地址空间和页表，而同一进程中的多个线程通常共享同一个虚拟地址空间及其页表
{%endright%}
>同一进程的多个线程共享**代码**、**数据**、**堆**及**内存映射区域**等，但拥有独立的**用户栈**、**内核栈**、**寄存器状态**和**线程局部存储**等
{%warning%}
虚拟地址空间中允许存在尚未建立映射的地址空洞，访问这些区域时通常会触发缺页异常，并由Linux内核检查访问是否合法
{%endwarning%}
![内存管理与地址映射](/image/Linux_mm_7.png)
**②`mm_struct`**
>**概述**：用于描述和管理**用户虚拟地址空间**的核心数据结构，记录**地址空间布局**、**虚拟内存区域**、**页表**及**内存使用统计**等信息
{%list%}
每个任务的task_struct中都包含mm指针，普通用户任务通过该指针关联其对应的mm_struct，主要成员如下所示
{%endlist%}
{%right%}
mm_struct通过maple_tree组织管理VMA，并通过pgd指向顶层页表的内核虚拟地址，便于内核管理页表及切换地址空间
{%endright%}
>`Maple Tree`是`Linux`内核中一种基于`B`树的**高效区间管理数据结构**，查找效率高、缓存友好、内存开销小且并发读取性能好
{%warning%}
普通进程的mm_struct主要描述和管理用户虚拟地址空间，而内核虚拟地址空间由内核统一管理，其映射通常由各进程共享
{%endwarning%}
>`init_mm`是`Linux`内核中一个**特殊的全局`mm_struct`实例**，主要用于描述**内核地址空间**，为内核内存映射管理提供基础
```c
/* 描述并管理进程的用户虚拟地址空间 */
struct mm_struct {

    /* 地址空间引用管理 */
    atomic_t mm_count;                     // 内存描述符自身的引用计数
    atomic_t mm_users;                     // 地址空间的使用引用计数

    /* 虚拟内存区域管理 */
    struct maple_tree mm_mt;               // 组织和查找 VMA
    int map_count;                         // 当前 VMA 数量
    struct rw_semaphore mmap_lock;         // 保护 VMA 管理操作

    /* 页表管理 */
    pgd_t *pgd;                            // 指向顶层页表的内核虚拟地址

    /* 虚拟地址空间布局 */
    unsigned long task_size;               // 用户地址空间上限
    unsigned long mmap_base;               // mmap 区域布局基址

    unsigned long start_code, end_code;    // 代码区域边界
    unsigned long start_data, end_data;    // 数据区域边界

    unsigned long start_brk;               // 传统堆起始地址
    unsigned long brk;                     // 当前堆边界
    unsigned long start_stack;             // 初始用户栈位置

    /* 内存使用统计 */
    unsigned long total_vm;                // 已映射虚拟内存总页数
    
    /* 其他成员省略 */
};
```
```c
/* 内核全局内存描述符 */
struct mm_struct init_mm = {

    /* VMA 管理 */
    .mm_mt = MTREE_INIT_EXT(mm_mt, MM_MT_FLAGS,
                            init_mm.mmap_lock),

    /* 内核顶级页表 */
    .pgd = swapper_pg_dir,

    /* 其他初始化成员省略 */
};
```
**③`vm_area_struct`**
>**概述**：用于描述和管理**虚拟内存区域**的核心数据结构，记录其**地址范围**、**访问权限**、**映射属性**、**关联资源**和**相关操作函数**等
{%list%}
虚拟内存区域是进程虚拟地址空间中一段连续且映射属性相同的地址区间，例如代码段、数据段、堆和栈通常由不同VMA管理
{%endlist%}
>`vm_page_prot`用于保存**页表保护属性**如**访问权限**和**内存缓存属性**等，为实际**页表项的创建及访问权限调整**提供依据

>`vm_flags`和`flags`用于保存`VMA`**属性标志**，如**读写执行权限**、**共享属性**及**区域扩展方**式等，分别采用**传统位标志与新式位图**

>`vm_pgoff`用于记录**映射区域的页偏移**，`vm_file`用于关联**后备文件**，两者共同描述**虚拟内存区域与文件的映射关系**

>`vm_ops`指向`VMA`操作函数表，包含**缺页处理**和**映射打开与关闭**等回调函数，为不同类型的虚拟内存区域提供**相应的操作接口**
{%right%}
VMA描述的虚拟地址区间是连续的，但对应的物理页面可以不连续，部分尚未访问的虚拟页面甚至可能未分配物理页框
{%endright%}
{%warning%}
VMA按地址范围及映射属性划分，不一定与代码段等区域一一对应，如共享库可能包含多个VMA，且权限变化也可能导致其被拆分
{%endwarning%}
```c

/* 描述一段连续虚拟地址区域及其映射属性 */
struct vm_area_struct {

    /* 虚拟地址范围 */
    unsigned long vm_start;                     // 起始虚拟地址（包含）
    unsigned long vm_end;                       // 结束虚拟地址（不包含）

    /* 所属地址空间 */
    struct mm_struct *vm_mm;                    // 指向所属的 mm_struct

    /* 映射权限与属性 */
    pgprot_t vm_page_prot;                      // 建立或更新页表项时使用的保护属性

    union {
        const vm_flags_t vm_flags;              // 传统 VMA 属性标志
        vma_flags_t flags;                      // 新式 VMA 属性标志
    };

    /* 文件映射信息 */
    unsigned long vm_pgoff;                     // 映射偏移，以页为单位
    struct file *vm_file;                       // 关联的后备文件，匿名映射通常为 NULL

    /* 映射操作 */
    const struct vm_operations_struct *vm_ops;  // 指向 VMA 操作函数表，提供缺页处理等回调

    /* 其他成员省略 */
};
```
**④映射管理**
>**概述**：`Linux`提供`mmap`、`munmap`、`mprotect`和`brk`等接口用于**创建和管理**虚拟地址区域，并维护相关**页表映射**
{%list%}
内存映射可分为文件映射和匿名映射，前者将文件映射到虚拟地址空间以供访问，后者不直接关联文件，主要用于动态内存分配
{%endlist%}
>`Linux`可以在调用`mmap`时通过是否设置`MAP_ANONYMOUS`标志区分**匿名映射与文件映射**以确定映射的数据来源

>`mmap`、`munmap`、`mprotect`和`brk`分别用于**建立新的内存映射**、**解除内存映射**、**修改访问权限**及**调整堆空间边界**
{%right%}
创建VMA时不一定立即分配物理页面或建立页表映射，Linux通常采用按需分页机制，避免提前占用不必要的物理内存资源
{%endright%}
>首次访问**未建立物理映射的虚拟页**时可能触发**缺页异常**，由内核**分配物理页面**或**从页缓存、存储设备获取数据**并更新页表
{%warning%}
解除虚拟地址映射并不意味着物理页面立即释放，因为页面可能仍被其他进程共享或由页缓存持有，满足释放条件后才能回收
{%endwarning%}
{%wrong%}
malloc是用户态内存分配接口，具体实现由C库的内存分配器决定，可以通过brk扩展传统堆，也可以通过匿名mmap获取内存
{%endwrong%}
![内存映射管理](/image/Linux_mm_8.png)
**⑤内存共享**
>**概述**：指`Linux`通过将多个虚拟地址映射到**相同的物理页面**使不同进程或线程能够**访问同一份内存数据**实现数据共享
{%list%}
内存映射还可分为共享映射和私有映射，前者允许不同进程共享数据及其修改，后者提供独立的修改视图，避免影响其他进程
{%endlist%}
>`Linux`可以在调用`mmap`时通过`MAP_SHARED`和`MAP_PRIVATE`标志指定**内存映射的共享方式**以满足不同的内存访问需求

>采用`MAP_PRIVATE`的不同进程在**映射同一文件时**也可能共享物理页面，但写入时通常通过**写时复制机制**保持数据独立
{%right%}
写时复制允许多个私有映射暂时共享同一物理页面，仅在发生写入且需要保持数据独立时才复制页面，减少内存占用和复制开销
{%endright%}
{%warning%}
内存共享不保证并发访问的原子性与操作顺序，多个进程同时修改共享数据时仍需通过互斥锁、信号量或原子操作等机制实现同步
{%endwarning%}
![内存共享机制](/image/Linux_mm_9.png)
