---
title: GetPlayer3DTextLabelVirtualW
sidebar_label: GetPlayer3DTextLabelVirtualW
description: Gets the player's 3D text label virtual world id.
tags: ["player", "3dtextlabel"]
---

:::warning

This function is deprecated. Please see [GetPlayer3DTextLabelVirtualWorld](GetPlayer3DTextLabelVirtualWorld).

:::

## Description

Gets the player's 3D text label virtual world id.

| Name                | Description                                                          |
| ------------------- | -------------------------------------------------------------------- |
| playerid            | The ID of the player.                                                |
| PlayerText3D:textid | The ID of the player's 3D text label to get the virtual world id of. |

## Returns

The player's virtual world (player 3D text labels have no virtual world of their own).

**0** if the player's 3D text label doesn't exist.

## Good to know

:::note

This function is just short name of [GetPlayer3DTextLabelVirtualWorld](GetPlayer3DTextLabelVirtualWorld).

:::

## Related Functions

- [Get3DTextLabelVirtualWorld](Get3DTextLabelVirtualWorld): Gets the 3D text label virtual world id.
