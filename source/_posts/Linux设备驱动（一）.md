---
title: Linux设备驱动（一）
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
img: /medias/featureimages/10.webp
date: 2026-11-19 15:20:11
keywords:
summary: 统一设备模型
---
# Linux内核
## Linux设备驱动
### Linux设备驱动（一）
#### 基础知识
**①引言**
>**概述**：`Linux`设备驱动体系负责**将硬件设备接入内核**，并负责**设备初始化**、**资源配置**、**数据传输**、**事件处理**和**运行状态管理**等
{%list%}
Linux设备驱动体系主要由统一设备模型、驱动核心、总线框架、功能子系统、公共支持机制及具体设备驱动组成，详细如下图所示
{%endlist%}
{%right%}
Linux通过统一硬件抽象和复用公共驱动框架，降低硬件适配与驱动开发成本，提高设备管理的一致性、代码复用性及系统可扩展性
{%endright%}
{%warning%}
设备驱动需要根据具体硬件特性选择相应的总线框架、功能接口和资源管理机制，并正确处理资源依赖、并发访问和设备生命周期
{%endwarning%}
{%wrong%}
驱动中的资源管理错误、非法内存访问或并发控制缺陷，可能导致设备运行异常、数据损坏或资源泄漏，严重时甚至引发内核崩溃
{%endwrong%}
![设备驱动体系结构图](/image/Linux_driver_1.png)
**②设备对象**
>**概述**：用于描述和管理设备，记录设备的**标识信息**、**连接关系**、**所属总线**及**关联驱动**等信息，通用数据结构为`struct device`
{%list%}
struct device是统一设备模型的基本设备结构，而不同总线和功能子系统会采用结构体嵌入的方式在它的基础上增加专用成员
{%endlist%}
>如`struct platform_device`会在其基础上增加**设备名称**、**实例编号**及**硬件资源列表**等专用成员，用于描述和管理`Platform`设备
{%right%}
设备对象体系为不同设备提供统一的管理基础，支持设备层次组织、驱动关联及生命周期管理，提高管理的一致性与可扩展性
{%endright%}
{%warning%}
Linux设备对象不仅用于描述物理硬件，还可表示逻辑设备及设备管理对象，因此不一定与实际存在的独立物理硬件一一对应
{%endwarning%}
```c
/* 描述设备对象及其管理信息 */
struct device {

    /* 设备标识与层次关系 */
    struct kobject kobj;                    // 设备内核对象，支持层次组织与引用计数
    struct device *parent;                  // 指向父设备，建立设备层次关系
    const char *init_name;                  // 设备的初始名称
    const struct device_type *type;         // 设备的具体类型

    /* 总线与驱动关联 */
    const struct bus_type *bus;             // 设备所属的总线类型
    struct device_driver *driver;           // 当前关联的设备驱动
    void *driver_data;                      // 驱动使用的设备私有数据

    /* 设备依赖与电源管理 */
    struct dev_links_info links;            // 设备与资源提供者、使用者之间的依赖关系
    struct dev_pm_info power;               // 设备电源管理状态
    struct dev_pm_domain *pm_domain;        // 设备所属的电源管理域

    /* DMA资源管理 */
    u64 *dma_mask;                          // 设备支持的DMA寻址范围掩码
    u64 coherent_dma_mask;                  // 一致性DMA分配的地址掩码

    /* 固件描述信息 */
    struct device_node *of_node;            // 关联的设备树节点
    struct fwnode_handle *fwnode;           // 关联的通用固件节点

    /* 设备实例信息 */
    dev_t devt;                             // 设备号，用于相关设备节点接口
    u32 id;                                 // 设备实例编号

    /* 托管资源管理 */
    spinlock_t devres_lock;                 // 保护托管资源链表的自旋锁
    struct list_head devres_head;           // 设备托管资源链表

    /* 设备分类与属性 */
    const struct class *class;              // 设备所属的功能类别
    const struct attribute_group **groups;  // 设备的属性组

    /* 设备生命周期 */
    void (*release)(struct device *dev);    // 设备对象引用归零时的释放回调

    /* 其他成员省略 */
};
```
```c
/* 描述Platform设备及其专用管理信息 */
struct platform_device {

    /* 设备标识 */
    const char *name;                       // Platform设备名称，用于设备匹配与识别
    int id;                                 // 设备实例编号，用于区分同名设备
    bool id_auto;                           // 是否自动分配设备实例编号

    /* 通用设备对象 */
    struct device dev;                      // 嵌入通用设备结构，提供统一设备管理机制

    /* DMA资源管理 */
    u64 platform_dma_mask;                  // Platform设备的DMA寻址掩码
    struct device_dma_parameters dma_parms; // 设备DMA传输参数及相关限制

    /* 硬件资源管理 */
    u32 num_resources;                      // 设备硬件资源的数量
    struct resource *resource;              // 设备硬件资源列表，如寄存器地址和中断资源

    /* 其他成员省略 */
};
```
**③驱动对象**
>**概述**：用于描述和管理驱动程序，记录驱动的**标识信息**、**所属总线**和**操作回调**等内容，通用数据结构为`struct device_driver`
{%list%}
struct device_driver是基本驱动结构，类似地不同总线如platform也会采用结构体嵌入的方式，在其基础上增加专用成员
{%endlist%}
{%right%}
驱动程序负责实现具体设备的控制与管理功能，驱动对象则通过记录驱动信息和关联操作回调，将其纳入Linux统一设备模型管理
{%endright%}
{%warning%}
驱动对象与设备对象并非一一对应，同一驱动可以管理多个兼容设备，但需要为不同设备实例分别维护资源信息和运行状态
{%endwarning%}
```c
/* 描述驱动对象及其管理信息 */
struct device_driver {

    /* 驱动标识与总线关联 */
    const char *name;                                        // 驱动名称
    const struct bus_type *bus;                              // 驱动所属的总线类型
    struct module *owner;                                    // 驱动所属的内核模块
    const char *mod_name;                                    // 内建模块的名称信息

    /* 驱动绑定与探测配置 */
    bool suppress_bind_attrs;                                // 是否禁用sysfs手动绑定与解绑接口
    enum probe_type probe_type;                              // 设备探测的同步或异步策略

    /* 设备匹配信息 */
    const struct of_device_id *of_match_table;               // 设备树匹配表
    const struct acpi_device_id *acpi_match_table;           // ACPI设备匹配表

    /* 设备操作回调 */
    int (*probe)(struct device *dev);                        // 设备探测与初始化回调
    void (*sync_state)(struct device *dev);                  // 设备软硬件状态同步回调
    int (*remove)(struct device *dev);                       // 设备解绑回调
    void (*shutdown)(struct device *dev);                    // 系统关闭时的设备处理回调
    int (*suspend)(struct device *dev, pm_message_t state);  // 设备挂起
    int (*resume)(struct device *dev);                       // 设备恢复

    /* 驱动属性管理 */
    const struct attribute_group **groups;                   // 驱动属性组
    const struct attribute_group **dev_groups;               // 绑定设备的属性组

    /* 电源管理 */
    const struct dev_pm_ops *pm;                             // 设备电源管理操作集合

    /* 驱动核心内部管理 */
    struct driver_private *p;                                // 驱动核心使用的私有管理信息

    /* 其他成员省略 */
};
```
```c
/* 描述Platform驱动及其专用管理信息 */
struct platform_driver {

    /* 设备操作回调 */
    int (*probe)(struct platform_device *);                        // Platform设备探测与初始化
    void (*remove)(struct platform_device *);                      // Platform设备解绑与清理
    void (*shutdown)(struct platform_device *);                    // 系统关闭时的设备处理

    /* 电源管理回调 */
    int (*suspend)(struct platform_device *, pm_message_t state);  // 设备挂起
    int (*resume)(struct platform_device *);                       // 设备恢复

    /* 通用驱动对象 */
    struct device_driver driver;                                   // 嵌入通用驱动结构，复用驱动核心管理机制

    /* 设备匹配信息 */
    const struct platform_device_id *id_table;                    // Platform设备ID匹配表

    /* 驱动管理选项 */
    bool prevent_deferred_probe;                                   // 是否禁止延迟探测
    bool driver_managed_dma;                                       // 是否由驱动自行管理DMA地址空间相关事务

    /* 其他成员省略 */
};
```
**④总线对象**
>**概述**：用于组织和管理**同一总线类型的设备对象与驱动对象**，提供**设备组织**和**驱动探测**等机制，通用数据结构为`struct bus_type`
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}
```c
/* 描述总线类型及其管理机制 */
struct bus_type {

    /* 总线标识 */
    const char *name;                               // 总线类型名称
    const char *dev_name;                           // 总线设备的默认命名前缀

    /* 总线属性管理 */
    const struct attribute_group **bus_groups;      // 总线属性组
    const struct attribute_group **dev_groups;      // 设备属性组
    const struct attribute_group **drv_groups;      // 驱动属性组

    /* 设备匹配与事件处理 */
    int (*match)(struct device *dev,
                 const struct device_driver *drv);  // 设备与驱动匹配回调
    int (*uevent)(const struct device *dev,
                  struct kobj_uevent_env *env);     // 设备事件信息生成回调

    /* 设备操作回调 */
    int (*probe)(struct device *dev);               // 总线层设备探测回调
    void (*sync_state)(struct device *dev);         // 设备状态同步回调
    void (*remove)(struct device *dev);             // 总线层设备解绑回调
    void (*shutdown)(struct device *dev);           // 系统关闭时的设备处理

    /* 设备上下线管理 */
    int (*online)(struct device *dev);              // 设备上线回调
    int (*offline)(struct device *dev);             // 设备下线回调

    /* DMA资源管理 */
    int (*dma_configure)(struct device *dev);       // 配置设备DMA参数
    void (*dma_cleanup)(struct device *dev);        // 清理设备DMA配置

    /* 电源管理 */
    const struct dev_pm_ops *pm;                    // 总线电源管理操作集合

    /* 总线管理选项 */
    bool driver_override;                           // 是否支持驱动匹配覆盖机制
    bool need_parent_lock;                          // 探测时是否需要锁定父设备

    /* 其他成员省略 */
};
```
```c
/* Platform总线类型对象 */
const struct bus_type platform_bus_type = {

    /* 总线标识 */
    .name = "platform",                       // Platform总线名称

    /* 驱动管理 */
    .driver_override = true,                  // 支持驱动匹配覆盖

    /* 设备匹配与事件处理 */
    .match = platform_match,                  // Platform设备匹配
    .uevent = platform_uevent,                // Platform设备事件

    /* 设备操作 */
    .probe = platform_probe,                  // Platform设备探测
    .remove = platform_remove,                // Platform设备解绑
    .shutdown = platform_shutdown,            // 系统关闭处理

    /* DMA资源管理 */
    .dma_configure = platform_dma_configure,  // DMA配置
    .dma_cleanup = platform_dma_cleanup,      // DMA清理

    /* 电源管理 */
    .pm = &platform_dev_pm_ops,               // Platform电源管理

    /* 其他成员省略 */
};
```
Platform 则更特殊，它本质上是一种逻辑总线，用于组织相应设备和驱动，而不是实际的数据传输通道。
需要特别注意，Linux 设备模型中的总线不一定对应真实的物理总线，例如 Platform 总线就是用于组织和管理一类设备的逻辑总线
**⑤设备类**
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
/* 描述设备类及其管理信息 */
struct class {

