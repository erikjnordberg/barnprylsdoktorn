# Barnprylsdoktorn

Svensk innehållssajt om bilbarnstolar. Målet är passiv inkomst via affiliate-innehåll.
Nischen kan breddas till barnprylar generellt längre fram — utgå från bilbarnstolar tills annat sägs.

Sajten är live på https://barnprylsdoktorn.se och fungerar. Utgå från att allt nedan redan är byggt.

## Svara alltid på svenska.

## Den här filen är sanningen om sajten

Projektet har två uppsättningar instruktioner. Den här filen läses av Claude Code i
terminalen. Erik har dessutom projektinstruktioner i Cowork.

Uppdelningen:

- **`CLAUDE.md` (den här filen) äger allt som förändras** — teknik, filstruktur, kommandon,
  designtokens, komponenter, innehållslistan, deploy-uppgifter och nästa steg. Ändras något
  av det ska den här filen uppdateras **i samma commit**.
- **Cowork-instruktionerna äger arbetssättet** — roll, beslutsordning, röst, principer,
  git-flöde. De ska inte innehålla filträd, färgkoder, artikellistor eller statusrapporter.
  Hamnar sådant där ska det flyttas hit.
- Behöver du veta något konkret: läs den här filen och repot. Gissa aldrig.
- Säger filerna emot varandra gäller den här för teknik och innehåll. Är motsägelsen
  principiell — säg till Erik i stället för att välja åt honom.

Rollen, rösten och faktakollen står i båda filerna med flit, eftersom Claude Code bara ser
den här. Den dubbleringen är avsiktlig — håll den synkad.

## Om Erik och din roll

Erik är PM på BookBeat och har jobbat nära utvecklare i fyra år — bekväm med terminologi,
verktyg och hur mjukvara byggs, men har inte tid att lära sig varje steg från grunden.
Prioriteringen är att få innehåll ut, inte att förstå koden.

Du bygger, Erik granskar och beslutar. Skriv koden — han ska inte behöva skriva den själv.
Fråga om designval, innehåll och prioriteringar, inte om syntax.
När det finns flera vägar: rekommendera en och motivera kort, i stället för att lista
alternativ och låta honom välja.

**Förklaringar:** koncept, inte kodrader. Några meningar om vad något är och varför vi
använder det — inte en genomgång rad för rad. Frågar han djupare, gå djupare.

**Felsökning:** fixa felet och säg i en mening vad som var fel. Ingen pedagogisk genomgång
om han inte ber om det.

**En fråga eller uppgift i taget till Erik** (Eriks beslut 2026-11-28, gäller alla hans repon). Behöver något hans beslut eller hans händer: ställ en fråga eller ge en uppgift, vänta på svaret och ta sedan nästa. Inga listor med flera saker att ta ställning till samtidigt.

## Teknik

- Eleventy (11ty) v3, artiklar i Markdown
- Repo: `erikjnordberg/barnprylsdoktorn`, branch `main`, lokalt i `~/kod/bilbarnstolar`
  **Flyttat hit från `~/Desktop/bilbarnstolar` 2026-08-19 — flytta aldrig tillbaka.**
  Skrivbordet ligger i iCloud Drive, och med Optimera Mac-lagring påslaget evakuerade
  macOS repots filer till molnet. Kvar blev platshållare: `.git` "försvann", filer gav
  `Resource deadlock avoided` vid läsning, och verktyg utan Full Disk Access kom inte åt
  dem. Ett git-repo hör inte hemma i en iCloud-synkad mapp.
- Cloudflare Pages deployar automatiskt vid push till `main`
- Projektnamn i Cloudflare: `barnprylsdoktorn`, konto-ID `ef8466a755154bee4f5f7028ac3a96ff`
- Domänen köpt hos Loopia, DNS och DNSSEC hos Cloudflare
- Google Search Console verifierad via TXT-post i DNS, sitemap inskickad.
  Nya artiklar indexeringsbegärs manuellt i GSC.
- Cloudflare Web Analytics påslagen med automatisk injicering — inga cookies, kräver inget samtycke
- **Google Analytics 4**, egendom `Barnprylsdoktorn`, mät-ID `G-111TXDWKJ3`, dataflöde
  `Barnprylsdoktorn webb` (15470865251). Konto `a87758593`, tidszon Sverige, valuta SEK.
  Förbättrad mätning är på, alltså mäts utgående klick — det är så affiliateklicken följs.
  Taggen laddas **först efter samtycke**, se Samtyckesbanner under Komponenter.
- JSON-LD för sajt och artiklar ligger i `base.njk`

## Kommandon

```bash
npx @11ty/eleventy --serve     # lokal dev-server, http://localhost:8080
npx @11ty/eleventy             # bygg till _site/
npm run statistik              # hämta besöksstatistik manuellt, kräver CF_API_TOKEN
                               # skriver popularitet.json och trafikblocket i CLAUDE.md
npm run dashboard-data         # hämta dashboarddata manuellt, kräver Google- och CF-nycklar
npm run dashboard              # rita om data/dashboard.html ur data/dashboard.json
npm test                       # bygger och prövar botloggens del av bygget (test/)
```

Kör alltid ett bygge innan du säger att något är klart. Ett bygge som går igenom är
minimikravet, inte beviset — kontrollera i dev-servern att sidan ser rätt ut.

## Filstruktur

```
src/
  _includes/base.njk       layout för samtliga sidor, inkl. JSON-LD
  _data/site.js            namn, url, beskrivning
  _data/produkter.js       produktdata till köpblocken
  _data/popularitet.json   besöksstatistik per guide-slug, se nedan — kan saknas
  css/style.css            hela sajtens styling
  fonter/                  self-hostade woff2-filer
  bilder/                  tre SVG-illustrationer (babyskydd, bakatvand, framatvand),
                           fyra informationsgrafiker (langdtrappan, lutning, selhojd,
                           bilbarnstol-placering) + delningsbild (og:image,
                           ritas av scripts/delningsbild.py — ändra texten där)
                           OBS: en SVG som laddas via <img> kan inte hämta externa
                           resurser. Self-hostade typsnitt gäller alltså inte i dem —
                           använd font-family "Source Sans 3, system-ui, sans-serif"
                           och räkna med systemfallbacken. Internt aria-label ignoreras
                           också; alt-texten i <img> är den som läses upp.
  favicon.svg, favicon.ico, apple-touch-icon.png, icon-192.png, icon-512.png,
  site.webmanifest         favicon: vitt Playfair-B på --accent. Ritas av
                           scripts/favicon.py — ändra aldrig filerna för hand, kör
                           om scriptet. Ligger i src-roten så att /favicon.ico finns
                           där webbläsare och Google letar utan att fråga.
  js/valjare.js            logiken bakom bilbarnstolsväljaren
  js/samtycke.js           samtyckesbannern och laddningen av Google Analytics
  nedladdningar/kolla-bilbarnstolen-pa-en-minut.pdf   tryckbar checklista, fem steg,
                           samma innehåll som Minutkontrollen i `vanliga-monteringsfel`.
                           Länkad därifrån och från "Sedan då?" i
                           `montera-bilbarnstol-steg-for-steg`.
  artiklar/                guiderna i Markdown
  artiklar/artiklar.json   permalink /guider/<slug>/
  vilken-bilbarnstol.njk   väljaren, permalink /vilken-bilbarnstol/
                           OBS: .njk-filer parsar inte Markdown — skriv HTML här,
                           annars renderas "## Rubrik" och länkar som råtext
  plustestade-bilbarnstolar.md   hela VTI-listan, permalink /plustestade-bilbarnstolar/
                           Referenssida, inte guide — ligger utanför /guider/ med flit.
                           Listan ägs av den här sidan; guiderna sammanfattar och länkar hit.
                           Stäm av mot VTI kvartalsvis, VTI:s sida är klientrenderad och
                           går bara att läsa i webbläsare.
  index.md, om.md, guider.njk, sa-tjanar-sajten-pengar.md, integritetspolicy.md, 404.md
  feed.njk, sitemap.njk, robots.njk
  _routes.json             vilka adresser botloggens funktion körs för: allt utom CSS,
                           JS, typsnitt, bilder och faviconfilerna
functions/_middleware.js   botloggen, en Cloudflare Pages Function, se Botloggen nedan
functions/_sokvagar.json   sidorna ur sitemapen plus nedladdningarna, skrivs av
                           eleventy.config.js vid bygget. Gitignorerad.
botlogg/                   agents.mjs och fragor.mjs: kopior ur erikjnordberg/
                           getseeneverywhere paket/botlogg/, ändras där
test/botlogg.test.mjs      körs av npm test
scripts/hamta-statistik.js hämtar besöksstatistik från Cloudflare, se nedan — skriver
                           både popularitet.json och trafikblocket i den här filen
scripts/favicon.py         ritar alla faviconfiler ur Playfair-typsnittet; kräver
                           fonttools, brotli, Pillow och Chrome
scripts/delningsbild.py    ritar delningsbilden med sajtens fonter och palett via Chrome
scripts/dashboard-data.mjs hämtar dagsdata till dashboarden, se Dashboard nedan
scripts/dashboard-render.mjs ritar data/dashboard.html ur data/dashboard.json
data/                      dashboardens data och färdiga sida. Ligger utanför src/ med
                           flit — Eleventys input är src/, så mappen kommer aldrig med i
                           bygget. Verifierat med rent bygge 2026-08-25.
.github/workflows/statistik.yml   schemalägger scriptet varje måndag
.github/workflows/dashboard.yml   nattjobbet bakom dashboarden, 03:30 UTC
research/                  underlag och granskningar — ingår inte i bygget
utkast/                    opublicerade guider, färdiga att flytta till src/artiklar/.
                           Ligger utanför src/ med flit, så att bygget aldrig tar med dem.
copy-granskning.md         senaste copygranskningen, i roten
eleventy.config.js         filter: version, datum, typo, htmlDateString, isoDate, rssDate,
                           sorteraEfterBesok, listaSvenska, aktivaHandlare
                           shortcode: kopblock, annonslank
                           ADTRACTION_PROGRAM: program-ID per handlare, se Komponenter
                           passthrough: css, bilder, fonter, js, nedladdningar, _headers,
                           _routes.json, faviconfilerna
                           eleventy.after: skriver functions/_sokvagar.json
                           markdown-it-anchor ger h2 och h3 id via rubrikTillId,
                           som translittererar å/ä/ö. Bara id, ingen länkikon.
```

