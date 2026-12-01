# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Ověřeno průběžně během úprav | Desktop 100, Mobile 100 |
| WAVE (Errors a Contrast Errors) | Ověřeno v rozšíření WAVE | 0 Errors, 0 Contrast Errors (pouze jedno upozornění na odkaz) |
| Test klávesnicí | Ověřeno přes Tab, Shift+Tab a Enter | Viditelný fokus, funkční skip link, bez klávesnicové pasti |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Redundantní odkaz na stejný GitHub profil v sekci Projekty | WAVE / kontrola odkazů | `e7304dd` | 2.4.4 |
| Obecný alternativní text u úvodní fotografie | Ruční kontrola atributů `alt` | `2bebf92` | 1.1.1 |
| Přejmenování konkrétních souborů v `img/` a úprava cest v `index.html` | Kontrola složky `img/` a cest v HTML | `6672bf2` | 1.1.1 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé schéma, světlý text, přizpůsobené proměnné a posuvníky | Ano |
| prefers-contrast: more | Vyšší kontrast, podtržené odkazy, výrazné okraje, bez přechodu na pozadí | Ano |
| prefers-reduced-motion: reduce | Vypnutá animace karet, plynulé rolování a přechody | Ano |
| prefers-reduced-transparency: reduce | Plné pozadí karet bez rozostření | Ano |
| forced-colors: active | Systémové barvy pro text, odkazy, okraje i fokus | Ano |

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
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky ve složce `img/` mají v `index.html` vyplněný výstižný atribut `alt`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádné předem nahrané audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není předem nahrané video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video vyžadující zvukový popis nebo alternativu. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není předem nahrané video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické prvky (`header`, `nav`, `main`, `section`, `article`, `address`, `footer`), nadpisy `h1`–`h3` a tabulka s `caption` a `th` (`scope`). |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá logickému čtení shora dolů. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Popisy nespoléhají pouze na tvar, polohu nebo barvu. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení funguje na výšku i na šířku bez uzamčení orientace. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulářová pole pro zadávání osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Informace nejsou předávány pouze barvou; v režimu vyššího kontrastu mají odkazy podtržení a prvky výrazné okraje. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává žádný automatický zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text a odkazy mají dostatečný kontrast ve světlém i tmavém režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti písma a rozvržení používají relativní jednotky (`rem`, `em`) a text lze zvětšit bez ztráty obsahu. |
| 1.4.5 | Images of Text | AA | Splněno | Místo obrázků s textem je použit živý text v HTML. |
| 1.4.10 | Reflow | AA | Splněno | Při přiblížení na 400 % a úzkém zobrazení se obsah přizpůsobí bez vodorovného posuvníku. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Ohraničení, oddělovače a vizuální indikátory mají dostatečný kontrast. |
| 1.4.12 | Text Spacing | AA | Splněno | Při úpravě řádkování, rozestupů písmen a slov v DevTools nedochází k ořezávání ani překrývání textu. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Stránka nezobrazuje dodatečný vyskakovací obsah při najetí kurzorem nebo zaostření. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky jsou ovladatelné klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při procházení klávesnicí (`Tab` / `Shift+Tab`) nikde nevzniká klávesnicová past. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce nejsou žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky běžící, blikající nebo posouvající se obsah vyžadující pozastavení. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádné záblesky. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je odkaz „Přejít na obsah“ (`.skip-link`) a sémantické landmarky. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný prvek `<title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí zaostření odpovídá logickému pořadí obsahu. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů jasně určují cíl v kontextu stránky. |
| 2.4.5 | Multiple Ways | AA | Splněno | K orientaci slouží hlavní navigace na sekce i posouvání stránkou. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy (`h1`–`h3`) výstižně popisují obsah sekcí a karet. |
| 2.4.7 | Focus Visible | AA | Splněno | Aktivní prvek má viditelný obrys přes `:focus-visible`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá fixní ani překrývající prvky, které by zakryly zaostřený prvek. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje složitá vícedotyková gesta ani tahání po dráze. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy se aktivují standardním kliknutím/uvolněním bez nechtěného spuštění. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá jejich přístupnému názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Funkce stránky nejsou ovládány pohybem nebo naklápěním zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka nevyžaduje přetahování ukazatelem. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy a prvky mají dostatečnou klikací plochu a rozestupy. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek má nastaven atribut `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Stránka je v češtině a neobsahuje souvislé cizojazyčné pasáže vyžadující změnu `lang`. |
| 3.2.1 | On Focus | A | Splněno | Zaostření prvku nezpůsobuje neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá vstupní pole ani ovládací prvky měnící stav při zadávání. |
| 3.2.3 | Consistent Navigation | AA | Splněno | Hlavní navigace je na stránce jednotná a na stejném místě. |
| 3.2.4 | Consistent Identification | AA | Splněno | Prvky se stejným účelem jsou označeny konzistentně. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nemá nápovědu ani opakující se kontaktní/podpůrný prvek napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formuláře ani zadávání dat s chybovými hlášeními. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nemá formulářová pole vyžadující popisky nebo návody k vyplnění. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formulář s validací a návrhy oprav. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani datové transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nemá vícestupňový proces s opakovaným zadáváním údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlašování ani ověřování identity. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity standardní sémantické prvky HTML se správnou rolí a názvem. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje dynamické stavové zprávy bez změny fokusu. |