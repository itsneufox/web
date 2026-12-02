---
title: GetPVarsUpperIndex
sidebar_label: GetPVarsUpperIndex
description: "Obtém o número de PVars (variáveis do jogador) definidas para um jogador."
tags: ["player variable", "pvar"]
---

## Descrição

Obtém o número de PVars (variáveis do jogador) definidas para um jogador. Os índices válidos para [GetPVarNameAtIndex](GetPVarNameAtIndex) são de 0 até este número - 1.

| Nome     | Descrição                                          |
| -------- | -------------------------------------------------- |
| playerid | O ID do jogador para obter o índice PVar superior. |

## Retornos

O número de PVars definidas para o jogador.

## Exemplos

```pawn
new PVarUpperIndex = GetPVarsUpperIndex(playerid);
new pVarName[128];

for (new i = 0; i < PVarUpperIndex; i++) // Os índices válidos são de 0 a PVarUpperIndex - 1
{
    GetPVarNameAtIndex(playerid, i, pVarName, sizeof(pVarName));
    SendClientMessage(playerid, -1, pVarName);
}

SendClientMessage(playerid, -1, "You have %i player-variables set.", PVarUpperIndex);
```

## Funções Relacionadas

- [GetPVarNameAtIndex](GetPVarNameAtIndex): Obtenha o nome da variável do jogador em seu índice.
- [GetPVarType](GetPVarType): Obtenha o tipo da variável do jogador.