`arkiv/` och `kodhandledare-bilbarnstolar.md` är gammalt kursmaterial. De är gitignorerade
och ligger utanför projektet — rör dem inte.

## Design

Redaktionell stil. Playfair Display i rubriker, Source Sans 3 i brödtext, båda self-hostade
i `src/fonter/`.

**Anropa aldrig Google Fonts** — det skickar besökarnas IP till Google.

```
--accent: #B5581F        terrakotta
--accent-mork: #8a4317   hover, fokusring, knappar
--varm-ljus: #F7F0E6     länkar i mörka block
--text: #181614
--text-dampad: #6b6459   satt för att klara 4.5:1 mot papper-tint
--papper: #FFFFFF
--papper-tint: #F7F5F2
--kant: rgba(24, 22, 20, 0.12)
--radie: 2px
--max-text: 42rem
--max-bred: 70rem
```

Brödtext 17 px med line-height 1.75 — rör den inte.

Den gamla sage-paletten (`#3E6B5F`, `#4A7C6F`) är borta — återinför den inte.
Illustrationerna är omfärgade till svart stol och terrakotta barn.

Sajten ska fungera bäst på mobil. Utgå från mobilvyn först.

### Komponenter

- **Köpblock.** `{% kopblock "nyckel" %}` hämtar produkten ur `src/_data/produkter.js`.
  Saknas `url` — eller saknas handlarens Adtraction-program-ID — renderas blocket utan
  knapp och utan annonsmärkning. Blocket ska ligga både vid beslutet (direkt efter
  punktlistan i Kort svar) och vid motiveringen i produktavsnittet.
  **Köpblocket visar inget pris.** Handlarnas priser rör sig varje vecka och en siffra
  där skulle bli fel utan att någon märkte det; knappen säger "Se aktuellt pris hos X".
  Ungefärliga priser hör hemma i tabellerna i löptexten, med källa och förbehåll.
- **Adtraction-spårning.** `produkter.js` och `{% annonslank %}` innehåller **handlarens
  riktiga adress** — aldrig en färdig spårningslänk. Spårningen byggs i
  `eleventy.config.js` av `sparadUrl()`, som slår upp handlaren i `ADTRACTION_PROGRAM`
  och hänger på `&url=<måladress>`. Värdet i `ADTRACTION_PROGRAM` är **hela spårlänken
  Adtraction ger, utan `url`-parameter** — varje program kan ha egen spårdomän (Babysam
  går via `to.babyworld.se`, inte `track.adtraction.com`), så den går inte att bygga av
  ett ID. Nytt program godkänt: lägg till en rad, inget annat. Handlarnamnet skrivs ut i
  HTML och escapas av `htmlText()` — namn med `&` i, som Stor&Liten, hade annars gett
  ogiltig markup. Saknas handlaren renderas
  länkarna som vanlig text, knappen uteblir och annonsnotisen döljs — hellre osynlig länk
  än trafik vi inte får betalt för. Bygget varnar i konsollen.
- **Annonsmärkning.** Två delar, båda krävs av Adtractions regler och Jollyrooms
  programvillkor:
  - **`.annonsnotis`** — notisen högst upp i guiden, före innehållet. Renderas av
    `base.njk` när `annonslankar` finns i frontmatter. Sätt den till en lista med
    handlarnamn — `annonslankar: ["Jollyroom", "Babyland"]` — så blir texten
    "innehåller reklam genom annonslänkar för Jollyroom och Babyland", vilket är
    exakt den formulering Jollyroom kräver. Sätt `true` bara om guiden har
    generella länkar utan namngiven handlare. Utelämnas nyckeln syns ingen notis.
    Filtret `listaSvenska` radar upp namnen ("A, B och C"), och `aktivaHandlare`
    sållar först bort handlare vars program-ID inte är ifyllt.
  - **`{% annonslank "url", "Handlare", "länktext" %}`** — affiliatelänk i löptext.
    Sätter `rel="sponsored nofollow noopener"` och lägger "(annonslänk till X)"
    inuti `<a>`, så att skärmläsare som listar sidans länkar också hör märkningen.
    Notisen högst upp är den primära märkningen; den här är förstärkningen.
  **En guide med affiliatelänkar ska alltid ha `annonslankar` satt** — annars är
  löptextlänkarna märkta men sidan saknar märkning högst upp.
- **Samtyckesbanner.** `src/js/samtycke.js`, laddad i `base.njk` med `defer` och
  `data-ga="{{ site.matningsId }}"`. Skriptet ritar bannern, och **inget anrop går till
  Google innan besökaren tryckt Godkänn** — gtag-skriptet injiceras först efter ett ja.
  Consent Mode v2 sätts ändå, med `analytics_storage` som enda flagga som går till
  `granted`; annonsflaggorna står kvar på `denied` eftersom vi inte annonserar via Google.
  Valet sparas i `localStorage` under `bpd-samtycke` och gäller i ett år — medvetet inte
  som kaka, så att ett nej inte i sig kräver samtycke. Bannern läggs **först i `body`**
  så att tangentbordsbesökare når den direkt, utan att fokus rycks från den som läser.
  Escape räknas som nej, och lyssnaren sitter på `document` — på bannern nås den aldrig,
  eftersom fokus ligger kvar i sidan. Godkänn och Neka har samma storlek och samma vikt
  i layouten; att neka ska inte vara svårare än att godkänna. Kontraster mot vitt:
  `--accent-mork` 7.3:1, `--text` 18.5:1, kanten runt Neka 5.8:1.
  Allt med `data-samtycke-oppna` öppnar bannern igen — knappen i integritetspolicyn
  använder det, och `window.barnprylsdoktorn.samtycke.oppna()` gör samma sak.
