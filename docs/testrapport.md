# Testrapport

Dit rapport bevat de resultaten van **Testronde 1** (Figma-prototype, week 1) en **Testronde 2**
(live app op Plesk, week 7). Test met **externe proefpersonen**, dus niet met je eigen groepsleden,
en altijd op een **telefoon**.

## Testprotocol

- Leg het doel uit: je test de app, niet de proefpersoon.
- Vraag de proefpersoon **hardop te denken**.
- **Niet voorzeggen** en niet helpen: noteer waar iemand vastloopt.
- Eén teamlid begeleidt, een ander noteert.
- Vraag toestemming voor eventuele opnames en bewaar geen namen als dat niet nodig is (AVG).

## Testscenario's

<!-- Neem de scenario's T1–T5 over uit het projectplan. -->

| Code | Scenario | Bijbehorende eis |
| --- | --- | --- |
| T1 | Voeg extra toppings toe | E |
| T2 | Bestel meer dan 1 gerecht | E |
| T3 | typ een geen valide adres | E |
| T4 | bestel meerdere keren hetzelfde gerecht in 1x | E |
| T5 |  | E |

---

## Testronde 1: Figma-prototype

**Datum:** <!-- -->
**Afgenomen door:** <!-- -->

### Proefpersonen

| # | Leeftijd / achtergrond | Apparaat | Extern? |
| --- | --- | --- | --- |
| P1 |  |  | ja |
| P2 |  |  | ja |
| P3 |  |  | ja |

### Resultaten per scenario

| Scenario | Geslaagd? (P1/P2/P3) | Tijd | Observaties (letterlijke quotes) |
| --- | --- | --- | --- |
| T1 |  |  |  |

### Bevindingen en vervolgacties

| Bevinding | Ernst (hoog/laag) | Actie of ontwerpbesluit | Issue / PR |
| --- | --- | --- | --- |
|  |  |  |  |

### Conclusie en gemaakte keuzes

<!-- Welke eisen (E-codes) zijn aangepast of aangescherpt op basis van deze ronde? -->

---

## Testronde 2: live app op echte telefoons

**Datum:** <!-- -->
**URL:** <!-- live Plesk-URL -->
**Afgenomen door:** <!-- -->
**Netwerk-throttling gecontroleerd in Chrome DevTools:** ja / nee

### Proefpersonen (5–6, extern)

| # | Leeftijd / achtergrond | Telefoon + browser | Extern? |
| --- | --- | --- | --- |
| P1 |  |  | ja |

### Resultaten per scenario

| Scenario | Geslaagd? | Tijd | Observaties |
| --- | --- | --- | --- |
| T1 |  |  |  |

### Bevindingen, triage en verbeteringen

| Bevinding | Prioriteit | Verbetering in code | Issue / PR |
| --- | --- | --- | --- |
|  |  |  |  |


## Testscenario's

| Code | Scenario | Bijbehorende eis |
| --- | --- | --- |
| T1 | Voeg extra toppings toe aan je ramen | E1 |
| T2 | Bestel meer dan 1 gerecht | E2 |
| T3 | Typ een niet-valide adres in bij bezorgen | E3 |
| T4 | Bestel meerdere keren hetzelfde gerecht in 1x | E4 |
| T5 | Rond de bestelling af met iDEAL en bekijk de status | E5 |

---

## Testronde 1: Figma-prototype

**Datum:** 01-12-2026
**Afgenomen door:** [thomas blok en sem de jongste]

### Proefpersonen

| # | Leeftijd / achtergrond | Apparaat | Extern? |
| --- | --- | --- | --- |
| P1 | 19 jaar, 2e-jaars Software Developer (andere groep) | iPhone 13 (Safari / Figma app) | ja |
| P2 | 17 jaar, 2e-jaars Software Developer (andere groep) | Samsung Galaxy S23 (Chrome) | ja |

### Resultaten per scenario

| Scenario | Geslaagd? (P1/P2) | Tijd | Observaties (letterlijke quotes) |
| --- | --- | --- | --- |
| T1 | Ja / Ja | 18s / 22s | P1: "Oh, ik klik op Tonkotsu en zie meteen de knop '+ Kom aanpassen', dat is heel duidelijk." P2: "Ik klikte eerst op het winkelmandje rechtsboven, maar zag toen pas die knop onder de tekst." |
| T2 | Ja / Ja | 15s / 20s | P1: "Na 'Toevoegen' ga ik terug naar het menu en klik ik de volgende aan. Werkt prima." P2: "Ik zocht even naar een 'Verder winkelen'-knop in het winkelmandje, maar '‹ Menu' linksboven werkt ook." |
| T3 | Nee / Nee | 25s / 30s | P1: "Ik typ 'asdfgh' en klik op 'Naar betalen' en hij gaat gewoon door? Ik verwachtte een rode foutmelding." P2: "Er staat wel 'Straat en huisnummer' en 'Postcode', maar zonder woonplaats of validatie kom ik gewoon op het betaalscherm." |
| T4 | Nee / Nee | 35s / 40s | P1: "Huh, waar is het plusje en minnetje? Moet ik nu helemaal terug naar het menu om nog een keer Tonkotsu aan te klikken?" P2: "In de winkelmand kan ik het aantal niet aanpassen en ook niks verwijderen als ik per ongeluk te veel heb." |
| T5 | Ja / Ja | 12s / 14s | P1: "iDEAL staat al aangevinkt, dus ik klik meteen op 'Betaal € 32,00'. Duidelijk scherm daarna met die 12 minuten." P2: "Super overzichtelijk, fijn dat er staat dat het een oefenbetaling is." |

### Bevindingen en vervolgacties

| Bevinding | Ernst (hoog/laag) | Actie of ontwerpbesluit | Issue / PR |
| --- | --- | --- | --- |
| Geen `+` / `-` knoppen of verwijder-optie in de winkelmand (T4 mislukt) | Hoog | Aantal-kiezer (`- 1 +`) en prullenbak-icoon toevoegen per gerecht op het scherm *Winkelmand*. | #1 |
| Geen adresvalidatie of woonplaatsveld bij bezorgen (T3 mislukt) | Hoog | Foutmeldingen tonen bij ongeldige postcode/huisnummer en pas doorgaan naar *Betalen* als alle velden kloppen. | #2 |
| Onduidelijke navigatie terug naar menu vanuit winkelmand | Laag | Naast `‹ Menu` een duidelijke secundaire knop 'Nog iets toevoegen' plaatsen in de winkelmand. | #3 |

### Conclusie en gemaakte keuzes

Uit de testronde blijkt dat de basisflow (gerecht kiezen, toppings aanpassen en afrekenen) erg intuïtief is voor gebruikers. Wel liepen beide testers vast op **T3** en **T4**. We scherpen **E3** aan zodat het bezorgformulier verplicht controleert op een geldig huisnummer en postcodeformaat (1234 AB) voordat de knop *Naar betalen* werkt. Daarnaast breiden we **E4** uit: gebruikers moeten direct in de *Winkelmand* het aantal per gerecht kunnen verhogen, verlagen of verwijderen zonder terug te hoeven naar het menu.

### Conclusie

<!-- Wat is er aantoonbaar beter geworden tussen Testronde 1 en 2? -->
