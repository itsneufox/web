---
title: SetPlayer3DTextLabelDrawDistance
sidebar_label: SetPlayer3DTextLabelDrawDistance
description: Sets the player's 3D text label draw distance.
tags: ["player", "3dtextlabel"]
---

<VersionWarn version='omp v1.1.0.2612' />

## Description

Sets the player's 3D text label draw distance.

| Name                | Description                                                    |
| ------------------- | -------------------------------------------------------------- |
| playerid            | The ID of the player.                                          |
| PlayerText3D:textid | The ID of the player's 3D text label to set the draw distance. |
| Float:drawDistance  | The distance from where you are able to see the 3D Text Label. |

## Returns

**true** - The function executed successfully.

**false** - The function failed to execute. The player or the player's 3D text label doesn't exist.

## Examples

```pawn
new PlayerText3D:playerTextId;
new Float:x, Float:y, Float:z;

GetPlayerPos(playerid, x, y, z);
playerTextId = CreatePlayer3DTextLabel(playerid, "Hello\nI'm at your position", 0x008080FF, x, y, z, 10.0);

SetPlayer3DTextLabelDrawDistance(playerid, playerTextId, 20.0);
// The draw distance changed from 10.0 to 20.0
```

## Related Functions

- [GetPlayer3DTextLabelDrawDistance](GetPlayer3DTextLabelDrawDistance): Gets the player's 3D text label draw distance.
- [Set3DTextLabelDrawDistance](Set3DTextLabelDrawDistance): Sets the 3D text label draw distance.
