---
title: SetGravity
sidebar_label: SetGravity
description: جاذبه رو برای همه بازیکنا تنظیم می‌کنه.
tags: ["world", "gravity"]
---

## توضیحات

جاذبه رو برای همه بازیکنا تنظیم می‌کنه.

| نام           | توضیحات                             |
| ------------- | ----------------------------------- |
| Float:gravity | مقداری که جاذبه باید بهش تنظیم بشه. |

## مقدار برگشتی

این تابع همیشه **1** برمی‌گردونه. مقادیر خارج از -50.0 تا 50.0 هم تنظیم می‌شن.

## مثال‌ها

```pawn
public OnGameModeInit()
{
    // Set moon-like gravity
    SetGravity(0.001);

    return 1;
}
```

## خوب است بدانید

:::note

جاذبه پیش‌فرض 0.008 هست.

:::

## توابع مرتبط

- [GetGravity](GetGravity): گرفتن جاذبه فعلی تنظیم شده.
- [SetPlayerGravity](SetPlayerGravity): تنظیم جاذبه بازیکن.
- [SetWeather](SetWeather): تنظیم آب و هوای گلوبال.
- [SetWorldTime](SetWorldTime): تنظیم زمان گلوبال سرور.
