# Medarbetarportalen

Medarbetarportalen är en SharePoint-pilot för interna IT-beställningar och support. Medarbetaren hittar rätt tjänst från en gemensam startsida. IT och inköp kan förvalta sortimentet och ändra vilka tjänster som visas direkt i SharePoint.

![Medarbetarportalens startsida med beställningar, support och chefsingång](../bilder/medarbetarservice/medarbetarportalen-startsida-bla.png)

*Startsidan samlar beställningar, support och en separat ingång för chefer.*

## Så går en beställning till

Medarbetaren väljer en produkt, anger antal och kan lägga till önskat leveransdatum och kommentar. Beställningen får ett ärendenummer i SharePoint. Chefen får en begäran i Teams och Outlook. Efter ett godkännande kan IT ta ärendet, ange leveransuppgifter och avsluta beställningen när utrustningen har lämnats ut.

![Produktkatalog med kategorifilter för IT-utrustning](../bilder/medarbetarservice/produktkatalog.png)

*Kategorifiltren hjälper medarbetaren att hitta till exempel telefoner, headset eller dockor i produktkatalogen.*

![Beställningsformulär med ett USB-headset valt](../bilder/medarbetarservice/bestall-it-utrustning-headset.png)

*Beställningsformuläret visar vald produkt, artikelnummer och mottagare. Medarbetaren anger antal och kan lägga till önskat leveransdatum och kommentar.*

![Godkännandekort i Teams för beställning nummer 1](../bilder/medarbetarservice/teams-godkannande.png)

*Chefen får beställning #1 för godkännande i Teams.*

![Godkänd beställning i vyn Nya att ta](../bilder/medarbetarservice/handlaggarkon.png)

*Den godkända beställningen visas under Nya att ta i IT:s handläggarvy.*

| Under behandling | Beställd |
|---|---|
| ![Tilldelad beställning under behandling](../bilder/medarbetarservice/under-behandling.png) | ![Tilldelad beställning med status Beställd](../bilder/medarbetarservice/bestalld.png) |

![Teams-avisering om att beställning nummer 1 är beställd](../bilder/medarbetarservice/teams-avisering.png)

*När IT sätter status till Beställd får beställaren ett Teams-kort med en länk tillbaka till ärendet.*

## Support och hjälp

Medarbetaren kan felanmäla IT-problem eller problem med lokal och arbetsplats. Här finns också separata ingångar till **Vanliga frågor** och **Guider**.

![Felanmälan för IT med fält för rubrik, system, påverkan och beskrivning](../bilder/medarbetarservice/felanmal-it.png)

*I Felanmäl IT anger medarbetaren vilket system eller vilken utrustning som berörs och beskriver felet.*

## Beställ åt medarbetare

I **Förbered IT inför start** väljer chefen avdelning och roll. Rollprofilen styr vilka förslag på utrustning och åtkomst som visas. Inskick av chefsbeställningar är avstängt i förhandsvisningen.

![Val av avdelning och roll för Förbered IT inför start](../bilder/medarbetarservice/chefsbestallning.png)

*Chefen väljer IT som avdelning och IT-support som roll.*

![Formulär med utrustning, sajt- och systemåtkomst samt mottagare för IT-support](../bilder/medarbetarservice/chefsbestallning-rollval.png)

*Chefen markerar utrustning, väljer åtkomstnivå och söker fram mottagaren eller fyller i uppgifter för en medarbetare utan konto.*

## Översikt

```mermaid
flowchart LR
    A[Medarbetare] --> B[Startsida och Mina beställningar]
    B --> C[Beställningar i SharePoint]
    C --> D[Chefsgodkännande i Teams och Outlook]
    D -->|Godkänd| C
    E[IT-handläggare] --> F[Hantera beställningar]
    F --> C
    C --> G[Leverans- och slutaviseringar]
```

## Beställningsarkitektur

**Huvudkategorier** och **Tjänster** styr vad beställaren ser på startsidan. SPFx visar aktiva produkter ur rätt del av **Produktkatalog** och sparar beställningen med produktuppslag och uppgifter från katalogen. Power Automate hämtar beställarens chef från Entra ID. Chefen kan godkänna i Teams eller Outlook. **Mina beställningar** visar status på samma SharePoint-post.

## Handläggararkitektur

Godkända beställningar utan handläggare visas under **Nya att ta**. Tilldelade ärenden hanteras under **Pågående**. När handläggaren sätter **Beställd** får beställaren en avisering med leveransuppgifter om de finns. När ärendet **Avslutas** får både beställaren och chefen en slutavisering. Medarbetar- och handläggarguiden har varsin sida.

## Verktyg

| Verktyg | Användning |
|---|---|
| SharePoint Online och Microsoft Lists | Portal, produktkatalog, beställningar, vyer, behörigheter och guider. |
| SPFx och TypeScript | Produktval och beställningsformulär på startsidan. |
| Power Automate, Approvals, Entra ID och Office 365 Users | Chefsuppslag, chefsgodkännande och aviseringslogik. |
| Teams och Outlook | Godkännanden och beställningsuppdateringar. |
| PowerShell, PnP.PowerShell, npm och Heft | Installation, verifiering och paketering. |

## Provisionering och kundworkshop

PowerShell och PnP.PowerShell används för att skapa sajten, grupperna, listorna och innehållstyperna samt installera SPFx. **Plan** visar stegen, **Apply** utför dem och **Verify** läser tillbaka konfigurationen.

I kundworkshoppen bestäms vilka beställningstyper som ingår, vilka fält som krävs och vem som ansvarar för åtkomst, godkännande och handläggning. Kundkonfigurationen kan exempelvis lägga till **Kostnadsställe** för utrustning eller skapa typen **Beställ kontorsmaterial** med egna fält och ett SharePoint-formulär.

## Verifiering och fortsatt arbete

- **Verifierat i utrustningspiloten.** Beställning #1 godkändes i Teams, hanterades i IT:s kö och gav en Teams-avisering vid **Beställd**.
- **Återstår inför bredare införande.** Hantering av avslag och saknad chef, kontroll av behörigheter och godkännandestatus vid inskick samt nyinstallation i en annan miljö.
- **Utökad omfattning.** Formulären för programvara, behörighet, felanmälan och rollbyte behöver verifieras i sina respektive flöden. Inskick av chefsbeställningar och formuläret för avslut återstår inför bredare användning.
