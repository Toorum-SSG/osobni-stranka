# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | `100` | `100` |
| WAVE (Errors a Contrast Errors) | `0, 0` | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Fokus byl vidět, ale odkaz na telefon nic neotevřel | Celá stránka ovladatelná klávesnicí, fokus vždy viditelný, žádná past |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Odkaz na telefon měl chybné schéma `telto:` místo `tel:` | Ruční test odkazů a klávesnicí | `5d0ff67` | 2.4.4 |
| Alternativní texty „ilustrační obrázek“ a „profilova fotka“ nic nevypovídají | Ruční kontrola, WAVE | `b09bde9` | 1.1.1 |
| Příliš světlá barva odkazů (`--link`) po cvičném konfliktu | WAVE (Contrast Errors), Lighthouse | `92ed381` | 1.4.3 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Tmavé pozadí, světlý text, tmavé posuvníky, kontrast v pořádku | Ano |
| prefers-contrast: more | Černý text na bílém, silné okraje, podtržené odkazy, zmizel gradient na pozadí | Ano |
| prefers-reduced-motion: reduce | Karty se nehýbou, rolování je okamžité, odkazy se při najetí nehýbou | Ano |
| prefers-reduced-transparency: reduce | Karty mají plné pozadí bez rozostření | Ano |
| forced-colors: active | Viditelné okraje karet a odkazů, fokus v systémové barvě | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny obrázky mají popisný `alt`, žádné dekorativní obrázky ani ikony nejsou. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce nejsou živé přenosy. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není video. |
| 1.3.1 | Info and Relationships | A | Splněno | Sémantické prvky `header`, `nav`, `main`, `section`, `article`, `address`, `footer`; tabulka má `caption` a `th scope`; nadpisy h1 až h3 jdou po sobě. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v HTML odpovídá vizuálnímu pořadí, CSS grid pořadí nemění. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádný pokyn nespoléhá na tvar, barvu ani umístění. |
| 1.3.4 | Orientation | AA | Splněno | Orientace displeje není nijak omezena. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není žádný formulář. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy v textu jsou podtržené, odkazy v navigaci mají okraj, informace není předávána jen barvou. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Světlé schéma: odkazy `#0b57d0` na bílé mají asi 6,5:1; tmavé schéma: `#8ab4f8` na tmavém pozadí přes 9:1. Ověřeno WAVE. |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti jsou v `rem` a `em`, při 200 % nic nezmizí ani se nepřekrývá. |
| 1.4.5 | Images of Text | AA | Splněno | Veškerý text je skutečný text, obrázky jsou jen fotografie a náhledy projektů. |
| 1.4.10 | Reflow | AA | Splněno | Mobile first rozvržení, při šířce 320 px a zoomu 400 % není vodorovný posuvník. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet a odkazů (`#6b7280` na bílé) a obrys fokusu mají kontrast alespoň 3:1. |
| 1.4.12 | Text Spacing | AA | Splněno | Nikde nejsou pevné výšky; po přepsání `line-height`, `letter-spacing` a `word-spacing` v DevTools nic nezmizelo ani se nepřekrývá. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí ani zaostření se nezobrazuje žádný další obsah, jen se mění styl odkazu. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny ovládací prvky jsou nativní odkazy, celá stránka je ovladatelná klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Prošlo se celou stránkou Tabem a Shift+Tabem, nikde fokus neuvízl. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá žádné klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá žádné časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Jediná animace je jednorázový náběh karet (0,6 s), nic se nehýbe samo a při `prefers-reduced-motion` se animace vypíná. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Nic na stránce nebliká. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je odkaz „Přejít na obsah“, který se zobrazí při fokusu. |
| 2.4.2 | Page Titled | A | Splněno | `<title>Samuel Svoboda – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá pořadí prvků v HTML. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů jsou srozumitelné (O mně, Projekty, e-mail, telefon), odkaz na telefon používá správné `tel:`. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web je jediná stránka, kritérium se týká sad stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy a popisky vystihují obsah sekcí. |
| 2.4.7 | Focus Visible | AA | Splněno | `:focus-visible` má 3px obrys s dostatečným kontrastem. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Hlavička není pevně ukotvená (není `sticky`), nic nezakrývá prvek se zaostřením; `scroll-padding-top` je nastaven. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje žádná vícedotyková ani dráhová gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Používají se nativní odkazy, které se aktivují až při uvolnění tlačítka. |
| 2.5.3 | Label in Name | A | Splněno | Přístupný název odkazů se shoduje s viditelným textem, žádné `aria-label`. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Ovládání pohybem zařízení stránka nepoužívá. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není nic, co by se ovládalo tažením. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají `min-height: 2.75rem`; odkazy v textu (e-mail, telefon) jsou vložené do věty, na ně se výjimka vztahuje. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Splněno | Celý text je česky, názvy projektů (Pixel Paint, Island Escape) jsou vlastní jména. |
| 3.2.1 | On Focus | A | Splněno | Zaostření nevyvolá žádnou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné vstupní prvky. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web je jediná stránka, nemá s čím být navigace nekonzistentní. |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web je jediná stránka. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neposkytuje žádnou nápovědu ani podporu. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá žádná právní, finanční ani uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nevyžaduje zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Na stránce není žádné přihlášení. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Používají se jen nativní prvky; `nav` má `aria-label`, sekce mají `aria-labelledby`. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na stránce se nic samo nemění a nevznikají stavové zprávy. |