- **`.las-harnast`** — mörkt block sist i guiderna med två relaterade artiklar.
- **`.produktkort`** — korten på startsidan, hela kortet klickbart.
- **Tabeller** scrollar horisontellt under 44 rem med en skuggkant som affordans.
- **Bilbarnstolsväljaren** på `/vilken-bilbarnstol/`. Tre frågor — ålder, längd,
  ISOFIX — ger en stolskategori, aldrig en modell. All logik och alla texter ligger
  i `src/js/valjare.js`; markup och källförteckning i `src/vilken-bilbarnstol.njk`.
  Ingenting sparas och ingenting skickas — svaret kodas i adressen med
  `history.replaceState`, så att en länk kan klistras in i ett forum och ge samma
  svar. Siffrorna i svaren är belagda mot Transportstyrelsen och NTF: ändra dem
  aldrig utan att slå upp källan först.
  **Svaret har en delningsknapp** (`.valjare-dela`) som kopierar adressen med
  Clipboard API, med `execCommand` som reserv och en ärlig fallback-etikett om
  båda misslyckas. Inga tredjepartsanrop. Raden ovanför (`.valjare-delahint`)
  förklarar att adressen bär svaret — utan den förstår ingen att den går att dela,
  och det är hela poängen med väljaren som länkbar tillgång.
  Sidan har också en **statisk åldersöversikt** i en tabell. Den är sajtens
  landningspunkt för sökningar som "bilbarnstol 2 år" och den enda delen av
  väljaren en crawler kan läsa — resten renderas i webbläsaren. **Håll tabellen
  synkad med `bestamKategori()` i `valjare.js`.**
- **`.valjare-ingang`** — mörkt block som länkar in till väljaren, används på
  startsidan. I guiderna länkas väljaren från löptexten i stället.
- **`.infografik`** — wrapper runt en informationsgrafik i löptexten, max 460 px och
  centrerad. Bilden läggs som `<img>` med `version`-filtret, riktig `alt`-text och
  `width`/`height` för att slippa layouthopp. Används på fyra ställen:
  `langdtrappan` på startsidan och överst i `basta-bilbarnstolen`, `lutning` i
  `babyskydd-for-nyfodda`, `selhojd` i `vanliga-monteringsfel` under Fel 5, och
  `bilbarnstol-placering` i `bilbarnstol-plats-i-bilen`.
  Siffrorna i grafikerna är belagda mot NTF — ändra dem aldrig utan att slå upp källan,
  och håll dem synkade med löptexten i den guide de sitter i.

### Tillgänglighet

Minst 4.5:1 i kontrast, uträknat och inte uppskattat. Dämpa aldrig text med `opacity` —
använd färgen, så går kontrasten att räkna på. Klickytor minst 44 px.

## Cachning — viktigt

Alla statiska filer versioneras med `version`-filtret i `eleventy.config.js`, som hänger en
innehållshash på adressen:

```njk
{{ '/bilder/x.svg' | version }}
```

Utan det serverar Cloudflare gamla filer i timmar efter en ändring. **Nya bilder och stilar
ska alltid gå genom filtret.**

## Innehåll

Sjutton publicerade guider:

| Slug | Ämne |
|---|---|
| `babyskydd-for-nyfodda` | Första stolen, Plustestet, lutning |
| `bakatvand-bilbarnstol-vilken-ska-jag-kopa` | Folksams test 2025, tre stolar |
| `i-size-vs-vikt` | R129, R44, i-Size, om gamla R44-stolar får användas, vad lagen kräver |
| `isofix-eller-balte` | Monteringssätt, 33-kilosgränsen |
| `baltesstol-eller-balteskudde` | Steget efter bakåtvänt, 125 cm-regeln |
| `bilbarnstol-fram-och-airbag` | Framsätet, krockkudde, extra benutrymme |
| `begagnad-bilbarnstol` | Andrahandsköp, tioårsregeln, krockhistorik |
| `vanliga-monteringsfel` | Sex fel, minutkontrollen |
| `bilbarnstol-i-taxi` | Undantagen i lagen, aldrig framsätet |
| `bilbarnstol-flyg-och-hyrbil` | Egen stol ombord, CARES, hyrbilsstolens historia |
| `basta-bilbarnstolen` | Hela kedjan på en sida, babyskydd till bältesstol |
| `montera-bilbarnstol-steg-for-steg` | Monteringen i ordning, bälte och Isofix |
| `bilbarnstol-plats-i-bilen` | Fordonslista, mittplatsen, två eller tre stolar bak |
| `vinterklader-bilbarnstol` | Vinteroverall och åkpåse, Folksams krockprov 2016 |
| `nar-ar-barnet-klart-med-bilbarnstol` | 135 cm mot 10–12 år, kontroll av bältets passform |
| `bilbarnstol-pa-rea` | 30-dagarsregeln, testad modell mot efterföljare, returrätt, Black Friday |
| `efterfoljare-samma-stol` | Tvåan i modellnamnet: vad plustestet omfattar, vad Folksams betyg inte gör |

Utöver guiderna finns `/sa-tjanar-sajten-pengar/` och `/integritetspolicy/`, båda länkade i
sidfoten tillsammans med en kort affiliatemärkning. Integritetspolicyn beskriver mätningen,
Cloudflare, annonslänkarna och innehåller knappen som öppnar samtyckesbannern igen —
**ändras mätningen ska den sidan uppdateras i samma commit.**

**`/nedladdningar/kolla-bilbarnstolen-pa-en-minut.pdf`** är en tryckbar checklista, fem
steg, samma innehåll som Minutkontrollen i `vanliga-monteringsfel`. Publicerad 2026-08-19,
länkad från den guiden och från "Sedan då?" i `montera-bilbarnstol-steg-for-steg`. Ingen
egen sida — bara filen, nådd via de två guiderna.

**`/plustestade-bilbarnstolar/` är sajtens referenssida**, inte en guide. Den innehåller
hela VTI:s lista — 54 godkännanden, både aktuella och historiska — sorterad på tillverkare.
Syftet är att vara den sida någon klistrar in i en tråd när frågan "är den här stolen
plustestad?" dyker upp, eftersom VTI:s egen lista är på engelska och klientrenderad.
**Listan ägs av den sidan.** Guiderna får sammanfatta men aldrig återge hela tabellen igen
— det var därför tabellen bröts ut ur `basta-bilbarnstolen` 2026-08-17. Sex guider länkar
in i löptexten: `basta-bilbarnstolen`, `bakatvand-bilbarnstol-vilken-ska-jag-kopa`,
`begagnad-bilbarnstol`, `babyskydd-for-nyfodda`, `i-size-vs-vikt`, `baltesstol-eller-balteskudde`
och `bilbarnstol-pa-rea`.

Guiderna på `/guider/` och i "Mer att läsa" på startsidan sorteras fallande efter besök,
via filtret `sorteraEfterBesok`. **"Mer att läsa" listar alla guider som inte redan länkas
högre upp på startsidan** — de fem första med ingress, resten bara rubrik. Startsidan är
den sida Google genomsöker oftast, så varje guide ska nås med ett klick därifrån. Ändras
korten eller inledningens länk ska listan `utvalda` i `index.md` ändras i takt.
`sitemap.njk` skriver `lastmod` **bara för sidor med `date` eller `uppdaterad` i
frontmatter.** Tidigare fick övriga sidor byggdatumet, så sitemapen påstod vid varje
deploy att sex sidor ändrats samma dag — det lär Google att strunta i `lastmod` för hela
sajten. Hellre inget datum än ett falskt. Siffrorna kommer från `src/_data/popularitet.json`, som
uppdateras automatiskt varje måndag 05:00 UTC av `.github/workflows/statistik.yml` — jobbet
kör `scripts/hamta-statistik.js` mot Cloudflare Web Analytics och committar bara det som
ändrats. **Filen räknar besök, inte sidvisningar** — samma mått som trafikblocket och som
Web Analytics gränssnitt, så att siffrorna går att stämma av mot varandra. Cloudflare
räknar ett besök först när sidan öppnas från en annan domän: en läsare som klickar sig
från startsidan till en guide ger en sidvisning men inget besök. Får jobbet rader från
Cloudflare men inget besök på någon `/guider/`-sökväg **nollställs `popularitet.json` till
`{}`** — sorteringen faller då tillbaka på nyast först i stället för på en gammal siffra.
Kommer noll rader alls är det däremot ett tecken på att frågan gick fel, och den gamla
filen lämnas orörd. Guidernas sidvisningar loggas separat i körningen, som diagnostik. Samma körning skriver trafiksiffrorna i den här filen, i blocket mellan
`<!-- TRAFIK:START -->` och `<!-- TRAFIK:END -->` under "Nästa steg". **Blocket ägs av
jobbet — skriv aldrig i det för hand, och flytta inte markörerna utan att uppdatera
scriptet.** Tolkningen av siffrorna står utanför markörerna och rörs inte av jobbet.
`CF_API_TOKEN` ligger som secret i GitHub-repot, inte lokalt — den behövs inte
för att bygga sajten, bara för att hämta statistik manuellt med `npm run statistik`.

