---
title: GetPlayerConnectMode
sidebar_label: GetPlayerConnectMode
description: Gets the player's current connection status.
tags: ["player", "network monitoring"]
---

<VersionWarn version='omp v1.4.0.2779' />

## Description

Gets the player's current connection status. This is another name for [NetStats_ConnectionStatus](NetStats_ConnectionStatus).

| Name     | Description                                           |
| -------- | ----------------------------------------------------- |
| playerid | The ID of the player to get the connection status of. |

## Returns

The player's [connection status](../resources/connectionstatus), as a `CONNECTION_STATUS` value.

**CONNECTION_STATUS_NO_ACTION** (0) if the player is not connected or is an NPC.

## Examples

```pawn
public OnPlayerCommandText(playerid, cmdtext[])
{
    if (!strcmp(cmdtext, "/connectmode"))
    {
        new CONNECTION_STATUS:status = GetPlayerConnectMode(playerid);

        new string[64];
        format(string, sizeof(string), "Your current connection status: %d", _:status);
        SendClientMessage(playerid, -1, string);
    }
    return 1;
}
```

## Related Functions

- [NetStats_ConnectionStatus](NetStats_ConnectionStatus): Gets the player's current connection status.
- [GetPlayerNetworkStats](GetPlayerNetworkStats): Gets a player's networkstats and saves it into a string.
- [NetStats_GetConnectedTime](NetStats_GetConnectedTime): Get the time that a player has been connected for.
- [IsPlayerConnected](IsPlayerConnected): Check if a player is connected to the server.

## Related Callbacks

- [OnPlayerConnect](../callbacks/OnPlayerConnect): Called when a player connects to the server.
- [OnPlayerDisconnect](../callbacks/OnPlayerDisconnect): Called when a player leaves the server.

## Related Resources

- [Connection Status](../resources/connectionstatus)
