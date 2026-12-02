---
title: SetGravity
sidebar_label: SetGravity
description: Set the gravity for all players.
tags: ["world", "gravity"]
---

## Description

Set the gravity for all players.

| Name          | Description                                  |
| ------------- | -------------------------------------------- |
| Float:gravity | The value that the gravity should be set to. |

## Returns

This function always returns **1**. Values outside -50.0 to 50.0 are set too.

## Examples

```pawn
public OnGameModeInit()
{
    // Set moon-like gravity
    SetGravity(0.001);

    return 1;
}
```

## Good to know

:::note

Default gravity is 0.008.

:::

## Related Functions

- [GetGravity](GetGravity): Get the currently set gravity.
- [SetPlayerGravity](SetPlayerGravity): Set a player's gravity.
- [SetWeather](SetWeather): Set the global weather.
- [SetWorldTime](SetWorldTime): Set the global server time.
