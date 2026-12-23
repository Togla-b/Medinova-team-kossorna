
# MediNova – Threat Model v1.1 (Checkpoint A)

**Team:** Kossorna  
**Ansvarig för Sprint A:** Gabriel  
**Datum:** 2026-12-22  
**Status:** Färdigställt arbetsutkast för gruppgranskning. Extern peer review inväntas.

## 1. Syfte, omfattning och underlag

Vi kvalitetssäkrar tre prioriterade hotscenarier från gruppens STRIDE-analys:

- F2-I – Information Disclosure
- F1-S – Spoofing
- F2-R – Repudiation

Analysen omfattar workshopens **Flöde 1 – Patientinloggning** och **Flöde 2 – Hämtning av laboratoriesvar**.

Dessa namn avser workshopens flöden och ska inte förväxlas med F1–F10 i lärarens tillgångsdiagram.

### Systemkoppling

- Flöde 1: Patient (A01) → Patientportal (A04) → Identitetstjänst (A06).
- Flöde 2: Patient (A01) → Patientportal (A04) → journalsystem (A08) och patientdatalager (A09).
- A15 är loggning och övervakning i referensdiagrammet, inte verifierad produktionsteknik.
- I workshopens Flöde 2 skickar patientportalen en begäran till journalsystemet (A08), som hämtar laboratoriesvar från patientdatalagret (A09). Behörighet förutsätts innan uppgifterna lämnas ut, men var och hur kontrollen sker är inte verifierat (U-019, U-021).


**Underlag:**

- `../Diagram-Medinova/Data_flows.md`
- `../Diagram-Medinova/Diagram.md`
- `flode1&2.md`
- `../living-document/assumptions-evidence-unknowns.md`
- Martins `stride-review.md` och `threat-records.md`
- `christmas-threat-challenge.md`

**Källkritik:** Hoten är möjliga scenarier, inte bekräftade tekniska sårbarheter. Muntliga klientuppgifter är evidens för vad som har sagts men bevisar inte hur säkerhetskontrollerna fungerar.

---

## 2. Prioriterade Threat Records

### F2-I – Information Disclosure

**Scenario:**  
En inloggad patient kan få åtkomst till en annan patients laboratoriesvar via patientportalen.

**Systemkoppling:**  
Flöde 2 – Patientportal (A04), journalsystem (A08) och patientdatalager (A09).

**Attack path:**  
Patienten begär ett laboratoriesvar. Om systemet inte kontrollerar att svaret tillhör rätt patient kan någon annans information lämnas ut.

Att exempelvis ändra ett patient-ID är en möjlig attackväg, men det är inte tekniskt verifierat att det går att göra hos MediNova.

**Prerequisites:**  
Patienten har en giltig session och systemet måste ha en brist som möjliggör utlämnande av fel patients uppgifter.

**Konsekvens:**  
Känsliga hälsouppgifter exponeras för obehöriga. Det kan leda till integritetsintrång och en personuppgiftsincident.

**Evidence:**  
MediNova använder en patientportal och ett elektroniskt journalsystem (E-008).

Klientrepresentanten har uppgett att patienter bara kan se sina egna journaler (E-003). Detta är inte tekniskt verifierat.
Det finns även en obekräftad uppgift om att en patient har sett en annan patients uppgifter. Uppgiftens riktighet, källa och omfattning behöver undersökas (U-030).

**Assumption:**  
A-013 innebär att vi antar att behörigheten kontrolleras innan laboratoriesvar lämnas ut.

F2-I beskriver vad som kan hända om kontrollen är felaktig eller otillräcklig. Vi påstår inte att en sådan brist är bekräftad.


**Unknown:**

- Hur behörighetskontrollen fungerar (U-019).
- Hur systemen faktiskt är uppbyggda (U-021).
- Omfattningen av den rapporterade händelsen (U-030).
- Vilka åtkomstloggar som finns (U-020).

**STRIDE-motivering:**  
Information Disclosure eftersom känsliga patientuppgifter kan lämnas ut till obehöriga. Det påverkar konfidentialiteten.

