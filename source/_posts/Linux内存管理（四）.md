---
title: Linux内存管理（四）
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
date: 2026-11-09 17:39:33
keywords:
summary: 物理内存初始化
---
# Linux内核
## Linux内存管理
### Linux内存管理（四）
#### 内存初始化
**①引言**
>**概述**：`Linux`在启动过程中，会逐步**识别物理内存布局**、**建立内存管理结构**并**初始化页面分配器**，为后续物理内存管理提供基础
{%list%}
由于Linux启动早期Node、Zone、Page等管理结构及伙伴系统尚未初始化完成，内核通过memblock管理物理内存及保留区域
{%endlist%}
>`memblock`采用简单的**地址区间管理机制**，无需依赖完整的**物理页面管理结构**，即可完成启动早期的**内存分配与预留**

>`memblock`主要记录`memblock.memory`和`memblock.reserved`，分别为**内核识别的物理内存范围**和**已分配及需要保留的内存区域**
{%right%}
memblock通过静态初始化建立基本管理结构，无需依赖尚未就绪的常规内存分配器，其静态初始化代码如下所示
{%endright%}
{%warning%}
memblock.memory与memblock.reserved并非相互独立的内存区域，后者记录的保留范围可以位于前者之内，允许存在地址重叠
{%endwarning%}
{%wrong%}
memblock.reserved中的内存并非永久保留，部分区域可在完成特定任务后解除保留并释放，重新交由常规页面分配器管理
{%endwrong%}
```c
/* 静态分配物理内存区域描述符数组 */
static struct memblock_region
    memblock_memory_init_regions[INIT_MEMBLOCK_MEMORY_REGIONS];     // 保存已识别的物理内存区域

/* 静态分配保留内存区域描述符数组 */
static struct memblock_region
    memblock_reserved_init_regions[INIT_MEMBLOCK_RESERVED_REGIONS]; // 保存已分配及需要保留的区域

/* 静态初始化全局 memblock 管理结构 */
struct memblock memblock __initdata_memblock = {

    /* 物理内存区域管理 */
    .memory.regions   = memblock_memory_init_regions,               // 指向物理内存区域数组
    .memory.max       = INIT_MEMBLOCK_MEMORY_REGIONS,               // 区域数组的初始容量
    .memory.name      = "memory",                                   // 内存区域集合名称

    /* 保留内存区域管理 */
    .reserved.regions = memblock_reserved_init_regions,             // 指向保留内存区域数组
    .reserved.max     = INIT_MEMBLOCK_RESERVED_REGIONS,             // 保留区域数组的初始容量
    .reserved.name    = "reserved",                                 // 保留区域集合名称

    /* 内存分配策略 */
    .bottom_up        = false,                                      // 默认从高地址向低地址查找空闲内存
    .current_limit    = MEMBLOCK_ALLOC_ANYWHERE,                    // 初始不限制分配的物理地址上限
};
```
**②内存识别**
>**概述**：`Linux`在启动早期通过**设备树或固件提供的内存信息**识别系统的物理内存布局，确定`RAM`**地址范围**及**需要保留的内存区域**
{%list%}
在ARM64的传统设备树启动协议中，Bootloader通过x0寄存器向内核传递DTB的物理地址，供其读取设备树中的硬件描述信息
{%endlist%}
>设备树的`memory`节点用于描述**物理内存的起始地址及大小**，`reserved-memory`节点则用于声明**特殊用途的保留内存区域**
{%right%}
相关函数调用链如下所示，Linux通过memblock_add登记物理内存范围，并利用fdt_scan_reserved_mem解析保留内存区域
{%endright%}
{%warning%}
设备树描述的RAM并非全部可供普通内存分配，部分区域可能被内核、固件或设备保留，需要在初始化过程中加以保护
{%endwarning%}
{%wrong%}
reserved-memory并不总是直接登记到memblock.reserved，可能通过特殊内存属性排除在常规映射与分配范围之外
{%endwrong%}
>`reserved-memory`属性被设置为`no-map`时，`Linux`会将其排除在**常规内核线性映射及普通页面分配范围之外**
```c
/* ARM64 Linux 启动早期识别 RAM 地址范围的调用流程 */
start_kernel()                                                  // Linux 内核通用初始化入口
    └── setup_arch()                                            // 执行 ARM64 架构相关初始化
          └── setup_machine_fdt()                               // 映射并解析设备树
                └── early_init_dt_scan()                        // 扫描设备树早期启动信息
                      └── early_init_dt_scan_memory()           // 识别 RAM 节点并提取地址范围
                            └── early_init_dt_add_memory_arch() // 检查并调整内存范围及页对齐
                                  └── memblock_add()            // 将 RAM 范围登记到 memblock.memory
```
```c
/* ARM64 Linux 启动早期识别保留内存区域的调用流程 */
start_kernel()                                                         // Linux 内核通用初始化入口
    └── setup_arch()                                                   // 执行 ARM64 架构相关初始化
          └── arm64_memblock_init()                                    // 初始化早期内存布局及保留区域
                └── early_init_fdt_scan_reserved_mem()                 // 扫描设备树保留内存信息
                      └── fdt_scan_reserved_mem()                      // 解析 reserved-memory 节点
                            └── __reserved_mem_reserve_reg()           // 读取静态保留区域的 reg 属性
                                  └── early_init_dt_reserve_memory()   // 根据属性选择内存保留方式
                                        ├── memblock_reserve()         // 将普通保留区域登记到 reserved
                                        └── memblock_mark_nomap()      // 标记禁止普通线性映射的区域
```
**③区间描述**
>**概述**：`Linux`通过`memblock`、`memblock_type`和`memblock_region`等数据结构按**物理地址区间**管理**早期物理内存及保留区域**
{%list%}
memblock统一组织内存区域集合，memblock_type维护对应的区域描述符数组，memblock_region则记录物理地址范围及属性
{%endlist%}
{%right%}
常见的内存区域属性有MEMBLOCK_NONE、MEMBLOCK_HOTPLUG、MEMBLOCK_NOMAP和MEMBLOCK_RSRV_KERN等
{%endright%}
>`MEMBLOCK_NONE`表示内存区域**无特殊管理属性**，通常用于描述**普通物理内存**，未被保留时可按默认规则参与**早期内存分配**

