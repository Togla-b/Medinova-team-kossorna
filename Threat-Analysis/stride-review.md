# MediNova – STRIDE-review

**Kurs:** ITSX26 – Kurs 3 · **Team:** Kossorna · **Datum:** 2026-12-16
**Status:** Preliminär analys för gruppgranskning
**Flöde 1:** Gabriel – Patientinloggning · **Flöde 2:** Algot – Laboratoriesvar
**Threat records:** [Threat Records](threat-records.md)

> **Gäller nu (2026-12-23)**
> - **Hot-ID:** T-01 till T-10 gäller bara i den här filen och i `threat-records.md`. I `medinova-stride-hotidentifiering.md` betyder samma nummer andra hot.
> - **Prioritering:** Prioriteringen i den här filen är preliminär. Gruppens aktuella tre prioriterade hot finns i [Threat Model v1.1](threat-model-v1.1.md): F2-I (T-04), F1-S (T-01) och F2-R (T-10).

## Syfte och avgränsning

Identifiera möjliga hot mot patientinloggning och hämtning av laboratoriesvar. Analysen omfattar enbart flöde 1 och 2 och följer arbetsgången i STRIDE.pdf:

1. Identifiera element och dataflöden.
2. Gå igenom STRIDE per element/flöde.
3. Beskriv hotet (hot → mål → väg → konsekvens).
4. Föreslå motåtgärder (förebygga, detektera, svara, återhämta).

**Underlag:** Data flows.pdf (inklusive lärarens "Questions for students"), gruppens A/E/U-logg, Data_flows.md, Trust-boundaries.md och uppgift från Robert (IT, MediNova, rollspel 16/12). Inga scenarier är påhittade utanför detta underlag.

- **Evidens:** vad underlaget anger.
- **Antagande:** kan vara sant men är inte verifierat.
- **Unknown:** behöver undersökas.

Hoten är möjliga scenarier, inte bekräftade sårbarheter.

---

## Steg 1 – Element och dataflöden

### Flöde 1 – Patientinloggning

| Typ | Element | Funktion enligt underlaget |
|---|---|---|
| Extern enhet | Patient (A01) | Anger användarnamn och lösenord |
| Process | Patientportal (A04) | Skickar autentiseringsbegäran, bekräftar inloggning |
| Process | Identitetstjänst (A06) | Kontrollerar uppgifter, utfärdar token |
| Datalager | Användardatabas | Används för verifiering |

| Steg | Händelse (Data flows.pdf) |
|---|---|
| F1.1 | Patienten anger användarnamn och lösenord. |
| F1.2 | Portalen skickar autentiseringsbegäran till identitetstjänsten. |
| F1.3 | Identitetstjänsten kontrollerar mot användardatabasen. |
| F1.4 | Databasen returnerar verifieringsresultat. |
| F1.5 | Token utfärdas om autentiseringen lyckas. |
| F1.6 | Portalen bekräftar inloggningen. |

*F1.1–F1.6 används bara här och ska inte förväxlas med F1–F10 i tillgångsdiagrammet.*

| Område | Vad underlaget visar |
|---|---|
| Trust boundary | Internet → DMZ (patient → portal), DMZ → Internal (A04 → A06) |
| Känslig information | Användarnamn, lösenord, token |
| Autentisering | Identitetstjänsten (A06) |
| Auktorisation | Ingår inte i inloggningsflödet |

**Evidens:**
- Lärarens Data flows.pdf beskriver autentiseringsbegäran, verifiering och token.
- E-014: Enligt MediNovas nätverkstekniker loggar patienter in med personnummer och lösenord. Patienten kan välja att spara personnumret på enheten i 60 dagar.
- Hur personnumret lagras och skyddas är inte tekniskt verifierat.


**Antaganden:** A-006 (AD/Entra ID som identitetstjänst), A-011 (Microsoft 365 levererar identitetstjänster enligt avtal).

**Unknowns:** U-019 (autentisering, MFA och tokenhantering), U-020 (loggning), U-005 (skydd vid överföring). Det är fortfarande okänt hur personnumret lagras, skyddas och hanteras efter 60 dagar.


### Flöde 2 – Laboratoriesvar

| Typ | Element | Funktion enligt underlaget |
|---|---|---|
| Extern enhet | Patient (A01) | Begär laboratoriesvar |
| Process | Patientportal (A04) | Skickar begäran, visar resultat |
| Process | EHR (A08) | Hämtar laboratorieinformation |
| Datalager | Databas / patientdatalager (A09) | Returnerar resultat |

