# Faktakoll — Minikid 4 Pro och Beyond², 2026-12-08

De två öppna faktafrågorna som mejlades till Axkid (2026-08-20) och förbereddes till BeSafe
fick aldrig svar. Outreachen är avslutad, så frågorna är besvarade här ur publika
primärkällor i stället. Allt hämtat 2026-12-08.

## Fråga 1 — omfattar VTI-0041 Axkid Minikid 4 Pro?

**Svar: Axkid säger ja, offentligt och skriftligt. VTI skriver fortfarande inte ut namnet.**

| Källa | Ordagrant |
|---|---|
| VTI, plustestlistan | `VTI-0041 \| Axkid Minikid 3, Minikid 4 \| 125 cm` — oförändrat sedan 2026-08-19. Ingen egen rad för Pro eller Max. |
| Axkid, pressmeddelande 2025-03-05 (Mynewsdesk) | "Minikid 4 Max and Minikid 4 Pro have passed the Swedish Plus Test". Om Pro: "offers the same trusted safety with a streamlined design at a more affordable price" — skillnaden mot Max är 2 lutningslägen i stället för 3, färre färger, inga magnetiska selhållare. |
| Axkid, produktsidan Minikid 4 Pro | "Plus Test NEW – 125 CM", "It is approved by the Swedish Plus Test", "Certificate: UN R129", "Height: 61–125 cm", "Up to 36kg". |
| Folksam | Raden heter fortfarande `Axkid Minikid 3/Minikid 4/Minikid 4 Max`, testår 2023, betyg 4. **Pro finns inte.** |
| ADAC, test maj 2026 | Minikid 4 Pro: "Testergebnis 3,6", "Sicherheit 2,8" (tysk skala, lägre är bättre — 3,6 är "ausreichend"). Ett annat prov än Folksams, med andra regler. |

**Slutsats.** Plustestet för Pro är nu belagt mot tillverkarens egen skriftliga uppgift, och
VTI-0041 räknar upp "Minikid 4" utan att avgränsa varianterna. Det räcker för att skriva
att **Axkid uppger** att Pro är plustestad — attribuerat, inte som VTI:s ord. Folksams betyg
gäller fortfarande inte Pro och får aldrig skrivas ut för den. Det som återstår obesvarat
är bara om VTI formellt räknar Pro under samma nummer; det går inte att läsa ut ur någon
publik källa.

## Fråga 2 — är BeSafe Beyond² samma stol som Beyond?

**Svar: nej. Beyond² är en vidareutvecklad stol med samma gränser. Folksams betyg följer inte med.**

BeSafes svenska sajt, tekniska data sida vid sida:

| | Beyond (+ Beyond bas) | Beyond² |
|---|---|---|
| Status hos BeSafe | "Hyra" — säljs inte längre, bara uthyrning | "Nyhet", rek. pris "Från 5.999 kr" |
| Längd | 61 - 125 cm | 61 - 125 cm |
| Vikt (max) | 22 kg | 22 kg |
| Lutningslägen / huvudstöd / benutrymme | 6 / 11 / 3 | 6 / 11 / 3 |
| Bas | Beyond-basen | Beyond-basen |
| Godkännande | (ej angivet på sidan) | "UN R129 (61-105 cm i-Size, 105-125 cm Specific vehicle)" |
| Plustest | "PLUS-testgodkänd" | "Plustestad" |

Det som skiljer, enligt BeSafe själva på Beyond²-sidan:
- "Vi har designat insidan av sätet för att göra det ännu rymligare"
- "Dynamic Force Absorber™" och "Ergo Cushion™" — finns inte i listan för Beyond
- Allaboutcarseats (brittisk återförsäljare, bara som stöd): "an upgraded version of the BeSafe Beyond 360"

**Slutsats.** Plustestet gäller båda (VTI-0045 skriver ut `Beyond, Beyond 2, Beyond B`).
Folksams betyg 3 och Bra val 2025 gäller Beyond, och Beyond säljs inte längre ny. Sajtens
linje — ingen länk till Beyond² från texten om Folksams test — är alltså rätt, och punkten
kan stängas: den ska inte omprövas, eftersom Beyond² inte "visar sig vara samma stol".

## Föreslagna ändringar

### F1 — Pro-stycket är inaktuellt  [BÖR ÅTGÄRDAS]

**Fil:** `src/artiklar/efterfoljare-samma-stol.md`, rad 61–63