    /* 设备类标识 */
    const char *name;                                  // 设备类名称

    /* 设备类与属性管理 */
    const struct attribute_group *const *class_groups; // 设备类属性组
    const struct attribute_group *const *dev_groups;   // 类成员设备的默认属性组

    /* 设备事件与节点管理 */
    int (*dev_uevent)(const struct device *dev,
                      struct kobj_uevent_env *env);    // 设备事件信息生成回调
    char *(*devnode)(const struct device *dev,
                     umode_t *mode);                   // 设备节点名称及权限配置回调

    /* 对象释放与关闭管理 */
    void (*class_release)(const struct class *class);  // 设备类释放回调
    void (*dev_release)(struct device *dev);           // 类成员设备的默认释放回调
    int (*shutdown_pre)(struct device *dev);           // 驱动关闭前的处理回调

    /* 命名空间管理 */
    const struct kobj_ns_type_operations *ns_type;     // 命名空间类型及操作
    const struct ns_common *(*namespace)(
        const struct device *dev);                     // 获取设备所属命名空间

    /* 所有权管理 */
    void (*get_ownership)(const struct device *dev,
                          kuid_t *uid, kgid_t *gid);   // 获取设备属性的所有者信息

    /* 电源管理 */
    const struct dev_pm_ops *pm;                       // 设备类电源管理操作集合
};
```
**⑥驱动核心**
>**概述**：
{%list%}

{%endlist%}
{%right%}

{%endright%}
{%warning%}

{%endwarning%}
{%wrong%}

{%endwrong%}