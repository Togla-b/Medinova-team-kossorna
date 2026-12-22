# Christmas Threat Challenge – F2-I

**Team:** Kossorna  
**Sprint:** A – Threat Model v1.1  
**Threat ID:** F2-I  
**STRIDE:** Information Disclosure  
**Status:** Preliminär analys

### 1. What could happen?
En inloggad patient kan få tillgång till en annan patients laboratoriesvar via MediNovas patientportal. Känsliga patientuppgifter kan då lämnas ut till obehöriga.

### 2. Where could it happen?
I **Flöde 2 – Hämtning av laboratoriesvar**, där patientportalen (A04) begär uppgifter från interna system, bland annat journalsystem (A08) och patientdatalager (A09). I lärarens modell hanterar Records API behörighetskontrollen.

### 3. How could it happen?
Patienten loggar in och begär laboratoriesvar. Om systemet inte kontrollerar att svaret tillhör rätt patient kan en annan patients information lämnas ut.

### 4. What must be true?
Systemet måste kunna lämna ut laboratoriesvar till fel patient. En möjlig förutsättning är att den objektspecifika behörighetskontrollen inte fungerar korrekt.

### 5. What case facts support the scenario?
MediNova använder en patientportal. Det finns en rapport om att en patient har kunnat se en annan patients laboratoriesvar. Den tekniska orsaken är inte verifierad.

### 6. What are you assuming?
Vi antar att felvisningen kan bero på en brist i behörighetskontrollen mellan patientportalen och de interna systemen.

### 7. What remains unknown?
Vi vet inte var och hur behörigheten kontrolleras, om kontrollen sker vid varje begäran eller hur omfattande den rapporterade händelsen är.

### 8. Why does STRIDE fit?
**Information Disclosure** passar eftersom känsliga patientuppgifter kan lämnas ut till någon utan behörighet. Det påverkar konfidentialiteten.

### 9. Which control addresses the scenario?
Kontrollera på serversidan vid varje begäran att patienten har rätt att läsa det specifika laboratoriesvaret. Annars nekas åtkomst. Åtgärden minskar främst sannolikheten för obehörigt utlämnande.

### 10. What would change your conclusion?
Om loggar, tester och utredning visar att behörighetskontrollen fungerar och att felvisningen berodde på något annat behöver attackvägen och riskbedömningen ändras.

---

**Underlag:** `Threat-Analysis/flode1&2.md`, `Diagram-Medinova/Data_flows.md`, systemdiagrammet och A/E/U-loggen.

**Avgränsning:** Den rapporterade händelsen är underlag för analysen, men den tekniska orsaken och omfattningen är fortfarande okända.
