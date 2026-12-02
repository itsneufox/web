---
title: setarg
sidebar_label: setarg
description: Magtakda ng argument na naipasa sa isang function.
tags: ["core", "arguments", "args"]
---

## Description

Magtakda ng argument na naipasa sa isang function.

| Name  | Description                                                                         |
| ----- | ----------------------------------------------------------------------------------- |
| arg   | Ang numero ng pagkakasunud-sunod ng argument. Gamitin ang 0 para sa unang argument. |
| index | Ang index (kung ang argument ay isang array).                                       |
| value | Ang halaga kung saan itatakda ang argument.                                         |

## Returns

[edit]

:::warning

Ang numero ng argument ay hindi sinusuri laban sa [numargs](numargs): ang `arg` na lampas sa huling argument ay magsusulat kung saan man tumuturo ang stack slot na iyon. Ang address lamang na nasa labas ng data ng script ang tinatanggihan.

:::

## Related Functions

- [getarg](getarg): Kumuha ng argument mula sa isang variable na listahan ng argument.
- [numargs](numargs): Ibalik ang bilang ng mga argument.
