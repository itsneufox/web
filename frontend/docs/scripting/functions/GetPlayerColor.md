---
title: GetPlayerColor
sidebar_label: GetPlayerColor
description: Gets the color of the player's name and radar marker.
tags: ["player"]
---

## Description

Gets the color of the player's name and radar marker. Only works after [SetPlayerColor](SetPlayerColor).

| Name     | Description                               |
| -------- | ----------------------------------------- |
| playerid | The ID of the player to get the color of. |

## Returns

The player's color. If no color was set, the player's default color ([GetDefaultPlayerColour](GetDefaultPlayerColour)). 0 if the player is not connected.

## Examples

```pawn
SendClientMessage(playerid, GetPlayerColor(playerid), "This message is in your color :)");

new output[144];
format(output, sizeof(output), "You can also use the player's color for {%06x}color embedding!", GetPlayerColor(playerid) >>> 8);
SendClientMessage(playerid, -1, output);
// will output the message in white, with ''color embedding'' in the player's color
```

## Related Functions

- [SetPlayerColor](SetPlayerColor): Set a player's color.
- [ChangeVehicleColor](ChangeVehicleColor): Set the color of a vehicle.
