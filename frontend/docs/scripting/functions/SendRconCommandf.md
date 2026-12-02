---
title: SendRconCommandf
sidebar_label: SendRconCommandf
description: Sends a formatted RCON (Remote Console) command.
tags: ["administration"]
---

:::warning

This function was deprecated.

[SendRconCommand](SendRconCommand) function now is built-in with format!

:::

## Description

Sends a formatted RCON (Remote Console) command. It is the same function as [SendRconCommand](SendRconCommand).

| Name             | Description                                                                      |
| ---------------- | -------------------------------------------------------------------------------- |
| const format[]   | The [RCON command](../../server/ControllingServer#rcon-commands) to be executed. |
| OPEN_MP_TAGS:... | Indefinite number of arguments of any tag.                                       |

## Returns

**true** - The function executed successfully.

**false** - The function failed to execute. The command is empty.

## Examples

```pawn
new szMapName[] = "Los Santos";
SendRconCommandf("game.map %s", szMapName);
```

## Good to know

:::note

- Does not support **login**, due to the lack of a `playerid` parameter.
- This function will result in [OnRconCommand](../callbacks/OnRconCommand) being called.

:::

## Related Functions

- [SendRconCommand](SendRconCommand): Sends an RCON (Remote Console) command.
- [IsPlayerAdmin](IsPlayerAdmin): Checks if a player is logged into RCON.

## Related Callbacks

- [OnRconCommand](../callbacks/OnRconCommand): Called when an RCON command is sent.
