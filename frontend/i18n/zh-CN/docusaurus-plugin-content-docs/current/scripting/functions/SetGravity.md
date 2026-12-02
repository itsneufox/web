---
title: SetGravity
sidebar_label: SetGravity
description: 为所有玩家设置重力值。
tags: []
---

## 描述

设置所有玩家的重力参数。

| 参数          | 说明           |
| ------------- | -------------- |
| Float:gravity | 要设置的重力值 |

## 返回值

此函数总是返回 **1**。超出 -50.0 至 50.0 范围的值同样会被设置。

## 示例代码

```pawn
public OnGameModeInit()
{
    // 设置类似月球的重力
    SetGravity(0.001);

    return 1;
}
```

## 须知

:::note

默认重力值为 0.008

:::

## 相关函数

- [GetGravity](GetGravity): 获取当前重力值
- [SetPlayerGravity](SetPlayerGravity): 设置单个玩家的重力值
- [SetWeather](SetWeather): 设置全局天气
- [SetWorldTime](SetWorldTime): 设置全局服务器时间
