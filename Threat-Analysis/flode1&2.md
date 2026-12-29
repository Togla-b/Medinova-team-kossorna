
# MediNova – STRIDE-analys av dataflöde 1 och 2

**Team:** Kossorna  
**Datum:** 2026-12-16  
**Status:** Preliminär STRIDE-analys  
**Ansvariga:** Kossorna

> Syftet är att identifiera möjliga säkerhetshot mot
> patientinloggningen och hämtningen av laboratoriesvar.
> Hoten är preliminära och behöver verifieras med MediNova.

---

## Steg 1 – Identifiera system och dataflöden

### Flöde 1 – Patientinloggning

Patienten loggar in via MediNovas patientportal.

**Dataflöde:**

1. Patienten anger personnummer och lösenord.
2. Patientportalen skickar en autentiseringsbegäran.
3. Identitetstjänsten (A06) verifierar uppgifterna.
4. Identitetstjänsten utfärdar en token vid godkänd inloggning.
5. Patienten får tillgång till patientportalen.

**Trust boundaries:**
- Patientens enhet → Patientportal (A04)
- Patientportal → Identitetstjänst (A06)

**Känd information:**
Enligt MediNovas nätverkstekniker kan personnumret sparas
på enheten i 60 dagar.

**Informationsluckor:**
- Används MFA?
- Hur lagras personnumret?
- Hur skyddas autentiseringstoken?
- Loggas inloggningsförsök?

### Flöde 2 – Hämtning av laboratoriesvar

Patienten begär sina laboratoriesvar via patientportalen.

**Dataflöde:**

1. Patienten loggar in i patientportalen.
2. Patienten begär sina laboratoriesvar.
3. I modellen skickar patientportalen (A04) begäran till journalsystemet (A08).
4. Behörigheten ska kontrolleras innan data lämnas ut.
5. Om patienten har behörighet hämtar journalsystemet laboratoriesvaren från patientdatalagret (A09).
6. I modellen skickas svaren tillbaka via journalsystemet och patientportalen för att visas för patienten.

**Trust boundaries:**
- Patientens enhet → Patientportal (A04)
- Patientportal → Interna system (A08/A09)

**Viktig information:**
Det har rapporterats att en patient kunnat se en annan
patients laboratoriesvar.

Den tekniska orsaken är ännu inte verifierad.

---

## Steg 2 – STRIDE: Identifiera hot

### Flöde 1 – Patientinloggning

| ID | STRIDE | Hotbeskrivning |
|---|---|---|
| F1-S | Spoofing | Angripare använder stulna inloggningsuppgifter för att utge sig för att vara en patient. |
| F1-T | Tampering | Ett autentiseringssvar eller en token manipuleras eller förfalskas. |
| F1-R | Repudiation | Inloggningar kan inte spåras på grund av bristfällig loggning. |
| F1-I | Information Disclosure | Lösenord, personnummer eller token exponeras genom osäker hantering. |
| F1-D | Denial of Service | Patientportalen eller identitetstjänsten överbelastas och blir otillgänglig. |
| F1-E | Elevation of Privilege | Ett patientkonto får tillgång till funktioner med högre behörighet än tillåtet. |

### Flöde 2 – Hämtning av laboratoriesvar

| ID | STRIDE | Hotbeskrivning |
|---|---|---|
| F2-S | Spoofing | Angripare använder en annan patients inloggning eller kapade session. |
| F2-T | Tampering | Patientreferenser eller laboratorieresultat manipuleras om nödvändiga kontroller saknas. |
| F2-R | Repudiation | Det går inte att fastställa vem som har läst ett laboratoriesvar. |
| F2-I | Information Disclosure | En patient får tillgång till en annan patients laboratoriesvar. |
| F2-D | Denial of Service | Journalsystemet eller andra beroende tjänster blir otillgängliga. |
| F2-E | Elevation of Privilege | En patient får åtkomst till otillåtna uppgifter eller funktioner genom en behörighetsbrist. |

---

## Steg 3 – Bedöm hur allvarliga hoten är

