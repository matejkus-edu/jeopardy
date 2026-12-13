# Riskuj! (Jeopardy)

Hra ve stylu „Bereme Historii za 300“ pro promítání ve třídě. Skupiny se střídají, skóre se počítá samo.
Všechno běží v prohlížeči – nepotřebuje server, funguje na GitHub Pages i otevřená přímo z disku.

## Struktura

```
index.html        celá aplikace
fonts/            písma (Onest, Unbounded) – hra funguje i bez internetu
hry/
  seznam.json     seznam her, které se nabízejí v menu
  ukazka.txt      ukázková hra
```

## Zveřejnění na GitHub Pages

1. *Settings → Pages → Build and deployment → Source: Deploy from a branch*, větev `main`, složka `/ (root)` → *Save*.
2. Za minutu je hra na adrese `https://matejkus-edu.github.io/jeopardy/`.

## Vytváření her v aplikaci (Moje hry)

- **+ Nová hra** otevře editor ve tvaru tabule: sloupce = kategorie, řádky = částky. Do políček píšeš otázku
  a odpověď, volitelně odkaz na obrázek. Prázdná políčka na tabuli zůstanou prázdná.
- Částky jdou přepsat (sloupec vlevo), řádky i kategorie přidat, smazat a kategorie přesouvat šipkami.
- Políčko s otázkou bez odpovědi (nebo naopak) je orámované oranžově.
- **Uložit** (Ctrl+S) uloží hru do *Mých her*. **✎ Upravit** u ukázky nebo hry z webu vytvoří vlastní kopii.
- Moje hry jsou uložené **jen v tomto prohlížeči** na tomto počítači. Pro přenos na jiný počítač
  a jako zálohu použij *Exportovat všechny moje hry (.json)* a na druhém počítači *Importovat…*
  (smazání dat prohlížeče hry smaže).
- *Exportovat tuto hru (.txt)* uloží hru v textovém formátu – ten jde i nahrát do repozitáře (viz níže).
- *Vložit hru jako text* – sem jde vložit hra v textovém formátu (např. vygenerovaná AI).

## Hry nahrané v repozitáři (pro všechny počítače)

1. Do složky `hry/` přidej soubor, např. `dejepis-1-svetova.txt` (třeba exportovaný z aplikace).
2. Připiš ho do `hry/seznam.json`:

```json
[
  { "nazev": "Ukázka – všeobecný přehled", "soubor": "ukazka.txt" },
  { "nazev": "Dějepis – 1. světová válka", "soubor": "dejepis-1-svetova.txt" }
]
```

Hru jde otevřít i rovnou odkazem: `…/jeopardy/?hra=dejepis-1-svetova.txt`

## Formát hry (.txt)

```
# Název hry
hodnoty: 100, 200, 300, 400, 500

## Umění
Kdo namaloval Monu Lisu?
> Leonardo da Vinci
Co je na obrázku?
!https://adresa.cz/obrazek.jpg
> Slovanská epopej

## Historie
Ve kterém roce vzniklo Československo?
> 1918
```

- `# …` název hry, `## …` nová kategorie (sloupec)
- každý jiný řádek = otázka (pořadí v kategorii = řádek tabule: 1. otázka za 100, 2. za 200…)
- `> …` odpověď (víc řádků `>` = víc řádků odpovědi)
- `!adresa` obrázek k otázce (adresa obrázku na webu, nebo soubor nahraný do repozitáře, např. `!hry/obrazky/mucha.jpg`)
- `hodnoty:` nepovinné; bez nich 100, 200, 300…
- `-` na samostatném řádku = prázdné políčko
- řádky začínající `//` jsou poznámky a ignorují se
- počet kategorií i otázek je libovolný (kategorie nemusí mít stejný počet)

Funguje i JSON: `{"title": "...", "categories": [{"name": "...", "questions": [{"q": "...", "a": "...", "img": "..."}]}]}`

## Pravidla

- Otázku vybírá a jako první odpovídá skupina **na tahu**.
- Když odpoví špatně (✗) nebo neví (*Neví → další*), otázku automaticky **přebírá další skupina v pořadí**,
  pak další… dokud někdo neodpoví správně, nebo to nezkusí všichni (pak se ukáže odpověď).
- Za převzatou otázku jsou plné nebo poloviční body (volba v nastavení). Odečítá se jen skupině na tahu
  (lze vypnout); převzetí ani „neví“ body nestojí.
- Na tah pak jde další skupina v pořadí, nebo ta, která odpověděla správně (volba v nastavení).
- Převzetí jde v nastavení vypnout (*otázka končí*).

## Barvy

V nastavení (krok 3) jde vybrat barevné téma (volba se pamatuje):

- **Educanet** (výchozí) – tmavě modrá a barvy školy; sloupce se střídají žlutá / oranžová / tyrkysová
- **Vánoce** – jedlová zelená, červená a zlatá, jemné sněžení, stromeček, vločky na odehraných políčkách
- **Moře**, **Švestka**, **Klasická modrá**
- **Křída** – světlé, lepší do světlé třídy, kde tmavé barvy na projektoru blednou

## Ovládání při hře

| | |
|---|---|
| klik na políčko | otevře otázku |
| mezerník | ukáže odpověď |
| ✓ / klávesa 1–9 | skupina odpověděla správně (+body) |
| ✗ / Shift + 1–9 | skupina odpověděla špatně → otázku přebírá další skupina |
| Neví → další / N | skupina na řadě neví (bez ztráty bodů) → otázku přebírá další |
| Enter / Hotovo | připíše body, políčko zmizí, na tahu je další skupina |
| Esc / Zrušit | zavře otázku bez započítání (omylem otevřené políčko) |
| U nebo Ctrl+Z | vrátí poslední krok |
| F | celá obrazovka |
| klik na skupinu | změní, kdo je na tahu |
| najetí na skupinu → + / − | ruční úprava skóre |

Rozehraná hra se ukládá v prohlížeči – po obnovení stránky jde pokračovat.

## Tvorba otázek s AI

> Vytvoř kvíz pro 2. ročník gymnázia na téma ___. 5 kategorií po 5 otázkách, obtížnost stoupá od první
> k páté. Použij tento formát: `# Název`, `## Kategorie`, otázka na jednom řádku, odpověď na dalším řádku začínající `> `.
