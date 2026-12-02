---
title: GetPVarsUpperIndex
sidebar_label: GetPVarsUpperIndex
description: تعداد PVarهای (متغیرهای بازیکن) تنظیم شده برای یه بازیکن رو می‌گیره.
tags: ["player variable", "pvar"]
---

## توضیحات

تعداد PVarهای (متغیرهای بازیکن) تنظیم شده برای یه بازیکن رو می‌گیره. indexهای معتبر برای [GetPVarNameAtIndex](GetPVarNameAtIndex) از 0 تا این عدد - 1 هستن.

| نام      | توضیحات                                                 |
| -------- | ------------------------------------------------------- |
| playerid | ID بازیکنی که می‌خوای بالاترین index PVar رو ازش بگیری. |

## مقادیر برگشتی

تعداد PVarهای تنظیم شده برای بازیکن.

## مثال‌ها

```pawn
new PVarUpperIndex = GetPVarsUpperIndex(playerid);
new pVarName[128];

for (new i = 0; i < PVarUpperIndex; i++) // Valid indexes are 0 to PVarUpperIndex - 1
{
    GetPVarNameAtIndex(playerid, i, pVarName, sizeof(pVarName));
    SendClientMessage(playerid, -1, pVarName);
}

SendClientMessage(playerid, -1, "You have %i player-variables set.", PVarUpperIndex);
```

## توابع مرتبط

- [GetPVarNameAtIndex](GetPVarNameAtIndex): دریافت اسم متغیر بازیکن از index اش.
- [GetPVarType](GetPVarType): دریافت نوع متغیر بازیکن.
