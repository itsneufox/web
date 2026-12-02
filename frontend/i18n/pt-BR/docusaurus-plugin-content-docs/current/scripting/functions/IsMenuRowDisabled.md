---
title: IsMenuRowDisabled
sidebar_label: IsMenuRowDisabled
description: Verifica se uma linha de menu está desabilitada.
tags: ["menu"]
---

<VersionWarn version='omp v1.1.0.2612' />

## Descrição

Verifica se uma linha de menu está desabilitada.

| Name        | Description                                      |
| ----------- | ------------------------------------------------ |
| Menu:menuid | O ID do menu a ser verificado.                   |
| row         | O ID da linha a ser verificada (começando em 0). |

## Retorno

Retorna **true** se a linha estiver desabilitada, caso contrário **false**.

Uma linha fora de 0-11 retorna **true**. Um menu que não existe retorna **false**.

## Funções Relacionadas

- [IsValidMenu](IsValidMenu): Verifica se um ID de menu é válido.
- [IsMenuDisabled](IsMenuDisabled): Verifica se um menu está desabilitado.
