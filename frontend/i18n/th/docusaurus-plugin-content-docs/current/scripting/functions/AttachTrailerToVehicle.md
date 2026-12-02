---
title: AttachTrailerToVehicle
sidebar_label: AttachTrailerToVehicle
description: Attach a vehicle to another vehicle as a trailer.
tags: ["vehicle"]
---

## คำอธิบาย

Attach a vehicle to another vehicle as a trailer.

| Name      | Description                                       |
| --------- | ------------------------------------------------- |
| trailerid | The ID of the vehicle that will be pulled.        |
| vehicleid | The ID of the vehicle that will pull the trailer. |

## ส่งคืน

**1** - The function executed successfully.

**0** - The function failed to execute. One of the vehicles does not exist.

## ตัวอย่าง

```pawn
new vehicleid = CreateVehicle(...);
new trailerid = CreateVehicle(...);

AttachTrailerToVehicle(trailerid, vehicleid);
```

## ควรรู้

:::warning

This will only work if both vehicles are streamed in for a player (check IsVehicleStreamedIn).

:::

## ฟังก์ชั่นที่เกี่ยวข้องกัน

- [DetachTrailerFromVehicle](DetachTrailerFromVehicle): Detach a trailer from a vehicle.
- [IsTrailerAttachedToVehicle](IsTrailerAttachedToVehicle): Check if a trailer is attached to a vehicle.
- [GetVehicleTrailer](GetVehicleTrailer): Check what trailer a vehicle is pulling.
