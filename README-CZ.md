# Elektro Studium 2.6 – skutečný plynulý swipe

## Co je opraveno
- Čtyři hlavní obrazovky jsou vykresleny jako sousední panely (předchozí / aktuální / následující).
- Při tahu prstem se celý pás posouvá přímo podle prstu a vedle aktuální sekce se současně odkrývá další sekce.
- Gesto lze začít i na prázdné černé ploše; vynechána jsou pouze vstupní pole a textová pole, aby šlo bezpečně psát.
- Krátké gesto se vrátí na původní sekci, dostatečně dlouhý tah nebo rychlý swipe přejde na sousední sekci.
- Na prvním a posledním panelu je pružný odpor; aplikace nepřechází za hranici navigace.
- Zachován původní klíč localStorage `elektro-studium-v1`, takže se nemažou místní témata, historie ani kartičky.
- Aktualizována offline cache na `elektro-studium-v8`.

## Nahrání na GitHub
1. Rozbal ZIP.
2. Otevři složku `ed23`.
3. Nahraj vše uvnitř této složky přímo do kořene repozitáře `studej` (vedle `index.html`).
4. Potvrď **Commit changes** a vyčkej na GitHub Pages.
5. Na iPhonu otevři web aplikace jednou v Safari a obnov stránku; potom aplikaci na ploše úplně zavři a znovu spusť.

**Nemaž data Safari ani lokální data aplikace.** Tím by se mohl smazat dosavadní studijní pokrok.
