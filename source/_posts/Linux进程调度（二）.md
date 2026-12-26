---
title: Linux进程调度（二）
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
img: /medias/featureimages/19.webp
date: 2026-11-19 14:55:00
keywords:
summary: 调度流程
---
# Linux内核
## Linux进程调度
### Linux进程调度（二）
#### 调度流程
**①引言**
>**概述**：调度需求产生时，`Linux`内核根据**任务状态与调度规则**，通过核心调度器**选择下一运行任务**，并在必要时完成**上下文切换**
{%list%}
Linux调度主要包括主动调度和抢占调度，前者通常由任务阻塞或主动让出CPU触发，后者由调度时钟和任务唤醒等事件引发
{%endlist%}
{%right%}
核心调度器是负责组织和协调Linux任务调度的核心代码，通过调用各调度类接口，完成队列管理、任务选择及上下文切换等操作
{%endright%}
{%warning%}
调度需求的产生不代表立即执行调度，内核需要根据中断状态、抢占条件及当前执行环境，在允许调度的位置处理相关请求
{%endwarning%}
{%wrong%}
执行调度流程并不一定发生上下文切换，当调度器再次选择当前任务时，CPU可以继续执行原任务，无需切换任务执行上下文
{%endwrong%}
![核心调度流程](/image/Linux_task_3.png)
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

