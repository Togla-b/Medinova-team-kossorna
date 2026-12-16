## Flöde 1: Patientinloggning

```mermaid
sequenceDiagram
    participant P as Patient
    participant Portal
    participant IdP as Identity provider
    participant DB as User account database
    P->>Portal: 1. Användarnamn och lösenord
    Portal->>IdP: 2. Autentiseringsbegäran
    IdP->>DB: 3. Kontrollerar uppgifterna
    DB-->>IdP: 4. Verifieringsresultat
    IdP-->>Portal: 5. Token (om lyckad)
    Portal-->>P: 6. Bekräftar inloggning
```

## Flöde 2: Visa labbsvar

```mermaid
sequenceDiagram
    participant P as Patient
    participant Portal
    participant EHR as EHR system
    participant DB as Database
    P->>Portal: 1. Begär labbsvar
    Portal->>EHR: 2. Begäran
    EHR->>DB: 3. Hämtar labbinformation
    DB-->>EHR: 4. Returnerar resultat
    EHR-->>Portal: 5. Resultat (om behörig)
    Portal-->>P: 6. Visar resultat
```

Källa: Data flows.pdf (Workshop 1).
