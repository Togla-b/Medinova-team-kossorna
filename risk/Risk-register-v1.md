

# MediNova AB – Risk Register

**Kurs:** ITSX26 – Kurs 3  
**Grupp:** Team Kossorna  
**Version:** 1.1  
**Datum:** 2026-12-23  
**Status:** Utkast – under arbete  
**Ägare:** Grupp 5 – Team Kossorna  
**Granskare:** Inväntar granskning från annan grupp

## 1. Syfte

Detta riskregister identifierar och bedömer informationssäkerhetsrisker hos MediNova AB. Bedömningarna bygger på tillgänglig evidens, antaganden och informationsluckor från Assumptions, Evidence & Unknowns Log.

Riskerna är preliminära och ska uppdateras när nya uppgifter verifieras.

## 2. Bedömningsmetod

**Riskpoäng = Likelihood × Impact**

Varje dimension bedöms på en skala från 1 till 5. Poängen multipliceras för att få en riskpoäng mellan 1 och 25.

### Likelihood

| Score | Rating | Description |
|---|---|---|
| 1 | Rare | Requires unusual circumstances. No clear indication that it is likely to happen. |
| 2 | Unlikely | Possible, but significant barriers exist or there are few indicators that it will happen. |
| 3 | Possible | A realistic scenario. Could occur under plausible circumstances. |
| 4 | Likely | Clear weaknesses, exposure or reasons to expect that it will happen. |
| 5 | Almost certain | Already occurring, repeated, or expected to happen without intervention. |

### Impact

| Score | Rating | Description |
|---|---|---|
| 1 | Insignificant | Minimal disruption or harm. Easily resolved. |
| 2 | Minor | Limited disruption or exposure, with small consequences. |
| 3 | Moderate | Significant operational disruption, limited sensitive information exposure or substantial recovery effort. |
| 4 | Major | Serious disruption, significant sensitive-information exposure or substantial consequences for the organisation. |
| 5 | Severe | Potential patient-safety consequences, extensive exposure of sensitive information or major prolonged disruption. |

### Risknivåer

| Riskpoäng | Nivå |
|---|---|
| 1–4 | Low |
| 5–9 | Moderate |
| 10–16 | High |
| 17–25 | Critical |

Okända säkerhetskontroller räknas inte automatiskt som fungerande. Riskbedömningarna ska därför ta hänsyn till både bekräftade händelser och kontroller som ännu inte har verifierats.

## 3. Identifierade risker

### Risk 1 – Komprometterat personalkonto

**Beskrivning:**

Ett komprometterat personalkonto kan användas för att få obehörig åtkomst till MediNovas system och känsliga patientuppgifter. Incidentbeskrivningen bekräftar att ett personalkonto har komprometterats och att misstänkt aktivitet förekommit i kontots brevlåda. Det är däremot inte fastställt om angriparen faktiskt fick åtkomst till patientdokument eller vilken information som i så fall exponerades.

**Underlag:**
- E-010 – Ett personalkonto har komprometterats.
- E-011 – Misstänkt aktivitet förekom i kontots brevlåda.
- E-012 – Misstanke om möjlig åtkomst till patientdokument.
- A-012 – Antagande att vissa medarbetarkonton har behörighet till känsliga patientuppgifter.
- U-012 – Hur kontot kunde komprometteras.
- U-014–U-015 – Om patientdokument öppnades och vilken information som kan ha exponerats.

**Riskbedömning:**

| Dimension | Poäng | Motivering |
|---|---:|---|
| Likelihood | 3 – Possible | Ett personalkonto har redan komprometterats. Det visar att hotet är verkligt, men det är inte känt hur intrånget gick till eller om samma angrepp kan upprepas. |
| Impact | 4 – Major | Ett personalkonto med åtkomst till känsliga patientuppgifter kan innebära betydande exponering av information och allvarliga konsekvenser för verksamheten. Den faktiska behörigheten för det komprometterade kontot är ännu inte verifierad. |
| **Risk score** | **12** | **3 × 4 – High** |

**Föreslagna åtgärder:**
- Aktivera och verifiera MFA för personalkonton.
- Tillämpa principen om minsta möjliga behörighet.
- Granska behörigheterna för det komprometterade kontot.
- Granska inloggnings- och brevlådeloggar.
- Säkerställ övervakning av misstänkt kontoaktivitet.

**Ansvarig:** IT-ansvarig (förslag, ej bekräftat).

