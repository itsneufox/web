---
title: GetSVarsUpperIndex
sidebar_label: GetSVarsUpperIndex
description: 获取已设置的服务器变量(SVar)数量。
tags: ["服务器变量"]
---

## 描述

获取已设置的服务器变量(SVar)数量。[GetSVarNameAtIndex](GetSVarNameAtIndex) 的有效索引范围为 0 至该数量 - 1。

## 返回值

已设置的服务器变量数量。

## 示例

```pawn
new sVarUpperIndex = GetSVarsUpperIndex();
new sVarName[128];

for (new i = 0; i < sVarUpperIndex; i++) // 有效索引范围为 0 至 sVarUpperIndex - 1
{
    GetSVarNameAtIndex(i, sVarName, sizeof(sVarName));
    printf("%i: %s", i, sVarName);
}

printf("当前共设置了 %i 个服务器变量。", sVarUpperIndex);
```

## 相关函数

- [GetSVarNameAtIndex](GetSVarNameAtIndex): 通过索引获取服务器变量名称
- [GetSVarType](GetSVarType): 获取服务器变量类型