**Proposed control:**  
Verifiera och testa serversidig behörighetskontroll vid varje begäran om laboratoriesvar. Patienten ska endast kunna läsa sina egna uppgifter.

Kontrollen minskar främst sannolikheten för obehörigt utlämnande.

**Change trigger:**  
Om tester, loggar eller incidentutredning visar att behörighetskontrollen fungerar och att felvisningen har en annan orsak behöver bedömningen ändras.

**Fördjupning:**  
Se `christmas-threat-challenge.md`.

---

### F1-S – Spoofing

**Scenario:**  
En angripare använder stulna inloggningsuppgifter för att försöka logga in som en annan patient.

**Systemkoppling:**  
Flöde 1 – Patientportal (A04) och identitetstjänst (A06).

**Attack path:**  
Angriparen anger patientens inloggningsuppgifter. Om identitetstjänsten accepterar försöket och eventuella extra säkerhetskontroller passeras kan angriparen få tillgång till patientkontot.

**Prerequisites:**  
Angriparen behöver giltiga inloggningsuppgifter och måste kunna passera eventuella extra säkerhetskontroller.

**Konsekvens:**  
Obehörig åtkomst till ett patientkonto och risk för exponering av känsliga patientuppgifter.

**Evidence:**  
Enligt MediNovas nätverkstekniker använder patienter personnummer och lösenord. Patienten kan välja att spara personnumret på sin enhet i 60 dagar (E-014).

Detta verifierar inte hur uppgifterna lagras eller skyddas tekniskt.

**Assumption:**  
Stulna inloggningsuppgifter kan möjliggöra kontokapning om säkerhetskontrollerna inte stoppar försöket.

**Unknown:**

- Om MFA används (U-019).
- Hur token och sessioner skyddas (U-019).
- Vilka inloggningshändelser som loggas (U-020).
- Hur sparade personnummer skyddas (E-014).

**STRIDE-motivering:**  
Spoofing eftersom angriparen försöker utge sig för att vara en annan patient.

**Proposed control:**  
Verifiera eller inför MFA för patientkonton, säker sessionshantering och övervakning av misstänkta inloggningar.

MFA minskar främst sannolikheten för lyckad kontokapning.

**Change trigger:**  
Om MediNova visar att stark autentisering redan stoppar dessa försök behöver attackvägen och riskbedömningen omprövas.

---

### F2-R – Repudiation

**Scenario:**  
En användare läser ett laboratoriesvar, men MediNova kan inte fastställa vem som gjorde det om nödvändiga åtkomstloggar saknas eller är otillräckliga.

**Systemkoppling:**  
Flöde 2 – Patientportal (A04), journalsystem (A08), patientdatalager (A09) och eventuell loggning (A15).

**Attack path:**  
En användare läser patientuppgifter. Om åtkomsten inte loggas med tillräcklig information kan händelsen inte spåras till rätt användare i efterhand.

**Prerequisites:**  
Loggningen är otillräcklig, oskyddad eller otillgänglig vid en incidentutredning.

**Konsekvens:**  
MediNova kan få svårt att upptäcka och utreda obehörig åtkomst samt identifiera vilka patienter som har påverkats.

**Evidence:**  
Lärarens referensdiagram innehåller loggning och övervakning (A15), men detta bekräftar inte hur loggningen fungerar i MediNovas faktiska miljö.

**Assumption:**  
A-007 innebär att vi antar att MediNova kan ha central loggning.

F2-R handlar om risken att loggningen ändå inte innehåller tillräcklig information för att spåra åtkomst till laboratoriesvar. Att en logglösning finns betyder inte automatiskt att alla relevanta händelser loggas.


**Unknown:**

- Vilka loggar som finns (U-020).
- Hur länge loggarna sparas (U-020).
- Vem som övervakar loggarna (U-024).
- Hur loggar kopplas till användaridentiteter (U-019).

**STRIDE-motivering:**  
Repudiation eftersom det kan saknas tillräcklig spårbarhet för att fastställa vem som har utfört en handling.

