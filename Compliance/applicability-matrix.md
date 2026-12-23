# MediNova – Matris över regelverkens tillämplighet

**Version:** 1.1 · **Datum:** 2026-12-23 · **Team:** Kossorna

Preliminär bedömning, inte juridisk rådgivning. Slutsatserna är villkorade av kända fakta och kan ändras när informationsluckorna besvaras.

**Underlag:** Workshop 4 – MediNova Fact Sheet, lärarens Applicability matrix, A/E/U-loggen och officiella källor.

## Statusar
- **Sannolikt relevant:** kända fakta pekar tydligt på att regelverket gäller
- **Villkorat relevant:** gäller bara om ett visst villkor uppfylls
- **Ej fastställt utifrån tillgängliga fakta:** fakta räcker inte för att säga att det gäller
- **Kräver vidare utredning:** mer information behövs innan en bedömning kan göras

## Gäller nu – version 1.1

| Regelverk | Syfte | Typ | Villkor för tillämplighet | Kända fakta | Preliminär status | Saknad information | Källa | Nästa steg |
|---|---|---|---|---|---|---|---|---|
| GDPR (EU 2016/679) | Skydd av personuppgifter | EU-förordning | Behandling av personuppgifter, automatiserad eller manuell i register | Hanterar hälsodata (särskild kategori) och personnummer (personuppgift, men inte särskild kategori) i patientportal och journalsystem (E-008). Använder extern IT-leverantör och Microsoft 365 (E-009). | Sannolikt relevant | Finns biträdesavtal med IT-leverantören, Microsoft och andra som hanterar patientdata? (U-031) | GDPR art. 2.1, 9.1, 9.2 h, 9.3 och 28.1–28.3 | Begär biträdesavtalen |
| NIS2 (EU 2022/2555) / cybersäkerhetslagen (2025:1506) | Cybersäkerhet i samhällsviktiga sektorer | EU-direktiv / svensk lag | Sektor (hälso- och sjukvård) och minst medelstort företag. Undantag från storlekskravet finns i 1 kap. 5 §. | Vårdgivare med cirka 60 anställda (Fact Sheet) | Sannolikt relevant | Antal årsarbetskrafter, omsättning och balansomslutning. Kan en störning ha betydande påverkan på liv och hälsa (1 kap. 5 §)? (U-032) | Cybersäkerhetslagen 1 kap. 3–5 §; NIS2 art. 2 och bilaga 1 punkt 5; direktiv 2011/24/EU art. 3 g; rekommendation 2003/361/EG bilagan art. 2 och 5 | Fråga MediNova om årsarbetskrafter, omsättning och balansomslutning |
| CER (EU 2022/2557) / lag (2026:2139) | Motståndskraft hos kritiska verksamheter | EU-direktiv / svensk lag (gäller från 1 januari 2027) | En myndighet beslutar i det enskilda fallet. Kräver bland annat samhällsviktig tjänst, kategori i CER-bilagan, kritisk infrastruktur i Sverige och att en incident skulle få en betydande störande effekt. | Vårdgivare (sektorn finns i bilagan). Okänt om MediNova är utpekad (E-015). | Villkorat relevant | Har eller kommer MediNova att identifieras som kritisk? (U-026) | CER art. 6 och bilagan; lag (2026:2139) 2 kap. 1–2 § | Fråga MediNova och följ upp efter 1 januari 2027 |
| PCI-DSS | Skydd av kortdata | Branschstandard (krav via avtal, inte lag) | Aktörer som lagrar, behandlar eller överför kortdata, även merchants som tar emot kortbetalningar. Omfattningen beror på hur mycket som är utlagt. | Tar emot kortbetalningar (E-009) och använder en extern betalleverantör (Fact Sheet) | Villkorat relevant | Rör kortdata MediNovas egna system? (U-027) Vilken leverantör och vilket dataflöde? (U-018) Tas kort emot på plats? | PCI DSS SAQ A v4.0, Merchant Eligibility Criteria (s. iv) | Kartlägg betalflödet och läs avtalet med betalleverantören |
| CRA (EU 2024/2847) | Säkerhet i produkter med digitala delar | EU-förordning | Tillverkare, importörer och distributörer av produkter med digitala delar. Medicintekniska produkter enligt MDR (2017/745) undantas. | Använder uppkopplad diagnostisk utrustning (E-009). **Antagande:** MediNova tillverkar, importerar eller distribuerar inte sådana produkter (A-014). | Ej fastställt utifrån tillgängliga fakta | Stämmer antagandet? Vilka produkter köps in och från vem? | CRA art. 2, 13, 19 och 20 | Bekräfta A-014. Överväg CRA som krav vid inköp. |
| DORA (EU 2022/2554) | Digital motståndskraft i finanssektorn | EU-förordning | Finansiella entiteter enligt art. 2.1 och deras kritiska IT-leverantörer | Vårdgivare, finns inte i listan i art. 2.1 | Ej fastställt utifrån tillgängliga fakta | Inget som tyder på finansiell verksamhet | DORA art. 2.1 | Ingen åtgärd, ompröva om verksamheten ändras |
| ISO/IEC 27001 | Ledningssystem för informationssäkerhet (ISMS) | Standard för ledningssystem | Frivillig. Kraven gäller när en organisation hävdar överensstämmelse. Kan stödja NIS2-arbetet. | Certifieringar är okända (E-015) | Ej fastställt utifrån tillgängliga fakta | Har MediNova någon certifiering? (U-028) | ISO/IEC 27001 avsnitt 1 (Scope) | Fråga MediNova |