>`MEMBLOCK_HOTPLUG`表示内存区域具有**热插拔属性**，通常用于标记**可热插拔的物理内存**，便于后续进行**内存上线与下线管理**

>`MEMBLOCK_NOMAP`表示内存区域**禁止常规内核线性映射**，通常用于**保护固件或设备专用内存**，避免被普通内存分配机制使用

>`MEMBLOCK_RSRV_KERN`表示内存区域**保留供内核使用**，通常用于标记**启动早期分配或内核专用的内存**，防止被其他请求占用
{%warning%}
memblock_region的flags采用位标志机制，同一内存区域可同时具有多种属性，不能将不同属性标志理解为互斥的内存类型
{%endwarning%}
```c
/* 启动早期物理内存管理器 */
struct memblock {
    bool bottom_up;                  // 内存分配的地址搜索方向
    phys_addr_t current_limit;       // 当前分配所使用的物理地址上限
    struct memblock_type memory;     // 已登记的物理内存区域集合
    struct memblock_type reserved;   // 已分配及保留的内存区域集合
};
```
```c
/* 管理同一类别的物理内存区间 */
struct memblock_type {
    unsigned long cnt;                 // 当前有效区域数量
    unsigned long max;                 // 区域数组的容量，即最多能容纳多少个空间
    phys_addr_t total_size;            // 所有区域的总大小，不包含地址空洞
    struct memblock_region *regions;   // 指向区域描述符数组
    char *name;                        // 区域集合名称
};
```
```c
/* 描述一段物理内存区间及其属性 */
struct memblock_region {
    phys_addr_t base;          // 物理内存区间的起始地址
    phys_addr_t size;          // 物理内存区间的大小
    enum memblock_flags flags; // 内存区域的属性标志
#ifdef CONFIG_NUMA
    int nid;                   // 区域所属的 NUMA 节点编号
#endif
};
```
**④区间操作**
>**概述**：`Linux`可通过`memblock`提供的**区间管理接口**完成物理内存区域的**添加**、**移除**、**预留**和**解除预留**，详细如下所示
{%list%}
memblock的常用区间管理接口包括memblock_add、memblock_remove、memblock_reserve和memblock_phys_free等
{%endlist%}
>`memblock_add`用于向`memblock.memory`**添加新的内存区间**，`memblock_remove`则用于从中**移除指定的内存区间**

