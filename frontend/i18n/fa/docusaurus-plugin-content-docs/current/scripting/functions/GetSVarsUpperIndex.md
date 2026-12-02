---
title: GetSVarsUpperIndex
sidebar_label: GetSVarsUpperIndex
description: تعداد SVarهای (متغیرهای سرور) تنظیم شده رو می‌گیره.
tags: ["server variable", "svar"]
---

## توضیحات

تعداد SVarهای (متغیرهای سرور) تنظیم شده رو می‌گیره. indexهای معتبر برای [GetSVarNameAtIndex](GetSVarNameAtIndex) از 0 تا این عدد - 1 هستن.

## مقادیر برگشتی

تعداد SVarهای تنظیم شده.

## مثال‌ها

```pawn
new sVarUpperIndex = GetSVarsUpperIndex();
new sVarName[128];

for (new i = 0; i < sVarUpperIndex; i++) // Valid indexes are 0 to sVarUpperIndex - 1
{
    GetSVarNameAtIndex(i, sVarName, sizeof(sVarName));
    printf("%i: %s", i, sVarName);
}

printf("There are %i server-variables set.", sVarUpperIndex);
```

## توابع مرتبط

- [GetSVarNameAtIndex](GetSVarNameAtIndex): دریافت اسم متغیر سرور از index اش.
- [GetSVarType](GetSVarType): دریافت نوع متغیر سرور.
