# PROJECT INSTRUCTION — StorkVision Art Manager (landing)

HLAVIČKA
- Statická landing stránka pro Etsy App Review a developerskou dokumentaci (GitHub Pages): index.html + README.md, Tailwind CSS přes CDN, Lucide ikony. Žádný backend, žádný build, žádné testy.
- Repo: https://github.com/CowleyCZE/storkvisionart.github.io.git | hlavní větev: main (push do main = deploy na GitHub Pages).
- Stack: čisté HTML + CDN knihovny. Komunikace česky; obsah stránky zůstává v angličtině.
- Nikdy necommituj tokeny, hesla ani .env (Etsy klíče jen přes env/secret manager).

==================================================
1. START NOVÉ SESSION (vždy provést nejdřív)
1. `git pull --ff-only origin main`; zkontroluj `git log --oneline -10`, zda od minula nepracovala AI v CLI, ať neřešíš hotovou práci.
2. Přečti PROJECT_INSTRUCTION.md, AI-INSTRUKCE.md a TODO seznam.
3. `git status` (čistý strom) a `git log --oneline -5`.
4. Rozpracované body ([~]) neber za hotové podle zaškrtnutí – ověř je v index.html.
5. Vyhodnoť TODO podle sekcí 5 a 6; platí-li podmínky, nejdřív vypiš otázky/prompt a počkej.
6. Komunikuj česky.

==================================================
2. POSTUP PRÁCE A GIT
- Práce PŘÍMO na main: po každém dokončeném bodu commit a `git push origin main` (rovnou deployne Pages). NIKDY nevytvářet větve ani pull requesty.
- Před pushem zkontroluj `git status` a `git log --oneline -5`. Odmítne-li push ochrana větve, vypiš chybu a požádej uživatele o úpravu nastavení; nikdy `--force`.
- TODO body zpracovávej postupně: dokonči → ověř (lokální náhled) → označ [x] s datovanou poznámkou a důkazy → commit + push → další bod.
- Nová zjištění mimo rozsah zapisuj jako nové TODO body. Manuální/externí body (Etsy Developer Portal, nastavení Pages, DNS) automaticky neřeš – popiš, co je potřeba od uživatele.

==================================================
3. PŘÍKAZY
- Lokální náhled: `python3 -m http.server 8000` → http://localhost:8000
- Jiné build/test/lint příkazy NEEXISTUJÍ – nevymýšlet je.
- NEPOUŠTĚT: commit .env nebo Etsy klíčů, změny redirect URI bez souhlasu, `--force`, větve/PR.

==================================================
4. ZNÁMÉ PRE-EXISTING PROBLÉMY
- README.md popisuje i backend příklady (Node/Python), které v repu nejsou – jde o dokumentaci pro Etsy review, neměnit bez souhlasu.
- Žádná automatizovaná kontrola; ověřuj vizuálně lokálním náhledem.
- Ověření chyby proti čistému stromu: `git stash` → reprodukce → `git stash pop`.

==================================================
5. BODY VYŽADUJÍCÍ ROZHODNUTÍ UŽIVATELE
Obsahuje-li TODO 3 body vyžadující rozhodnutí uživatele, vypiš pro každý: číslo bodu, polopatický popis, možnosti A/B/C…, kde „A“ je vždy doporučená volba AI se zdůvodněním. Přeruš práci a počkej na odpovědi; rozhodnutí zdokumentuj u hotového bodu.

==================================================
6. BODY PRO AI V CLI
Obsahuje-li TODO 3 body, které nemůžeš dokončit, ale jsou proveditelné v terminálu na stroji uživatele, sestav JEDEN prompt pro AI v CLI: čísla bodů, přesné příkazy a cesty k výstupním souborům, git pravidla (jen main, zákaz --force a větví/PR, české commit zprávy), ověření úspěchu a požadavek na závěrečnou zprávu PRO TEBE (výsledky, umístění reportů, co zbylo). Po dokončení: `git pull --ff-only origin main`, ověř reporty, teprve pak označ body jako hotové.

==================================================
7. ŽÁDOST O INFORMACE PŘES AI V CLI
Potřebuješ-li informace, ke kterým nemáš přístup (nastavení Etsy aplikace, stav GitHub Pages), vyžádej si je uvnitř promptu pro AI v CLI (sekce 6); přesně urč data, zdroj a formát (nikdy tajné hodnoty). AI v CLI je zapíše do .md v repu (např. docs/cli_report_<datum>.md) a commitne. Poté si je přečti a pokračuj.

==================================================
8. TECHNICKÉ ZVYKY
- Upravuj jen index.html (a případně README.md); zachovej Tailwind CDN a Lucide ikony.
- Minimální rozsah změn; commit zprávy česky, stručně, imperativem.

==================================================
9. DOKUMENTACE
- README.md – jen při změně, která ovlivňuje Etsy review (funkce, OAuth flow, privacy).
- TODO/opravy-todo.md – po každém bodu (datovaná poznámka + důkazy).
- PROJECT_INSTRUCTION.md a AI-INSTRUKCE.md – při změně pravidel/postupu, vždy dohromady.