**Antaganden och osäkerheter:**

A-012 behöver verifieras genom en behörighetsbeskrivning. Det är fortfarande okänt vilka patientuppgifter det komprometterade kontot kunde nå och om angriparen faktiskt öppnade eller hämtade dokument.

**Bedömd kvarvarande risk efter åtgärder:**

| Likelihood | Impact | Risk score | Risk level |
|---:|---:|---:|---|
| 2 | 4 | 8 | Moderate |

Den kvarvarande risken förutsätter att åtgärderna genomförs och att deras funktion verifieras.

---

### Risk 2 – Komprometterat patientkonto

**Beskrivning:**

Ett patientkonto kan komprometteras och användas för att få obehörig åtkomst till patientinformation i MediNovas portal. Patienter loggar enligt uppgift in med personnummer och lösenord. Det är inte verifierat om MFA används eller hur autentisering och sessioner skyddas.

Det finns ingen bekräftad uppgift om att ett patientkonto har komprometterats. Risken bygger på möjliga svagheter i autentiseringen och de kontroller som ännu inte har undersökts.

**Underlag:**
- E-008 – MediNova använder en patientportal och ett molnbaserat journalsystem.
- E-014 – Patienter loggar in med personnummer och lösenord. Personnumret kan sparas på enheten i 60 dagar.
- U-019 – MFA, tokenhantering och behörighetskontroll är inte verifierade.

**Riskbedömning:**

| Dimension | Poäng | Motivering |
|---|---:|---|
| Likelihood | 3 – Possible | Inloggning sker enligt uppgift med personnummer och lösenord. Det är ännu okänt om MFA eller andra skydd används. |
| Impact | 4 – Major | Ett kapat patientkonto kan ge obehörig åtkomst till känslig patientinformation och innebära betydande konsekvenser för patientens integritet. |
| **Risk score** | **12** | **3 × 4 – High** |

**Föreslagna åtgärder:**
- Inför eller verifiera stark autentisering, exempelvis MFA eller BankID.
- Granska skyddet av sparade personnummer och inloggningssessioner.
- Inför skydd mot upprepade inloggningsförsök.
- Övervaka misstänkt inloggningsaktivitet.
- Testa att patienter endast kan komma åt sina egna uppgifter.

**Ansvarig:** IT-ansvarig (förslag, ej bekräftat).

**Antaganden och osäkerheter:**

Det är inte verifierat vilka ytterligare autentiseringsskydd som används eller hur patientkonton och sessioner hanteras. E-014 beskriver vad nätverksteknikern uppgett, inte en teknisk verifiering av implementationen.

**Bedömd kvarvarande risk efter åtgärder:**

| Likelihood | Impact | Risk score | Risk level |
|---:|---:|---:|---|
| 2 | 4 | 8 | Moderate |

Den kvarvarande risken förutsätter att autentiseringsskydd och övriga åtgärder har implementerats och testats.

---

### Risk 3 – Otillräcklig loggning och spårbarhet

**Beskrivning:**

Om MediNovas loggning är ofullständig eller inte övervakas tillräckligt kan obehörig aktivitet förbli oupptäckt. Det kan även bli svårt att utreda incidenter och fastställa vilken information som har påverkats.

A-007 anger som ett antagande att MediNova har en SIEM- eller annan central loggningslösning. Detta bygger på referensdiagrammet och är inte tekniskt verifierat. Det är därför osäkert om lösningen finns i den faktiska miljön och om den samlar in tillräckliga loggar.

**Underlag:**
- A-007 – Antagande om central loggningslösning.
- U-020 – Tillgängliga loggar och lagringstid är okända.
- U-024 – Det är okänt vem som övervakar loggarna.
- E-010–E-012 – Incidenten visar behovet av att kunna följa upp kontoaktivitet och eventuell dataexponering.

**Riskbedömning:**

| Dimension | Poäng | Motivering |
|---|---:|---|
| Likelihood | 3 – Possible | Det finns ett antagande om central loggning, men loggkällor, lagringstid och övervakning är inte verifierade. Därför kan det inte förutsättas att loggningen ger tillräcklig spårbarhet. |
| Impact | 4 – Major | Otillräcklig loggning kan försvåra upptäckt och utredning av incidenter, särskilt när känsliga patientuppgifter kan vara berörda. |
| **Risk score** | **12** | **3 × 4 – High** |

