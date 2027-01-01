---
title: "软件推荐: Smooth"
published: 2027-01-01
description: "Windows 11 上用 Rust 写的新壳：玻璃任务栏 + 会变身的小药丸"
image: ""
tags: ["Smooth", "软件推荐"]
category: "推荐"
draft: false
lang: "zh-CN"
slug: ruan-jian-tui-jian-smooth
---

# 今日份软件推荐~

还是先把新鲜的项目贴出来~

::github{repo="fursonek/smooth"}

项目网站在这👉 [Smooth](https://smoothapp.dev/)

## 介绍

先带大家简单看看几幅实际用下来的截图
(都是我自己用的，所以可能不是最优的awa):

![示例图 1 - 总览](image/Screenshot-1-all.png)
![示例图 2 - 开始菜单](image/Screenshot-2-start-menu.png)
![示例图 3 - 控制面板](image/Screenshot-3-control-panel.png)
![示例图 5 - 通知](image/Screenshot-5-notification.png)
![示例图 6 - Github](image/Screenshot-6-github.png)
![示例图 7 - AI 额度 (CommandCode 是我自己写的awa)](image/Screenshot-7-AI.png)
![示例图 4 - 设置菜单](image/Screenshot-4-settings.png)

这是一个基于 Rust 的窗口切换器，支持自定义组件，是一个非常好看的任务栏

_(其实这不只是一个任务栏，它还能支持窗口切换、任务管理等等，功能十分丰富！)_

- 任务栏：一排玻璃质感的「岛」，每个岛是一个组件——应用、日期天气、内存/CPU/显卡/磁盘/网络
  、AI 额度、GitHub 动态、屏幕使用时间、壁纸等，可拖拽排序，支持自动隐藏、多屏、顶部/侧边竖排。
- 胶囊（pill）：中间的动态胶囊，平时显示音乐波形、计时器、通知、音量/摄像头占用；
  点开变成主面板——音乐播放器（带歌词）
  、计时器/番茄钟、剪贴板历史、待办、通知、日历（还支持农历/波斯历等）。

还附带：Win 键搜索（应用/Steam 游戏/计算/自定义快捷查询）、Win+V 剪贴板
、Alt+Tab 实时预览切换、AI 计划额度汇总、截图飞入胶囊
、快捷设置（Wi-Fi/蓝牙/音量/亮度/夜灯等）、40 种语言含简体中文、触屏和键盘无障碍支持。

## 安装

你可以直接进入官网后下载使用或在 Github Release 上下载

当第一次打开时，你可能需要在设置中点击 安装 来真正安装 Smooth

好啦 不多说 各位可以自由搭配体验啦~
