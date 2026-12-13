# Inre Citadellet

Ett sällskapsspel för två om stoisk ro och jungiansk självkännedom. Spelet är tänkt för par som vill tävla, skratta och lära känna varandra bättre.

**Spela här:** https://johan-martensson.github.io/inre-citadellet/

## Så fungerar det

Ni spelar på en och samma enhet och lämnar över den när någon ska svara i hemlighet. Rundorna växlar mellan två typer:

- **Kontrolldikotomin (stoisk):** Ni får en vardagssituation. Var och en sorterar vad som ligger i ens makt och vad som inte gör det, väljer hur man faktiskt skulle reagera och gissar hur den andra reagerar. Poängen kommer från rätt sortering och från att känna igen varandra. Det "rätta" svaret ger inga poäng, så ärlighet lönar sig.
- **Skuggspegeln (jungiansk):** Ni får ett påstående om er själva, ibland uppdelat på olika situationer. Var och en svarar 1–5 och gissar vad partnern svarade.

Varje runda avslutas med en reflektionsfråga att prata om. Den som vinner en runda erövrar en dygd eller en arketyp, och varje sådan symbol ger en bonuspoäng i slutet.

## Omgångar

Korten är indelade i fyra omgångar med helt olika frågor, så att ni kan spela igen utan att få samma kort:

1. **Grunden:** vardagssituationer, de klassiska skuggfrågorna och de första övningarna.
2. **Vardagen:** jobbet, hemmet, tiden och skärmarna.
3. **Vi två:** närhet, gräl, svartsjuka, familj och vänner.
4. **Livets stora frågor:** förändring, åldrande, förlust och mening.

Ni väljer omgång när ni startar ett spel. Spelet kommer ihåg vilka omgångar ni har spelat på enheten och föreslår nästa ospelade.

## Filer

- `index.html` är själva sidan.
- `cards.js` innehåller omgång 1 och listan över alla omgångar (`CARD_SETS`).
- `cards-2.js`, `cards-3.js` och `cards-4.js` innehåller omgång 2–4. En ny omgång läggs till som en egen fil med `CARD_SETS.push(...)` och en `<script>`-rad i `index.html`.
- `game.js` innehåller spellogiken.
- `style.css` styr utseendet, med ljust och mörkt läge.

Spelet är rena statiska filer och behöver inget byggsteg. Öppna `index.html` i en webbläsare för att spela lokalt.

Citaten är fria översättningar till svenska.
