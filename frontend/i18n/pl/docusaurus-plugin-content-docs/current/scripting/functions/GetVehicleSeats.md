---
title: GetVehicleSeats
sidebar_label: GetVehicleSeats
description: Pobiera liczbę miejsc pasażerskich w pojeździe.
tags: ["vehicle"]
---

<VersionWarn version='omp v1.1.0.2612' />

## Opis

Pobiera liczbę miejsc pasażerskich w pojeździe (miejsce kierowcy nie jest liczone).

| Name    | Description        |
| ------- | ------------------ |
| modelid | ID modelu pojazdu. |

## Wartości zwrotne

Liczba miejsc pasażerskich (np. 1 dla Infernusa, 3 dla Landstalkera).

**255** gdy model jest niepoprawny.

## Przykład

```pawn
new vehicleid = GetPlayerVehicleID(playerid);
new modelid = GetVehicleModel(vehicleid);
new seats = GetVehicleSeats(modelid);

new string[64];
format(string, sizeof(string), "Najwyzsze seatid w tym pojezdzie: %d", seats);
SendClientMessage(playerid, -1, string);
```

## Powiązane funkcje

- [PutPlayerInVehicle](PutPlayerInVehicle): Puts a player in a vehicle.
