---
title: UnBlockIpAddress
sidebar_label: UnBlockIpAddress
description: Unblock an IP address that was previously blocked using BlockIpAddress.
tags: ["administration", "ip address"]
---

## Description

Unblock an IP address that was previously blocked using [BlockIpAddress](BlockIpAddress).

| Name              | Description                |
| ----------------- | -------------------------- |
| const ipAddress[] | The IP address to unblock. |

## Returns

**true** - The function executed successfully.

**false** - The function failed to execute. The IP address is empty.

## Examples

```pawn
public OnGameModeInit()
{
    UnBlockIpAddress("127.0.0.1");
    return 1;
}
```

## Related Functions

- [BlockIpAddress](BlockIpAddress): Block an IP address from connecting to the server for a set amount of time.
- [IsBanned](IsBanned): Checks if the given IP address is banned.

## Related Callbacks

- [OnIncomingConnection](../callbacks/OnIncomingConnection): Called when a player is attempting to connect to the server.
