
# Christmas Threat Challenge – F2-I

**Team:** Kossorna  
**Sprint:** A – Threat Model v1.1  
**Threat ID:** F2-I  
**STRIDE:** Information Disclosure  
**Status:** Preliminär analys

### 1. What could happen?
En inloggad patient kan få tillgång till en annan patients laboratoriesvar via MediNovas patientportal. Känsliga patientuppgifter kan då lämnas ut till obehöriga.

### 2. Where could it happen?
I Flöde 2 – Hämtning av laboratoriesvar, där patientportalen (A04) begär uppgifter från journalsystemet (A08) och patientdatalagret (A09).

### 3. How could it happen?
Patienten loggar in och begär laboratoriesvar. Om behörighetskontrollen inte säkerställer att svaret tillhör rätt patient kan någon annans information lämnas ut.

### 4. What must be true?
Systemet måste ha en brist som gör det möjligt att lämna ut fel patients laboratoriesvar. En möjlig förutsättning är att behörighetskontrollen inte fungerar korrekt vid varje begäran.

### 5. What case facts support the scenario?
MediNova använder en patientportal och ett journalsystem (E-008).

Det finns en obekräftad uppgift om att en patient har sett en annan patients laboratoriesvar (U-030).

Samtidigt har klientrepresentanten uppgett att patienter endast kan se sina egna journaler (E-003). Detta är inte tekniskt verifierat.

### 6. What are you assuming?
A-013 antar att patientens behörighet kontrolleras innan laboratoriesvar lämnas ut.

Vårt hotscenario undersöker vad som kan hända om kontrollen inte fungerar korrekt eller inte är tillräcklig.

### 7. What remains unknown?
Vi vet inte hur behörighetskontrollen fungerar (U-019), vilka åtkomstloggar som finns (U-020) eller om den rapporterade felvisningen faktiskt inträffat (U-030).

### 8. Why does STRIDE fit?
Information Disclosure passar eftersom känsliga patientuppgifter kan lämnas ut till obehöriga. Det påverkar konfidentialiteten.

### 9. Which control addresses the scenario?
Kontrollera på serversidan vid varje begäran att patienten har rätt att läsa det specifika laboratoriesvaret. Annars nekas åtkomst.

Åtgärden minskar främst sannolikheten för obehörigt utlämnande.

### 10. What would change your conclusion?
**Förkasta scenariot:** Om utredning och tester visar att den misstänkta händelsen var felrapporterad och att den beskrivna attackvägen inte är möjlig i den aktuella systemmodellen.

**Ändra bedömningen:** Om tester eller loggar visar att uppgifter kan exponeras, men genom en annan teknisk orsak än bristande behörighetskontroll. Då behöver attackvägen och riskbedömningen uppdateras.

---

**Underlag:** `flode1&2.md`, `Data_flows.md`, systemdiagrammet och A/E/U-loggen.

**Avgränsning:** Den rapporterade händelsen och dess tekniska orsak är inte verifierade.

**Underlag:** `Threat-Analysis/flode1&2.md`, `Diagram-Medinova/Data_flows.md`, systemdiagrammet och A/E/U-loggen.

**Avgränsning:** Den rapporterade händelsen är underlag för analysen, men den tekniska orsaken och omfattningen är fortfarande okända.
