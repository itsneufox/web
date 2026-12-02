---
title: AddMenuItem
sidebar_label: AddMenuItem
description: Dodaje element do konkretnego menu.
tags: ["menu"]
---

## Opis

Dodaje element do konkretnego menu.

| Nazwa   | Opis                                              |
| ------- | ------------------------------------------------- |
| menuid  | ID menu, do którego element ma zostać dodany.     |
| column  | Kolumna, do której dana pozycja ma zostać dodana. |
| title[] | Tytuł nowego elementu w menu.                     |

## Zwracane wartości

Indeks rzędu, do którego element został dodany.

**-1**, jeśli kolumna ma już 12 elementów.

**0**, jeśli menu nie istnieje. 0 jest również prawidłowym indeksem rzędu: najpierw sprawdź [IsValidMenu](IsValidMenu).

## Przykłady

```pawn
new Menu:examplemenu;

public OnGameModeInit()
{
    examplemenu = CreateMenu("Twoje menu", 2, 200.0, 100.0, 150.0, 150.0);
    AddMenuItem(examplemenu, 0, "element 1");
    AddMenuItem(examplemenu, 0, "element 2");
    return 1;
}
```

## Warto wiedzieć

:::warning

Podanie nieprawidłowego ID menu powoduje crash.

:::

:::note

- Możesz mieć tylko 12 elementów w każdym menu (w SA-MP 13 przechodzi na prawą stronę nagłówka nazwy kolumny (pokolorowany), 14 i większe nie są wyświetlane wcale. open.mp odrzuca 13 element i zwraca -1.
- Możesz używać tylko 2 kolumn (0 i 1).
- Możesz dodać tylko 8 kolorów do jednego elementu (`~r~`, `~g~`, itd.).
- Maksymalna długość elementu menu to 31 znaków.

:::

## Powiązane funkcje

- [CreateMenu](CreateMenu): Tworzy menu.
- [SetMenuColumnHeader](SetMenuColumnHeader): Ustawia nagłówek dla jednej z kolumn w menu.
- [DestroyMenu](DestroyMenu): Kasuje menu.
- [OnPlayerSelectedMenuRow](../callbacks/OnPlayerSelectedMenuRow): Wywoływane, gdy gracz wybrał rząd w menu.
- [OnPlayerExitedMenu](../callbacks/OnPlayerExitedMenu): Wywoływane, gdy gracz zamknie menu.