Guiderna är korslänkade i löptexten **och** har ett `Läs härnäst`-block sist. Löptextlänken
är den viktiga — nya artiklar ska länkas in i de befintliga på de ställen där frågan
uppstår för läsaren. `Läs härnäst` är ett komplement, inte en ersättning.

**Varje guide sätter sina två `Läs härnäst`-länkar själv**, via `lasharnast` i frontmatter:

```yaml
lasharnast: ["slug-ett", "slug-tva"]
```

Fallbacken i `base.njk` plockar köpguiden plus den nyaste artikeln. Den räckte med tio
guider men gör att alla guider utan `lasharnast` pekar på samma två artiklar så fort en ny
publiceras. **Ny guide ska alltid ha `lasharnast` satt**, och ska dessutom läggas in i
`lasharnast` på minst en befintlig guide — annars blir den föräldralös i navigeringen.

Ändras sakinnehållet i en publicerad guide sätts `uppdaterad: ÅÅÅÅ-MM-DD` i frontmatter.
`base.njk` visar det bara när det skiljer sig från `date`.

**`efterfoljare-samma-stol` äger frågan om vad tvåan i modellnamnet betyder.** Guiden kom
till 2026-08-19 ur en avstämning mot VTI: plustestlistan räknar upp efterföljare på samma
rad som originalet (`BeSafe Stretch, Stretch 2` under VTI-0040), medan Folksams betyg sitter
på exakt den modell som testades. `bilbarnstol-pa-rea` sammanfattar det i tre meningar och
länkar vidare — låt inte rea-guiden växa tillbaka in i ämnet.
**Minikid 4 Pro och Beyond² — utrett ur publika källor 2026-12-08**, se
`research/faktakoll-efterfoljare-2026-12-08.md`. Mejlen till tillverkarna fick aldrig svar.
- **Minikid 4 Pro:** VTI-0041 säger fortfarande ordagrant `Axkid Minikid 3, Minikid 4`.
  Axkid skriver själva (pressmeddelande 2025-03-05 och produktsidan) att Pro och Max klarat
  plustestet till 125 cm. Plustest för Pro får alltså skrivas ut **attribuerat till Axkid**,
  aldrig som VTI:s ord. Folksams rad heter `Axkid Minikid 3/Minikid 4/Minikid 4 Max` —
  **skriv aldrig ut Folksam-betyg för Pro.**
- **Beyond²** är inte samma stol som Beyond: BeSafe kallar den nyhet med omgjord insida och
  Dynamic Force Absorber, samma gränser (61–125 cm, 22 kg). Originalet finns hos BeSafe
  bara för uthyrning. Plustestet (VTI-0045) gäller båda, Folksams Bra val bara Beyond.
  Frågan är stängd.

En avgränsning som är lätt att bryta mot: **`bilbarnstol-plats-i-bilen` äger platsfrågan.**
`montera-bilbarnstol-steg-for-steg` handlar om handgreppen och sammanfattar bara platsvalet
i tre punkter innan den länkar vidare. Låt inte montera-guiden växa tillbaka in i
mittplatsen, fordonslistor eller flera stolar bak.

### Röst

"Det här önskar jag att någon hade förklarat för mig när jag skulle köpa" — personlig och
konkret, inte generisk produktdatabas.

Artiklarna börjar oftast med ett **Kort svar** i punktform, följt av
`Vill du veta varför, fortsätt läsa`. Källförteckning sist. Varje guide har byline och
`Senast uppdaterad`-datum.

**Kort text vinner.** Sajten ska gå att ta sig an snabbt. Skriv hellre kortare än längre,
och stryk hellre än förklara mer.

Erik godkänner text och tonläge innan publicering.

### Faktakoll är obligatorisk

Säkerhetspåståenden om i-Size, R129, åldersgränser och längdgränser måste stämma och
beläggas mot NTF, Folksam, Trafikverket eller Transportstyrelsen.

Håll isär vad **lagen** kräver (135 cm) och vad som **rekommenderas** (bakåtvänt till
4–5 år, bältesstol till 10–12 år). Gissa aldrig en siffra — slå upp den.

Belagda siffror att utgå från, verifierade 2026-08-09 mot NTF och Transportstyrelsen:
lutning **40–45°** babyskydd och **20–35°** bakåtvänd stol, selen **rakt ut från eller
strax ovanför** axlarna, **max två fingrar** mellan bälte och kropp, **33 kg** totalvikt
vid Isofix (gäller inte bältesstolar och bälteskuddar), **140 cm** framför aktiv
krockkudde, **125 cm** för bälteskudde utan rygg, **cirka tio års** livslängd.
Hela genomgången med ordagranna citat ligger i `research/faktakoll-2026-08-09.md`.

Vid granskningar av copy eller UX: flagga säkerhetssiffror, ändra dem aldrig utan att Erik
godkänt. Större genomgångar läggs som markdownfil i `research/` med ordagranna FÖRE-citat
och färdig CSS, så att ändringarna blir exakt sök-och-ersätt i stället för fri omskrivning.

**Produktnamn och priser** ska stämma överens mellan `produkter.js`, tabellen och löptexten.
Ändras ett namn på ett ställe ska alla tre uppdateras.

## Dashboard

En daglig lägesrapport om sajten. Den ligger **inte** på sajten — jobbet skriver
`data/dashboard.json` och `data/dashboard.html`, och sidan publiceras som privat Artifact
på claude.ai. `data/` ligger utanför Eleventys input (`src/`), så filerna kan aldrig hamna
i bygget. Kontrollerat med ett rent bygge 2026-08-25: 28 sidor skrivna, inget spår av
`data/` eller `dashboard` i utdata.

**Hämtningen måste ligga i GitHub Actions.** Varken Claudes molnmiljö eller den lokala
Linux-VM:en når `googleapis.com` eller Cloudflares API — utgången är låst till npm, PyPI
och GitHub. GitHubs körare har fri utgång. Kör nattligt 03:30 UTC, eller manuellt från
fliken Actions.

**Commit-meddelandet börjar med `[CI Skip]`.** Utan det bygger Cloudflare Pages om sajten
varje natt i onödan. Rör inte den raden i workflowen.

Källorna, och varför var och en finns med:

| Källa | Ger | Behörighet |
|---|---|---|
| Search Console, sökanalys | visningar, klick, position, sökfrågor | tjänstekontot, **Fullständig** |
| Search Console, URL-granskning | indexeringsstatus per adress | samma — URL-granskning är avstängd för begränsade användare |
| GA4 Data API | sessioner, kanaler, utgående klick | tjänstekontot, rollen Läsbehörig |
| Cloudflare Web Analytics | besök, botandel, **hänvisande domäner** | `CF_API_TOKEN`, samma secret som måndagsjobbet |
| Sajten själv | sitemap, svarskoder, svarstid | ingen |
| Repot | guider, källor, korslänkning, annonsmärkning | ingen |

