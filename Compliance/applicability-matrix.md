# MediNova – Preliminär matris över regelverkens tillämplighet

Preliminär bedömning, inte juridisk. Underlag: Workshop 4 – MediNova Fact Sheet och Applicability matrix.

## Statusar
- **Sannolikt relevant:** kända fakta pekar tydligt på att regelverket gäller
- **Villkorat relevant:** gäller bara om ett visst villkor uppfylls
- **Ej fastställt utifrån tillgängliga fakta:** fakta räcker inte för att säga att det gäller
- **Kräver vidare utredning:** mer information behövs innan en bedömning kan göras

## Matris

| Regelverk | Syfte | Typ | Villkor för tillämplighet | Kända fakta | Preliminär status | Saknad information | Källa | Nästa steg |
|---|---|---|---|---|---|---|---|---|
| GDPR (EU 2016/679) | Skydd av personuppgifter | EU-förordning | Behandling av personuppgifter, automatiserad eller manuell i register | Hanterar hälsodata och personnummer (känsliga uppgifter) | Sannolikt relevant | – | GDPR art. 2.1 (tillämpningsområde) och art. 9 (särskilda kategorier, hälsa); eur-lex.europa.eu, imy.se | Koppla till risker kring patientdata |
| NIS2 (EU 2022/2555) / cybersäkerhetslagen | Cybersäkerhet i samhällsviktiga sektorer | EU-direktiv / svensk lag | Sektor (hälso- och sjukvård) och storlek (minst medelstort företag, 50 anställda eller fler) | Vårdgivare med cirka 60 anställda | Sannolikt relevant | Exakt antal anställda (Fact Sheet anger "cirka 60") | Cybersäkerhetslagen 1 kap. 3–4 §; NIS2 art. 2 och bilaga 1 punkt 5; direktiv 2011/24/EU art. 3 g; rekommendation 2003/361/EG bilaga art. 2 | Koppla till risker och leverantörskedjan |
| CER (EU 2022/2557) | Motståndskraft hos kritiska entiteter | EU-direktiv | Gäller bara om medlemsstaten pekar ut verksamheten som kritisk entitet | Vårdgivare (sektorn finns i bilagan), okänt om MediNova är utpekad | Villkorat relevant | Är MediNova utpekad som kritisk entitet? | CER art. 6 (identifiering senast 17 juli 2026) och bilagan (hälso- och sjukvård); eur-lex.europa.eu | Lägg som unknown i A/E/U |
| PCI-DSS | Skydd av kortdata | Branschstandard | Aktörer i betalkedjan som lagrar, behandlar eller överför kortdata (merchants, service providers) | Extern betalleverantör sköter betalningar (Fact Sheet), skild från extern IT-support | Villkorat relevant (främst betalleverantören) | Rör kortdata MediNovas egna system? | pcisecuritystandards.org; Workshop 4 – MediNova Fact Sheet | Kontrollera avtal med betalleverantören |
| CRA (EU 2024/2847) | Säkerhet i produkter med digitala delar | EU-förordning | Tillverkare, importörer och distributörer av uppkopplade produkter med digitala delar; medicintekniska produkter enligt MDR (2017/745) undantas | MediNova köper och använder produkter, tillverkar, importerar eller distribuerar inte | Ej fastställt utifrån tillgängliga fakta (krav på leverantörer) | Vilka produkter köps in och från vem? | CRA art. 2 (tillämpningsområde, undantag MDR) och art. 13, 19, 20 (skyldigheter); eur-lex.europa.eu | Kan ställas som krav vid inköp |
| DORA (EU 2022/2554) | Digital motståndskraft i finanssektorn | EU-förordning | Finansiella entiteter enligt art. 2.1 (kreditinstitut, betalningsinstitut, värdepappersföretag, försäkringsföretag m.fl.) och deras kritiska IT-leverantörer | MediNova är vårdgivare och finns inte i listan | Ej fastställt utifrån tillgängliga fakta | – | DORA art. 2.1; eur-lex.europa.eu | – |
| ISO/IEC 27001 | Ledningssystem för informationssäkerhet (ISMS), inkl. riskbedömning och riskbehandling | Standard för ledningssystem | Frivillig; kraven gäller när en organisation hävdar överensstämmelse | Certifieringar har inte granskats | Inget krav, kan stödja NIS2 | Har MediNova någon certifiering? | ISO/IEC 27001 avsnitt 1 (Scope); iso.org | Undersöka om den behövs |

## Avgränsning
MDR (medicintekniska produkter, 2017/745) tas inte med. Kraven ligger på tillverkaren, och MediNova kontrollerar CE-märkningen vid inköp. CRA art. 2 undantar dessutom produkter som omfattas av MDR.

## Unknowns till A/E/U-loggen
- U-xxx: Är MediNova utpekad som kritisk entitet enligt CER?
- U-xxx: Rör kortdata MediNovas egna system, eller bara betalleverantörens?
- U-xxx: Har MediNova någon ISO 27001-certifiering eller annan certifiering?
- U-xxx: Vem hos MediNova ansvarar för incidentrapportering enligt NIS2 och GDPR?

## Att undersöka senare
- Anmälningsplikt enligt cybersäkerhetslagen: påverkar inte om MediNova omfattas, men är relevant när vi bedömer om MediNova *följer* lagen.
- Misstänkt incident (en patient kunde se en annan patients data): har den rapporterats? Enligt NIS2 art. 23.4 gäller tidig varning inom 24 h, incidentanmälan inom 72 h och slutrapport senast en månad efter anmälan. Enligt GDPR art. 33.1 ska den anmälas till IMY inom 72 h.