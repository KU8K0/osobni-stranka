# Osobní stránka – Jakub Gajdošík

Osobní webová stránka se sekcemi O mně, Projekty, Dovednosti a Kontakt. Je napsaná v čistém HTML a CSS, s důrazem na přístupnost (WCAG 2.2, úroveň AA) a na přizpůsobení nastavení uživatele.

**Nasazená stránka:** https://ku8k0.github.io/osobni-stranka/

## Media rules

| Pravidlo | Co se mění a proč |
|---|---|
| Šířka okna (`min-width`) | Navigace se na širším displeji přeskupí do řádku a projekty do dvou a tří sloupců, aby stránka využila místo a na mobilu nevznikl vodorovný posuvník. |
| Tmavý režim (`prefers-color-scheme: dark`) | Přepíšou se barvy proměnných na tmavé a přizpůsobí se posuvníky, aby stránka neoslepovala a text zůstal čitelný. |
| Vyšší kontrast (`prefers-contrast: more`) | Černobílý text, podtržené odkazy, výraznější okraje a pozadí bez přechodu, aby byl text dobře čitelný i pro slabozraké. |
| Omezený pohyb (`prefers-reduced-motion: reduce`) | Vypne se animace karet, plynulé rolování a přechody odkazů, protože pohyb může některým lidem způsobovat nevolnost. |
| Omezená průhlednost (`prefers-reduced-transparency: reduce`) | Poloprůhledné karty s rozostřením se nahradí plnou barvou pro lepší čitelnost. |
| Vynucené barvy (`forced-colors: active`) | Okraje karet, tabulky a fokus se kreslí systémovými barvami, aby byly vidět i ve vysokokontrastním režimu Windows. |

Kombinace `prefers-contrast: more` a `prefers-color-scheme: dark` používá černé pozadí s bílým textem, aby byl v tmavém režimu zachován nejvyšší kontrast.

## Přístupnost

Zpráva o přístupnosti s tabulkou kritérií WCAG 2.2 je v souboru [ACCESSIBILITY.md](ACCESSIBILITY.md).