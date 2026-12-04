# Zpráva o přístupnosti

Zpráva shrnuje výsledky automatických a ručních kontrol osobní stránky. Nálezy jsou uvedeny spolu s hashem commitu, který je opravil.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Neprovedeno | 20/20 (desktop) |
| WAVE (Errors a Contrast Errors) | Neprovedeno | 0 Errors, 0 Contrast Errors, 0 Alerts |
| W3C HTML validátor | Neprovedeno | 0 chyb, 0 upozornění |
| Test klávesnicí | Neprovedeno | Fokus viditelný, skip link funguje, bez pasti; ověřeno při 200 % a 400 % |
| Čtečka obrazovky | Neprovedeno | Úvod a tabulka byly srozumitelné ve Windows Předčítání |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Při vyšším kontrastu nebyly okraje a fokus zvlášť zvýrazněné. | Kontrola původního CSS a emulace `prefers-contrast: more` | `c83b76d` | 1.4.11 |
| Při nastavení omezeného pohybu se nevypínal přechod odkazů ani plynulé rolování. | Kontrola původního CSS a emulace `prefers-reduced-motion: reduce` | `c80bb96` | 2.3.3 (AAA) |
| Ve vynucených barvách nebyly výslovně použity systémové barvy pro okraje a fokus. | Kontrola původního CSS a emulace `forced-colors: active` | `839cd66` | 1.4.11 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| Šířka okna | Při 320, 640, 960 a 1280 px se rozvržení přeskupí a stránka se vejde. | Ano |
| prefers-color-scheme: dark | Tmavá paleta zachová čitelný text, odkazy i fokus. | Ano |
| prefers-contrast: more | Zesílí okraje, fokus a podtržení odkazů; funguje také spolu s tmavým režimem. | Ano |
| prefers-reduced-motion: reduce | Přechody a animace se vypnou a rolování je okamžité. | Ano |
| prefers-reduced-transparency: reduce | Karty mají plné pozadí a bez rozostření. | Ano |
| forced-colors: active | Systémové barvy zachovají okraje, odkazy a fokus. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria je uveden stav a stručné zdůvodnění nebo popis ověřeného prvku stránky.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Profilová fotka i všechny tři ilustrace mají výstižný alternativní text. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje zvukové ani videozáznamy. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živý zvuk ani video. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Stránka používá sémantické sekce a nadpisy; tabulka má popisek a záhlaví s atributy scope. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí obsahu v HTML odpovídá jeho logickému pořadí při čtení. |
| 1.3.3 | Sensory Characteristics | A | Nevztahuje se | Stránka neobsahuje pokyny závislé pouze na tvaru, barvě nebo umístění. |
| 1.3.4 | Orientation | AA | Splněno | Stránka neomezuje orientaci zařízení a rozvržení se přizpůsobuje šířce okna. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje vstupní pole pro osobní údaje. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené; žádná informace není vyjádřena pouze barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | WAVE hlásí 0 Contrast Errors; čitelnost textu byla ověřena ve světlém i tmavém režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Při přiblížení na 200 % a 400 % zůstává obsah čitelný a použitelný. |
| 1.4.5 | Images of Text | AA | Splněno | Ilustrace neobsahují text; text stránky je skutečný HTML text. |
| 1.4.10 | Reflow | AA | Splněno | Při šířce 320 px a při přiblížení na 400 % se obsah vejde bez vodorovného posouvání stránky. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Fokus a okraje karet jsou viditelné; WAVE nehlásí kontrastní chyby. |
| 1.4.12 | Text Spacing | AA | Splněno | Po dočasném zvětšení řádkování a rozestupů text nezmizel ani se nepřekrýval. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí ani zaostření se nezobrazuje ani nemizí žádný další obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy lze ovládat klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Při průchodu Tabem a Shift+Tabem se lze volně pohybovat a nikde se neuvízne. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá klávesové zkratky tvořené jedním znakem. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka neobsahuje časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje automaticky se pohybující ani aktualizovaný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Odkaz „Přejít na obsah“ přeskočí navigaci na hlavní obsah. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má titulek „Filip Dalík – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá pořadí odkazů a obsahu v HTML. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkazy na projekty i navigační odkazy mají srozumitelný text. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web obsahuje pouze jednu stránku. |
| 2.4.6 | Headings and Labels | AA | Splněno | Stránka má jeden nadpis h1 a popisné nadpisy sekcí. |
| 2.4.7 | Focus Visible | AA | Splněno | Fokus klávesnice má viditelný obrys. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá pevně ukotvené prvky, které by mohly fokus zakrýt. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání stránky nevyžaduje vícedotyková ani složitá gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Nativní odkazy se aktivují kliknutím; stisk lze před uvolněním zrušit. |
| 2.5.3 | Label in Name | A | Splněno | Přístupné názvy odkazů odpovídají jejich viditelnému textu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Funkce stránky se neovládají pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje funkce ovládané přetahováním. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy navigace mají dostatečnou výšku a textové odkazy jsou běžné inline odkazy. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element HTML má nastaveno `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Stránka neobsahuje celé úseky textu v jiném jazyce; názvy technologií a značek nejsou samostatnými jazykovými pasážemi. |
| 3.2.1 | On Focus | A | Splněno | Zaostření odkazu nemění kontext ani nespouští neočekávanou akci. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje vstupní pole ani jiné ovládací prvky měnící obsah po zadání. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web obsahuje pouze jednu stránku. |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web obsahuje pouze jednu stránku a neopakuje ovládací prvky napříč stránkami. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka nemá mechanismus nápovědy, který by se opakoval na více stránkách. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formulář ani pole, která by mohla vytvořit chybu zadání. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje formuláře ani ovládací prvky vyžadující pokyny. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formulář, který by mohl vracet chyby zadání. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani jiné datové transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje procesy, při kterých by uživatel opakovaně zadával údaje. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Odkazy používají nativní prvky `<a>` s viditelným textem; tabulka má sémantické záhlaví. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka neobsahuje stavové zprávy ani dynamicky oznamovaný obsah. |
