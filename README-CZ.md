# Elektro Studium – aktualizace 2.9

## Změny
- Hlášky (např. „Téma uloženo.“, chyby) jsou vždy uprostřed pod horní navigací, zobrazí se plynule a po 5 sekundách samy zmizí.
- Hlášky mají vzhled jako pohyblivá bublina: průsvitná barevná výplň, tenký okraj a stejné zaoblení. Zelená zůstala, červená má stejnou sytost a jas jako zelená.
- Všechna tlačítka (hlavní, vedlejší, červená „Smazat“, „Ukončit“, hodnocení, „Zpět“) mají styl bubliny.
- Tlačítko „Přidat téma“ je bez plusu, v malém rámečku ve stylu bubliny. Stejně je upraveno „Přidat kartičku“.
- Při zadávání nového tématu se pod polem Kategorie zobrazují už vytvořené kategorie. Klepnutím se doplní do pole a napsaný název ani poznámky se nesmažou. Při psaní se odpovídající kategorie zvýrazní.
- Kategorie se při ukládání spojují bez ohledu na velikost písmen (např. „měření“ a „Měření“ je jedna kategorie).
- Service worker používá cache `elektro-studium-v11`.

## Nahrání
1. Rozbal ZIP.
2. Nahraj vše uvnitř složky `ed25` do kořene repozitáře `studej` (tam, kde je `index.html`), včetně složky `icons`.
3. Potvrď Commit changes.
4. Počkej na GitHub Pages a aplikaci úplně zavři a znovu otevři. Pokud se nezmění, otevři její adresu v Safari a obnov stránku.

Nemaž data Safari ani lokální data aplikace.
