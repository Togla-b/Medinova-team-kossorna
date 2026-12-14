
# Flöde 1 – Patientinloggning

**Ansvarig:** Gabriel
**Datum:** 2026-12-14
**Underlag:** Data flows.pdf och Sophias tillgångsdiagram

## 1. Hur fungerar flödet?

Enligt lärarens dataflödesdiagram sker följande:

1. Patienten anger användarnamn och lösenord i patientportalen.
2. Portalen skickar en begäran till identitetstjänsten.
3. Identitetstjänsten kontrollerar uppgifterna mot användardatabasen.
4. Databasen returnerar resultatet.
5. Vid lyckad autentisering utfärdas en token.
6. Portalen bekräftar att patienten är inloggad.

## 2. Trust boundaries

- **External → Patientportal:** Patienten ansluter från en extern miljö som MediNova inte kontrollerar.
- **Patientportal → Identitetstjänst:** Portalen behöver kunna lita på autentiseringssvaret. Den faktiska tekniska gränsen behöver verifieras.

## 3. Evidence – Vad vet vi?

- Lärarens dataflödesdiagram visar hur patientinloggningen fungerar i modellen.
- Identitetstjänsten verifierar uppgifterna mot användardatabasen.
- En token utfärdas vid lyckad autentisering.
- Sophias referensdiagram visar MFA och tokens i flöde F10.

Detta är evidens för vad modellerna visar, inte bevis för MediNovas faktiska konfiguration.

## 4. Assumptions – Vad antar vi?

- MediNova kan använda AD/Entra ID som identitetstjänst (A-006).
- MFA kan användas vid patientinloggning, men detta är inte bekräftat.
- Portalen antas kunna verifiera att autentiseringssvaret är äkta.

## 5. Unknowns – Vad behöver vi veta?

1. Använder MediNova MFA vid patientinloggning?
2. Vilken MFA-metod används och var lagras en eventuell MFA-nyckel?
3. Hur skyddas och verifieras inloggningstoken?
4. Hur skyddas kommunikationen mellan portalen och identitetstjänsten?
5. Vilka loggar finns för lyckade och misslyckade inloggningar?

**Befintliga A/E/U-kopplingar:** A-006, U-019 och U-020.

## 6. Möjliga problem enligt lärarens frågor

**Om någon stjäl patientens lösenord:**
Angriparen kan försöka logga in som patienten. Vi vet inte om MFA eller andra skydd förhindrar detta.

**Om någon utger sig för att vara identitetstjänsten:**
Portalen kan riskera att acceptera ett falskt autentiseringssvar om kommunikationen och svaret inte verifieras.

**Om autentiseringssvaret manipuleras:**
En obehörig inloggning kan bli möjlig om systemet accepterar ett ändrat svar.

**Om identitetstjänsten blir otillgänglig:**
Patienter kan få problem att logga in.

**Om någon försöker komma åt ett annat konto:**
Det kan finnas risk för obehörig åtkomst om inloggningsuppgifter komprometteras eller säkerhetskontroller brister.

## 7. Slutsats

Vi har tillräcklig information för att förstå inloggningsflödet och använda det i STRIDE-analysen.

Däremot vet vi ännu inte om MFA används, var en eventuell MFA-nyckel lagras eller hur token och autentiseringssvaret skyddas.

Dessa informationsluckor behöver verifieras innan vi kan bedöma säkerheten i MediNovas faktiska inloggningslösning.
___