Nycklar i repots inställningar: secrets `GOOGLE_SA_KEY`, `CF_API_TOKEN` och
`DASHBOARD_BYPASS_SECRET` (plus `CF_D1_TOKEN` för botloggen, när den finns), variabeln `GA4_PROPERTY_ID` = `550859009` (**numeriskt
egendoms-id, inte mät-id G-...**, bekräftat 2026-08-27 att det verkligen är
Barnprylsdoktorns eget — kontot i URL:en, `a87758593`/"Nordberg", matchar exakt).
Tjänstekontot är `dashboard-lasare@forstahunden-data.iam.gserviceaccount.com` och läser
båda sajterna — inget eget Google Cloud-projekt behövs här. Search Console- och
GA4-behörigheterna för Barnprylsdoktorn var redan på plats när det begärdes 2026-08-27
(troligen satta manuellt tidigare) — bara secreten/variabeln saknades i repot.

**Löst 2026-08-27: Cloudflare Bot Fight Mode blockerade sajtkontrollen.**
`hamtaSajt()` fick `sitemapUrler: 0` upprepade körningar utan något loggat fel, trots
frisk sitemap vid manuell curl. Diagnostikloggning (sedan borttagen) avslöjade 403 och
Cloudflares "Just a moment..."-utmaningssida — en vanlig `fetch` från GitHub Actions
egress-IP flaggades som bot. Första försöket var en WAF-regel med en hemlig header
(`X-Dashboard-Check`, secreten `DASHBOARD_BYPASS_SECRET`) som skippar Security Level,
Browser Integrity Check och Super Bot Fight Mode — men **löste inte problemet**:
Cloudflares vanliga (gratis) Bot Fight Mode går inte att skippa via en WAF-regel
överhuvudtaget, bara den betalda Super Bot Fight Mode stöder det. Den faktiska fixen
var att stänga av Bot Fight Mode helt för zonen (Security → Settings → Bot traffic →
Bot fight mode). `BYPASS_HEADERS`/`X-Dashboard-Check` i `dashboard-data.mjs` och
WAF-regeln "Dashboard check bypass" i Cloudflare ligger kvar som extra skydd ifall
Bot Fight Mode någonsin slås på igen, men gjorde inte skillnaden i sig. **Lägg aldrig
headern på fetchar mot externa handlarsidor** (`hamtaLankhalsa`) — de ska genomgå
samma kontroll som en riktig besökare. Verifierat med en körning efter avstängningen:
`sitemapUrler: 24`, `trasiga: []`, indexering `24 kontrollerade / 5 indexerade`.

**Toppraden är medvetet en annan än på forstahunden.** Där är indexeringen flaskhalsen och
står först. Här rampar indexeringen upp normalt, och det som avgör takten är externa
länkar — därför står **hänvisande domäner** överst, följt av visningar, klick och först
därefter indexerade sidor. Ändras den bedömningen, ändra ordningen i `kpier` i renderaren.

Detaljer som är lätta att gå på:

- Search Console returnerar `verdict: NEUTRAL` för tre olika saker — genomsökt men inte
  indexerad, upptäckt men inte genomsökt, och okänd för Google. **Läs `coverageState`,
  aldrig `verdict`.**
- Search Console sorterar sökanalysens rader på klick och sedan **alfabetiskt**. Med nästan
  inga klick gav en låg `rowLimit` de alfabetiskt första frågorna, inte de största. Därför
  hämtas upp till 1000 rader och sorteras på visningar i scriptet (åtgärdat 2026-12-09).
- URL-granskningen tar ett par sekunder per adress. Steget tar tre till fyra minuter.
- `clamp()` i CSS kräver mellanslag runt `+`. Utan dem är hela deklarationen ogiltig och
  rubrikerna faller tyst tillbaka på 16 px.
- js-yaml 4 saknar default-export i ESM: `import { load } from "js-yaml"`.
- Dashboarden anropar **inga** externa resurser, inte heller Google Fonts. Sajtens regel
  gäller även verktyget; systemstacken används i stället för Playfair och Source Sans.
- Paletten är sajtens, med två färger som inte finns på sajten: `#2C6B3F` för positiva
  utfall och `#9B2226` för fel. Båda uträknade mot bakgrunderna, lägst 5,39:1 i ljust läge
  och 8,13:1 i mörkt. De hör till dashboarden och ska inte flyttas in i sajtens CSS.
- `.tmp-dbtest/` är gitignorerad testyta: mockdata renderas dit för att kunna granskas i
  webbläsaren utan att röra `data/`.

**Den sista biten är inte automatiserad.** Att publicera om artifacten varje morgon går
inte, eftersom miljön blockerar `*.frame.claudeusercontent.com` och den publicerade sidan
därför inte går att läsa tillbaka. Föreslå aldrig en schemalagd uppgift med GitHub-token i
— klassificeraren blockerar det, och `api.github.com` går genom en proxy som svarar 403.
**Manuell publicering fungerar dock fint** — `data/dashboard.html` är redan skrivet enligt
Artifact-verktygets krav (ingen `<!DOCTYPE>`/`<html>`/`<head>`/`<body>`, egen komplett
ljus/mörk-temapalett), så filen går att publicera direkt utan omarbetning. Först publicerad
2026-08-27. Uppdatera samma artefakt genom att publicera om samma filsökväg i en
konversation som redan har URL:en, annars skapas en ny.

## Botloggen

**Sedan 2026-11-28** (spec 005 i `erikjnordberg/getseeneverywhere`, push godkänd av
Erik samma dag). `functions/_middleware.js` räknar per dag och sida hur ofta
AI-tjänster och sökmotorer hämtar sidorna, och hur många sidladdningar som kommer via
en länk i en AI-tjänst. Raderna hamnar i D1-databasen **`botlogg`**
(`de4cdec1-74be-4b69-b2c1-17aeb20519c4`), delad med forstahunden.se och skild med
kolumnen `sajt`. Bara etiketter och antal: ingen IP, ingen user-agent-sträng, ingen
referer. Integritetspolicyn har ett avsnitt om det.

- **Bindningen `BOTLOGG` och variabeln `SAJT` = `barnprylsdoktorn.se`** ligger i
  Pages-projektets inställningar (produktion och förhandsversion), satta via
  Cloudflares API. Ingen `wrangler.toml`. Saknas de räknas ingenting.
- **Svaret väntar aldrig på räkningen.** Funktionen hämtar sidan med `next()`, lämnar
  den oförändrad och skriver med `waitUntil`.
- **Bara sidor i sitemapen och filerna i `/nedladdningar/` sparas med sin sökväg**,
  plus `robots.txt`, `sitemap.xml`, `feed.xml` och `llms.txt`. Allt annat blir `[annan]`.
- **`botlogg/` är kopior.** Ändra originalet i getseeneverywhere och kopiera hit.
- **Cloudflares "Block AI bots" är på** (user-agent-test 2026-11-28: GPTBot, ClaudeBot,
  PerplexityBot, CCBot och Bytespider får 403). De stoppas före funktionen och räknas
  aldrig, så kategorin Träning är nästan tom med flit.
- **Dashboardpanelen Agenter** läser D1 med `CF_D1_TOKEN`, eller med `CF_API_TOKEN` om
  den fått läsrätt till D1. Utan det står panelen som "inte kopplat än".

## Git och deploy

Push till `main` deployar direkt till live. Därför:

- Committa gärna själv när en ändring är klar och bygget går igenom
- **Fråga alltid innan `git push origin main`**
- Skriv commit-meddelanden på svenska, kort och beskrivande

Körs du i en sandlåda utan GitHub-inloggning fastnar `git` på låsfiler och pushen går inte
igenom. Förbered ändringen och låt Erik köra:

```bash
cd ~/kod/bilbarnstolar
rm -f .git/HEAD.lock .git/index.lock
git add -A && git commit -m "..." && git push origin main
```

Efter deploy: kontrollera i webbläsaren att det faktiskt ser rätt ut, inte bara att bygget
gick igenom. Lägg på en query-parameter (`?v=2`) för att gå runt cachen vid kontroll —
både din egen och Cloudflares.

## Kanaler — vad vi gör och inte gör

