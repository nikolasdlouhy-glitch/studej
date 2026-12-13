# Elektro Studium 2.4 – plynulé ovládání a iPhone

## Změny
- Přejetí prstem nyní plynule posouvá obsah podle pohybu prstu. Po puštění se zobrazí sousední sekce (Studium → Kartičky → Statistiky → Nastavení).
- Při tahu na krajní sekci se obsah jen pružně vrátí zpět.
- Horní navigace má větší horní odsazení, aby byla níže mimo problematickou oblast displeje iPhonu 11.
- Aktualizována offline cache na verzi v6.
- Zachována původní data a ostatní funkce verze 2.3.

## Upozornění k notifikacím
GitHub Pages je pouze statický hosting. Spolehlivé push notifikace na iPhonu/iPadu, když je aplikace zavřená, vyžadují push službu a její serverové přihlašovací údaje (VAPID / poskytovatel push). Samotný HTML/JS soubor nedokáže naplánovat systémová upozornění na později. Tato verze proto notifikace nepředstírá ani nezobrazuje falešné potvrzení.

## Nahrání
1. Rozbal ZIP.
2. Nahraj vše uvnitř tohoto balíčku přímo do kořene repozitáře `studej` (tam, kde je `index.html`).
3. Potvrď Commit changes a počkej na GitHub Pages.
4. Na iPhonu otevři web aplikace v Safari a obnov stránku, potom aplikaci úplně zavři a znovu spusť.

Data aplikace jsou uložena v místním úložišti; nemaž data Safari ani aplikace.
