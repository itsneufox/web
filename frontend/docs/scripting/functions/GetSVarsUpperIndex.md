---
title: GetSVarsUpperIndex
sidebar_label: GetSVarsUpperIndex
description: Gets the number of SVars (server-variables) that are set.
tags: ["server variable", "svar"]
---

## Description

Gets the number of SVars (server-variables) that are set. Valid indexes for [GetSVarNameAtIndex](GetSVarNameAtIndex) are 0 to this number - 1.

## Returns

The number of SVars that are set.

## Examples

```pawn
new sVarUpperIndex = GetSVarsUpperIndex();
new sVarName[128];

for (new i = 0; i < sVarUpperIndex; i++) // Valid indexes are 0 to sVarUpperIndex - 1
{
    GetSVarNameAtIndex(i, sVarName, sizeof(sVarName));
    printf("%i: %s", i, sVarName);
}

printf("There are %i server-variables set.", sVarUpperIndex);
```

## Related Functions

- [GetSVarNameAtIndex](GetSVarNameAtIndex): Get the server variable's name from its index.
- [GetSVarType](GetSVarType): Get the type of the server variable.
