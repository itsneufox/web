---
title: setarg
sidebar_label: setarg
description: Set an argument that was passed to a function.
tags: ["core", "arguments", "args"]
---

## คำอธิบาย

Set an argument that was passed to a function.

| Name  | Description                                                 |
| ----- | ----------------------------------------------------------- |
| arg   | The argument sequence number. Use 0 for the first argument. |
| index | The index (if the argument is an array).                    |
| value | The value to set the argument to.                           |

## ส่งคืน

[edit]

:::warning

The argument number isn't checked against [numargs](numargs): `arg` past the last argument writes wherever that stack slot points. Only an address outside the script's data is refused.

:::

## ฟังก์ชั่นที่เกี่ยวข้องกัน

- getarg: Retrieve an argument from a variable argument list.
- numargs: Return the number of arguments.