**Föreslagna åtgärder:**
- Verifiera om en central loggningslösning finns.
- Kontrollera vilka system och händelser som loggas.
- Säkerställ tillräcklig lagringstid och skydd mot manipulation.
- Fastställ vem som ansvarar för övervakningen.
- Testa att loggar kan användas för att utreda säkerhetsincidenter.

**Ansvarig:** IT-ansvarig (förslag, ej bekräftat).

**Antaganden och osäkerheter:**

A-007 är ännu inte verifierat. Det är inte fastställt om central loggning finns eller om den ger tillräcklig täckning. U-020 och U-024 behöver besvaras innan loggningsförmågan kan bedömas som tillräcklig.

**Bedömd kvarvarande risk efter åtgärder:**

| Likelihood | Impact | Risk score | Risk level |
|---:|---:|---:|---|
| 2 | 4 | 8 | Moderate |

Den kvarvarande risken förutsätter att loggkällor, lagring och övervakning har verifierats och fungerar. Sannolikheten bedöms minska från 3 till 2, men konsekvensen är oförändrad eftersom en framtida loggningsbrist fortfarande kan försvåra en incidentutredning.

---

### Risk 4 – Obehörig åtkomst till en annan patients uppgifter

**Beskrivning:**

Om behörighetskontrollen i patientportalen eller journalsystemet inte fungerar korrekt kan en patient få åtkomst till en annan patients information. Under rollspelet lämnades en muntlig uppgift från MediNovas IT-avdelning om att en patient kan ha kunnat se en annan patients uppgifter. Själva händelsen är ännu inte bekräftad och omfattningen är okänd.

A-013 anger att patientens behörighet kontrolleras innan laboratoriesvar lämnas ut. Detta är ett antagande från lärarens modell och är inte verifierat i MediNovas faktiska system.

**Underlag:**
- E-003 – Klientrepresentanten uppgav att patienter endast kan se sina egna journaler.
- A-013 – Antagande om behörighetskontroll innan laboratoriesvar lämnas ut.
- U-019 – Dataflöde, autentisering och behörighetskontroll är inte verifierade.
- U-030 – Uppgiften om att en patient kan ha sett en annan patients information behöver undersökas.
- Muntlig uppgift från MediNovas IT-avdelning under rollspelet – möjlig åtkomst till en annan patients uppgifter. Händelsen är inte verifierad.

**Riskbedömning:**

| Dimension | Poäng | Motivering |
|---|---:|---|
| Likelihood | 3 – Possible | Det finns en muntlig uppgift från IT-avdelningen om möjlig obehörig åtkomst som behöver undersökas. Behörighetskontrollen är inte tekniskt verifierad, men det är inte heller bekräftat att en sådan brist finns. |
| Impact | 5 – Severe | Ett fel i behörighetskontrollen skulle potentiellt kunna exponera känsliga uppgifter för flera patienter. Omfattande exponering av journal- eller laboratoriesvar kan även innebära risker för patienternas integritet och patientsäkerhet. |
| **Risk score** | **15** | **3 × 5 – High** |

**Föreslagna åtgärder:**
- Följ upp den muntliga uppgiften från IT-avdelningen och undersök vad som kan ha inträffat.
- Verifiera behörighetskontrollen i patientportalen och journalsystemet.
- Säkerställ att servern kontrollerar patientens behörighet vid varje relevant begäran.
- Testa att en patient inte kan komma åt en annan patients journaler eller laboratoriesvar.
- Säkerställ loggning av åtkomst till patientinformation.

**Ansvarig:** IT-ansvarig (förslag, ej bekräftat).

**Antaganden och osäkerheter:**

A-013 behöver verifieras genom teknisk dokumentation eller tester. E-003 är en uppgift från klientrepresentanten och bevisar inte att behörighetskontrollen fungerar. Den muntliga uppgiften från IT-avdelningen behöver följas upp. U-030 ska besvaras innan det går att dra slutsatser om en faktisk incident.

**Bedömd kvarvarande risk efter åtgärder:**

| Likelihood | Impact | Risk score | Risk level |
|---:|---:|---:|---|
| 2 | 5 | 10 | High |

Den kvarvarande risken förutsätter att behörighetskontrollerna har åtgärdats och testats. Konsekvensen är fortfarande hög eftersom en eventuell framtida behörighetsbrist kan få allvarliga följder.

## 4. Sammanställning

