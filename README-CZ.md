# Elektro Studium – aktualizace 2.8

## Změny
- Stránky se už při přepnutí nenačítají znovu a neškubou. Všechny čtyři obrazovky jsou hotové vedle sebe a jen se plynule posouvají. Obsah se při posunu nepřekresluje a nic se nepodmění.
- Text v růžové bublině se při jejím pohybu plynule odbarvuje a vybarvuje. Písmeno může být vybarvené třeba z poloviny. Stránky, bublina i barva písmen se hýbou jednou společnou animací, takže jsou vždy přesně v souladu.
- Při pomalém tažení stránka přeskočí na tu stranu, ke které je blíž (víc než půlka šířky). Rychlý švih prstem přepne i při kratším tažení.
- Klepnutí na položku navigace teď stránky také plynule posune.
- Tažení můžeš chytit i uprostřed animace.
- Každá obrazovka se posouvá svisle samostatně a pamatuje si, kde jsi skončil/a.
- Opraveno: tlačítka Předchozí, Další, Umím a Ještě procvičit na obrazovce Kartičky nefungovala.
- Přidáno tlačítko Zpět u formulářů pro nové téma a novou kartičku.
- Service worker (cache `elektro-studium-v10`) si při otevření nejdřív stáhne nejnovější stránku, takže se nová verze nezasekne ve staré kopii. Bez internetu se použije uložená kopie.

## Nahrání
1. Rozbal ZIP.
2. Nahraj vše uvnitř složky `ed24` do kořene repozitáře `studej` (tam, kde je `index.html`), včetně složky `icons`.
3. Potvrď Commit changes.
4. Počkej na GitHub Pages a aplikaci úplně zavři a znovu otevři. Pokud se nezmění, otevři její adresu v Safari a obnov stránku.

Nemaž data Safari ani lokální data aplikace.
