---
title: SetGravity
sidebar_label: SetGravity
description: Set the gravity for all players.
tags: ["world", "gravity"]
---

## คำอธิบาย

Set the gravity for all players.

| Name          | Description                                  |
| ------------- | -------------------------------------------- |
| Float:gravity | The value that the gravity should be set to. |

## ส่งคืน

This function always returns **1**. Values outside -50 to 50 are set too.

## ตัวอย่าง

```pawn
public OnGameModeInit()
{
    // Set moon-like gravity
    SetGravity(0.001);

    return 1;
}
```

## ควรรู้

:::note

Default gravity is 0.008.

:::

## ฟังก์ชั่นที่เกี่ยวข้องกัน

- GetGravity: Get the currently set gravity.
- SetWeather: Set the global weather.
- SetWorldTime: Set the global server time.
