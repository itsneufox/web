---
title: CreateExplosionForPlayer
sidebar_label: CreateExplosionForPlayer
description: Kreira eksploziju koja je vidljiva samo jednom igraču.
tags: ["player"]
---

## Deskripcija

Kreira eksploziju koja je vidljiva samo jednom igraču. Ovo se može koristiti da izdvojite eksplozije od ostalih igrala ili da ih prikažete samo u određenim virtualnim svjetovima.

| Ime          | Deskripcija                              |
| ------------ | ---------------------------------------- |
| playerid     | ID igrača za kojeg se kreira eksplotija. |
| Float:X      | X kordinata eksplozije.                  |
| Float:Y      | Y kordinata eksplozije.                  |
| Float:Z      | Z kordinata eksplozije.                  |
| type         | Tip eksplozije.                          |
| Float:Radius | Radijus eksplozije.                      |

## Returns

**1**: Funkcija uspješno izvršena, čak i ako je radijus ili tip eksplozije nevažeći.

**0**: Funkcija neuspješno izvršena. Ovo znači da navedeni igrač ne postoji.

## Primjeri

```pawn
if (strcmp(cmdtext, "/burnme", true) == 0)
{
    new Float: playerPos[3];
    GetPlayerPos(playerid, playerPos[0], playerPos[1], playerPos[2]);
    CreateExplosionForPlayer(playerid, playerPos[0], playerPos[1], playerPos[2], 1, 10.0);
    return 1;
}
```

## Dobro je znati

:::note

Postoji ograničenje koliko igrač može odjednom vidjeti eksplozije. Ovo je otprilike 10.

:::

## Srodne Funkcije

- [CreateExplosion](CreateExplosion): Kreiraj eksploziju koja je vidljiva svim igračima.