| Risk | Likelihood | Impact | Risk score | Risk level |
|---|---:|---:|---:|---|
| Risk 1 – Komprometterat personalkonto | 3 | 4 | 12 | High |
| Risk 2 – Komprometterat patientkonto | 3 | 4 | 12 | High |
| Risk 3 – Otillräcklig loggning och spårbarhet | 3 | 4 | 12 | High |
| Risk 4 – Obehörig åtkomst till annan patients uppgifter | 3 | 5 | 15 | High |

## 5. Prioriterade åtgärder

Prioriteringen utgår från riskpoängen, men tar även hänsyn till om en händelse redan har bekräftats.

1. **Risk 4 – Obehörig åtkomst till en annan patients uppgifter (15 – High)**  
   Har högst riskpoäng. Den muntliga uppgiften från IT-avdelningen behöver följas upp och behörighetskontrollen verifieras eftersom en eventuell brist kan påverka flera patienter.

2. **Risk 1 – Komprometterat personalkonto (12 – High)**  
   Prioriteras också högt eftersom komprometteringen av personalkontot är bekräftad. Eventuell åtkomst till patientdokument behöver utredas.

3. **Risk 3 – Otillräcklig loggning och spårbarhet (12 – High)**  
   Loggningen behöver verifieras för att MediNova ska kunna upptäcka och utreda incidenter, inklusive de två ovanstående riskerna.

4. **Risk 2 – Komprometterat patientkonto (12 – High)**  
   Patientportalens autentisering och sessionshantering behöver granskas för att minska risken för obehörig åtkomst.

Åtgärderna behöver följas upp med dokumenterad evidens. Risknivåerna ska omvärderas när informationsluckorna har besvarats.

## 6. Uppföljning

Riskägare och deadlines är ännu inte bekräftade av MediNova. Angivna ansvariga är därför förslag från gruppen.

När åtgärder har genomförts ska deras funktion verifieras innan kvarvarande risk fastställs. Riskpoängen för kvarvarande risk är preliminära uppskattningar och beskriver den förväntade nivån efter genomförda åtgärder, inte nuläget.

## 7. Dokumenthistorik

| Version | Datum | Ändring |
|---|---|---|
| 1.0 | Före 2026-12-23 | Ursprunglig version av riskregistret. Finns kvar som historik nedan. |
| 1.1 | 2026-12-23 | Förtydligat kopplingarna till A/E/U-loggen. Korrigerat A-007, A-012 och A-013. Infört poäng 1–5 enligt Risk Scoring Rubric. Uppdaterat sannolikhetsmotiveringen för risk 3 och konsekvensmotiveringen för risk 4. Förtydligat källan till risk 4, ansvariga, kvarvarande risker och prioritering. |

---

## Historik – Risk Register v1.0

*Ersatt av version 1.1 ovan. Sparas oförändrad för att visa hur bedömningen utvecklats. Gäller inte längre.*

**Projekt:** MediNova Vård AB  
**Grupp:** Team Kossorna  
**Version:** 1.0  
**Status:** Utkast

### Risk 1 – Compromised employee account (v1.0)

**Beskrivning:**  
En angripare får åtkomst till ett medarbetarkonto och kan använda kontot för att komma åt e-post, dokument eller andra system som medarbetaren har behörighet till. Det kan även innebära åtkomst till känsliga patientuppgifter.

**Likelihood:** High  
**Motivering:** Komprometterade konton är en vanlig angreppsmetod. MediNovas incidentkort beskriver dessutom ett komprometterat medarbetarkonto.

**Impact:** High  
**Motivering:** Ett medarbetarkonto kan ha tillgång till känslig information, exempelvis patientjournaler och provresultat. Om kontot missbrukas kan det leda till obehörig åtkomst och exponering av patientuppgifter.

**Treatment:**  
Införa multifaktorautentisering (MFA) för alla medarbetarkonton för att minska risken för obehöriga inloggningar.

**Assumptions:**  
Det antas att vissa medarbetarkonton har behörighet till känsliga patientuppgifter. Exakt vilka uppgifter olika roller kan komma åt behöver verifieras.

**Residual Risk:** Medium  
**Motivering:** MFA ger ett extra skydd vid inloggning, men risken kvarstår exempelvis vid nätfiske, social manipulation eller stulna aktiva sessioner.

### Risk 2 – Compromised patient account (v1.0)

**Beskrivning:**  
En angripare får åtkomst till ett patientkonto och kan därmed komma åt patientens personliga uppgifter, exempelvis journalinformation eller provresultat.

