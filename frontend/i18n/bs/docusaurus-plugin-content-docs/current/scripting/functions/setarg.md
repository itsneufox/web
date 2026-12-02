---
title: setarg
sidebar_label: setarg
description: Postavite argument koji je proslijeđen funkciji.
tags: ["core", "arguments", "args"]
---

## Deskripcija

Postavite argument koji je proslijeđen funkciji.

| Ime   | Deskripcija                                          |
| ----- | ---------------------------------------------------- |
| arg   | Broj sekvence argumenta. Koristi 0 za prvi argument. |
| index | Index (ako je argument niz/array).                   |
| value | Vrijednost na koju treba postaviti argument.         |

## Returns

[edit]

:::warning

Broj argumenta se ne provjerava u odnosu na [numargs](numargs): `arg` iza posljednjeg argumenta piše gdje god pokazuje taj slot stacka. Odbija se samo adresa izvan podataka skripte.

:::

## Srodne Funkcije

- [getarg](getarg): Dohvaćanje argumenta iz liste argumenata varijable.
- [numargs](numargs): Vrati broj argumenata.
