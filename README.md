# Naša Dovolenka – statická stránka (zadarmo)

Toto je moderná, statická stránka pre plánovanie dovoleniek partie (cca 10 ľudí). Beží zadarmo na **GitHub Pages** alebo **Netlify** a nepotrebuje backend.

## Funkcie
- Meniteľné **pozadie** (URL alebo lokálny súbor – uloží sa len vo vašom prehliadači)
- **Odpočítavanie** do odchodu
- **Rotácia** „kto vyberá“ podľa zoznamu mien a začiatočného roku
- **Kalendár** (vložený Google Calendar – cez embed)
- **Hlasovanie** (Google Forms / Tally – embed)
- **Rozpočet** (lokálna kalkulačka + vyrovnanie) alebo **Google Sheets** (embed)
- **Úlohy** (jednoduchý Kanban – lokálne uložené)
- **Fotky & videá** (ročné albumy – embed/URL)
- **Príbehy** (Google Doc – embed) + lokálne poznámky
- **Chat** (Chatango / Tawk.to – embed)
- **Mapa & Počasie** (embedy)

## Nasadenie na Netlify
1. Prihlás sa na Netlify → **Add new site → Deploy manually**.
2. Pretiahni **celý priečinok** alebo **ZIP** s týmto projektom (musí obsahovať `index.html` v koreňi).
3. Hotovo – dostaneš verejný link.

## Nasadenie na GitHub Pages (odporúčané)
1. Na GitHube klikni **New repository** (napr. `dovolenka`).
2. Nahraj `index.html` a `app.js` do rootu repa a commitni.
3. V repo: **Settings → Pages → Deploy from branch**, vyber `main` a root.
4. Dostaneš URL `https://<tvoje-uzivatelske-meno>.github.io/dovolenka`.

## Nastavenie
Klikni na **⚙️ Nastavenia** na stránke a doplň:
- mená partie, začiatočný rok rotácie
- dátum odchodu
- embedy (Google Calendar, Forms/Tally, Sheets, Google Doc, Chat, Maps, Počasie)
- ročné albumy (rok + embed)

> Embedy nájdeš v službách pod „Share/Publish/Embed“. Zapni „Anyone with link can view“. V prípade Chatango/Tawk.to vlož celý `<iframe>` alebo `<script>`.

## Poznámky
- Dáta v kalkulačke, úlohách a rýchlych poznámkach sa ukladajú **lokálne** v prehliadači. Ak chcete spoločné dáta pre všetkých, použi Google Sheets/Docs/Calendar & embedy.
- Pre notifikácie odporúčam OneSignal (voliteľné, vyžaduje vlastné nastavenie).

