---
title: SetPlayer3DTextLabelDrawDist
sidebar_label: SetPlayer3DTextLabelDrawDist
description: Sets the player's 3D text label draw distance.
tags: ["player", "3dtextlabel"]
---

:::warning

This function is deprecated. Please see [SetPlayer3DTextLabelDrawDistance](SetPlayer3DTextLabelDrawDistance).

:::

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

## Good to know

:::note

This function is just short name of [SetPlayer3DTextLabelDrawDistance](SetPlayer3DTextLabelDrawDistance).

:::

## Related Functions

- [GetPlayer3DTextLabelDrawDistance](GetPlayer3DTextLabelDrawDistance): Gets the player's 3D text label draw distance.
