# Osobní stránka – Jakub Suchánsky

Přístupná osobní stránka (WCAG 2.2 AA) s podporou CSS media rules.

## Nasazená verze

- GitHub Pages: *TODO*

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `min-width` (`40em`, `60em`, `80em`) | Přeskupuje navigaci do řádku a karty do 2–3 sloupců, aby web fungoval bez vodorovného scrollu na každém displeji. |
| `prefers-color-scheme: dark` | Přepíná barvy i posuvníky do tmavého režimu, aby stránka neoslňovala. |
| `prefers-contrast: more` | Zvyšuje kontrast na AAA, zesiluje okraje, podtrhává odkazy a ruší přechody pro lepší čitelnost. |
| `prefers-color-scheme: dark` + `prefers-contrast: more` | Nastavuje tmavé pozadí s AAA kontrastem, aby se v kombinaci obou režimů stránka nepřepsala na světlou. |
| `prefers-reduced-motion: reduce` | Vypíná animace, přechody a plynulé rolování, aby pohyb nerušil citlivé uživatele. |
| `prefers-reduced-transparency: reduce` | Nahrazuje průhlednost a rozostření plnou barvou pro čitelnější text. |
| `forced-colors: active` | Přidává okraje prvků a fokus systémovými barvami, protože vlastní barvy a stíny v tomto režimu zmizí. |
