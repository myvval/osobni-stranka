# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 (SEO 91 bez meta description) | 100 (SEO 100) |
| WAVE (Errors a Contrast Errors) | 0 Errors, 0 Contrast Errors, 1 Alert (Long alternative text) | 0 Errors, 0 Contrast Errors, 0 Alerts |
| Test klávesnicí | Fokus viditelný, chyběl `:focus` na skip-linku a `tabindex="-1"` na `<main>` | Celá stránka ovladatelná klávesnicí (`Tab`, `Shift+Tab`, `Enter`), skip link funguje, nikde se neuvízne |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Zástupný odkaz `TODO` (`mailto:TODO`) v kontaktu, chybějící obrázky s `alt` a slova bez diakritiky v navigaci (`Zajmy`) | Ruční audit HTML a WCAG 2.2 | `c3e5cf1` | 1.1.1, 2.4.4, 2.4.6 |
| Příliš dlouhý `alt` text u obrázku RoomSense (106 znaků – Alert „Long alternative text“) a prázdný řádek `<tr></tr>` v tabulce dovedností | WAVE, kontrola HTML / W3C | `b3b14f3` | 1.1.1, 1.3.1, 2.4.1 |
| Chybějící `:focus` na skip-linku, klikací plocha odkazu v kontaktu pod 24 px a buňky tabulky bez odsazení a okrajů | Ruční test klávesnicí a audit WCAG 2.2 | `0bb61b9` | 2.4.1, 2.5.8, 1.4.12 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Barevné proměnné v `:root` i posuvníky prohlížeče se přepnuly do tmavého schématu, text i odkazy zůstaly dobře čitelné. | Ano |
| prefers-contrast: more | Kontrast vzrostl na úroveň AAA, zesílily se okraje (`2px`) i fokus (`3px`), odkazy zůstaly podtržené a zmizely přechody za textem (`background-image: none`). | Ano |
| prefers-color-scheme: dark + prefers-contrast: more | Aktivovala se tmavá vysoce kontrastní paleta (černé pozadí, bílý text, jasně zelené odkazy AAA), tmavý režim se nepřepsal na světlý. | Ano |
| prefers-reduced-motion: reduce | Vypnula se vstupní animace karet, přechody na odkazech i plynulé rolování (`scroll-behavior: auto`). | Ano |
| prefers-reduced-transparency: reduce | Poloprůhledné pozadí karet a tabulky se nahradilo plnou barvou (`--bg-surface-solid`) a vypnulo se `backdrop-filter`. | Ano |
| forced-colors: active | Stránka použila systémové barvy (`CanvasText`, `ButtonBorder`, `LinkText`, `Highlight`), okraje karet, tabulky, navigace i fokus zůstaly jasně viditelné. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny tři obrázky v sekci Projekty a zájmy (`roomsense.jpg`, `plavani.jpg`, `posilovna.jpg`) mají výstižný, stručný atribut `alt` (`c3e5cf1`, `b3b14f3`). |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádný audio ani video obsah. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není předem nahrané video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není předem nahrané video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není žádné živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není předem nahrané video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantika (`header`, `nav`, `main`, `section`, `article`, `footer`, `h1`–`h3`, `table` s `caption` a `th[scope]`) je správná; prázdný řádek `<tr></tr>` byl odstraněn (`b3b14f3`). |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá vizuálnímu pořadí bez přerovnávání v CSS. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Stránka nepoužívá pokyny závislé jen na barvě, tvaru nebo poloze na obrazovce. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení se nezamyká na jednu orientaci, funguje na výšku i na šířku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není formulář ani vstupní pole. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou odlišené i podtržením, žádná informace nestojí pouze na barvě. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává žádný automatický zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Texty i odkazy mají ve světlém i tmavém režimu kontrast přes 7,5 : 1 (požadavek AA je 4,5 : 1). |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma i mezer jsou v relativních jednotkách (`rem`, `em`, `%`), text lze zvětšit na 200 % bez ztráty obsahu. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text na stránce je skutečný HTML text, nikoli obrázky textu. |
| 1.4.10 | Reflow | AA | Splněno | Mobile-first mřížka (`minmax(0, 1fr)`) a responzivní prvky fungují při šířce 320 px (zoom 400 %) bez vodorovného posouvání. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Rámečky karet, tabulky i `:focus-visible` mají kontrast přes 3,6 : 1 (požadavek AA je 3 : 1). |
| 1.4.12 | Text Spacing | AA | Splněno | Prvky nemají pevné výšky, takže při zvětšení `line-height`, `letter-spacing` a `word-spacing` se nic neořízne ani nepřekryje. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce nejsou vyskakovací tooltipy ani skrytý překryvný obsah při najetí. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky jsou nativní odkazy `<a>` ovladatelné klávesami `Tab`, `Shift+Tab` a `Enter`. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Na stránce nejsou modální okna ani skripty blokující fokus, klávesnicí se nikde neuvízne. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Žádný prvek se nepohybuje déle než 5 s; vstupní animace karet trvá 0,4 s a vypíná se přes `prefers-reduced-motion: reduce`. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádný blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Funkční skip link `<a class="skip-link" href="#obsah">` se styly `:focus` a `:focus-visible` vede na `<main id="obsah" tabindex="-1">` (`b3b14f3`, `0bb61b9`). |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný `<title>Jakub Suchánsky – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu kopíruje logické pořadí prvků v HTML (skip link → navigace → kontakt). |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy v navigaci i e-mail `jakubsuchansky@seznam.cz` v kontaktu dávají jasný smysl i mimo kontext (`c3e5cf1`). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web má pouze jednu stránku (nejedná se o sadu více stránek). |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy i navigace mají správnou českou diakritiku, popisují obsah sekcí a shodují se v pojmenování (`c3e5cf1`). |
| 2.4.7 | Focus Visible | AA | Splněno | Fokus je vždy zřetelně vidět díky `:focus-visible` (`outline: 2px solid`, `outline-offset: 2px`). |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá pevnou ani lepivou hlavičku (`position: fixed/sticky`), fokusovaný prvek není ničím zakrytý. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje vícedotyková ani složitá gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Nativní odkazy se aktivují až při uvolnění tlačítka myši (`click`). |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text všech odkazů se shoduje s jejich přístupným názvem. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Žádná funkce nevyžaduje pohyb nebo naklánění zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádná interakce vyžadující tažení (drag and drop). |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy mají výšku ~40 px a odkaz v kontaktu (`address a`) má `min-height: 24px` s odsazením, všechny klikací plochy splňují min. 24×24 px (`0bb61b9`). |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek dokumentu má nastaven jazyk `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Celý text je v češtině; názvy technologií (`Python`, `Java`, `Spring Boot`, `Docker`, `Git`) jsou vlastní jména s výjimkou dle WCAG 3.1.2. |
| 3.2.1 | On Focus | A | Splněno | Zaostření žádného prvku nespouští neočekávanou změnu kontextu ani přesměrování. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné formulářové prvky ani vstupní pole. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web tvoří pouze jedna stránka, nejedná se o sadu více stránek. |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web tvoří pouze jedna stránka a všechny prvky na ní jsou pojmenované jednotně. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Jednostránkový web neobsahuje mechanismus nápovědy opakující se napříč sadou stránek. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není formulář ani validace uživatelského vstupu. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce není formulář vyžadující uživatelský vstup. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není formulář ani návrhy oprav chyb vstupu. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka nezpracovává právní, finanční ani uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není vícekrokový proces ani opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používají se nativní sémantické prvky (`header`, `nav` s `aria-label`, `main`, `section` s `aria-labelledby`, `article`, `table`, `a`, `footer`) místo obecných `<div>`. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka dynamicky nemění obsah ani nezobrazuje stavové hlášky (`aria-live` není potřeba). |