| Steg | Händelse (Data flows.pdf) |
|---|---|
| F2.1 | Patienten begär laboratoriesvar. |
| F2.2 | Portalen skickar begäran till EHR. |
| F2.3 | EHR hämtar laboratorieinformation. |
| F2.4 | Databasen returnerar resultaten. |
| F2.5 | EHR skickar resultat till portalen, "assuming the request is authorised". |
| F2.6 | Portalen visar resultaten. |

| Område | Vad underlaget visar |
|---|---|
| Trust boundary | Internet → DMZ (patient → portal), DMZ → Internal (portal → EHR) |
| Känslig information | Laboratoriesvar och patientuppgifter |
| Autentisering | Patienten är redan inloggad |
| Auktorisation | Förutsätts i steg F2.5; var och hur är okänt |

**Evidens:** E-008 (patientportal och molnbaserat EHR), E-003 (klientrepresentantens uppgift om journalåtkomst, ej tekniskt verifierad) samt lärarens Data flows.pdf.

**Antaganden:** Vi antar att behörigheten kontrolleras innan laboratoriesvar lämnas ut, men detta är inte verifierat. A-007 (central loggning kan finnas).

**Unknowns:** U-019 (behörighetskontroll och patientidentitet), U-001 (lagring och åtkomst), U-005 (skydd vid överföring), U-020 (loggning), U-021 (faktisk systemarkitektur), U-022 (kritiska beroenden).

---

## Steg 2 – STRIDE per element

**Relevant** = konkret scenario med stöd i underlaget. **Ej separat** = inget stöd i underlaget för ett eget scenario (betyder inte omöjligt).

### Flöde 1

| Element | S | T | R | I | D | E |
|---|---|---|---|---|---|---|
| Patient (F1.1) | Relevant: stulet lösenord används | Ej separat | Relevant: inloggning svår att styrka (U-020) | Relevant: lösenord kan röjas | Ej separat | Ej separat |
| Patientportal | Relevant: någon loggar in som patienten | Relevant: manipulerat svar accepteras | Relevant: loggning okänd | Relevant: "kom ihåg mig" sparar något på enheten | Relevant: inloggning stoppas | Ej separat |
| Identitetstjänst (F1.2–F1.5) | Relevant: någon utger sig för att vara IdP | Relevant: autentiseringssvaret manipuleras | Relevant: loggning okänd | Relevant: token kan missbrukas | Relevant: IdP otillgänglig | Ej separat |
| Användardatabas (F1.3–F1.4) | Ej separat | Ej separat | Ej separat | Relevant: kontouppgifter | Relevant: verifiering stoppas | Ej separat |

### Flöde 2

| Element | S | T | R | I | D | E |
|---|---|---|---|---|---|---|
| Patient (F2.1) | Ej separat | Relevant: patient-ID ändras i begäran | Relevant: läsning svår att spåra | Relevant: annans svar visas | Ej separat | Ej separat |
| Patientportal | Ej separat | Relevant: begäran ändras | Relevant: loggning okänd | Relevant: fel svar visas | Relevant: kan inte visa svar | Ej separat |
| EHR (F2.2–F2.5) | Ej separat | Relevant: labbsvar ändras | Relevant: loggning okänd | 
Relevant: behörighet förutsätts enligt modellen, men är inte verifierad (U-019) | Relevant: EHR otillgängligt | Ej separat |
| Datalager (F2.3–F2.4) | Ej separat | Relevant: lagrade svar ändras | Relevant: läsning ska spåras | Relevant: känslig data | Relevant: hämtning stoppas | Ej separat |
| Överföring F2.5–F2.6 | Ej separat | Ej separat | Ej separat | Relevant: resultat avlyssnas (U-005) | Ej separat | Ej separat |

**Om E:** Att läsa en annan patients svar räknas här som Information Disclosure. Underlaget beskriver ingen väg till högre roll.

---

## Steg 3 – Hot → mål → väg → konsekvens

Varje hot utgår från lärarens "Questions for students" (Data flows.pdf) eller A/E/U-loggen.

### Flöde 1

| ID | STRIDE | Hot → mål → väg → konsekvens | Grund |
|---|---|---|---|
| T-01 | S | Stulet lösenord → patientkonto → angripare loggar in som patienten → obehörig åtkomst | Lärarfråga 1; U-019 |
| T-02 | T | Manipulerat eller förfalskat autentiseringssvar → inloggningsbeslut → portalen accepterar falskt svar → felaktigt godkänd inloggning | Lärarfråga 2–3; U-019 |
| T-03 | D | Identitetstjänsten otillgänglig → inloggning → ingen kan autentiseras → patienter kommer inte in | Lärarfråga 4; A-011, U-022 |
| T-07 | I | Exponerad token / sparad inloggning → patientidentitet → "kom ihåg mig"-data missbrukas → kontoåtkomst | Robert 16/12 |
| T-08 | R | Bristande loggning → spårbarhet → inloggning kan inte styrkas → utredning försvåras | U-020, A-007 |

