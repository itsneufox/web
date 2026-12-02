---
title: UnBlockIpAddress
sidebar_label: UnBlockIpAddress
description: Deblokirajte IP adresu koja je prethodno bila blokirana pomoću BlockIpAddress.
tags: ["administration", "ip address"]
---

## Deskripcija

Deblokirajte IP adresu koja je prethodno bila blokirana pomoću [BlockIpAddress](BlockIpAddress).

| Ime        | Deskripcija                |
| ---------- | -------------------------- |
| ip_address | IP addresa za deblokirati. |

## Returns

**1**: Funkcija uspješno izvršena.

**0**: Funkcija neuspješno izvršena. IP adresa je prazna.

## Primjeri

```pawn
public OnGameModeInit()
{
    UnBlockIpAddress("127.0.0.1");
    return 1;
}
```

## Srodne Funkcije

- [BlockIpAddress](BlockIpAddress): Block an IP address from connecting to the server for a set amount of time.
- [OnIncomingConnection](../callbacks/OnIncomingConnection): Pozvano kada igrač pokušava da se konektuje na server.