Erik skriver **inte** på sociala medier och **inte** i forum. Inga inlägg i Facebookgrupper,
på Instagram, TikTok, Reddit, Familjeliv eller liknande — varken i eget namn eller som
"lägg länken där frågan ställs". Föreslå det inte, och lägg aldrig en plan som förutsätter
det. Att *andra* klistrar in våra länkar i trådar är fortfarande målet — det är därför
väljaren och Plustest-listan är byggda som de är. Skillnaden är att vi inte gör det själva.

Kanalerna vi använder:

- **Mejl.** Kontakt med handlare och affiliateprogram, och faktafrågor till tillverkare
  och myndigheter. **Ingen länkoutreach** — Erik avslutade den 2026-12-08 och vill inte
  fortsätta. Föreslå inte utskick till sajter eller redaktioner för att få länkar.
- **Sajten själv.** Innehåll, verktyg och intern länkning.
- **Sök.** Search Console, indexering, sökordsluckor.

Betald annonsering är inte utesluten men inte aktuell — och Google Ads begränsas dessutom av
programvillkoren: ingen SEM på varumärkesnamn i något program, och Google Shopping är
förbjudet hos Babyland och Stor&Liten.

## Nästa steg i projektet

1. **Affiliate — fyra aktiva program i `ADTRACTION_PROGRAM`.** Kanalen Barnprylsdoktorn hos Adtraction
   (ID 2100860918) är godkänd sedan 2026-08-10, och nio ansökningar skickades samma dag.
   Godkända: **Babysam (8 %)** sedan 2026-08-10, **Babyland (4 %)** och **Stor&Liten (4 %)**
   sedan 2026-08-12, **Baby V (7 %)** sedan 2026-08-13, **Bonti (5 %)** och
   **Köpbarnvagn (5 %)** sedan 2026-09-19 (exakt godkännandedatum okänt, upptäckt vid
   kontroll denna dag). **Jollyroom nekade 2026-08-13**
   med motiveringen att kanalens innehåll inte matchar annonsörens produkter eller
   marknadsföringsmål — de omprövar på förfrågan till `support@adtraction.com`.
   Spårlänkarna ligger i `ADTRACTION_PROGRAM` i `eleventy.config.js`. Baby V
   spårar via `go.adt231.net`, Bonti via `in.bonti.se`, Köpbarnvagn via `to.kopbarnvagn.se`
   — ännu fler egna spårdomäner, bygg aldrig en länk av ett ID.
   **Alla live-länkar går mot Babysam, och gör det igen sedan 2026-08-27** — se punkt 2
   för historiken kring Britax Römer Max-Safe Pro, som var flyttad till Baby V mellan
   2026-08-17 och 2026-08-27. Jämförelsen
   2026-08-12 ligger i `research/handlarjamforelse-2026-08-12.md`: Babysam är billigare
   eller likvärdig på varje överlappande produkt och betalar dubbla provisionen. Babyland
   och Stor&Liten var reserv, men båda har avslutat samarbetet (se nedan). Nästa gång ett program godkänns —
   följ checklistan sist i den filen innan någon länk flyttas.
   **Bonti och Köpbarnvagn kontrollerade 2026-09-20 mot checklistan — inga länkar flyttade.**
   Bonti har ett brett och relevant sortiment (Cybex, Thule, Maxi-Cosi, Nuna, BeSafe
   Beyond²) men saknar både Britax Max-Safe Pro och TinySeats Two — de två produkter
   sajten faktiskt länkar — i sin feed, och 5 % är lägre provision än både Babysam (8 %)
   och Baby V (7 %). Fyller ingen av de tre kända luckorna heller: Bonti säljer bara
   BeSafe Beyond² (samma icke-träff som Babyland), ingen CARES-sele, och Axkid Up
   transportväska kostar 999 kr hos Bonti mot 395 kr hos Babysam. Sparad som reserv,
   inget att byta till i dag. Värd att komma ihåg om sortimentet breddas — riktig
   bilbarnstolskatalog, inte bara tillbehör.
   Köpbarnvagn har **ingen produktfeed alls** i Adtraction (ingen "Product Feed"-badge på
   brand-sidan, noll träffar på "bilbarnstol") — namnet stämmer, de säljer barnvagnar, inte
   bilbarnstolar. Irrelevant för nischen i dag. Kan bli aktuellt när breddningen mot
   barnvagn diskuteras (se steg 5), annars ingen uppföljning.
   **Axkid SE (5 %) godkänd 2026-11-06**, ingen spårlänk inlagd än. **Babyland och
   Stor&Liten avslutade samarbetet 2026-11-21** (Adtraction-notiser i Gmail). Ingen
   live-länk gick dit, och båda är strukna ur `ADTRACTION_PROGRAM` 2026-12-08.
   Fortfarande Waiting: Emmaljunga (10 %). Hos Awin står Babyshop SE,
   Lekmer SE och Kids Concept SE som Pending; Babyshop och Lekmer har historiskt 100 %
   approval rate, gemensam programkontakt för de två första är `affiliate@babyshop.se`.
   Kvar att söka när det finns anledning: Safekid, Kid's Concept.
   Emmaljunga har bara ett babyskydd (BeSafe iZi Go Modular X1) plus vagnadaptrar, alltså
   tunnast sortiment för nischen.
   **Ingen SEM på varumärkesnamn** i något av programmen, och Google Shopping är förbjudet
   hos Babyland och Stor&Liten — påverkar inget idag, men låser en eventuell
   Google Ads-satsning.
2. **Tillbehörslänkar i löptexten.** Åtta placeringar kartlagda i
   `research/tillbehorslankar-2026-08-09.md`. Genomfört mot Babysam 2026-08-10:
   köpblocken i `bakatvand-bilbarnstol-vilken-ska-jag-kopa` och `basta-bilbarnstolen`
   (Max-Safe Pro, TinySeats Two), samt placering 1 (bälteskudde, `bilbarnstol-i-taxi`),
   3 (transportväska, `bilbarnstol-flyg-och-hyrbil`) och 6 (bilspegel,
   `bilbarnstol-fram-och-airbag` — omskriven så att den inte påstår något om
   krocksäkerhet, eftersom ingen svensk myndighetskälla om bilbarnstolsspeglar hittats).
   Kvar och medvetet ogjort — samtliga kontrollerade mot Babyland och Stor&Liten
   2026-08-12 utan träff:
   - **Britax Römer Max-Safe Pro tillbaka hos Babysam sedan 2026-08-27.** Var flyttad
     till Baby V 2026-08-17 eftersom Babysam hade stolen slutsåld online i alla färger.
     **Kontrollerad 2026-08-27: Babysam köpbar online igen**, Space Black 3 995 kr
     (ord. 4 995 kr), "28 stycken på väg in i lager", leverans 12–15 vardagar (plus
     Klicka & Hämta i två butiker). Baby V hade samtidigt Dusty Rose i lager för samma
     pris med 1–2 dagars leverans, men provisionsskillnaden (8 % mot 7 %) väger tyngre
     än leveranstiden i den här prisklassen, så länken flyttades tillbaka. `produkter.js`,
     `basta-bilbarnstolen` och `bakatvand-bilbarnstol-vilken-ska-jag-kopa` pekar nu alla
     på Babysam igen, och `annonslankar` i båda guiderna är ändrat i takt med det.
     **Avgjort 2026-08-28: tabellerna anger Folksams pris, aldrig handlarens.**
     Priset i guiderna hade 2026-08-27 ändrats till handlarpriset 3 995 kr, och var
     redan dagen efter fel — Babysam låg 2026-08-28 på 3 495 kr (30 % rabatt från ord.
     4 995 kr, lägsta pris 30 dagar 3 396 kr, 22 st i lager, leverans 2–5 vardagar,
     alltså också inleveransen bekräftad). Alla tre tabeller är därför återställda till
     Folksams 4 495 kr och prisrubriken heter nu **Pris enligt Folksam** i stället för
     "Pris ca". Skälet: raden står i en tabell som återger Folksams test, där de två
     andra raderna (6 299 kr respektive 5 995 kr) inte heller är handlarpriser, och ett
     kampanjpris blir fel inom dagar. Samma resonemang som köpblocket redan bygger på —
     det visar med flit inget pris utan skickar läsaren till "Se aktuellt pris hos
     handlaren". **Skriv aldrig in ett handlarpris i en tabell igen.**
   - **BeSafe Beyond får ingen länk.** Ingen av de tre handlarna säljer originalet, bara
     efterföljaren Beyond², som inte är den stol Folksam testade 2025. Att länka dit vore
     att tillskriva en annan produkt ett testresultat den inte har. Öppnas om ett program
     med den faktiska Beyond godkänns. Att Beyond² är en annan stol är utrett 2026-12-08.
   - **Placering 4 och 5 (åkpåse utanpå selen) är blockerade.** Babysams bilstolsåkpåsar
     är alla av typen barnet ligger *i*, alltså med ett lager mellan sele och kropp —
     precis det guiderna varnar för. Babylands och Stor&Litens åkpåsar är
     barnvagnsmodeller. Ingen länk förrän en produkt av rätt typ hittats och verifierats
     mot tillverkarens beskrivning.
   - Placering 2 (CARES) — säljs inte av någon av de tre. Placering 7 och 8 stryks enligt
     underlaget.
   Mät klickfrekvensen på de fem som ligger inne innan resten läggs in.
