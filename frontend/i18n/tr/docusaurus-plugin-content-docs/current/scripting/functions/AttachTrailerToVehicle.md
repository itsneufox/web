---
title: AttachTrailerToVehicle
sidebar_label: AttachTrailerToVehicle
description: Bir aracı bir başka araca römork olarak bağlama.
tags: ["vehicle"]
---

## Açıklama

Bir aracı bir başka araca römork olarak bağlama.

| Parametre | Açıklama                            |
| --------- | ----------------------------------- |
| trailerid | Römork işlevi görecek aracın ID'si. |
| vehicleid | Römorku çekecek olan aracın ID'si.  |

## Çalışınca Vereceği Sonuçlar

**1**: Fonksiyon başarıyla çalıştı.

**0**: Fonksiyon çalışmadı. Araçlardan biri mevcut değil.

## Örnekler

```pawn
new vehicleId = CreateVehicle(...);
new trailerId = CreateVehicle(...);

AttachTrailerToVehicle(trailerId, vehicleId);
```

## Bilmekte fayda var

:::warning

Bu fonksiyon, araçlar eğer oyuncunun görüş açısındaysa işe yarar. ((bknz. [IsVehicleStreamedIn](IsVehicleStreamedIn)).

:::

## Bağlantılı Fonksiyonlar

- [DetachTrailerFromVehicle](DetachTrailerFromVehicle): Bağlı olan araçları birbirinden ayırma.
- [IsTrailerAttachedToVehicle](IsTrailerAttachedToVehicle): Aracın belirtilen araca bağlı olup olmadığını kontrol etme.
- [GetVehicleTrailer](GetVehicleTrailer): Aracın hangi aracı çektiğini kontrol edin.
