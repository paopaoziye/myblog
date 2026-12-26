---
title: SPI协议（三）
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
  - 串行协议
categories: 通信协议
updated: ''
img: /medias/featureimages/29.webp
date: 2026-11-26 09:52:46
keywords:
summary: RK3588 FSPI驱动
---
# 串行协议
## SPI协议
### SPI协议（三）
#### FSPI
**①引言**
>**概述**：`FSPI`是`RK3588`内部集成的**专用串行存储器控制器**，主要用于连接外部`NOR Flash`和`NAND Flash`，相关寄存器如下所示
{%list%}
串行Flash通信通常分为命令、地址、等待和数据四个阶段，主设备先通过命令与地址指定访问类型及位置，再按时序完成数据读写
{%endlist%}
>**等待周期**是指`SPI Flash`在**命令或地址传输完成后**主设备额外提供的一段时钟周期，用于满足`Flash`**内部数据准备及输出时序要求**
{%right%}
通用SPI控制器主要负责数据收发，指令和地址等通信内容需要由软件组织，而FSPI针对串行Flash的访问特点进行了专用硬件优化
{%endright%}
>`FSPI`支持将一次典型`Flash`通信组织为**命令**、**地址**、**等待**和**数据**四个阶段，并通过**专用寄存器**配置各阶段的传输参数

>`FSPI`支持对**命令**、**地址**和**数据**阶段分别配置**数据线宽度**，提供**单线**、**双线**和**四线**传输模式，并支持配置`Dummy`**等待周期**

>`FSPI`集成`DMA`**主控传输逻辑**，可通过`AHB Master`直接读写系统内存，通用`SPI`需通过`DMA`请求外部`DMA`控制器进行传输

{%warning%}
并非所有Flash指令都包含完整的四个阶段，阶段组成、传输位宽及Dummy周期由Flash指令定义，FSPI根据软件配置执行相应操作
{%endwarning%}
{%wrong%}
FSPI不会自动解析Flash指令含义，仍需软件依据器件数据手册配置操作码、地址及各阶段传输参数，再由控制器执行相应通信事务
{%endwrong%}
![RK3588 FSPI寄存器地图](/image/SPI_6.png)
**②寄存器组**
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