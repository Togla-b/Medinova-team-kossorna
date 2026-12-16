## Flöde 1: Patientinloggning

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#E8F0FE','primaryBorderColor':'#3B6FD8','primaryTextColor':'#1F2937','lineColor':'#4B5563','noteBkgColor':'#FFF7E0','noteBorderColor':'#D4A72C','fontFamily':'Segoe UI, Arial'}}}%%
sequenceDiagram
    autonumber
    actor P as Patient
    participant Portal as Patientportal
    participant IdP as Identity provider
    participant DB as User account database

    P->>Portal: Användarnamn och lösenord
    Portal->>IdP: Autentiseringsbegäran
    IdP->>DB: Kontrollerar uppgifterna
    rect rgba(59,111,216,0.08)
        DB-->>IdP: Verifieringsresultat
        IdP-->>Portal: Autentiseringstoken
        Portal-->>P: Bekräftar inloggning
    end
    Note over IdP,Portal: Token utfärdas endast om autentiseringen lyckas
```

## Flöde 2: Visa labbsvar

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#E6F4EA','primaryBorderColor':'#2E8B57','primaryTextColor':'#1F2937','lineColor':'#4B5563','noteBkgColor':'#FFF7E0','noteBorderColor':'#D4A72C','fontFamily':'Segoe UI, Arial'}}}%%
sequenceDiagram
    autonumber
    actor P as Patient (inloggad)
    participant Portal as Patientportal
    participant EHR as EHR system
    participant DB as Database

    P->>Portal: Begär senaste labbsvar
    Portal->>EHR: Begäran om labbsvar
    EHR->>DB: Hämtar labbinformation
    rect rgba(46,139,87,0.08)
        DB-->>EHR: Returnerar resultat
        EHR-->>Portal: Skickar resultat
        Portal-->>P: Visar resultat
    end
    Note over EHR,Portal: Förutsätter att begäran är behörig
```

*Källa: Data flows.pdf (Workshop 1). Inga trust boundaries är ritade, eftersom källan inte anger dem.*
