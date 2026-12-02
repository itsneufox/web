---
title: SetGravity
sidebar_label: SetGravity
description: "Defina a gravidade para todos os jogadores."
tags: ["world", "gravity"]
---

## Descrição

Defina a gravidade para todos os jogadores.

| Nome          | Descrição                                     |
| ------------- | --------------------------------------------- |
| Float:gravity | O valor em que a gravidade deve ser definida. |

## Retornos

Esta função sempre retorna **1**. Valores fora de -50.0 a 50.0 também são definidos.

## Exemplos

```pawn
public OnGameModeInit()
{
    // Definir gravidade semelhante à da lua
    SetGravity(0.001);

    return 1;
}
```

## Bom saber

:::note

A gravidade padrão é 0.008.

:::

## Funções Relacionadas

- [GetGravity](GetGravity): Obtenha a gravidade atualmente definida.
- [SetPlayerGravity](SetPlayerGravity): Define a gravidade de um jogador.
- [SetWeather](SetWeather): Defina o clima global.
- [SetWorldTime](SetWorldTime): Defina a hora global do servidor.