**FÖRE (ordagrant):**
> **Axkid Minikid 4, Pro och Max.** Här är det knivigare. VTI-0041 säger `Axkid Minikid 3, Minikid 4`. Varken Pro eller Max står utskrivet. Folksam listar å sin sida `Minikid 3/4/4 Max` som plustestad, vilket täcker Max. För **Pro** har jag inte hittat något belägg hos VTI under det namnet — och den marknadsförs ändå som plustestad i handeln.
>
> Det kan mycket väl vara så att Pro är samma godkända stol med en annan utrustningsnivå. Men det är inget jag kan slå fast, och därför gör jag det inte. **Fråga butiken eller Axkid vilket plustestnummer som gäller för just Pro innan du utgår från att det gör det.** Ett godkännande som ingen kan hänvisa till ett nummer är inget godkännande.

**EFTER (förslag):**
> **Axkid Minikid 4, Pro och Max.** Här är det knivigare. VTI-0041 säger `Axkid Minikid 3, Minikid 4`. Varken Pro eller Max står utskrivet. Axkid skriver däremot själva att både Pro och Max har klarat plustestet, upp till 125 cm. Pro är en enklare variant av Max, med färre lutningslägen. Plustestet för Pro har alltså tillverkarens ord bakom sig, men inte VTI:s.
>
> Folksams betyg är en annan sak. Folksam listar `Minikid 3/4/4 Max` med betyg 4. **Pro finns inte med**, så betyget gäller inte den, hur lik den än är.

### F2 — Beyond-stycket kan säga varför  [KOSMETISKT]

**Fil:** `src/artiklar/efterfoljare-samma-stol.md`, rad 59

**FÖRE (ordagrant):**
> Beyond 2 är plustestad enligt VTI-0045 — men Bra val-märkningen tillhör Beyond.

**EFTER (förslag):**
> Beyond 2 är plustestad enligt VTI-0045 — men Bra val-märkningen tillhör Beyond. BeSafe beskriver Beyond 2 som en nyhet med omgjord insida och ny stötdämpning. Gränserna är desamma, men det är en vidareutvecklad stol.

### F3 — Källor i samma guide

Lägg till efter Folksam-raden:
> - [Axkid — Minikid 4 Max och Minikid 4 Pro](https://www.mynewsdesk.com/axkid/pressreleases/axkid-introduces-minikid-4-max-and-minikid-4-pro-tested-beyond-standards-3373488) — tillverkarens uppgift om plustestet, 2025-03-05
> - [BeSafe — Beyond²](https://www.besafe.com/sv/bilstolar/bilbarnstolar/besafe-beyond-2/) — teknisk information, avläst 2026-12-08

Sätt `uppdaterad: 2026-12-08` i frontmatter.

### F4 — CLAUDE.md

- Stycket **"Öppen punkt, kontrollerad mot källorna 2026-08-21"** under Innehåll ersätts med
  läget ovan: Pro plustestad enligt Axkid (attribuera), aldrig Folksam-betyg för Pro.
- **"BeSafe Beyond får ingen länk"** under Nästa steg punkt 2: stryk "eller om Beyond² visar
  sig vara samma stol" och skriv att det är utrett 2026-12-08 — det är det inte.

Säkerhetssiffror (längd, vikt) ändras inte i något av förslagen.

## Källförteckning (hämtat 2026-12-08)

- VTI, plustestade bilbarnstolar — https://www.vti.se/tjanster/laboratorium-och-provning/krocksakerhetsprovning/bilbarnstolar/plustestet/plustestade-bilbarnstolar
- Folksam, bilbarnstolar — https://www.folksam.se/tester-och-goda-rad/vara-tester/bilbarnstolar
- Axkid, pressmeddelande 2025-03-05 — https://www.mynewsdesk.com/axkid/pressreleases/axkid-introduces-minikid-4-max-and-minikid-4-pro-tested-beyond-standards-3373488
- Axkid, Minikid 4 Pro — https://axkid.com/uk/product/minikid-4-pro/
- ADAC, Axkid Minikid 4 Pro — https://www.adac.de/rund-ums-fahrzeug/ausstattung-technik-zubehoer/kindersitze/kindersitztest/marken/axkid/axkid-minikid-4-pro-id-941/
- BeSafe, Beyond² — https://www.besafe.com/sv/bilstolar/bilbarnstolar/besafe-beyond-2/
- BeSafe, Beyond + Beyond bas — https://www.besafe.com/sv/bilstolar/bilbarnstolar/beyond--beyond-bas/
- All About Car Seats, Beyond² 360 — https://allaboutcarseats.co.uk/store/extended-rearward-facing-isofix/besafe-beyond%C2%B2-360/
