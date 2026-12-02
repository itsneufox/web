---
title: GetPVarsUpperIndex
sidebar_label: GetPVarsUpperIndex
description: Dobija broj PVar-ova (igrač-varijabli) postavljenih za igrača.
tags: ["player variable", "pvar"]
---

## Deskripcija

Dobija broj PVar-ova (igrač-varijabli) postavljenih za igrača. Važeći indeksi za [GetPVarNameAtIndex](GetPVarNameAtIndex) su od 0 do ovog broja - 1.

| Ime      | Deskripcija                                |
| -------- | ------------------------------------------ |
| playerid | ID igrača da dobije gornji PVar indeks od. |

## Returns

Broj PVar-ova postavljenih za igrača.

## Primjeri

```pawn
new PVarUpperIndex = GetPVarsUpperIndex(playerid);
new pVarName[128];

for (new i = 0; i < PVarUpperIndex; i++) // Važeći indeksi su od 0 do PVarUpperIndex - 1
{
    GetPVarNameAtIndex(playerid, i, pVarName, sizeof(pVarName));
    SendClientMessage(playerid, -1, pVarName);
}

SendClientMessage(playerid, -1, "Imaš %i postavljenih igračevih varijabli.", PVarUpperIndex);
```

## Srodne Funkcije

- [GetPVarNameAtIndex](GetPVarNameAtIndex): Uzmite ime varijable igrača iz njenog indeksa.
- [GetPVarType](GetPVarType): Dobij tip igračeve varijable.