## Officiella källor
- [GDPR (EU 2016/679)](https://eur-lex.europa.eu/legal-content/SV/TXT/HTML/?uri=CELEX:32016R0679)
- [NIS2 (EU 2022/2555)](https://eur-lex.europa.eu/legal-content/SV/TXT/HTML/?uri=CELEX:32022L2555)
- [Cybersäkerhetslagen (2025:1506)](https://data.riksdagen.se/dokument/sfs-2025-1506.html)
- [Rekommendation 2003/361/EG, företagsstorlek](https://eur-lex.europa.eu/legal-content/SV/TXT/HTML/?uri=CELEX:32003H0361)
- [CER (EU 2022/2557)](https://eur-lex.europa.eu/legal-content/SV/TXT/HTML/?uri=CELEX:32022L2557)
- [Lag (2026:2139) om motståndskraft hos kritiska verksamhetsutövare](https://data.riksdagen.se/dokument/sfs-2026-2139.html)
- [CRA (EU 2024/2847)](https://eur-lex.europa.eu/legal-content/SV/TXT/HTML/?uri=CELEX:32024R2847)
- [DORA (EU 2022/2554)](https://eur-lex.europa.eu/legal-content/SV/TXT/HTML/?uri=CELEX:32022R2554)
- [PCI DSS SAQ A v4.0](https://listings.pcisecuritystandards.org/documents/PCI-DSS-v4-0-SAQ-A.pdf)
- [ISO/IEC 27001](https://www.iso.org/standard/27001)

## Avgränsning
MDR (medicintekniska produkter, 2017/745) tas inte med som egen rad. CRA art. 2 undantar produkter som omfattas av MDR.

## Incidentrapportering
Alla incidenter ska inte anmälas automatiskt. Det beror på risken och hur allvarlig incidenten är.

- **GDPR art. 33.1:** anmälan till IMY inom 72 timmar från att MediNova fått vetskap om incidenten, såvida det inte är osannolikt att den medför en risk för personers rättigheter och friheter.
- **NIS2 art. 23:** gäller betydande incidenter. Tidig varning inom 24 timmar, incidentanmälan inom 72 timmar och slutrapport senast en månad efter anmälan.

**Koppling till MediNova:** det finns en obekräftad uppgift om att en patient har sett en annan patients uppgifter (U-030). Bekräftas den behöver MediNova bedöma om den ska anmälas. Vem som ansvarar för det är okänt (U-029).

## Att undersöka senare
- Anmälningsplikt enligt cybersäkerhetslagen, om MediNova omfattas.

## Ändringar
| Version | Datum | Ändring |
|---|---|---|
| 1.0 | 2026-12-17 | Första preliminära matrisen. |
| 1.1 | 2026-12-23 | Kopplad till A/E/U-loggen. NIS2: årsarbetskrafter och undantag. CER: svensk lag tillagd. PCI-DSS: eget ansvar som merchant. CRA: uppgift ändrad till antagande. Incidentrapportering: villkor för anmälan. Direkta källänkar tillagda efter granskning. |

**AI-användning:** AI har använts för att strukturera matrisen, föreslå formuleringar och hitta källor. Martin har läst de centrala bestämmelserna i källorna. Se AI-use loggen.

---

## Historik – version 1.0 (2026-12-17), förkortad, gäller inte längre

| Regelverk | Kända fakta | Preliminär status | Saknad information | Nästa steg |
|---|---|---|---|---|
| GDPR | Hanterar hälsodata och personnummer (känsliga uppgifter) | Sannolikt relevant | – | Koppla till risker kring patientdata |
| NIS2 | Vårdgivare med cirka 60 anställda | Sannolikt relevant | Exakt antal anställda | Koppla till risker och leverantörskedjan |
| CER | Vårdgivare, okänt om MediNova är utpekad | Villkorat relevant | Är MediNova utpekad som kritisk entitet? | Lägg som unknown i A/E/U |
| PCI-DSS | Extern betalleverantör sköter betalningar | Villkorat relevant (främst betalleverantören) | Rör kortdata MediNovas egna system? | Kontrollera avtal med betalleverantören |
| CRA | MediNova tillverkar, importerar eller distribuerar inte | Ej fastställt (krav på leverantörer) | Vilka produkter köps in och från vem? | Kan ställas som krav vid inköp |
| DORA | Vårdgivare, finns inte i listan | Ej fastställt | – | – |
| ISO/IEC 27001 | Certifieringar har inte granskats | Inget krav, kan stödja NIS2 | Har MediNova någon certifiering? | Undersök om den behövs |