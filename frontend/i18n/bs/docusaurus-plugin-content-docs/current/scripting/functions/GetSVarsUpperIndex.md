---
title: GetSVarsUpperIndex
sidebar_label: GetSVarsUpperIndex
description: Dobija broj SVar-ova (server-varijabli) koji su postavljeni.
tags: ["server variable", "svar"]
---

## Deskripcija

Dobija broj SVar-ova (server-varijabli) koji su postavljeni. Važeći indeksi za [GetSVarNameAtIndex](GetSVarNameAtIndex) su od 0 do ovog broja - 1.

## Returns

Broj SVar-ova koji su postavljeni.

## Primjeri

```pawn
new sVarUpperIndex = GetSVarsUpperIndex();
new sVarName[128];

for (new i = 0; i < sVarUpperIndex; i++) // Valid indexes are 0 to sVarUpperIndex - 1
{
    GetSVarNameAtIndex(i, sVarName, sizeof(sVarName));
    printf("%i: %s", i, sVarName);
}

printf("%i server varijabli je postavljeno.", sVarUpperIndex);
```

## Srodne Funkcije

- [GetSVarNameAtIndex](GetSVarNameAtIndex): Dobij ime server varijable iz njenog indexa.
- [GetSVarType](GetSVarType): Dobij tip server varijable.
