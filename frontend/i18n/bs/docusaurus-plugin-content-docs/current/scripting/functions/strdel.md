---
title: strdel
sidebar_label: strdel
description: Obriši dio stringa.
tags: ["string"]
---

## Deskripcija

Obriši dio stringa.

| Ime      | Deskripcija                                        |
| -------- | -------------------------------------------------- |
| string[] | Stringa za izbrisati njegov dio.                   |
| start    | Pozicija prvog karaktera za izbrisati.             |
| end      | Pozicija nakon posljednjeg karaktera za izbrisati. |

## Returns

**1**: Funkcija uspješno izvršena.

**0**: Funkcija neuspješno izvršena. `start` je iza kraja stringa; ništa nije izbrisano.

## Primjeri

```pawn
new string[42] = "We will delete everything apart from this"; // izbrisati ćemo sve osim 'this'
strdel(string, 0, 37); // string je sada "this"
```

## Srodne Funkcije

- [strcmp](strcmp): Uporedi dva stringa kako bi provjerio da li su isti.
- [strfind](strfind): Pretraži string u drugom stringu.
- [strins](strins): Unesi tekst u string.
- [strlen](strlen): Dobij dužinu stringa.
- [strmid](strmid): Izdvoji dio stringa u drugi string.
- [strpack](strpack): Upakuj string u odredišni string.
- [strval](strval): Pretvori string u cijeli broj.
- [strcat](strcat): Spojite dva stringa u odredišnu referencu.
