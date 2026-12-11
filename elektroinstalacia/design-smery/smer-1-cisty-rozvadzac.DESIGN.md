---
version: alpha
name: "Čistý Rozvádzač"
description: "Vizuálny smer 1 pre Elektroinštalácie na Orave — technická presnosť, poriadok v rozvádzači a transparentnosť na rovinu."
---

## Overview

Vizuálny smer **Čistý Rozvádzač** stavia na dôvere v poctivú elektrotechniku a priehľadnú komunikáciu. Nadväzuje na existujúcu farebnosť projektu (hlboká bridlicová v kombinácii s elektrickou jantárovou) a prekladá ju do modulárnej geometrie moderného ističa.

Identita pôsobí čisto, sebavedomo a odborne — bez zbytočných ozdôb. Logo tvorí štvorcový modul rozvádzača s negatívnym výrezom elektrického impulzu, ktorý funguje rovnako dobre v hlavičke webu, ako favicon aj na polepe pracovnej dodávky na Orave.

## Colors

Paleta kombinuje hlboký antracitový základ s vysoko čitateľným svetlým pozadím a bezpečnostným jantárovým akcentom pre výzvy k akcii (CTA).

- **Primary (`#0B1120`):** Hlboká bridlica pre hlavné nadpisy, tmavé hlavičky a primárne logo na svetlom podklade.
- **Secondary (`#475569`):** Technická sivá pre sekundárne popisy, metadáta a okrajové štítky.
- **Tertiary (`#F59E0B`):** Elektrická jantárová pre primárne CTA tlačidlá, symbol blesku a zvýraznenie kľúčových prvkov.
- **Neutral (`#F8FAFC`):** Čistý technický podklad pre celkovú čitateľnosť stránky.
- **Surface (`#FFFFFF`):** Čisté biele karty pre služby, ukážky rozvádzačov a cenník.

```yaml
colors:
  primary: "#0B1120"
  on-primary: "#F8FAFC"
  secondary: "#475569"
  on-secondary: "#FFFFFF"
  tertiary: "#F59E0B"
  on-tertiary: "#0B1120"
  neutral: "#F8FAFC"
  on-neutral: "#0F172A"
  surface: "#FFFFFF"
  on-surface: "#0F172A"
  muted: "#E2E8F0"
  on-muted: "#0F172A"
```

## Typography

Typografia spája geometrickú pevnosť písma **Plus Jakarta Sans** pre logotyp a nadpisy s vysokou čitateľnosťou písma **Inter** pre texty a **JetBrains Mono** pre položky orientačného cenníka a štítky okruhov.

```yaml
typography:
  headline-display:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: 800
    lineHeight: 1.12
    letterSpacing: -0.025em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: -0.015em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.02em
  mono-price:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.4
```

## Layout

Rozloženie využíva prísnu 8px mriežku s maximálnou šírkou kontajnera 1140px. Karty a cenníkové riadky majú jasne oddelené zóny tak, aby majiteľ domu na prvý pohľad našiel telefónne číslo, pôsobnosť na Orave a orientačnú cenu.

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

Hĺbka vzniká kontrastom medzi bridlicovými blokmi a bielymi kartami na jemne sivastom pozadí (`#F8FAFC`), doplnená jemnými tieňmi a 1px technickými okrajmi bez ťažkých efektov.

## Shapes

Tvaroslovie vychádza z presného priemyselného modulu DIN lišty — kompaktné zaoblenie rohov (`10px` pre tlačidlá a logomark, `16px` pre karty) vyvažuje technickú prísnosť a moderný webový vzhľad.

```yaml
rounded:
  sm: 6px
  md: 10px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Prechody sú svižné a vecné (120 ms až 220 ms), bez dekoračných slučiek. Rešpektujú `prefers-reduced-motion` a používajú iba `transform` a `opacity`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tón komunikácie:** Vecny, priamy a zrozumiteľný — „na rovinu“ bez technického žargónu a prázdnych fráz.
- **Veľkosť písmen:** Bežná vetná kapitalizácia (sentence case) pre nadpisy, služby aj tlačidlá; skratky okresov (`DK`, `NO`, `TS`) a normy veľkými písmenami.
- **Terminológia:** Používať výrazy „rozvádzač“, „revízna správa“, „orientačná cena“ namiesto vágneho „cena dohodou“.
- **Akčné tlačidlá:** Konkrétna akcia s výsledkom („Zavolať pri poruche“, „Dohodnúť obhliadku“, „Pozrieť cenník“).

## Components

Komponenty spájajú všetky definované farebné, typografické a tvarové tokeny vrátane svetlej a tmavej aplikácie loga.

```yaml
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 14px
  button-secondary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 14px
  card-service:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  badge-region:
    backgroundColor: "{colors.muted}"
    textColor: "{colors.on-muted}"
    typography: "{typography.mono-price}"
    rounded: "{rounded.sm}"
    padding: 8px
  badge-status:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: 8px
  page-canvas:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-neutral}"
    typography: "{typography.body-md}"
    padding: 32px
```

## Do's and Don'ts

- Používaj jantárovú (`#F59E0B`) primárne na tlačidlá kontaktu a symbol blesku v logu, aby nestratila vizuálnu prioritu.
- Udržiavaj čistú ochrannú zónu okolo štvorcového modulu loga minimálne na šírku jedného vnútorneho zuba blesku.
- Nepoužívaj tenký svetlý text na jantárovom pozadí — na `#F59E0B` patrí výhradne tmavá bridlica `#0B1120`.
- Nemiešaj ostré 0px rohy s výrazne zaoblenými kartami v jednom bloku.