### Flöde 2

| ID | STRIDE | Hot → mål → väg → konsekvens | Grund |
|---|---|---|---|
| T-04 | I | Ändrat patient-ID → annan patients labbsvar → behörighet kontrolleras inte per begäran → hälsodata exponeras | Lärarfråga 1 och 5; U-019 |
| T-05 | T | Ändrat labbsvar → resultatets riktighet → information ändras → felaktigt beslutsunderlag | Lärarfråga 2; U-005 |
| T-06 | D | EHR otillgängligt → hämtning → EHR svarar inte → patient ser inte resultat | Lärarfråga 4; U-022, U-021 |
| T-09 | I | Avlyssnade resultat → labbsvar → överföring otillräckligt skyddad → obehörig läser | Lärarfråga 3; U-005 |
| T-10 | R | Bristande åtkomstloggning → spårbarhet → läsning kan inte knytas till användare → utredning försvåras | U-020, A-007 |

---

## Steg 4 – Motåtgärder

### Flöde 1

| ID | Förebygga | Detektera | Svara | Återhämta |
|---|---|---|---|---|
| T-01 | Starkare autentisering, utvärdera MFA | Följ upp misstänkta inloggningar | Spärra konto | Återställ säker åtkomst |
| T-02 | Portalen verifierar svar och token | Logga ogiltiga svar | Avvisa sessionen | Återställ autentiseringen |
| T-03 | Redundans / avtal med leverantör | Övervaka tillgänglighet | Reservrutin | Återställ och verifiera |
| T-07 | Begränsa vad "kom ihåg mig" sparar och hur länge | Upptäck ovanlig användning | Återkalla sparade inloggningar | Ny säker inloggning |
| T-08 | Skyddad inloggningsloggning | Granska loggar | Säkra evidens | Återskapa förlopp |

### Flöde 2

| ID | Förebygga | Detektera | Svara | Återhämta |
|---|---|---|---|---|
| T-04 | Server-side behörighetskontroll per begäran | Logga obehöriga försök | Stoppa åtkomst, utred | Bedöm exponering |
| T-05 | Skydda resultat mot ändring | Upptäck avvikelser | Stoppa visning | Hämta från betrodd källa |
| T-06 | Reservrutiner, hantera beroenden | Övervaka EHR | Avbrottsrutin | Återställ och verifiera |
| T-09 | Skyddad överföring | Övervaka trafik | Stoppa läcka | Bedöm exponering |
| T-10 | Logga identitet, objekt, tid | Granska loggar | Säkra loggar | Återskapa historik |

### Befintliga skydd enligt underlaget

| Skydd | Vad vi vet | Status |
|---|---|---|
| Autentisering | Användarnamn + lösenord via identitetstjänst (E-014) | Modell, ej verifierad |
| MFA | Referensdiagrammet nämner MFA för F10, men användningen vid patientinloggning är inte verifierad (U-019) | Okänt |
| "Kom ihåg mig" | Finns, cirka 60 dagar (Robert) | Funktion okänd |
| Behörighetskontroll | Förutsätts i steg F2.5 enligt lärarens modell. E-003 är ett muntligt påstående. Den faktiska behörighetskontrollen är okänd (U-019). | Ej verifierad |
| Loggning | A15/SIEM i referensdiagrammet (A-007) | Okänt |
| Säker överföring | U-005 | Okänt |

**Slutsats:** Vi kan inte påstå att kontrollerna saknas, bara att deras existens och effekt inte är verifierad.

---
## Prioritering – Tre viktigaste hoten

Prioriteringen är preliminär och utgår från möjlig påverkan på patienterna och MediNovas verksamhet.

| Prioritet | Hot-ID | Hot | Motivering |
|---|---|---|---|
| 1 | T-04 | Obehörig åtkomst till laboratoriesvar | Kan exponera känsliga patientuppgifter och är direkt relevant för behörighetskontrollen. |
| 2 | T-01 | Inloggning med stulet lösenord | En angripare kan få obehörig åtkomst till en patients konto. |
| 3 | T-05 | Manipulerade laboratoriesvar | Felaktiga laboratorieresultat kan påverka patientsäkerheten. |

De prioriterade hoten finns i [Threat Records](threat-records.md).

En fullständig riskbedömning görs senare.


## Källor

- Lärarens: STRIDE.pdf, Data flows.pdf, Threat record template.pdf
- Gruppens: A/E/U-logg, Data_flows.md, Trust-boundaries.md
- Muntligt: Robert, IT MediNova (rollspel), 16/12

**AI-användning:** AI har strukturerat analysen utifrån lärarens och gruppens underlag. Hot och motåtgärder är inte tekniskt verifierade och granskas av Team Kossorna.
