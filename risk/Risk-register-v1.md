** # MediNova – Risk Register v1 **

**Projekt:** MediNova Vård AB  
**Grupp:** Team Kossorna  
**Version:** 1.0  
**Status:** Utkast

## Risk 1 – Compromised employee account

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

---

## Risk 2 – Compromised patient account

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

---

## Risk 3 – Insufficient logging and traceability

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

---

## Risk 4 – Unauthorized access to another patient's data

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

---

## Frågor att ta upp under rollspelet

Följande frågor behöver klargöras med läraren innan vi kan fastställa ansvarsfördelningen:

- Vem är ansvarig för respektive risk?
- Vilket ansvar ligger hos MediNova och vilket ligger hos den externa IT-leverantören?
- Vem ansvarar för att genomföra och följa upp de föreslagna säkerhetsåtgärderna?

## Övrigt att verifiera

- Vilka behörigheter olika medarbetarroller har till patientuppgifter.
- Vilka inloggningsskydd som används för medarbetare och patienter.
- Hur loggning och övervakning fungerar i MediNovas system.
- Orsaken och omfattningen bakom den bekräftade obehöriga åtkomsten via patientportalen.**