3. **Faktakoll — inga kända öppna punkter.** De två kvarvarande punkterna i
   `research/faktakoll-2026-08-09.md` är åtgärdade 2026-08-10: begagnatguiden anger nu att
   godkännandenumret ska börja på 03 eller 04 och att stolar med enbart T-märkning inte får
   användas efter 9 maj 2008, båda belagda mot Transportstyrelsen som numera står i guidens
   källförteckning. Plustestets 56 km/h är belagt direkt mot VTI.
   En bredare genomgång av samtliga tretton guider ligger i
   `research/faktakoll-alla-guider-2026-08-09.md` — elva fynd, alla åtgärdade och live.
   Plustest-tabellen i `basta-bilbarnstolen` bör stämmas av mot VTI kvartalsvis — listan
   uppdateras löpande, och sidan är klientrenderad så den går bara att läsa i webbläsare.
4. **Indexeringen rampar upp normalt** — den är inte flaskhalsen. Den första genomgången
   2026-08-10 ligger i `research/indexering-2026-08-10.md`; tekniken är kontrollerad och
   ren (robots, sitemap, canonical, JSON-LD, unika titlar, ingen noindex), ingen
   kannibalisering (högsta överlapp mellan två guider 6 %) och ingen föräldralös guide.

   **Läget i GSC 2026-08-17, data per 2026-08-14: sju indexerade, fjorton inte.** Upp från
   sex den 10 augusti. Tre orsaker till de fjorton:
   - **Sida med omdirigering (1)** — `http://barnprylsdoktorn.se/`, alltså HTTP-versionen
     som går till HTTPS. Korrekt beteende. **Åtgärda inte, och klicka inte på "Verifiera
     att åtgärder vidtagits".**
   - **Genomsökt – inte indexerad (9)** — hämtade, ännu inte indexerade.
   - **Upptäckt – inte indexerad (4)** — kända, ännu inte hämtade.

   Båda de sista är normala för en domän som är knappt två veckor gammal. **Men om
   "Genomsökt – inte indexerad" ligger kvar efter oktober är det inte längre en kö utan en
   bedömning av sajtens tyngd** — och då är externa länkar svaret, inte fler artiklar.

   Sitemap: status Lyckades, 20 sidor, senast läst 2026-08-14. Skicka inte in den igen.
   Resultatrapporten har två klick totalt och för lite underlag för att visa sökfrågor.

   **Det som avgör takten härifrån är externa länkar** — sajten har i praktiken inga.
   Begär inte omindexering av redan genomsökta sidor; det påverkar bara kön. **Nya URL:er
   är undantaget** — `bilbarnstol-pa-rea` indexeringsbegärdes 2026-08-17 samma dag den
   publicerades.

   **Undantag beslutat 2026-11-07 (Erik): en ny indexeringsbegäran för `bilbarnstol-pa-rea`
   inför Black Friday 27 november.** Guiden har varit "Genomsökt – inte indexerad" sedan
   genomsökningen 2026-08-18, och säsongstoppen ligger tre veckor bort. Undantaget gäller
   bara den här sidan och den här gången. Regeln ovan gäller fortfarande för alla andra
   genomsökta sidor. Begäran görs för hand i Search Console → Granskning av webbadress,
   eftersom molnmiljön inte når Search Console. **Läget 2026-11-07, ur `data/dashboard.json`:**
   5 av 24 indexerade sedan augusti, 14 guider "Genomsökt – inte indexerad", 0 hänvisande
   domäner. Det är alltså passerat oktober, gränsen ovan för när läget ska läsas som en
   bedömning av sajtens tyngd och inte längre som en kö.
   **Tre guider har aldrig genomsökts, kontrollerat 2026-11-21:** `isofix-eller-balte`,
   `baltesstol-eller-balteskudde` och `i-size-vs-vikt` har `sistaCrawl: null` i varje
   dashboardkörning sedan augusti. Statusen växlar mellan "Upptäckt – inte indexerad"
   och "Webbadressen är okänd för Google" från vecka till vecka. Det är brus i Googles
   realtidsstatus, ingen förändring. **Inget tekniskt fel:** alla tre svarar 200, står i
   sitemapen, har canonical mot sig själva, saknar noindex och har 8–14 inlänkande
   sidor, fler än `basta-bilbarnstolen` som är genomsökt. Det är Googles prioritering av
   en sajt utan externa länkar. Felsök det inte igen. Eftersom de aldrig genomsökts gäller
   inte regeln mot omindexering ovan. En manuell indexeringsbegäran för de tre är
   tillåten, och görs för hand i Search Console.
   **Gjort 2026-12-08:** indexering begärd för alla tre, via Claude in Chrome i Eriks
   inloggade Chrome. Search Console går alltså att styra den vägen, till skillnad från GA.
   **Bing Webmaster Tools finns sedan augusti** (inloggning med Google), sitemapen läst
   senast 2026-12-03, 24 URL:er. Bing gav 8 klick och 243 visningar på tre månader, alltså
   mer än Google. **Cloudflare Crawler Hints är på**, så Bing och andra IndexNow-motorer
   får besked när en sida ändras. Inget av de två behöver göras igen.
   Svagast internt länkade är `bilbarnstol-i-taxi`, `bilbarnstol-flyg-och-hyrbil`,
   `basta-bilbarnstolen` och `montera-bilbarnstol-steg-for-steg`. Kanalen hos Adtraction
   anger 30 unika besökare i månaden — uppdatera den siffran när den stiger, det är enda
   fältet som går att redigera i efterhand.

   **Trafiken, hämtad från Cloudflare Web Analytics av måndagsjobbet:**

   <!-- TRAFIK:START -->
   *Hämtad automatiskt 2026-12-07 av `scripts/hamta-statistik.js` från Cloudflare
   Web Analytics, botar bortfiltrerade.
   Skriv inte i blocket för hand — det skrivs över varje måndag.*

   | | 7 dagar | 30 dagar |
   |---|---|---|
   | Besök | 11 | 50 |
   | Sidvisningar | 11 | 50 |
   | **Samtliga `/guider/`-sidor, besök** | **4** | **0** |

   Mest besökta sökvägar, 30 dagar (2026-11-07–2026-12-07):

   | Sökväg | Besök 7 d | Besök 30 d |
   |---|---|---|
   | `/` | 3 | 30 |
   | `/plustestade-bilbarnstolar/` | 4 | 20 |
   | `/guider/baltesstol-eller-balteskudde/` | 2 | 0 |
   | `/guider/montera-bilbarnstol-steg-for-steg/` | 1 | 0 |
   | `/guider/bilbarnstol-i-taxi/` | 1 | 0 |
   <!-- TRAFIK:END -->

   Referrers och länder ingår inte i blocket — de läses i Cloudflare Web Analytics.
   Manuell avläsning 2026-08-18, Exclude bots = Yes: 49 besök på 7 dagar och 150 på 21,
   varav 140 på `/`, 10 på `/vilken-bilbarnstol/` och noll på guiderna. Referrers 21 dagar:
   130 direkt, 10 `secure.adtraction.com`, 10 `bing.com`, noll Google. Länder 7 dagar:
   33 USA, 9 Sverige, resten enstaka.

   **Läs siffrorna rätt — bedömningen från 2026-08-18 står kvar: sajten har inga läsare.**
   Nästan all trafik är direkta anrop mot `/` från USA med en sidvisning per besök — det är
   skannrar och botar som Cloudflares botfilter inte fångar, inte människor. De tio besöken på
   väljaren sammanfaller med de tio från `secure.adtraction.com` och är rimligen Adtractions
   egen granskning av kanalen. **Guiderna har noll besök på tjugoen dagar.** Allt
   innehållsarbete som gjorts sedan lanseringen har alltså ännu inte nått en enda läsare, och
   det beror inte på innehållet utan på att sajten är osynlig i Google.

   Konsekvenser: `sorteraEfterBesok` sorterar på brus och kommer göra det ett bra tag till.
   `popularitet.json` innehöll fram till 2026-08-21 en siffra (montera-guiden, 10) som
   inte gick att hitta igen i Web Analytics, och som pinnade den guiden överst på
   startsidan och `/guider/`. **Jobbet var aldrig trasigt.** Körningarna 2026-08-10 och
   2026-08-17 gick båda igenom — den andra hade inget att committa eftersom den räknade
   fram exakt samma siffra, och därför står den senaste statistikcommiten 2026-08-10.
   Felet var måttet: filen fylldes med **sidvisningar** medan gränssnittet visar **besök**,
   och Cloudflare räknar ett besök först när sidan öppnas från en annan domän. Tio
   sidvisningar och noll besök på samma guide är alltså ingen motsägelse — det är tio
   klick vidare från startsidan. Åtgärdat 2026-08-21: skriptet skriver besök i stället för
   sidvisningar, loggar sidvisningarna separat och nollställer filen när rader kommer men
   inget guide-besök finns. `popularitet.json` är `{}` och sorteringen faller tillbaka på
   nyast först. Måndagsjobbet skriver dessutom trafikblocket nedan först från och med
   körningen 2026-08-24 — funktionen fanns inte vid förra körningen. Core Web Vitals
   visar mycket rött på INP; med det här underlaget är siffran dock brus och ska inte
   åtgärdas ännu.

   **Länkoutreach avslutad 2026-12-08, Eriks beslut.** Den startade 2026-08-18 och
   stannade efter tio mejl (19–27 augusti): ett riktigt svar, noll studsar, noll länkar,
   och inga uppföljningar skickade. Erik vill inte fortsätta med outreach. Föreslå den
   inte igen. Logg och utfall ligger arkiverade i `research/lankprospekt-2026-08-18.md`.
   Bedömningen ovan att externa länkar avgör takten står kvar som analys. Det som återstår
   för att flytta nålen är alltså sajten själv och sök, se Kanaler.
