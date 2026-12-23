# MediNova – Threat Records (peer review)

**Team:** Kossorna · **Datum:** 2026-12-16 · **Status:** Preliminär, för granskning
**Underlag:** Data flows.pdf, Threat record template, gruppens A/E/U-logg, [STRIDE-review](stride-review.md)

> **Läs detta först**
> - **Tomma fält är avsiktliga.** *STRIDE category* och *Proposed control* lämnas tomma så att den granskande gruppen kan göra en egen bedömning.
> - **Hot-ID:** Samma nummer som i `stride-review.md`, men inte samma som i `medinova-stride-hotidentifiering.md`.
> - **Aktuell prioritering:** Se [Threat Model v1.1](threat-model-v1.1.md). T-10 beskrivs där som F2-R.


**Till granskande grupp:** Enligt mallen fyller vi i scenarierna men lämnar *STRIDE category* och *Proposed control* tomma. Bedöm gärna dessa själva.

*Hoten är möjliga scenarier, inte bekräftade sårbarheter. Varje scenario bygger på lärarens frågor i Data flows.pdf eller vår A/E/U-logg.*

---

## Flöde 1 – Patientinloggning

### T-01 – Inloggning med stulet lösenord

| Fält | Innehåll |
|---|---|
| Threat ID | T-01 |
| Component or data flow | Patient (A01) → Patientportal (A04) → Identitetstjänst (A06). Steg 1–5. |
| STRIDE category | |
| Threat scenario | En angripare som har fått tag på en patients lösenord loggar in i patientportalen som patienten. |
| Attack path or prerequisite | Angriparen behöver patientens inloggningsuppgifter och måste ta sig förbi eventuella extra säkerhetskontroller. Vi vet inte om MFA används. |
| Potential consequence | C: patientens uppgifter i portalen exponeras. Patient: integritetsintrång. Verksamhet: incidentutredning och förlorat förtroende. |
| Proposed control | |
| Assumptions and unknowns | Vi vet inte om MFA används (U-019). Enligt E-014 kan patientens personnummer sparas på enheten i 60 dagar, men vi vet inte hur det lagras och skyddas. |

### T-02 – Manipulerat eller förfalskat autentiseringssvar

| Fält | Innehåll |
|---|---|
| Threat ID | T-02 |
| Component or data flow | Identitetstjänst (A06) → Patientportal (A04). Steg 2 och 5. |
| STRIDE category | |
| Threat scenario | En angripare utger sig för att vara identitetstjänsten eller ändrar autentiseringssvaret, så att portalen godkänner en inloggning som inte borde godkännas. |
| Attack path or prerequisite | Angriparen måste kunna påverka kommunikationen mellan portalen och identitetstjänsten, och portalen får inte verifiera svaret ordentligt. |
| Potential consequence | C: obehörig åtkomst till patientkonton. I: inloggningsbeslutet blir felaktigt. Verksamhet: förlorad tillit till inloggningen. |
| Proposed control | |
| Assumptions and unknowns | Vi vet inte hur autentiseringssvar och token kontrolleras eller hur kommunikationen skyddas (U-019, U-005). Det är också okänt hur den faktiska inloggningen går mellan portalen och identitetstjänsten (U-019). |

### T-03 – Identitetstjänsten otillgänglig

| Fält | Innehåll |
|---|---|
| Threat ID | T-03 |
| Component or data flow | Identitetstjänst (A06). Steg 2–5. |
| STRIDE category | |
| Threat scenario | Identitetstjänsten blir otillgänglig, så att inga patienter kan logga in i portalen. |
| Attack path or prerequisite | Identitetstjänsten eller dess beroende (t.ex. extern leverantör) slutar svara, genom angrepp eller driftfel. |
| Potential consequence | A: patientportalen går inte att använda. Patient: kommer inte åt digitala tjänster. Verksamhet: ökat tryck på manuella rutiner. |
| Proposed control | |
| Assumptions and unknowns | Identitetstjänsten antas vara AD/Entra ID (A-006) levererad enligt avtal (A-011), ej verifierat. Okänt vilka reservrutiner som finns (U-022). |

---

## Flöde 2 – Visa laboratoriesvar

### T-04 – Annan patients laboratoriesvar via ändrat patient-ID

| Fält | Innehåll |
|---|---|
| Threat ID | T-04 |
| Component or data flow | Patientportal (A04) → EHR (A08) → Databas (A09). Steg 1–5. |
| STRIDE category | |
| Threat scenario | En inloggad patient ändrar patient-ID i sin begäran och får se en annan patients laboratoriesvar. |
| Attack path or prerequisite | Patienten har ett giltigt konto. Patient-ID i begäran kan påverkas, och behörigheten kontrolleras inte mot den inloggade patienten vid varje begäran. |
| Potential consequence | C: känsliga hälsouppgifter exponeras. Patient: allvarligt integritetsintrång. Verksamhet: möjlig personuppgiftsincident. |
| Proposed control | |
| Assumptions and unknowns | Enligt lärarens modell ska begäran vara behörig innan laboratoriesvar lämnas ut. Klientrepresentanten uppger att patienter bara kan se sina egna journaler (E-003), men detta är inte tekniskt verifierat. Vi vet inte hur systemet kontrollerar att rätt patient får rätt laboratoriesvar (U-019). |

### T-05 – Ändrade laboratoriesvar

| Fält | Innehåll |
|---|---|
| Threat ID | T-05 |
| Component or data flow | EHR (A08), Databas (A09) → Patientportal (A04). Steg 3–6. |
| STRIDE category | |
| Threat scenario | Någon ändrar laboratoriesvar så att patienten får se felaktiga resultat. |
| Attack path or prerequisite | Angriparen måste kunna påverka resultaten i lagring eller under överföring till portalen. |
| Potential consequence | I: felaktiga resultat. Patient: risk för felaktiga beslut utifrån informationen. Verksamhet: patientsäkerhetsrisk. |
| Proposed control | |
| Assumptions and unknowns | Okänt hur information skyddas vid överföring (U-005) och var data lagras (U-001). |

### T-06 – Journalsystemet otillgängligt

| Fält | Innehåll |
|---|---|
| Threat ID | T-06 |
| Component or data flow | EHR (A08). Steg 2–5. |
| STRIDE category | |
| Threat scenario | Journalsystemet blir otillgängligt, så att patienter inte kan se sina laboratoriesvar. |
| Attack path or prerequisite | EHR eller dess molnleverantör slutar svara, genom angrepp eller driftfel. |
| Potential consequence | A: laboratoriesvar kan inte hämtas. Patient: fördröjd information. Verksamhet: störningar och manuella rutiner. |
| Proposed control | |
| Assumptions and unknowns | Enligt E-008 är journalsystemet molnbaserat, men vi vet inte exakt hur det är uppbyggt (U-021). Vi vet inte heller vilka reservrutiner som finns om systemet blir otillgängligt (U-022). |

---

## Peer review

**Status:** Väntar på granskning.

**Prioriterade hot:** T-01, T-04 och T-10 (enligt Threat Model v1.1).

**Granskare:** Ej tilldelad.

**Kommentarer:** Kompletteras efter granskning.

**Åtgärder:** Kompletteras efter granskning.



**AI-användning:** AI har strukturerat posterna utifrån lärarens underlag och gruppens A/E/U-logg. Innehållet är inte tekniskt verifierat och granskas av Team Kossorna.
