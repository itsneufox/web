---
title: SetGravity
sidebar_label: SetGravity
description: I-set ang gravity para sa lahat ng player.
tags: ["world", "gravity"]
---

## Description

I-set ang gravity para sa lahat ng player.

| Name          | Description                      |
| ------------- | -------------------------------- |
| Float:gravity | Ang value ng gravity na i-seset. |

## Returns

Ang function na ito ay palaging rereturn ng **1**. Ang mga value na wala sa -50.0 hanggang 50.0 ay ini-seset din.

## Examples

```pawn
public OnGameModeInit()
{
    // I-set ang gravity na parang buwan
    SetGravity(0.001);

    return 1;
}
```

## Mabuting malaman

:::note

Ang default na gravity ay 0.008.

:::

## Related Functions

- [GetGravity](GetGravity): Kunin ang kasalukuyang naka set na gravity.
- [SetWeather](SetWeather): I-set ang pandaigdigang panahon.
- [SetWorldTime](SetWorldTime): I-set ang pandaigdigang oras ng server.
