# Osobní stránka – Jakub Gajdošík

Osobní webová stránka s úvodem, sekcemi O mně, Projekty, Dovednosti a Kontakt. Web je vytvořen v čistém HTML a CSS s důrazem na přístupnost podle WCAG 2.2 na úrovni AA, responzivitu a přizpůsobení uživatelským preferencím.

**Nasazená stránka:** https://ku8k0.github.io/osobni-stranka/

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| Šířka okna (`min-width`) | Navigace se na širších obrazovkách rozloží do řádku a sekce projektů do více sloupců, aby se na malých displejích neobjevoval vodorovný posuvník a na velkých obrazovkách byl prostor dobře využit. |
| Tmavý režim (`prefers-color-scheme: dark`) | Proměnné barev a nastavení posuvníků se přepnou na tmavé schéma, aby stránka v tmavém prostředí neoslňovala a zachovala dobrý kontrast. |
| Vyšší kontrast (`prefers-contrast: more`) | Zvýší se kontrast textu a prvků na nejvyšší úroveň, odkazy se podtrhnou, okraje se zvýrazní a odstraní se rušivé pozadí. |
| Omezený pohyb (`prefers-reduced-motion: reduce`) | Vypnou se animace karet, přechody a plynulé rolování, aby pohyb nevyvolával nevolnost nebo obtíže u citlivých uživatelů. |
| Omezená průhlednost (`prefers-reduced-transparency: reduce`) | Poloprůhledná pozadí karet a rozostření se nahradí plnou barvou pro lepší čitelnost. |
| Vynucené barvy (`forced-colors: active`) | Barvy textů, odkazů, okrajů i fokusu se řídí systémovými barvami, aby zůstaly dobře viditelné například ve vysokokontrastním režimu Windows. |

Kombinace `prefers-contrast: more` a `prefers-color-scheme: dark` přepne tmavé schéma na čistě černé pozadí s bílým textem a výrazným zvýrazněním odkazů pro zachování maximálního kontrastu.

## Přístupnost

Kompletní zpráva o přístupnosti, výsledky testů nástroji, seznam opravených nálezů a přehled kritérií WCAG 2.2 úrovně A a AA jsou v souboru [ACCESSIBILITY.md](ACCESSIBILITY.md).