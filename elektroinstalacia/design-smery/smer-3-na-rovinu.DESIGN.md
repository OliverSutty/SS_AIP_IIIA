---
version: alpha
name: "Na Rovinu"
description: "Vizuálny smer 3 pre Elektroinštalácie na Orave — minimalistická elektrotechnická sila, priamočiarosť a rýchly výjazd."
---

## Overview

Vizuálny smer **Na Rovinu** je postavený na maximálnej redukcii a technickej autorite. Inšpiruje sa presnosťou elektrotechnických schém a prémiových značiek elektromateriálu (ABB, Schrack, Schneider Electric), pričom zostáva okamžite pochopiteľný pre zákazníka v núdzi.

Logo tvorí čistý geometrický znak rovnej fázovej línie s ostrým elektrickým zlomom v kruhovom alebo šesťuholníkovom poli — priamo vizuálne stelesňuje slogan „s cenou na rovinu“ a funguje aj v najmenších rozmeroch na štítku ističovej skrine.

## Colors

Vysoko kontrastný grafit na čistej bielej v kombinácii s oblúkovou kobaltovou modrou vytvára dojem okamžitej akcieschopnosti, čistoty a technickej profesionality.

- **Primary (`#111827`):** Grafitová čierna pre dominantnú typografiu, logotyp a technické rámčeky.
- **Secondary (`#4B5563`):** Oceľová sivá pre vedľajšie parametre, popis prác a mriežku cenníka.
- **Tertiary (`#0369A1`):** Oblúková kobaltová modrá pre interaktívne akcie a kľúčové kontakty na svetlom podklade.
- **Electric Cyan (`#38BDF8`):** Svetlý elektrický výboj pre akcenty na tmavých grafitových plochách.
- **Neutral (`#F3F4F6`):** Technická hmla ako podklad oddeľujúci čisté biele karty.

```yaml
colors:
  primary: "#111827"
  on-primary: "#FFFFFF"
  secondary: "#4B5563"
  on-secondary: "#FFFFFF"
  tertiary: "#0369A1"
  on-tertiary: "#FFFFFF"
  electric-cyan: "#38BDF8"
  neutral: "#F3F4F6"
  on-neutral: "#111827"
  surface: "#FFFFFF"
  on-surface: "#111827"
  border-subtle: "#D1D5DB"
```

## Typography

Typografia stavia na technickom písme **Space Grotesk**, ktorého rovné ťahy dávajú logotypu charakter presného meracieho prístroja. Telo textu tvorí **DM Sans** a číselné rozpätia cenníka zobrazuje **Space Mono**.

```yaml
typography:
  headline-display:
    fontFamily: Space Grotesk
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: -0.03em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.02em
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
  label-caps:
    fontFamily: Space Grotesk
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: 0.08em
  mono-price:
    fontFamily: Space Mono
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.35
```

## Layout

Prísny katalógový grid s jasnými osami zarovnania, kompaktnými rozstupmi (`8px` základ) a dôrazom na rýchle skenovanie telefónneho čísla a cenníka do 3 sekúnd.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 48px
```

## Elevation & Depth

Plochá architektúra bez mäkkých tieňov — vizuálnu hierarchiu tvoria ostré kontrastné plochy, tenké linky mriežky a striedanie bieleho a grafitového povrchu.

## Shapes

Architektonická ostrosť s minimálnym zaoblením (`2px` – `6px`), ktorá podčiarkuje heslo „na rovinu“ a odkazuje na precízne zapojené vodiče pod pravým uhlom.

```yaml
rounded:
  none: 0px
  sm: 2px
  md: 6px
  lg: 8px
```

## Motion & Micro-interaction

Okamžitá, takmer digitálna odozva (100 ms – 160 ms) s ostrým dobehom, pripomínajúca prepnutie kvalitného ističa.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
```

## Voice & Content Strategy

- **Tón komunikácie:** Stručný, rázny a faktický — najkratšia cesta od problému k riešeniu.
- **Veľkosť písmen:** Nadpisy v sentence case, technické kategórie a štítky (`NONSTOP PORUCHY`, `REVÍZIA`, `DK / NO / TS`) v uppercase s väčším rozostupom znakov.
- **Terminológia:** Konkrétne čísla, jasné jednotky (`€`, `hod.`, `okres`), žiadne vágne prívlastky.
- **Akčné tlačidlá:** Krátke príkazové frázy („Zavolať hneď“, „Otvoriť cenník“, „Objednať revíziu“).

## Components

Komponenty definujú presné párovanie farieb, typografie a ostrého zaoblenia pre katalógové prvky aj tmavý hlavičkový pruh loga.

```yaml
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-caps}"
    rounded: "{rounded.md}"
    padding: 14px
  button-secondary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-caps}"
    rounded: "{rounded.md}"
    padding: 14px
  logo-dark-plate:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.electric-cyan}"
    typography: "{typography.headline-md}"
    rounded: "{rounded.sm}"
    padding: 16px
  card-spec:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  tag-technical:
    backgroundColor: "{colors.border-subtle}"
    textColor: "{colors.on-neutral}"
    typography: "{typography.mono-price}"
    rounded: "{rounded.sm}"
    padding: 6px
  badge-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-caps}"
    rounded: "{rounded.none}"
    padding: 8px
  page-canvas:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-neutral}"
    typography: "{typography.body-md}"
    padding: 32px
```

## Do's and Don'ts

- Znak rovnej línie s elektrickým zlomom vždy zarovnávaj na celočíselnú mriežku, aby zostal dokonale ostrý aj v 16px favicone.
- Svetlú oblúkovú modrú (`#38BDF8`) používaj výhradne na tmavom grafite (`#111827`), nikdy nie ako text na bielom podklade.
- Nepoužívaj okrúhle pilulkové tlačidlá (`9999px`) ani mäkké difúzne tiene, ktoré rozbíjajú priamočiaru geometriu smeru.
- V cenníku vždy zarovnávaj ceny vpravo písmom `Space Mono` pre rýchle porovnanie.