>`memblock_reserve`用于将指定地址范围**登记为保留区域**，`memblock_phys_free`则用于**释放早期内存预留并在适当阶段归还**
{%right%}
当memblock_add添加的内存区域与已有区域物理地址连续，且属性标志及NUMA节点归属相同时，Linux会自动将其合并
{%endright%}
{%warning%}
memblock_reserve不会从memblock.memory中移除对应的物理内存区间，而是将其单独登记到memblock.reserved中
{%endwarning%}
{%wrong%}
memblock_add仅将内存区间登记到管理结构中，不代表该区域均可分配，实际分配仍需排除已保留及禁止常规分配的内存区域
{%endwrong%}
```c
/*
 * 函数功能：
 * 将物理地址区间 [base, base + size) 登记到 memblock.memory，描述系统的物理内存范围
 * 已有重叠部分不会重复添加；相邻且属性兼容的区域可合并
 *
 * 参数：
 * base      输入，待登记区域的起始物理地址
 * size      输入，待登记区域的大小，单位为字节
 *
 * 返回值：
 * 0         登记成功
 * 负错误码  登记失败，例如区域描述符数组无法扩容
 */
int memblock_add(phys_addr_t base, phys_addr_t size);

/*
 * 函数功能：
 * 从 memblock.memory 中移除物理地址区间 [base, base + size) 的登记
 * 按需拆分已有区域，使移除部分不再属于 memblock 管理的系统内存范围
 *
 * 参数：
 * base      输入，待移除区域的起始物理地址
 * size      输入，待移除区域的大小，单位为字节
 *
 * 返回值：
 * 0         移除操作成功，目标区间没有登记时也可返回成功
 * 负错误码  移除失败，例如拆分区域所需的描述符空间不足
 */
int memblock_remove(phys_addr_t base, phys_addr_t size);

/*
 * 函数功能：
 * 将物理地址区间 [base, base + size) 加入 memblock.reserved，供分配器避开该区域
 * static 限定内部链接；__always_inline 向编译器请求强制内联
 *
 * 参数：
 * base      输入，待保留区域的起始物理地址
 * size      输入，待保留区域的大小，单位为字节
 *
 * 返回值：
 * 0         保留操作成功
 * 负错误码  保留失败，例如区域描述符数组无法扩容
 */
static __always_inline int memblock_reserve(phys_addr_t base, phys_addr_t size)
{
	// NUMA_NO_NODE 表示保留记录不指定 NUMA 节点；0 表示不附加区域标志
	// 将指定区间登记到 memblock.reserved，并返回登记结果
	return __memblock_reserve(base, size, NUMA_NO_NODE, 0);
}

/*
 * 函数功能：
 * 释放启动期分配的物理内存；早期通过移除 memblock.reserved 中的保留记录完成
 * slab 已可用时调用保留页释放路径，处理区间内可归还伙伴系统的完整页面
 * CONFIG_ARCH_KEEP_MEMBLOCK 启用时，后期仍同步移除 memblock 的保留记录
 *
 * 参数：
 * base      输入，待释放内存块的起始物理地址
 * size      输入，待释放内存块的大小，单位为字节
 *
 * 返回值：
 * 0         保留记录移除成功，或当前阶段无需更新保留记录
 * 负错误码  移除保留记录失败
 *
 * 返回值反映保留记录处理结果；后期归还伙伴系统的结果不通过此返回值报告
 */
int memblock_phys_free(phys_addr_t base, phys_addr_t size);
```
**⑤早期分配**
>**概述**：`Linux`在启动早期可通过`memblock`提供的**内存分配接口**从已登记的物理内存中查找**满足条件的可用内存区间**进行分配
{%list%}
常用的memblock内存分配接口有memblock_alloc和memblock_phys_alloc，分别返回内核虚拟地址和物理地址，声明如下所示
{%endlist%}
{%right%}
memblock默认从高地址向低地址搜索空闲内存，分配成功后将对应区域登记到memblock.reserved，防止后续重复分配
{%endright%}
{%warning%}
实际分配时memblock需排除已保留及禁止常规分配的内存区域，并满足内存大小、地址对齐、物理地址范围及NUMA节点等约束
{%endwarning%}
{%wrong%}
memblock_alloc需要通过phys_to_virt将物理地址转换为内核虚拟地址，因此要求分配的物理内存已建立有效的内核线性映射
{%endwrong%}
>`Linux`通常会为可映射的系统`RAM`建立**内核线性映射**，并将映射关系记录在**内核页表**中，但会排除`MEMBLOCK_NOMAP`等区域
```c
/*
 * 函数功能：
 * 在启动早期分配并保留一块物理连续内存，清零申请的 size 字节，返回内核虚拟地址
 * static 限定函数的内部链接；__always_inline 向编译器请求强制内联
 *
 * 参数：
 * size      输入，申请的内存大小，单位为字节
 * align     输入，分配起始地址的对齐要求，单位为字节
 *
 * 返回值：
 * 非 NULL   分配成功，返回已清零内存的内核虚拟地址
 * NULL      分配失败
 */
static __always_inline void *memblock_alloc(phys_addr_t size,
                                             phys_addr_t align)
{
    // MEMBLOCK_LOW_LIMIT 为搜索的物理地址下界，本版本定义为 0；底层仍会避开第一个物理页
    // MEMBLOCK_ALLOC_ACCESSIBLE 是上界标记，底层将其解释为 memblock.current_limit
    // NUMA_NO_NODE 表示不限定 NUMA 节点
    // 委托底层分配并保留物理内存，转换为内核虚拟地址，再清零 size 字节
    return memblock_alloc_try_nid(size, align, MEMBLOCK_LOW_LIMIT,
                                  MEMBLOCK_ALLOC_ACCESSIBLE, NUMA_NO_NODE);
}

/*
 * 函数功能：
 * 在启动早期分配并保留一块物理连续内存，返回物理地址；此接口不保证将内存清零
 * static 限定函数的内部链接；__always_inline 向编译器请求强制内联
 *
 * 参数：
 * size      输入，申请的内存大小，单位为字节
 * align     输入，分配起始物理地址的对齐要求，单位为字节
 *
 * 返回值：
 * 非 0      分配成功，返回内存块的起始物理地址
 * 0         分配失败
 */
static __always_inline phys_addr_t memblock_phys_alloc(phys_addr_t size,
                                                        phys_addr_t align)
{
    // 第三个参数 0 指定物理地址搜索下界；底层会将实际下界至少提高到 PAGE_SIZE
    // MEMBLOCK_ALLOC_ACCESSIBLE 指定使用 memblock.current_limit 作为搜索上界
    // 底层不限定 NUMA 节点，分配并保留内存后直接返回物理地址
    return memblock_phys_alloc_range(size, align, 0,
                                     MEMBLOCK_ALLOC_ACCESSIBLE);
}
```
```c
memblock_alloc()                                                    // 申请早期内存，返回内核虚拟地址
    └── memblock_alloc_try_nid()                                    // 根据地址范围及 NUMA 节点尝试分配
          ├── memblock_alloc_internal()                             // 执行内存分配并转换为虚拟地址
          │     └── memblock_alloc_range_nid()                      // 查找并分配满足条件的物理内存
          │           ├── memblock_find_in_range_node()             // 查找符合约束的空闲区域
          │           │     ├── __memblock_find_range_bottom_up()   // 从低地址向高地址搜索
          │           │     └── __memblock_find_range_top_down()    // 从高地址向低地址搜索
          │           └── __memblock_reserve()                      // 将分配区域登记为内核保留内存
          └── memset()                                              // 将分配的内存清零
```
**⑥内存交接**
>**概述**：`Linux`在完成内存识别及早期分配后，会根据`memblock`信息初始化`Node`、`Zone`及`Page`，并将空闲页面移交**伙伴系统**
{%list%}
Linux根据已识别的物理内存布局初始化Node、Zone管理结构，并为有效物理页帧建立Page描述符，包括内核保留及NOMAP区域
{%endlist%}
{%right%}
Linux会从.memory中筛选空闲内存并转换为物理页帧范围，再按阶数组织连续页面块，更新页面管理状态并加入伙伴系统空闲链表
{%endright%}
>`Linux`通过**物理页帧号**`PFN`标识物理内存中的每个页面，并提供实现`PHYS_PFN`和`PFN_PHYS`实现`PFN`和**页起始物理地址**的转换
{%warning%}
memblock_free_all仅将未被保留且允许常规分配的完整物理页面移交伙伴系统，不包含内核保留及MEMBLOCK_NOMAP区域
{%endwarning%}
{%wrong%}
内存交接不会移动实际内存数据，也不会取消已有的内核线性映射，主要改变页面管理状态及其在伙伴系统中的管理关系
{%endwrong%}
```c
start_kernel()                                                   // Linux 内核启动入口
    ├── setup_arch()                                             // 完成架构相关的早期内存初始化
    ├── mm_core_init_early()                                     // 建立物理内存管理结构
    │     └── free_area_init()                                   // 组织 Node、Zone、Page 初始化
    │           ├── sparse_init()                                // 建立稀疏内存元数据
    │           ├── free_area_init_node()                        // 初始化节点及 Zone
    │           │     └── free_area_init_core()                  // 设置 Zone 内部管理结构
    │           └── memmap_init()                                // 初始化 struct page
    └── mm_core_init()                                           // 初始化常规内存分配机制
          └── memblock_free_all()                                // 移交未保留的可用页面
                └── free_low_memory_core_early()                 // 遍历可用的物理地址区间
                      └── __free_memory_core()                   // 换算完整的物理页面范围
                            └── __free_pages_memory()            // 根据对齐与大小拆分页面块
                                  └── memblock_free_pages()      // 将页面块释放到伙伴系统
                                        └── __free_pages_core()  // 更新页面状态并加入空闲管理
```

