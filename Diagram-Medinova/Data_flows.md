
# Dataflöde 1 – Patientinloggning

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
