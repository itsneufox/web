---
title: AttachTrailerToVehicle
sidebar_label: AttachTrailerToVehicle
description: Przyczepia jeden pojazd do drugiego jako przyczepa.
tags: ["vehicle"]
---

## Opis

Przyczepia jeden pojazd do drugiego jako przyczepa.

| Nazwa     | Opis                                        |
| --------- | ------------------------------------------- |
| trailerid | ID pojazdu, który będzie ciągnięty.         |
| vehicleid | ID pojazdu, który będzie ciągnąć przyczepę. |

## Zwracane wartości

**1**: Funkcja wykonała się prawidłowo.

**0**: Funkcja nie wykonała się prawidłowo. Jeden z pojazdów nie istnieje.

## Przykłady

```pawn
new vehicleId = CreateVehicle(...);
new trailerId = CreateVehicle(...);

AttachTrailerToVehicle(trailerId, vehicleId);
```

## Warto wiedzieć

:::warning

Ta funkcja zadziała tylko wtedy, gdy obydwa pojazdy są widoczne dla gracza (zobacz [IsVehicleStreamedIn](IsVehicleStreamedIn)).

:::

## Powiązane funkcje

- [DetachTrailerFromVehicle](DetachTrailerFromVehicle): Odczepia przyczepę od pojazdu.
- [IsTrailerAttachedToVehicle](IsTrailerAttachedToVehicle): Sprawdza, czy przyczepa jest przyczepiona do pojazdu.
- [GetVehicleTrailer](GetVehicleTrailer): Podaje przyczepę ciągniętą aktualnie przez pojazd.
