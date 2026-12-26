# AGENTS.md – storkvisionart.github.io

> Stav: **pozastavená landing page** (audit 26. 12. 2026), jen minimální
> hygiena.

## Účel stránky

Statická stránka (`index.html`, GitHub Pages) existuje kvůli **schválení
Etsy Open API v3** pro aplikaci spravovanou v repozitáři `EtsyBrowser`:
popisuje účel aplikace, práci s daty, soukromí a kontakt pro recenzenty
Etsy. Není to marketingový web ani přihlašovací stránka – OAuth probíhá
v aplikaci, na stránce nesmí být tlačítko, které slibuje přihlášení.

## Co se bez důvodu nemění

- Sekce Compliance, Privacy Policy a Contact včetně e-mailu
  `hello@storkvision.art` (konzistentní na dvou místech stránky;
  ověření schránky a dalších kanálů StorkVisionArt je na vlastníkovi).
- Právní věta o ochranné známce Etsy v patičce.
- Tvrzení o stavu schválení API: z repozitáře se ověřit nedá, stránka
  proto žádný stav netvrdí. Po ověření v Etsy Developer Portal zapsat
  datum a stav do README (WEB-01).
- Žádné klíče ani tokeny do repozitáře; `.env` příklady v README jsou
  jen vzory bez hodnot.

## Úpravy

- Jedno souborové HTML, Tailwind a Lucide přes CDN, bez build kroku.
  Lokální náhled: `python3 -m http.server 8000`.
- Držet meta údaje (description, Open Graph, Twitter card), `lang="en"`,
  pořadí nadpisů a přístupnost (skip link, aria u navigace a ikon).
- Po změně ověřit nasazení přes workflow `deploy-pages.yml`.
