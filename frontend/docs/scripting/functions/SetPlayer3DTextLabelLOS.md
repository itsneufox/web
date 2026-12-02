---
title: SetPlayer3DTextLabelLOS
sidebar_label: SetPlayer3DTextLabelLOS
description: Sets the player's 3D text label line-of-sight.
tags: ["player", "3dtextlabel"]
---

<VersionWarn version='omp v1.1.0.2612' />

## Description

Sets the player's 3D text label line-of-sight.

| Name                | Description                                                                    |
| ------------------- | ------------------------------------------------------------------------------ |
| playerid            | The ID of the player.                                                          |
| PlayerText3D:textid | The ID of the player's 3D text label to set the line-of-sight.                 |
| bool:enable         | (false/true) Test the line-of-sight so this text can't be seen through objects |

## Returns

**true** - The function executed successfully.

**false** - The function failed to execute. The player or the player's 3D text label doesn't exist.

## Examples

```pawn
new PlayerText3D:playerTextId;
new Float:x, Float:y, Float:z;

GetPlayerPos(playerid, x, y, z);
playerTextId = CreatePlayer3DTextLabel(playerid, "Hello\nI'm at your position", 0x008080FF, x, y, z, 40.0, INVALID_PLAYER_ID, INVALID_VEHICLE_ID, true);

SetPlayer3DTextLabelLOS(playerid, playerTextId, false);
// The line-of-sight changed from 'true' to 'false'
```

## Related Functions

- [GetPlayer3DTextLabelLOS](GetPlayer3DTextLabelLOS): Gets the player's 3D text label line-of-sight.
- [Set3DTextLabelLOS](Set3DTextLabelLOS): Sets the 3D text label line-of-sight.