Vi använder en preliminär konsekvensskala från 1–5.

| Poäng | Konsekvens |
|---|---|
| 1 | Obetydlig |
| 2 | Mindre |
| 3 | Måttlig |
| 4 | Stor |
| 5 | Mycket allvarlig |

Bedömningen avser möjlig konsekvens om hotet inträffar.
Det är inte en färdig riskpoäng.

### Flöde 1 – Konsekvensbedömning

| ID | Hot | Konsekvens | Motivering |
|---|---|---|---|
| F1-S | Stulna inloggningsuppgifter | 4 – Stor | Kan ge obehörig åtkomst till patientkonto och känslig information. |
| F1-T | Manipulerat autentiseringssvar | 4 – Stor | Kan möjliggöra felaktigt godkänd inloggning. |
| F1-R | Bristande loggning | 3 – Måttlig | Försvårar utredning och spårning av misstänkta inloggningar. |
| F1-I | Exponering av inloggningsuppgifter | 4 – Stor | Kan leda till kontokapning och informationsläckage. |
| F1-D | Otillgänglig inloggningstjänst | 3 – Måttlig | Patienter kan inte använda portalen och dess funktioner. |
| F1-E | Otillåten behörighet | 4 – Stor | Patienten kan komma åt funktioner utanför sin behörighet. |

### Flöde 2 – Konsekvensbedömning

| ID | Hot | Konsekvens | Motivering |
|---|---|---|---|
| F2-S | Kapad patientsession | 4 – Stor | Kan exponera en patients journalinformation. |
| F2-T | Manipulation av patientinformation | 5 – Mycket allvarlig | Ändrade laboratorieresultat kan påverka patientsäkerheten. |
| F2-R | Bristande åtkomstloggning | 4 – Stor | Försvårar upptäckt och utredning av obehörig åtkomst. |
| F2-I | Fel patients laboratoriesvar visas | 5 – Mycket allvarlig | Känsliga hälsouppgifter exponeras för obehöriga. |
| F2-D | Otillgängligt journalsystem | 4 – Stor | Kan försena tillgång till viktiga laboratoriesvar. |
| F2-E | Otillåten behörighetsökning | 5 – Mycket allvarlig | Kan leda till obehörig läsning eller ändring av patientdata. |

**Observera:** Konsekvenspoängen är förslag från gruppens
analys och behöver diskuteras och motiveras.

För en fullständig riskbedömning behöver vi även bedöma
sannolikheten och kontrollera vilka skydd som redan finns.

---

## Steg 4 – Föreslagna säkerhetsåtgärder

### Flöde 1 – Patientinloggning

| ID | Hot | Föreslagen säkerhetsåtgärd |
|---|---|---|
| F1-S | Stulna inloggningsuppgifter | Inför eller verifiera MFA och övervaka misstänkta inloggningsförsök. |
| F1-T | Manipulerat autentiseringssvar | Verifiera token, signaturer och använd skyddad kommunikation. |
| F1-R | Bristande loggning | Logga inloggningsförsök med tidpunkt, konto och sessions-ID. |
| F1-I | Exponering av uppgifter | Skydda lösenord och token, använd säker sessionshantering och minimera lagrade personuppgifter. |
| F1-D | Otillgänglig inloggningstjänst | Använd övervakning, hastighetsbegränsning och återställningsrutiner. |
| F1-E | Otillåten behörighet | Tillämpa minsta privilegium och kontrollera behörigheter på serversidan. |

### Flöde 2 – Hämtning av laboratoriesvar

| ID | Hot | Föreslagen säkerhetsåtgärd |
|---|---|---|
| F2-S | Kapad patientsession | Använd säker sessionshantering, skyddade cookies och automatisk utloggning vid inaktivitet. |
| F2-T | Manipulation av patientinformation | Validera patientreferenser och inför behörighetskontroll för ändringar samt ändringsloggning. |
| F2-R | Bristande åtkomstloggning | Logga vem som läser patientuppgifter, när och vilket objekt som har lästs. |
| F2-I | Fel patients laboratoriesvar visas | Kontrollera på serversidan vid varje begäran att patienten har rätt till det specifika laboratoriesvaret. |
| F2-D | Otillgängligt journalsystem | Inför övervakning och dokumenterade reserv- och återställningsrutiner. |
| F2-E | Otillåten behörighetsökning | Tillämpa minsta privilegium och testa både rollbaserade och objektspecifika behörighetskontroller. |

