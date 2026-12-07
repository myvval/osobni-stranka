# Osobní stránka – Jakub Suchánsky

Přístupná osobní webová stránka vytvořená podle standardu WCAG 2.2 (úroveň AA) s podporou CSS media rules pro různá uživatelská nastavení systému.

## Nasazená verze

- GitHub Pages: [https://myvval.github.io/osobni-stranka/](https://myvval.github.io/osobni-stranka/)
- Zpráva o přístupnosti: [ACCESSIBILITY.md](ACCESSIBILITY.md)

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `@media (min-width: 40em / 60em / 80em)` | Přeskupuje navigaci ze sloupce do řádku a rozšiřuje karty projektů do 2 až 3 sloupců, aby rozvržení fungovalo bez vodorovného posuvníku od mobilu po široký monitor. |
| `@media (prefers-color-scheme: dark)` | Přepíná CSS proměnné v `:root` i posuvníky prohlížeče (`color-scheme`) do tmavého schématu s dostatečným kontrastem, aby stránka neoslňovala uživatele v tmavém režimu. |
| `@media (prefers-contrast: more)` | Zvyšuje kontrast textů na úroveň WCAG AAA, zesiluje okraje i fokus, podtrhává odkazy a odstraňuje přechody za textem, aby byl obsah co nejčitelnější pro slabozraké uživatele. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | Kombinuje tmavé pozadí s čistě bílým textem a jasnými odkazy na úrovni AAA, aby vyšší kontrast v tmavém režimu nepřepsal stránku zpět do světlé verze. |
| `@media (prefers-reduced-motion: reduce)` | Vypíná animaci karet, přechody odkazů a plynulé rolování (`scroll-behavior: auto`), aby pohyb na stránce nezpůsoboval nevolnost nebo rušení uživatelům citlivým na animace. |
| `@media (prefers-reduced-transparency: reduce)` | Nahrazuje poloprůhledné pozadí karet a tabulky plnou barvou a ruší rozostření (`backdrop-filter: none`), aby zůstala zachována čitelnost bez rušivého prosvítání pozadí. |
| `@media (forced-colors: active)` | Přidává zřetelné okraje karet, tabulky, hlavičky, tlačítek a fokusu pomocí systémových barev (`CanvasText`, `ButtonBorder`, `LinkText`, `Highlight`), protože stíny a vlastní barvy ve vysokém kontrastu Windows zmizí. |
