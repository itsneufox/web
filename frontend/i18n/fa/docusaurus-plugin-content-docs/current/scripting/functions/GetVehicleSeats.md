---
title: GetVehicleSeats
sidebar_label: GetVehicleSeats
description: تعداد صندلی‌های مسافر وسیله نقلیه رو دریافت می‌کنه.
tags: ["vehicle"]
---

<VersionWarn version='omp v1.1.0.2612' />

## توضیحات

تعداد صندلی‌های مسافر وسیله نقلیه رو دریافت می‌کنه (صندلی راننده حساب نمی‌شه).

| نام     | توضیحات             |
| ------- | ------------------- |
| modelid | ID مدل وسیله نقلیه. |

## مقادیر برگشتی

تعداد صندلی‌های مسافر رو برمی‌گردونه (مثلاً 1 برای Infernus، 3 برای Landstalker).

**255** اگه مدل نامعتبر باشه.

## مثال‌ها

```pawn
new vehicleid = GetPlayerVehicleID(playerid);
new modelid = GetVehicleModel(vehicleid);
new seats = GetVehicleSeats(modelid);

new string[64];
format(string, sizeof(string), "Number of seats in this vehicle: %d", seats);
SendClientMessage(playerid, -1, string);
```

## توابع مرتبط

- [PutPlayerInVehicle](PutPlayerInVehicle): گذاشتن یه بازیکن در وسیله نقلیه.
