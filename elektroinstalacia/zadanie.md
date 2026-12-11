# Elektroinštalácie na Orave

## 1. Cieľ webstránky
Predstaviť ponuku elektroinštalačných služieb na Orave a umožniť návštevníkovi rýchlo sa skontaktovať (telefonicky pri poruche alebo dohodnutím obhliadky).

## 2. Cieľová skupina a hlavná akcia
- **Cieľová skupina:** Bežný majiteľ domu alebo bytu na Orave, ktorý potrebuje opravu elektroinštalácie alebo novú elektroinštaláciu / rekonštrukciu.
- **Hlavná akcia:** Rýchle vyhľadanie kontaktu (telefón / e-mail) a základnej ponuky služieb s orientačným cenníkom.

## 3. Používateľské príbehy
- Ako majiteľ domu chcem vedieť, či a kedy mi môžete opraviť elektroinštaláciu.
- Ako majiteľ domu chcem vedieť, koľko približne stojí elektroinštalácia na celý dom a bežné úkony.
- Ako človek, ktorý má problém s elektrikou, chcem rýchlo zistiť kontakty a vedieť, kedy a kde ste k dispozícii.

## 4. Štruktúra stránky
1. **Hlavička s logom** (moderné jednoduché logo + navigácia na sekcie a rýchly kontakt)
2. **Hero sekcia** (jasný hlavný nadpis, krátky podnadpis a CTA tlačidlo *„Kontaktujte nás“* s odkazom na kontakty)
3. **Služby** (prehľad elektroinštalačných prác: opravy porúch, novostavby, rekonštrukcie, rozvádzače, revízie)
4. **Ukážka našich prác** (karty/galéria zrealizovaných zákaziek)
5. **CTA blok „Kontaktujte nás“** (výzva na telefonický alebo e-mailový kontakt)
6. **Cenník – orientačné ceny** (prehľad približných cien za vybrané práce a elektroinštaláciu domu)
7. **Kontakty + päta** (telefón, e-mail, pôsobnosť na Orave, pracovná doba / dostupnosť)

## 5. Čo v prvej verzii BUDE a NEBUDE
- **Bude (v1):**
  - Len statický, responzívny frontend (HTML/CSS/JS) prispôsobený aj pre mobily.
  - Moderná farebná paleta (napr. tmavá antracitová/bridlicová v kombinácii s moderným elektrickým akcentom a čistým svetlým pozadím) a jednoduché moderné SVG logo.
  - Realistické zástupné texty, ceny a ukážky prác (do dodania reálnych podkladov).
- **Nebude (až v ďalších verziách):**
  - Prihlasovanie používateľov ani administrácia.
  - Odosielací kontaktný formulár (v prvej verzii vedú všetky CTA tlačidlá priamo na sekciu Kontakty).

## 6. Inšpirácia
1. https://www.effecteam.sk/ – dizajn, moderné rozloženie a postupnosť sekcií.
2. https://www.elektroinstalacienitra.sk/ – štruktúra ponuky služieb a prezentácia pre zákazníkov.

## 7. Čo preberáme z analýzy iných webov
Na základe analýzy oravských a slovenských elektroinštalačných webov (`elektroviagroup.sk`, `elektroflow.sk`, `elektroorava.sk`, `elektrikarorava.sk`, `novaelektrika.sk`, `elektroinstalacienitra.sk`) do projektu cielene preberáme tieto overené prvky (pozri aj `positioning.md`):

- **Služby „pod jednou strechou“:** Jasne komunikovaný celý postup od obhliadky cez realizáciu až po odovzdanie revíznej správy (potrebnej ku kolaudácii a pre poisťovňu).
- **Konkrétna lokálna pôsobnosť na Orave:** Vymenovanie okresov *Dolný Kubín, Námestovo, Tvrdošín* a okolia spolu s jasnými podmienkami obhliadky, výjazdu a rýchlosťou reakcie.
- **Dôkaz odbornosti a kvality materiálu:** Uvedenie praktických skúseností, práce s overenými značkami elektromateriálu (napr. ABB, Schneider Electric, Schrack, Legrand) a dôraz na čisté, prehľadne popísané rozvádzače v ukážkach prác.
- **Transparentný orientačný cenník:** Rozdelenie na orientačné ceny bežných úkonov/porúch (napr. rozvádzač, revízia, zapojenie spotrebiča či zásuviek) a orientačné rozpätie pre celý byt alebo rodinný dom (namiesto nejasného *„cena dohodou“*).
- **Zrozumiteľný jazyk a okamžitý telefonický kontakt:** Popis služieb cez praktický prínos pre majiteľa domu/bytu bez zbytočného technického žargónu a viditeľný klikateľný telefón hneď v úvode aj v sekcii kontaktov.

## 8. Zvolený vizuálny smer a logo (Možnosť č. 3 – „Na Rovinu“)
Pre vizuálnu identitu značky bola zvolená **Možnosť č. 3: „Na Rovinu“ (`EL/ORAVA`)**, definovaná podľa špecifikácie v `design-smery/smer-3-na-rovinu.DESIGN.md`.

- **Koncept loga:** Minimalistická fázová priamka s ostrým elektrickým impulzom v technickom rámčeku – symbolizuje rýchly zásah, technickú presnosť a férovú komunikáciu *„na rovinu“*.
- **Farebná paleta:**
  - Primárna grafitová: `#111827` (text na svetlom podklade, tmavá hlavička)
  - Sekundárna oceľová sivá: `#4B5563`
  - Akcent na svetlom podklade (CTA, elektrický impulz): `#0369A1`
  - Akcent na tmavom podklade: `#38BDF8`
  - Pozadie a karty: `#F3F4F6` / `#FFFFFF`
- **Typografia:** `Space Grotesk` (nadpisy a logotyp), `DM Sans` (texty), `Space Mono` (orientačný cenník a technické štítky).
- **Súbory loga v priečinku `/img`:**
  - `img/logo-na-rovinu-light.svg` – verzia pre svetlý podklad (`#FFFFFF` / `#F3F4F6`)
  - `img/logo-na-rovinu-dark.svg` – inverzná verzia pre tmavý podklad (`#111827`)
