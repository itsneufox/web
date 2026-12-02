---
title: ClearAnimations
sidebar_label: ClearAnimations
description: Oyuncunun uyguladığı bütün animasyonları ipta eder.
tags: ["player", "animation"]
---

## Açıklama

Oyuncunun uyguladığı bütün animasyonları ipta eder. (Aynı zamanda jetpackteyken, paraşütle atlarken, araca binerken, araç kullanırken, yüzerken yapılan animasyonlarda bu duruma dahildir.)

| Parametre | Açıklama                                                                                                               |
| --------- | ---------------------------------------------------------------------------------------------------------------------- |
| playerid  | Animasyonu bozulacak oyuncunun ID'si.                                                                                  |
| forcesync | Oyuncunun animasyon akışını etrafındaki diğer oyuncularla senkronize etmeye zorlamak için 1'e ayarlayın (isteğe bağlı) |

## Çalışınca Vereceği Sonuçlar

**1**: Fonksiyon başarıyla çalıştı.

**0**: Fonksiyon çalışmadı. Bu, belirtilen oyuncunun bağlı olmadığı anlamına gelir.

## Örnekler

```pawn
public OnPlayerCommandText(playerid, cmdtext[])
{
    if (!strcmp(cmdtext, "/animclear", true))
    {
        ClearAnimations(playerid);
        return 1;
    }
    return 0;
}
```

## Bilmekte fayda var

:::note

- [ApplyAnimation](ApplyAnimation)'da freeze parametresi için 1 olarak girilirse, animasyon bittiğinde ClearAnimations hiçbir şey yapmaz.
- Oyuncuyu bir araçtan çıkarmanın diğer bazı yollarının aksine, bu aynı zamanda aracın hızını sıfırlayarak aracı anında durdurur. Oyuncu, araba koltuğu ile aynı konumda aracın üstünde görünecektir.

:::

## Bağlantılı Fonksiyonlar

- [ApplyAnimation](ApplyAnimation): Oyuncuya animasyon uygulatma.
