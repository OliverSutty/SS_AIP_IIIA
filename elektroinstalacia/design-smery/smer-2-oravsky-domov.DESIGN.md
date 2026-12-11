---
version: alpha
name: "Oravský Domov"
description: "Vizuálny smer 2 pre Elektroinštalácie na Orave — lokálna dôveryhodnosť, ochrana rodinného domu a poctivé remeslo."
---

## Overview

Vizuálny smer **Oravský Domov** oslovuje majiteľov rodinných domov, chalúp a bytov v okresoch Dolný Kubín, Námestovo a Tvrdošín. Namiesto chladného priemyselného dojmu stavia na pocite bezpečia, teple domova a istote, že elektrinu robí miestny odborník, ktorý príde načas a nechá po sebe poriadok.

Logo spája jednoduchý štít oravského domu a vrcholov s plynulou linkou elektrického vodiča, ktorý sa uzatvára kontaktným uzlom. Je prívetivé, čitateľné a okamžite komunikuje zameranie na bývanie.

## Colors

Prírodná oravská smreková zeleň dodáva značke stabilitu a odlišuje ju od konkurencie, zatiaľ čo medená farba evokuje kvalitný medený vodič a domáce teplo.

- **Primary (`#16302B`):** Hlboká oravská smreková pre dôveru, nadpisy a tmavé varianty loga.
- **Secondary (`#4A5D57`):** Tlmená machová bridlica pre sekundárne popisy a technické poznámky.
- **Tertiary (`#B45309`):** Sýta meď pre hlavné akčné tlačidlá na svetlom podklade (WCAG AA kontrast s bielym písmom).
- **Accent Warm (`#F59E0B`):** Teplá iskra pre kontaktný uzol loga na tmavom smrekovom pozadí.
- **Neutral (`#F7F5F0`):** Teplý vápenec, mäkší a príjemnejší než sterilná biela.

```yaml
colors:
  primary: "#16302B"
  on-primary: "#FAF8F4"
  secondary: "#4A5D57"
  on-secondary: "#FFFFFF"
  tertiary: "#B45309"
  on-tertiary: "#FFFFFF"
  accent-warm: "#F59E0B"
  neutral: "#F7F5F0"
  on-neutral: "#182420"
  surface: "#FFFFFF"
  on-surface: "#182420"
  surface-tinted: "#EAE6DC"
```

## Typography

Písmo **Outfit** prináša ľudský, prístupný a zároveň pevný geometrický charakter pre logotyp a nadpisy. Dopĺňa ho **Inter** pre pohodlné čítanie postupov a **IBM Plex Mono** pre prehľadné sumy v cenníku.

```yaml
typography:
  headline-display:
    fontFamily: Outfit
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Outfit
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.3
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
  label-md:
    fontFamily: Outfit
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.01em
  mono-price:
    fontFamily: IBM Plex Mono
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
```

## Layout

Priestranné rozloženie s väčšími vnútornými okrajmi (`24px` – `32px`) dáva obsahu dýchať a pôsobí pokojným, uprataným dojmom ako čerstvo odovzdaný rozvádzač v novostavbe.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  xxl: 56px
```

## Elevation & Depth

Hierarchia sa opiera o jemné tonálne vrstvy: podklad z teplého vápenca (`#F7F5F0`), biele karty (`#FFFFFF`) a tónované informačné pruhy (`#EAE6DC`) bez agresívnych tieňov.

## Shapes

Mäkké, ale stabilné zaoblenie (`10px` a `18px`) odkazuje na zaoblený ohyb kvalitného vodiča a ľudský prístup bez zbytočnej prísnosti.

```yaml
rounded:
  sm: 8px
  md: 12px
  lg: 18px
  full: 9999px
```

## Motion & Micro-interaction

Plynulé a pokojné prechody (180 ms až 260 ms) podporujú dojem spoľahlivosti a istoty pri každej interakcii.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-in-out
  surface-enter:
    duration: 260ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Tón komunikácie:** Ľudský, pokojný a otvorený — hovorí jazykom majiteľa domu bez povýšeneckého žargónu.
- **Veľkosť písmen:** Prirodzená vetná kapitalizácia naprieč celým webom.
- **Terminológia:** Vysvetľovať úžitok („popísaný rozvádzač, v ktorom sa hneď vyznáte“, „revízia ku kolaudácii“).
- **Akčné tlačidlá:** Priateľská a jasná výzva („Zavolať elektrikárovi“, „Dohodnúť obhliadku domu“).

## Components

Komponenty definujú farebné kombinácie spĺňajúce WCAG AA a viažu paletu na reálne prvky rozhrania.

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
  logo-dark-banner:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.accent-warm}"
    typography: "{typography.headline-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  card-service:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.lg}"
    padding: 24px
  callout-orava:
    backgroundColor: "{colors.surface-tinted}"
    textColor: "{colors.on-surface}"
    typography: "{typography.body-md}"
    rounded: "{rounded.md}"
    padding: 16px
  badge-locality:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.mono-price}"
    rounded: "{rounded.full}"
    padding: 8px
  page-canvas:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-neutral}"
    typography: "{typography.body-md}"
    padding: 32px
```

## Do's and Don'ts

- Zachovávaj rovnomernú hrúbku línie v symbole domu a obvodu, aby značka pôsobila remeselne čisto.
- Na biele alebo vápencové pozadie používaj sýtu meď (`#B45309`), teplú iskru (`#F59E0B`) si nechaj pre tmavé smrekové plochy.
- Nepoužívaj studené neónové ani fialové odtiene, ktoré by narušili lokálny oravský charakter značky.
- Udržuj dostatočný vnútorný odstup v kartách prác, aby vynikli fotografie rozvádzačov.