**Likelihood:** High  
**Motivering:** Det finns en risk att patienter använder svaga eller återanvända lösenord och att konton därför kan bli komprometterade. MediNovas faktiska inloggningsskydd och patienternas lösenordsvanor är dock inte verifierade.

**Impact:** Medium  
**Motivering:** Vi utgår från att ett patientkonto endast ska kunna komma åt den patientens egna uppgifter. Skadan blir därför mer begränsad än om en angripare får tillgång till flera patienters information.

**Treatment:**  
Införa multifaktorautentisering (MFA) även för patientkonton, exempelvis BankID om det stöds av MediNovas inloggningslösning.

**Assumptions:**  
Det antas att patientkonton endast har åtkomst till den egna patientens information. Behörighetskontrollerna behöver verifieras.

**Residual Risk:** Medium  
**Motivering:** MFA minskar risken för obehörig åtkomst, men risken kvarstår exempelvis vid social manipulation och bedrägerier riktade mot användaren.

### Risk 3 – Insufficient logging and traceability (v1.0)

**Beskrivning:**  
Bristande loggning och övervakning kan göra det svårt att upptäcka obehörig åtkomst och utreda säkerhetsincidenter. Det kan bli svårt att avgöra vem som har kommit åt information, vad som har ändrats och vilka uppgifter som kan ha exponerats.

**Likelihood:** Medium  
**Motivering:** Det är ännu inte verifierat hur MediNovas loggning och övervakning är konfigurerad. Därför går det inte att fastställa om loggningen är tillräcklig eller om det finns brister.

**Impact:** High  
**Motivering:** Om loggningen är otillräcklig kan MediNova få svårt att utreda incidenter, identifiera obehörig åtkomst och avgöra vilka patientuppgifter som kan ha exponerats.

**Treatment:**  
Införa centraliserad loggning och övervakning för att kunna följa upp viktiga händelser i exempelvis journalsystemet och Microsoft 365.

**Assumptions:**  
Det antas att loggning och övervakning kan vara otillräcklig i vissa system. Den nuvarande lösningen och vilka händelser som loggas behöver verifieras.

**Residual Risk:** Medium  
**Motivering:** Centraliserad loggning och övervakning förbättrar möjligheten att upptäcka och utreda incidenter. Risken kvarstår dock om loggar är ofullständiga, saknas eller manipuleras.

### Risk 4 – Unauthorized access to another patient's data (v1.0)

**Beskrivning:**  
En patient kan komma åt en annan patients uppgifter genom patientportalen. Detta kan innebära att känslig patientinformation exponeras för obehöriga.

**Likelihood:** Medium  
**Motivering:** Det finns en bekräftad uppgift om att en patient har kunnat se en annan patients information. Det visar att scenariot har inträffat, men omfattningen och hur ofta det kan ske är ännu inte fastställda.

**Impact:** High  
**Motivering:** Patientuppgifter är känsliga personuppgifter. Obehörig åtkomst kan skada patienternas förtroende för MediNova och få allvarliga konsekvenser för verksamheten.

**Treatment:**  
Granska och korrigera behörigheter i patientportalen så att patienter endast kan komma åt sina egna uppgifter. Förbättra även loggningen för att kunna upptäcka och följa upp obehörig åtkomst.

**Assumptions:**  
Det antas att problemet kan bero på brister i patientportalens behörighetskontroller. Den tekniska orsaken och omfattningen behöver utredas.

**Residual Risk:** High  
**Motivering:** Även efter att behörigheter har granskats och loggningen förbättrats finns risken att nya fel uppstår eller att tester missar vissa behörighetsproblem. Konsekvenserna av obehörig åtkomst till patientuppgifter kan fortfarande vara mycket allvarliga.

### Frågor att ta upp under rollspelet (v1.0)

Följande frågor behöver klargöras med läraren innan vi kan fastställa ansvarsfördelningen:

- Vem är ansvarig för respektive risk?
- Vilket ansvar ligger hos MediNova och vilket ligger hos den externa IT-leverantören?
- Vem ansvarar för att genomföra och följa upp de föreslagna säkerhetsåtgärderna?

### Övrigt att verifiera (v1.0)

- Vilka behörigheter olika medarbetarroller har till patientuppgifter.
- Vilka inloggningsskydd som används för medarbetare och patienter.
- Hur loggning och övervakning fungerar i MediNovas system.
- Orsaken och omfattningen bakom den bekräftade obehöriga åtkomsten via patientportalen.