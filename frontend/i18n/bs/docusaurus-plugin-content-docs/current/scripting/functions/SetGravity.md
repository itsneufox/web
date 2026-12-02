---
title: SetGravity
sidebar_label: SetGravity
description: Postavi gravitaciju za sve igrače.
tags: ["world", "gravity"]
---

## Deskripcija

Postavi gravitaciju za sve igrače.

| Ime           | Deskripcija                                                 |
| ------------- | ----------------------------------------------------------- |
| Float:gravity | Vrijednost na koju bi gravitacija trebala biti postavljena. |

## Returns

Ova funkcija uvijek returna (vraća) **1**. Vrijednosti izvan -50.0 do 50.0 se također postavljaju.

## Primjeri

```pawn
public OnGameModeInit()
{
    // Postavi gravitaciju kao na mjesecu
    SetGravity(0.001);

    return 1;
}
```

## Dobro je znati

:::note

Zadana gravitacija je 0.008.

:::

## Srodne Funkcije

- [GetGravity](GetGravity): Dobij trenutno postavljenu gravitaciju.
- [SetWeather](SetWeather): Postavite globalno vrijeme (weather).
- [SetWorldTime](SetWorldTime): Postavi globalno vrijeme servera.
