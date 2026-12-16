
# Dataflöde 1 – Patientinloggning

![Flöde 1 – Patientinloggning](flode1-patientinloggning.png)

**Ansvarig:** Gabriel

### Var kontrolleras patientens identitet?

I lärarens modell sker autentiseringen i identitetstjänsten (Identity Provider, A06). Den kontrollerar patientens inloggningsuppgifter mot användardatabasen.

Vid lyckad autentisering utfärdas en token och patienten får en inloggningsbekräftelse.

### Vilken trust boundary passeras vid inloggningen?

Gränsen mellan patientens externa enhet och MediNovas patientportal passeras.

Patientportalen kommunicerar även med identitetstjänsten. Portalen behöver kunna lita på autentiseringssvaret, men vi vet inte exakt hur kommunikationen skyddas.

### Vad vet vi inte om autentiseringen?

Vi vet inte exakt hur MediNova har konfigurerat autentiseringen. Vi vet exempelvis inte:

- Om MFA används vid patientinloggning.
- Vilken MFA-metod som används och var en eventuell MFA-nyckel lagras.
- Hur inloggningstoken skyddas och verifieras.
- Hur systemet skyddar mot stulna inloggningsuppgifter.
- Om lyckade och misslyckade inloggningar loggas.

## Övriga frågor från workshopdokumentet – Systemmodellen

### Vem eller vad initierar flödet?

Patienten initierar flödet genom att ange sina inloggningsuppgifter i patientportalen.

### Vilken information förflyttas?

Inloggningsuppgifter, autentiseringsbegäran, verifieringsresultat och en token förflyttas mellan komponenterna enligt lärarens modell.

### Var behandlas eller lagras informationen?

Identitetstjänsten kontrollerar inloggningsuppgifterna mot användardatabasen. Vi vet inte exakt hur eller var MediNova lagrar dessa uppgifter i sin faktiska miljö.

### Vilken identitet och behörighet används?

Patientens identitet verifieras genom autentiseringen. En lyckad inloggning innebär däremot inte automatiskt att patienten har rätt att läsa alla journaluppgifter.

Behörighet till specifika patientuppgifter måste kontrolleras separat.

### Vilken trust boundary passeras?

Den externa gränsen mellan patientens enhet och patientportalen passeras. Kommunikationen mellan portalen och identitetstjänsten är också en viktig förtroendeövergång att undersöka.

### Vilket externt beroende påverkar flödet?

Identitetstjänsten är ett viktigt beroende. Om den blir otillgänglig kan patienter få problem med att logga in.

Om identitetstjänsten driftas av en extern leverantör behöver även leverantörsberoendet undersökas.

## Fakta, antaganden och informationsluckor

**Fakta enligt lärarens modell:**
- Inloggningsuppgifter kontrolleras av identitetstjänsten.
- En token utfärdas efter lyckad autentisering.
- MFA nämns i flöde F10 i Sophias referensdiagram.

**Antaganden:**
- MediNova kan använda AD/Entra ID som identitetstjänst (A-006).
- MFA kan användas vid patientinloggning, men detta är inte bekräftat.

**Informationsluckor:**
- Hur MFA, tokenhantering och autentisering fungerar i MediNovas faktiska miljö (U-019).
- Vilka inloggnings- och säkerhetsloggar som finns tillgängliga (U-020).

## Slutsats

Vi har tillräckligt med information för att följa patientinloggningen i modellen och använda flödet som underlag för STRIDE.

Vi behöver däremot verifiera hur autentiseringen, MFA och tokenhanteringen faktiskt fungerar innan vi kan bedöma säkerheten.

# Dataflöde 2 – Hämtning av laboratoriesvar

**Ansvarig:** Algot
![Flöde 2 – Hämtning av laboratoriesvar](flode2-laboratoriesvar.png)
### Var kontrolleras patientens behörighet att se laboratoriesvaren?

I lärarens modell sker behörighetskontrollen i Records API. Där kontrolleras om patienten har rätt att komma åt de efterfrågade laboratoriesvaren.

Repository skickar tillbaka informationen efter att behörigheten har kontrollerats.

### Vilken trust boundary passeras när portalen begär data från interna system?

Gränsen mellan patientportalen och MediNovas interna system passeras.

Portalen begär känslig patientinformation från interna system. Därför behöver kommunikationen och åtkomsten skyddas.

### Vad vet vi inte om behörighetskontrollen?

Vi vet inte exakt hur MediNova har konfigurerat behörighetskontrollen. Vi vet exempelvis inte:

- Hur systemet kontrollerar att patienten bara får se sina egna laboratoriesvar.
- Om behörigheten kontrolleras vid varje begäran.
- Hur systemet förhindrar att någon ändrar vilken patients information som hämtas.
- Om åtkomst till laboratoriesvaren loggas.

## Övriga frågor från workshopdokumentet – Systemmodellen

### Vem eller vad initierar flödet?

Patienten initierar flödet genom att begära sina laboratoriesvar via patientportalen.

### Vilken information förflyttas?

En begäran om laboratoriesvar skickas från patientportalen till bakomliggande system. Laboratoriesvaren skickas sedan tillbaka till portalen för att visas för patienten.

### Var behandlas eller lagras informationen?

I lärarens modell hämtas laboratoriesvaren från Repository via Records API. MediNova har även ett molnbaserat journalsystem, men vi vet inte exakt hur dessa komponenter är kopplade i den faktiska miljön.

### Vilken identitet och behörighet används?

Patientens identitet verifieras genom autentiseringen. Därefter kontrollerar Records API om patienten har behörighet att se de efterfrågade laboratoriesvaren.

En lyckad inloggning innebär alltså inte automatiskt att patienten har rätt att läsa alla patientuppgifter.

### Vilken trust boundary passeras?

En extern gräns passeras mellan patientens enhet och MediNovas patientportal. Ytterligare en förtroendegräns finns mellan patientportalen och de interna systemen där patientinformationen hämtas.

### Vilket externt beroende påverkar flödet?

Identitetstjänsten är ett viktigt beroende eftersom patienten behöver kunna autentiseras innan laboratoriesvaren kan hämtas.

Om identitetstjänsten blir otillgänglig kan patienterna få problem med att logga in och därmed komma åt sina laboratoriesvar.

## Fakta, antaganden och informationsluckor

**Fakta enligt lärarens modell:**
- Patienten initierar begäran via patientportalen.
- Identitetstjänsten autentiserar patienten.
- Records API kontrollerar behörigheten.
- Repository skickar tillbaka informationen.

**Antaganden:**
- MediNovas molnbaserade journalsystem kan vara kopplat till motsvarande funktioner som Records API och Repository.
- Patientens behörighet kan kontrolleras mot patientens identitet och den information som begärs, men den exakta lösningen är inte bekräftad.

**Informationsluckor:**
- Hur behörighetskontrollen fungerar i MediNovas faktiska miljö.
- Hur patientportalen kommunicerar med journalsystemet och var patientinformationen lagras.
- Hur åtkomst till laboratoriesvar loggas och följs upp.

## Slutsats

Vi har tillräckligt med information för att följa hämtningen av laboratoriesvar i lärarens modell och använda flödet som underlag för STRIDE.

Vi behöver däremot verifiera hur behörighetskontrollen, kommunikationen mellan systemen och loggningen faktiskt fungerar innan vi kan bedöma säkerheten.
