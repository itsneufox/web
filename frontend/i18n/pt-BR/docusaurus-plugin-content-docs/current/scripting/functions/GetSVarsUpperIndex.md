---
title: GetSVarsUpperIndex
sidebar_label: GetSVarsUpperIndex
description: "Obtém o número de SVars (variáveis de servidor) que estão definidas."
tags: ["server variable", "svar"]
---


## Descrição

Obtém o número de SVars (variáveis de servidor) que estão definidas. Os índices válidos para [GetSVarNameAtIndex](GetSVarNameAtIndex) são de 0 até este número - 1.

## Retornos

O número de SVars que estão definidas.

## Exemplos

```pawn
new sVarUpperIndex = GetSVarsUpperIndex();
new sVarName[128];

for (new i = 0; i < sVarUpperIndex; i++) // Os índices válidos são de 0 a sVarUpperIndex - 1
{
    GetSVarNameAtIndex(i, sVarName, sizeof(sVarName));
    printf("%i: %s", i, sVarName);
}

printf("There are %i server-variables set.", sVarUpperIndex);
```
## Funções Relacionadas

- [GetSVarNameAtIndex](GetSVarNameAtIndex): Obtenha o nome da variável do servidor a partir de seu índice.
- [GetSVarType](GetSVarType): Obtenha o tipo da variável do servidor.
