---
title: GetPVarsUpperIndex
sidebar_label: GetPVarsUpperIndex
description: Gets the number of PVars (player-variables) set for a player.
tags: ["player variable", "pvar"]
---

## Description

Gets the number of PVars (player-variables) set for a player. Valid indexes for [GetPVarNameAtIndex](GetPVarNameAtIndex) are 0 to this number - 1.

| Name     | Description                                          |
| -------- | ---------------------------------------------------- |
| playerid | The ID of the player to get the upper PVar index of. |

## Returns

The number of PVars set for the player.

## Examples

```pawn
new PVarUpperIndex = GetPVarsUpperIndex(playerid);
new pVarName[128];

for (new i = 0; i < PVarUpperIndex; i++) // Valid indexes are 0 to PVarUpperIndex - 1
{
    GetPVarNameAtIndex(playerid, i, pVarName, sizeof(pVarName));
    SendClientMessage(playerid, -1, pVarName);
}

SendClientMessage(playerid, -1, "You have %i player-variables set.", PVarUpperIndex);
```

## Related Functions

- [GetPVarNameAtIndex](GetPVarNameAtIndex): Get the player variable's name from its index.
- [GetPVarType](GetPVarType): Get the type of the player variable.