Åtgärderna är förslag, inte bekräftade brister.
Vi behöver först undersöka vilka kontroller MediNova redan har.

---

## Steg 5 – Prioritera hot för Threat Records

Vi föreslår att gruppen fördjupar följande tre hot.

### 1. F2-I – Information Disclosure

**Scenario:** En patient får tillgång till en annan
patients laboratoriesvar.

**Konsekvens:** Känsliga patientuppgifter exponeras.

**Föreslagen kontroll:**
Objektspecifik behörighetskontroll på serversidan
vid varje begäran om laboratoriesvar.

**Informationslucka:**
Vi vet inte var behörighetskontrollen sker eller
varför fel laboratoriesvar kunde visas.

### 2. F1-S – Spoofing

**Scenario:** En angripare använder stulna
inloggningsuppgifter för att logga in som patient.

**Konsekvens:** Obehörig åtkomst till patientkonto.

**Föreslagen kontroll:**
MFA och övervakning av misstänkta inloggningsförsök.

**Informationslucka:**
Vi vet inte om MediNova använder MFA vid patientinloggning.

### 3. F2-R – Repudiation

**Scenario:** En patientuppgift läses men åtkomsten
kan inte spåras på grund av otillräcklig loggning.

**Konsekvens:** Det blir svårt att utreda vem som
har läst uppgifterna och vilka patienter som drabbats.

**Föreslagen kontroll:**
Detaljerad och skyddad åtkomstloggning.

**Informationslucka:**
Vi vet inte vilka loggar MediNova sparar eller
hur de granskas.

---

## Steg 6 – Frågor till MediNova

### Flöde 1

1. Använder patienter MFA vid inloggning?
2. Hur sparas personnumret i 60 dagar?
3. Hur skyddas och verifieras autentiseringstoken?
4. Loggas lyckade och misslyckade inloggningsförsök?
5. Vad händer om identitetstjänsten blir otillgänglig?

### Flöde 2

1. Var sker behörighetskontrollen för laboratoriesvar?
2. Kontrolleras patientens behörighet vid varje begäran?
3. Stämmer uppgiften att en patient kunde se en annan patients laboratoriesvar, och hur kan vi verifiera den? (U-030)
4. Loggas åtkomst till patientuppgifter?
5. Hur säkerställs att laboratoriesvar kopplas till rätt patient?

---

## Steg 7 – Slutsats

STRIDE-analysen identifierar tolv möjliga hotscenarier
för MediNovas två dataflöden.

De mest betydande hoten rör obehörig åtkomst
till patientinformation, manipulation av laboratorieresultat
och bristande behörighetskontroll.

Den rapporterade händelsen där en patient kunde se
en annan patients laboratoriesvar gör Information Disclosure
särskilt relevant att undersöka.

Analysen är preliminär. Vi behöver verifiera MediNovas
faktiska säkerhetskontroller innan vi kan avgöra vilka
sårbarheter som finns.

Nästa steg är att dokumentera prioriterade hotscenarier
enligt lärarens Threat Record Template och därefter
genomföra en separat riskbedömning.

---

## Underlag

- Lärarens STRIDE.pdf
- Lärarens Data flows.pdf
- Lärarens Threat record template.pdf
- Diagram-Medinova/Data_flows.md
- Diagram-Medinova/Trust-boundaries.md
- living-document/assumptions-evidence-unknowns.md

**AI-användning:**
AI har använts som stöd för att strukturera STRIDE-analysen,
formulera möjliga hotscenarier och föreslå säkerhetsåtgärder.
Bedömningar och antaganden behöver granskas av gruppen.
