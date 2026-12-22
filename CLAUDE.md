# Playbook

Fristående HTML-app (`playbook.html`) för spelmönster i handboll. PWA via `manifest.json` och `sw.js`.

## Inloggning

Det finns ingen inloggning, ingen profil, inget namn, ingen PIN och ingen välkomstskärm. Appen startar direkt i ritytan.

**Vad användaren anger:** Ingenting.

**Vad som sparas och var:**
- IndexedDB, databas `handball_playbook` (version 1), store `kv`, nyckel `root`. Hela datan ligger i ett objekt: `{v:3, patterns[], trash[], settings{def,speed,theme,showPaths,showDefNums}, draft}`. Sparas av `persist()` med 260 ms debounce.
- Pågående utkast ligger i `root.draft`.
- localStorage: bara nyckeln `handball_playbook.backup` (sedan 2.6), tiden i millisekunder för senaste export av banken. Den skrivs av `exportBank()`, visas som "Senast exporterad" i Inställningar, tas bort av "Nollställ allt" och ligger med flit utanför banken, så att en importerad bank inte tar med sig ett gammalt datum. Inbäddat läge läser och skriver den aldrig. Ingen sessionStorage.
- Service worker-cache: `handboll-playbook-v1`.

**Är datan knuten till inloggningen?** Det finns ingen inloggning. All data på enheten delas av den som öppnar appen.

**Utloggning:** Finns inte. "Nollställ allt" (`#resetAllBtn2`) kör `idbClear()`, skapar tom root och tomt utkast, och appen fortsätter utan skärmbyte.

**IndexedDB-databasnamn:** `handball_playbook`.

## Versionering och service worker

- Versionen står i **en enda konstant**: `const APP_VERSION` överst i scriptet i `playbook.html`. Den visas i sidomenyn (`#appVersion`, t.ex. `v2.0`) och styr service workerns cachenamn. Ändra den inte på något annat ställe, och skriv aldrig in en version i `sw.js` — den läses ur filens egen URL (`sw.js?v=`), och saknas `?v=` används `0`.
- **Regel, gemensam för hela sviten** (alla appar och startsidan började på 2.0 den 2026-12-03, därefter räknar varje app sin egen version): andra siffran höjs vid nya funktioner och fixar (2.0 → 2.1). Första siffran höjs vid stora steg, och alltid när IndexedDB-datamodellen ändras (2.x → 3.0), och då krävs alltid en migrering i `normalizeRoot()`. Äldre versionsnummer (1.x) i texter och commits avser tiden före omräkningen. Numren jämförs aldrig som tal, bara som cachenamn.
- **Höj versionen vid varje ändring av `playbook.html`.** Annars byts inte service workerns cache ut.
- `sw.js`: cachenamn `handboll-playbook-v<version>`. Install förcachar `playbook.html`, `manifest.json` och `index.html` med `cache:'reload'`. Activate raderar bara cacher som börjar med `handboll-playbook-v` och inte är den aktuella — IndexedDB rörs aldrig.
- **Fetch är nätverk-först för HTML och cache-först för allt annat.** Det är avsiktligt: med cache-först hela vägen serveras den gamla HTML-filen, som registrerar samma `sw.js?v=`-URL, så webbläsaren ser ingen ändring och en ny version når aldrig en enhet som redan har appen. Nätverk-först bryter den låsningen; offline faller den tillbaka på den cachade appen.
- `index.html` är en liten omdirigering till `playbook.html` så att rotadressen öppnar appen i stället för att Pages renderar `README.md`. `.nojekyll` stänger av Jekyll.

## Inbäddat läge (infört i v1.3, nu 2.x)

PracticePlanner använder Playbook som ritverktyg för planbilder. Planeraren öppnar `playbook.html?embed=1` i en `iframe` (helskärm), och ritningen skickas tillbaka med `postMessage`. Ingen navigering och ingen delad lagring behövs.

- **Aktivering:** `EMBED` är sann bara om `?embed=1` finns **och** sidan ligger i en iframe (`window.parent !== window`). Öppnas `?embed=1` direkt i en flik fungerar appen som vanligt.
- **I inbäddat läge:** menyn, Visning och Spara är dolda (`body.embed`), och verktygsraden börjar med **Avbryt**, övningens namn och **Klar**. Mönstrets namn med "Osparat" (`#docName`) visas inte. Appen startar med ett tomt utkast utan försvar, **läser eller skriver aldrig `handball_playbook`** (`persist()` gör inget) och rör inte bankens utkast.
- **Protokoll** (version 1, bara samma adress: `e.origin === location.origin` och `e.source === window.parent` kontrolleras åt båda håll):
  - Playbook → förälder `{type:'svit:ready'}` när appen är laddad.
  - Förälder → Playbook `{type:'svit:load', theme, title, diagram?}`. `diagram` är en befintlig ritning att redigera, annars börjar man på tom plan.
  - Playbook → förälder `{type:'svit:diagram', diagram}` vid **Klar**. Ritningen måste ha minst en bricka eller bana.
  - Playbook → förälder `{type:'svit:cancel'}` vid **Avbryt** (frågar om ändringar ska kastas om något ritats).
