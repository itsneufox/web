---
title: GetPVarsUpperIndex
sidebar_label: GetPVarsUpperIndex
description: 获取玩家已设置的玩家变量(PVar)数量
tags: ["玩家变量"]
---

## 描述

获取玩家已设置的玩家变量(PVar)数量。[GetPVarNameAtIndex](GetPVarNameAtIndex) 的有效索引范围为 0 至该数量 - 1

| 参数     | 说明                  |
| -------- | --------------------- |
| playerid | 需要获取索引的玩家 ID |

## 返回值

玩家已设置的玩家变量数量

## 示例代码

```pawn
new PVarUpperIndex = GetPVarsUpperIndex(playerid);
new pVarName[128];

for (new i = 0; i < PVarUpperIndex; i++) // 有效索引范围为 0 至 PVarUpperIndex - 1
{
    GetPVarNameAtIndex(playerid, i, pVarName, sizeof(pVarName));
    SendClientMessage(playerid, -1, pVarName);
}

SendClientMessage(playerid, -1, "你已设置了 %i 个玩家变量", PVarUpperIndex);
```

## 相关函数

- [GetPVarNameAtIndex](GetPVarNameAtIndex): 根据索引获取玩家变量名称
- [GetPVarType](GetPVarType): 获取玩家变量的数据类型