**Proposed control:**  
Verifiera eller inför skyddad åtkomstloggning som registrerar användare, tidpunkt och vilket laboratoriesvar som har lästs.

Åtgärden förbättrar främst spårbarheten och möjligheten att utreda incidenter. Den förhindrar inte i sig obehörig läsning.

**Change trigger:**  
Om MediNova kan visa att åtkomsten redan loggas tillförlitligt, att loggarna skyddas och kan användas vid utredning behöver hotbedömningen omprövas.

---

## 3. Koppling till Risk Register och A/E/U

| Threat ID | Risk Register v1 | A/E/U |
|---|---|---|
| F2-I | Risk 4 – Unauthorized access to another patient's data | E-003, E-008, A-013, U-019, U-030 |
| F1-S | Risk 2 – Compromised patient account | E-014, U-019, U-020 |
| F2-R | Risk 3 – Insufficient logging and traceability | A-007, U-020, U-024 |

Risk Register v1 innehåller även risken för ett komprometterat medarbetarkonto. Den finns kvar även om den inte ingår bland de tre prioriterade hoten i denna version.

Riskpoäng, likelihood och impact behandlas mer detaljerat under Sprint B.

### Koppling till Martins STRIDE-analys

| Vårt Threat ID | Martins Threat ID | Scenario |
|---|---|---|
| F2-I | T-04 | Obehörig åtkomst till laboratoriesvar |
| F1-S | T-01 | Inloggning med stulet lösenord |
| F2-R | T-10 | Bristande åtkomstloggning |

Martin har även prioriterat T-05 (Tampering), som handlar om manipulerade laboratoriesvar.

Det hotet behålls i STRIDE-analysen men ingår inte bland våra tre prioriterade hot i Threat Model v1.1.

---

## 4. Konsistenskontroll

| Kontrollpunkt | Bedömning |
|---|---|
| Systemkomponenter | A01, A04, A06, A08 och A09 används enligt systemmodellen. |
| Loggning | A15 finns i referensdiagrammet, men är inte verifierad i verkligheten. |
| Trust boundaries | Extern gräns vid patientportalen och intern gräns mot journalsystemet. |
| Behörighetskontroll i Flöde 2 | Behörighet förutsätts innan laboratoriesvar lämnas ut, men kontrollens tekniska placering och funktion är inte verifierad. |
| Sparat personnummer | Bekräftat 60 dagar enligt E-014. |
| Behörighetskontroll | Faktisk implementation är inte verifierad. |
| Åtkomstloggning | Funktion och omfattning är fortfarande okända. |
| Prioriterade hot | F2-I, F1-S och F2-R. |

### Informationsluckor

Vi använder befintliga poster i A/E/U-loggen i stället för att skapa dubbletter.

Särskilt viktiga är:

- U-019 – Autentisering och behörighetskontroll.
- U-020 – Loggning och lagringstid.
- U-021 – Faktisk systemarkitektur.
- U-024 – Ansvar för loggövervakning.
- U-030 – Rapporten om åtkomst till annan patients uppgifter.

---

## 5. Intern granskning och peer review

### Intern granskning

Martins `stride-review.md` och `threat-records.md` har granskats och jämförts med gruppens STRIDE-analys.

Följande förbättringar har identifierats:

1. Samordna de tre prioriterade hoten.
2. Markera manipulation av patient-ID som en möjlig attackväg, inte en bekräftad teknisk orsak.
3. Använd den bekräftade uppgiften om 60 dagar konsekvent i dokumentationen.
4. Säkerställ att hoten kopplas till rätt systemkomponenter och A/E/U-poster.

### Extern peer review

Team Kossorna har ännu inte fått någon kamratgranskning från en annan grupp.

**Status:** Väntar på extern peer review.

När feedback kommer ska varje kommentar dokumenteras med:

- Accept – Vi accepterar förslaget.
- Reject – Vi avvisar förslaget med motivering.
- Revise – Vi ändrar eller förbättrar arbetet.

Ingen extern feedback har hittats på i denna version.

---