- **Ritningens form** (`handbollssviten/diagram@1`): `{schema, court:'half', defense, tokens[], paths[]}`. `tokens` och `paths` har samma form som i ett mönster (`{id, kind, label, x, y, attachedTo}` och `{id, tokenId, step, type, pts}`, koordinater i meter på halvplanen). Mottagaren ska rensa den (okända fält bort, längder och antal begränsade).
- **Ändra inte** formen eller meddelandena utan att ändra PracticePlanner i samma veva. Versionen i meddelandena (`version`) höjs vid brytande ändring.

### Jämförelse mellan sviteappar

Jämförelsen mellan apparna finns i sviterepot `trenchrox/handbollssviten`, `CLAUDE.md`.

## Gemensam ID- och datastandard

`suite-schema.md` i repots rot är sviteövergripande ID- och dataformat (version 1, med tillägg 2026-11-18): ID-prefix, övningskoder, dataformat för träningsgrupper, övningar, pass och planbilder (`diagram@1`) samt export och import.

- Filen är en **kopia** som ska vara lika i alla repon (PracticePlanner, Playbook, Tracker, Teambuilder, Match Summary och handbollssviten). Ändra den inte här för sig: uppdatera alla kopior samtidigt.
- Standarden gäller **nya** ID:n och de format apparna utbyter. Playbook följer den inte fullt ut än: befintliga ID:n har andra format och får inte ändras utan migrering.
- Playbook skapar `handbollssviten/diagram@1` när appen körs inbäddat (se "Inbäddat läge").

## Manualen: samla tio ändringar (regel från 2026-12-07)

Manualen (`docs/guide.html` och `docs/Playbook-guide.pdf`) skrivs **inte om vid varje ändring**. Samla ändringar i `docs/guide-att-uppdatera.md`, en rad per ändring som påverkar vad en användare ser eller gör (version, vad som ändrats, vilket avsnitt som berörs). När listan har **10 ändringar**: skriv om guiden, bygg om PDF:en (`node docs/make_guide_pdf.cjs`) och kopiera båda till `trenchrox/handbollssviten` (`manualer/`), töm listan och sätt manualens versionstext till den nya versionen. Fram till dess står manualens versionstext kvar på den version den senast uppdaterades till. Versionshöjning, tester och commit-meddelanden gäller som vanligt. Användaren kan be om en uppdatering före tio, och då gäller det den gången. Regeln är gemensam för hela sviten.

## Svitbandet (infört 2026-12-03)

Överst i appen ligger ett 44 px högt band med **Hem**, namnen på de andra apparna (länkar, den aktiva markerad) och klubbens namn och logga från `svit_session` (bara visning, appen skriver aldrig dit). Det är ett eget `<script data-app="playbook">` längst ner i filen som bygger bandet och sin egen CSS. **Koden är identisk i alla appar**: ändra den inte här för sig, utan i `svitband.js` i `trenchrox/handbollssviten` och kopiera till alla. Hem-knappen i sidomenyn är borttagen. Bandet döljs vid utskrift, i inbäddat läge (`?embed=1` i iframe), i visningsläget (`body.present`) och flyttar den utfällda menyn i ritytan under sig. Lagval i bandet finns inte än.

## Ritytans uppställning och gemensamma regler (2.6)

- **Verktygsraden är en rad** (`flex-wrap: nowrap`): meny, mönstrets namn (`#docName`, med "Osparat" när `draftDirty()` är sann), Läge, Bana, Ångra, Rensa, Play, Reset, Visning, Spara. Under 1300 px visas Ångra, Rensa, Reset och Visning som ikoner (`.tbtn.ico`) och "Löpväg med boll" som "Med boll". Lägg inte tillbaka fler knappar i raden utan att mäta på 1180 px.
- **Högerlisten** (`#rail`) har Steg 1–7, Visa (Banor, Nummer) och Fart. Försvarsuppställningen (`#defSelect`) ligger i sidopanelen till vänster.
- **Raden för vald bana** (`#pathBar`) ligger inuti verktygsraden och täcker den (`.toolbar.pathsel`), så att planen inte krymper.
- **Ångra** (`snapshot()`) sparar brickor, banor och försvarsval. Rensa anropar `snapshot(true)`, som också sparar namn och koppling till banken, så att Rensa följt av Ångra inte ger en dubblett vid nästa Spara.
- **Dialoger** (`openModal`, `modalKey`): fokus i första fältet, annars huvudknappen (Avbryt när huvudknappen tar bort något), Enter sparar, Esc stänger, Tab stannar i dialogen, fokus går tillbaka när den stängs. Tomt namn ger besked i rutan.
- **Tangentbord på ritytan:** Ctrl/Cmd+Z ångrar, Delete/Backspace tar bort vald bricka eller bana, Esc avmarkerar, mellanslag spelar upp. Genvägarna gäller inte när man skriver i ett fält.
- **Färger:** `--save`, `--accent`, `--blue` och `--goal` är planens och banornas färger och ändras inte för kontrastens skull. Text och knappytor använder `--save-ui`, `--save-txt`, `--accent-txt`, `--goal-txt` och `--on-goal`, som är valda för minst 4,5:1 i båda teman. Etiketter är minst 12 px, knappar i ritytan minst 44 px, och bollen har en osynlig träffyta (`R_BALL_HIT`).
