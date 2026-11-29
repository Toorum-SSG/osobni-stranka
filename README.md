# Osobní stránka – Samuel Svoboda

Jednostránková osobní stránka studenta Střední průmyslové školy elektrotechnické v Ječné. Obsahuje sekce O mně, Projekty, Dovednosti a Kontakt. Stránka je přístupná podle WCAG 2.2 na úrovni AA, responzivní (mobile first) a přizpůsobuje se nastavení uživatele (tmavý režim, vyšší kontrast, omezený pohyb a průhlednost, vynucené barvy).

## Nasazená verze

https://toorum-ssg.github.io/osobni-stranka/

Stránka se na GitHub Pages nasazuje automaticky pomocí GitHub Actions po každém pushi do větve `main`.

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| Šířka okna | Navigace se na úzkém displeji skládá pod sebe a karty se řadí do 1, 2 nebo 3 sloupců, aby se nikde neobjevil vodorovný posuvník. |
| prefers-color-scheme: dark | Stránka dostane tmavé pozadí a světlý text, aby neoslňovala uživatele, kteří mají tmavý režim. |
| prefers-contrast: more | Text je černý na bílém, okraje silnější a odkazy podtržené, aby byl obsah dobře čitelný. |
| prefers-reduced-motion: reduce | Vypínají se animace karet, přechody a plynulé rolování, protože pohyb může někomu dělat potíže. |
| prefers-reduced-transparency: reduce | Poloprůhledná pozadí a rozostření se nahradí plnou barvou, aby byl text čitelnější. |
| forced-colors: active | Okraje a fokus používají systémové barvy, aby byly prvky vidět ve vysokokontrastním režimu Windows. |
| tmavý režim + vyšší kontrast | Při současném zapnutí obou nastavení je stránka černobílá s výraznými okraji a žlutým fokusem. |

## Přístupnost

Podrobná zpráva včetně tabulky všech kritérií WCAG 2.2 úrovně A a AA je v souboru [ACCESSIBILITY.md](ACCESSIBILITY.md).

## Struktura projektu

```
index.html                    hlavní stránka
css/style.css                 styly a media rules
img/                          obrázky
ACCESSIBILITY.md              zpráva o přístupnosti
.github/workflows/pages.yml   nasazení na GitHub Pages
```