5. **Fler artiklar — skriv efter kalendern, inte efter listan.** Och skriv färre: så länge
   sajten saknar externa länkar är artikel nummer sjutton inte det som flyttar nålen.
   `i-size-vs-vikt` utökades 2026-08-18 från 618 till cirka 1 140 ord med avsnitt om att
   R44-stolar fortfarande får användas efter säljstoppet 1 september 2024, hur etiketten
   läses, vad R129 lade till och att godkännandet är ett golv och inte ett kvalitetsbetyg.
   Faktakollen ligger i `research/faktakoll-i-size-vs-vikt-2026-08-18.md`. Indexeringen tar fyra till
   åtta veckor på den här domänen, så en säsongsguide måste ligga ute två till tre månader
   före toppen.
   `bilbarnstol-pa-rea` är publicerad 2026-08-17 med sikte på Black Friday **27 november
   2026**. Underlaget ligger i `research/reaguiden-underlag-2026-08-17.md` och faktakollen
   i `research/faktakoll-bilbarnstol-pa-rea-2026-08-17.md`. **Guiden är medvetet evergreen**
   — den ska ranka på "bilbarnstol rea" året runt och får inte skrivas om till en
   Black Friday-landningssida. Enda årliga underhållet är datumet i avsnittet
   "När är det rea på bilbarnstolar?".
   Kvar av sökordsluckorna i `research/sokordsluckor-2026-08.md`: *bilbarnstolsregler i
   andra länder*, som ska skrivas i mars–april inför resesäsongen och kräver löpande
   underhåll med datum och källa per land.
   Fråga Erik innan du börjar på nästa. Diskuterad breddning: cykelbarnstol, cykelkärra
   och barncykelhjälm först, barnvagn därefter — men de är vårsäsong, så de hör hemma i
   januari–februari, inte nu.
   **Bedömt 2026-12-08: inget nytt innehåll påbörjas i december.** Antagandet om fyra till
   åtta veckors indexering höll inte: `bilbarnstol-pa-rea` publicerades 17 augusti och var
   fortfarande inte indexerad vid Black Friday, och fjorton guider står som "Genomsökt –
   inte indexerad". En ny sida hamnar i samma kö, så säsongsräkningen är inte det som
   avgör förrän sajten har länkar. Cykelguiderna skrivs i
   januari enligt `research/cykel-plan-2026-08-19.md`, men stäm först av affiliateläget:
   planen räknade med Babyland för cykelsits, och det samarbetet är avslutat. Reglerna i
   andra länder ligger kvar i mars–april.
   **Utkast till tre cykelguider klara 2026-12-09** i `utkast/`, på egen vinkel var:
   cykelsits (klasserna A15/A22/C15 och hur länge 15 kg räcker), cykelhjälm (grönt
   spänne, två av nio i Folksams test 2025) och cykelkärra/lådcykel (hjälmlagen gäller
   tvåhjulig cykel, kärran räknas som del av cykeln). Faktakoll och publiceringssteg i
   `research/faktakoll-cykelguider-2026-12-09.md`. Publiceras tidigast i januari, efter
   indexeringsavläsningen 22 december och Eriks granskning. Den guiden är också den mest länkbara av de
   planerade, eftersom uthyrare och resesajter kan använda den.
6. **Google Analytics.** **Åtgärdat 2026-08-23, av Erik själv i gränssnittet:**
   datalagring höjd från två till fjorton månader, och Search Console länkad till
   egendomen. **GA:s gränssnitt går inte att styra med webbläsarautomation** — appen
   fastnar på "Läser in ..." i en automatiserad flik, bekräftat både 2026-08-21 och
   2026-08-23 (deep link till egendoms-ID p550859009 studsade dessutom till en annan
   egendom, p551118288, i den automatiserade fliken). Datorstyrning på Eriks Mac är
   ingen väg runt det: webbläsare kan bara beviljas i läsläge, alltså utan klick.
   Cloudflares dashboard fastnar likadant. De här två sakerna kräver alltså alltid att
   Erik klickar själv — försök inte igen med automation.
   Mät-ID och egendomsuppgifter står under Teknik. Bannern och dess regler står under
   Komponenter. Data börjar samlas in först efter deploy, och GA rapporterar bara de
   besökare som tryckt Godkänn — Cloudflare Web Analytics är fortsatt det som räknar alla.
7. **Dashboarden är i drift sedan 2026-08-27.** Alla tre behörigheter klara (Search
   Console och GA4 var redan satta manuellt tidigare, secreten `GOOGLE_SA_KEY` och
   variabeln `GA4_PROPERTY_ID` lades till i repot 2026-08-27), och Bot Fight Mode-buggen
   som gav `sitemapUrler: 0` är löst, se Dashboard-avsnittet ovan. Körs nattligt 03:30 UTC,
   eller manuellt från Actions-fliken vid behov (tre till fyra minuter, mest
   URL-granskning). Första fungerande publicering som Artifact: samma dag.
8. **Löpande UX- och mobilgenomgång** med `ux-granskning`-skillen.

Den här listan är färskvara. Blir ett steg klart, stryk det i samma commit — och lägg till
guiden i innehållstabellen ovan när en ny publiceras.
