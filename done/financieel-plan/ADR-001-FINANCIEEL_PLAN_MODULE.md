# ADR-001: Financieel Plan Module

## Status

**Proposed** - 13 maart 2026

## Context

De Fialibra applicatie registreert momenteel alleen werkelijke financiële transacties en biedt rapportages over historische gegevens. Er ontbreekt functionaliteit om toekomstige financiële situaties te plannen en te voorspellen, zoals beschikbaar is in het Rabo Financieel Plan.

### Huidige Situatie

- Gebruikers registreren inkomsten en uitgaven via boekingen
- Er zijn rubrieken met een budget bedrag dat handmatig wordt ingevoerd
- Rapportages tonen historische gegevens per jaar/maand
- Geen mogelijkheid om toekomstige inkomsten en uitgaven te projecteren
- Geen overzicht van verwachte financiële ruimte

### Probleem

Gebruikers willen:

1. Hun verwachte inkomsten en uitgaven voor de toekomst plannen
2. Deze planningen verdelen over meerdere jaren en maanden
3. Verschillende inkomensbronnen invoeren (salaris, lijfrente, pensioen, spaargeld)
4. Verwachte maandelijkse kosten beheren
5. Inzicht krijgen in de verwachte financiële ruimte per periode
6. Scenarioplanningen maken (optimistisch, pessimistisch, realistisch)

### Doelstellingen

- Gebruikers in staat stellen toekomstige financiële situaties te voorspellen
- Overzicht bieden van verwachte inkomsten en uitgaven per maand/jaar
- Berekening van beschikbare financiële ruimte
- Ondersteuning voor verschillende inkomensbronnen en pensioenplanning
- Visuele weergave van financiële projecties

## Decision

We implementeren een nieuwe **Financieel Plan Module** met de volgende architectuur:

### 1. Database Structuur

#### Nieuwe Tabellen

**planning_scenarios** - Verschillende planningsscenario's per gebruiker

```sql
- id (PK)
- naam (string) - bijv. "Optimistisch", "Realistisch", "Pessimistisch"
- omschrijving (text)
- is_actief (boolean) - welk scenario is momenteel actief
- administratie_id (FK)
- created_at, updated_at, deleted_at (timestamps)
```

**planning_inkomsten** - Geplande toekomstige inkomsten

```sql
- id (PK)
- scenario_id (FK, nullable) - NULL voor administratie-level (vast), gevuld voor scenario-level (variabel)
- scope (enum: 'administratie', 'scenario') - bepaalt of inkomst voor alle scenario's geldt
- type (enum: 'salaris', 'lijfrente', 'aow', 'pensioen', 'dividend', 'overig')
- omschrijving (string)
- bedrag (decimal)
- frequentie (enum: 'maandelijks', 'kwartaal', 'jaarlijks', 'eenmalig')
- start_datum (date)
- eind_datum (date, nullable)
- indexatie_percentage (decimal, nullable) - voor jaarlijkse verhogingen
- heeft_belasting (boolean)
- belasting_percentage (decimal, nullable)
- administratie_id (FK)
- created_at, updated_at, deleted_at

-- Constraint: als scope='administratie' dan scenario_id moet NULL zijn
-- Constraint: als scope='scenario' dan scenario_id moet gevuld zijn
```

**Toelichting Scope Veld:**

- `scope='administratie'`: Vaststaande inkomsten die in ALLE scenario's meetellen (bijv. pensioen, AOW)
- `scope='scenario'`: Variabele inkomsten die alleen in specifiek scenario gelden (bijv. optimistisch salaris)

**planning_uitgaven** - Geplande toekomstige uitgaven

```sql
- id (PK)
- scenario_id (FK, nullable) - NULL voor administratie-level (vast), gevuld voor scenario-level (variabel)
- scope (enum: 'administratie', 'scenario') - bepaalt of uitgave voor alle scenario's geldt
- rubriek_id (FK, nullable) - koppeling met bestaande rubrieken
- omschrijving (string)
- bedrag (decimal)
- frequentie (enum: 'maandelijks', 'kwartaal', 'jaarlijks', 'eenmalig')
- start_datum (date)
- eind_datum (date, nullable)
- indexatie_percentage (decimal, nullable)
- is_vast (boolean) - vaste of variabele last
- administratie_id (FK)
- created_at, updated_at, deleted_at

-- Constraint: als scope='administratie' dan scenario_id moet NULL zijn
-- Constraint: als scope='scenario' dan scenario_id moet gevuld zijn
```

**Toelichting Scope Veld:**

- `scope='administratie'`: Vaststaande uitgaven die in ALLE scenario's meetellen (bijv. vaste woonlasten, verzekeringen)
- `scope='scenario'`: Variabele uitgaven die alleen in specifiek scenario gelden (bijv. extra vakantiebudget in optimistisch scenario)

**planning_vermogen** - Spaargeld, beleggingen en ander vermogen

```sql
- id (PK)
- scenario_id (FK, nullable) - NULL voor administratie-level (vast), gevuld voor scenario-level (variabel)
- scope (enum: 'administratie', 'scenario') - bepaalt of vermogen voor alle scenario's geldt
- type (enum: 'spaarrekening', 'belegging', 'lijfrente_kapitaal', 'pensioen_kapitaal', 'eigen_woning', 'overig')
- omschrijving (string)
- saldo_start (decimal)
- rendement_percentage (decimal, nullable)
- peildatum (date)
- verwacht_einde_datum (date, nullable) - wanneer wordt vermogen opgebruikt
- administratie_id (FK)
- created_at, updated_at, deleted_at

-- Constraint: als scope='administratie' dan scenario_id moet NULL zijn
-- Constraint: als scope='scenario' dan scenario_id moet gevuld zijn
```

**Toelichting Scope Veld:**

- `scope='administratie'`: Vaststaand vermogen dat in ALLE scenario's meetelt (bijv. werkelijke spaarrekening, eigen woning)
- `scope='scenario'`: Scenario-specifiek vermogen (bijv. hogere beleggingswaarde in optimistisch scenario)

**planning_berekeningen** - Berekende projecties (cache voor performance)

```sql
- id (PK)
- scenario_id (FK)
- jaar (integer)
- maand (integer)
- totaal_inkomsten (decimal)
- totaal_uitgaven (decimal)
- netto_maandelijks (decimal)
- cumulatief_saldo (decimal)
- vermogen_waardering (decimal)
- administratie_id (FK)
- berekend_op (timestamp)
- created_at, updated_at
```

### 2. Backend Structuur

#### Models

```
app/Models/Planning/
├── PlanningScenario.php
├── PlanningInkomst.php
├── PlanningUitgave.php
├── PlanningVermogen.php
└── PlanningBerekening.php
```

#### Controllers

```
app/Http/Controllers/Planning/
├── ScenarioController.php       - CRUD voor scenario's
├── InkomstController.php        - CRUD voor inkomsten
├── UitgaveController.php        - CRUD voor uitgaven
├── VermogenController.php       - CRUD voor vermogen
└── ProjectieController.php      - Berekeningen en rapportages
```

#### Services/Business Logic

```
app/Services/Planning/
├── ProjectieCalculator.php      - Berekent toekomstige saldi
├── RendementCalculator.php      - Berekent vermogensgroei
├── BelastingCalculator.php      - Berekent netto inkomsten na belasting
└── ScenarioComparator.php       - Vergelijkt meerdere scenario's
```

#### API Endpoints

```
POST   /api/planning/scenarios                    - Nieuw scenario aanmaken
GET    /api/planning/scenarios                    - Lijst van scenario's
GET    /api/planning/scenarios/{id}               - Detail scenario
PUT    /api/planning/scenarios/{id}               - Update scenario
DELETE /api/planning/scenarios/{id}               - Verwijder scenario
POST   /api/planning/scenarios/{id}/activate      - Activeer scenario

# Administratie-level (vaststaande) inkomsten - gelden voor ALLE scenario's
GET    /api/planning/inkomsten/vast               - Lijst vaststaande inkomsten
POST   /api/planning/inkomsten/vast               - Nieuwe vaststaande inkomst toevoegen
PUT    /api/planning/inkomsten/{id}               - Update inkomst (vast of scenario-specifiek)
DELETE /api/planning/inkomsten/{id}               - Verwijder inkomst (vast of scenario-specifiek)

# Scenario-specifieke (variabele) inkomsten - gelden alleen voor 1 scenario
GET    /api/planning/scenarios/{id}/inkomsten     - Lijst inkomsten voor scenario (scenario-specifiek)
POST   /api/planning/scenarios/{id}/inkomsten     - Nieuwe scenario-specifieke inkomst toevoegen

# Administratie-level (vaststaande) uitgaven - gelden voor ALLE scenario's
GET    /api/planning/uitgaven/vast                - Lijst vaststaande uitgaven
POST   /api/planning/uitgaven/vast                - Nieuwe vaststaande uitgave toevoegen
PUT    /api/planning/uitgaven/{id}                - Update uitgave (vast of scenario-specifiek)
DELETE /api/planning/uitgaven/{id}                - Verwijder uitgave (vast of scenario-specifiek)

# Scenario-specifieke (variabele) uitgaven - gelden alleen voor 1 scenario
GET    /api/planning/scenarios/{id}/uitgaven      - Lijst uitgaven voor scenario (scenario-specifiek)
POST   /api/planning/scenarios/{id}/uitgaven      - Nieuwe scenario-specifieke uitgave toevoegen

# Administratie-level (vaststaand) vermogen - geldt voor ALLE scenario's
GET    /api/planning/vermogen/vast                - Lijst vaststaand vermogen
POST   /api/planning/vermogen/vast                - Nieuw vaststaand vermogensitem toevoegen
PUT    /api/planning/vermogen/{id}                - Update vermogensitem (vast of scenario-specifiek)
DELETE /api/planning/vermogen/{id}                - Verwijder vermogensitem (vast of scenario-specifiek)

# Scenario-specifiek vermogen - geldt alleen voor 1 scenario
GET    /api/planning/scenarios/{id}/vermogen      - Lijst vermogensitems voor scenario (scenario-specifiek)
POST   /api/planning/scenarios/{id}/vermogen      - Nieuw scenario-specifiek vermogensitem toevoegen

GET    /api/planning/scenarios/{id}/projectie     - Bereken en toon projectie (inclusief vaste én scenario-specifieke items)
  Query params:
  - start_jaar (int)
  - eind_jaar (int)
  - granulariteit (enum: 'maand', 'kwartaal', 'jaar')

POST   /api/planning/scenarios/{id}/herbereken    - Force herberekening van projecties

GET    /api/planning/scenarios/vergelijk          - Vergelijk meerdere scenario's
  Query params:
  - scenario_ids[] (array)
  - start_jaar (int)
  - eind_jaar (int)

GET    /api/planning/export/{scenario_id}         - Export naar Excel/PDF
```

### 3. Frontend Structuur

#### Components

```
src/app/features/planning/
├── components/
│   ├── scenario-list/
│   │   ├── scenario-list.component.ts
│   │   ├── scenario-list.component.html
│   │   └── scenario-list.component.scss
│   ├── scenario-detail/
│   │   ├── scenario-detail.component.ts
│   │   ├── scenario-detail.component.html
│   │   └── scenario-detail.component.scss
│   ├── vaststaande-gegevens/            # NIEUW - Administratie-level items
│   │   ├── vast-overzicht.component.ts  # Dashboard voor vaste items
│   │   ├── vast-inkomsten.component.ts
│   │   ├── vast-uitgaven.component.ts
│   │   └── vast-vermogen.component.ts
│   ├── inkomsten/
│   │   ├── inkomst-list.component.ts
│   │   ├── inkomst-detail.component.ts
│   │   └── inkomst-form.component.ts    # Formulier met scope selector
│   ├── uitgaven/
│   │   ├── uitgave-list.component.ts
│   │   ├── uitgave-detail.component.ts
│   │   └── uitgave-form.component.ts    # Formulier met scope selector
│   ├── vermogen/
│   │   ├── vermogen-list.component.ts
│   │   ├── vermogen-detail.component.ts
│   │   └── vermogen-form.component.ts   # Formulier met scope selector
│   ├── projectie/
│   │   ├── projectie-timeline.component.ts       - Tijdlijn visualisatie
│   │   ├── projectie-chart.component.ts          - Grafiek met inkomsten/uitgaven
│   │   ├── projectie-tabel.component.ts          - Tabelweergave per periode
│   │   └── financieel-overzicht.component.ts     - Dashboard met KPI's
│   └── scenario-vergelijking/
│       ├── scenario-vergelijking.component.ts
│       └── vergelijking-chart.component.ts
├── services/
│   ├── scenario.service.ts
│   ├── inkomst.service.ts
│   ├── uitgave.service.ts
│   ├── vermogen.service.ts
│   └── projectie.service.ts
├── models/
│   ├── planning-scenario.ts
│   ├── planning-inkomst.ts
│   ├── planning-uitgave.ts
│   ├── planning-vermogen.ts
│   └── planning-projectie.ts
└── planning-routes.ts
```

#### Navigatie Structuur

```
/planning
  /vaststaand                   - NIEUW: Beheer vaststaande gegevens (administratie-niveau)
    /inkomsten                  - Vaste inkomsten (pensioen, AOW, etc.)
    /uitgaven                   - Vaste uitgaven (woonlasten, verzekeringen)
    /vermogen                   - Vast vermogen (spaarrekening, eigen woning)
  /scenarios                    - Overzicht van scenario's
  /scenarios/nieuw              - Nieuw scenario maken
  /scenarios/{id}               - Scenario detail
    /inkomsten                  - Beheer scenario-specifieke inkomsten
    /uitgaven                   - Beheer scenario-specifieke uitgaven
    /vermogen                   - Beheer scenario-specifiek vermogen
    /projectie                  - Toon financiële projectie (vast + scenario-specifiek)
  /vergelijking                 - Vergelijk scenario's
```

### 4. Berekeningslogica

#### ProjectieCalculator

De calculator voert de volgende stappen uit:

1. **Maandelijkse Berekening**

   ```
   Voor elke maand van start_datum tot eind_datum:
     1. Haal alle relevante inkomsten op:
        - Administratie-level inkomsten (scope='administratie')
        - Scenario-specifieke inkomsten (scope='scenario' voor dit scenario)
     2. Bereken inkomsten voor deze maand (rekening houdend met frequentie)
     3. Trek belasting af van inkomsten
     4. Haal alle relevante uitgaven op:
        - Administratie-level uitgaven (scope='administratie')
        - Scenario-specifieke uitgaven (scope='scenario' voor dit scenario)
     5. Bereken uitgaven voor deze maand (rekening houdend met frequentie)
     6. Pas indexatie toe indien van toepassing
     7. Bereken netto maandelijks resultaat = inkomsten - uitgaven
     8. Update cumulatief saldo
     9. Haal alle relevante vermogensitems op en voeg rendement toe
     10. Sla berekening op in planning_berekeningen tabel
   ```

2. **Vermogensberekening**

   ```
   Voor elk vermogensitem:
     - Pas rendement toe: saldo * (1 + rendement_percentage/12) per maand
     - Trek bestedingen af uit vermogen indien van toepassing
     - Bereken resterende vermogen
   ```

3. **Indexatie**
   ```
   Voor elk jaar na start:
     - Verhoog bedrag met indexatie_percentage
     - bijv. €1000 met 2% indexatie wordt €1020 na 1 jaar
   ```

#### Performance Optimalisatie

- Berekeningen worden gecachet in `planning_berekeningen` tabel
- Herberekening alleen bij wijzigingen in inkomsten/uitgaven/vermogen
- Lazy loading: bereken alleen de gevraagde periode
- Queue jobs voor langlopende berekeningen (>5 jaar projectie)

### 4.1. Twee-Laags Architectuur: Vaststaande vs Variabele Items

Een belangrijke architectuurbeslissing is de scheiding tussen **vaststaande** en **variabele** financiële items via het `scope` veld.

#### Probleem

In veel planningsscenario's zijn bepaalde inkomsten en uitgaven vaststaand (bijv. pensioen, AOW, vaste woonlasten). Het is inefficiënt om deze bij elk scenario opnieuw in te moeten voeren. Gebruikers willen:

- Eenmalig vaststaande items invoeren
- Automatisch in alle scenario's laten meetellen
- Alleen de variaties per scenario specificeren

#### Oplossing: Scope Veld

Elk financieel item (inkomst, uitgave, vermogen) heeft een `scope` veld:

**scope='administratie'** (Vaststaand - geldt voor ALLE scenario's)

- `scenario_id` is NULL
- Geldt administratie-breed
- Voorbeelden:
  - Pensioen dat op 67-jarige leeftijd ingaat
  - AOW uitkering
  - Vaste woonlasten (hypotheek, verzekeringen)
  - Bestaand spaarsaldo

**scope='scenario'** (Variabel - geldt voor ÉÉN scenario)

- `scenario_id` is gevuld
- Scenario-specifiek
- Voorbeelden:
  - Optimistisch salaris (+10% in optimistisch scenario)
  - Extra vakantiebudget in optimistisch scenario
  - Hogere zorgkosten in pessimistisch scenario

#### Database Constraints

```sql
-- Check constraint op planning_inkomsten
ALTER TABLE planning_inkomsten ADD CONSTRAINT chk_inkomst_scope
  CHECK (
    (scope = 'administratie' AND scenario_id IS NULL) OR
    (scope = 'scenario' AND scenario_id IS NOT NULL)
  );

-- Idem voor planning_uitgaven en planning_vermogen
```

#### Voorbeeld: Jan's Pensioenplanning

**Vaststaande items (scope='administratie'):**

```json
{
  "inkomsten_vast": [
    {
      "type": "pensioen",
      "omschrijving": "Pensioen werkgever",
      "bedrag": 1200,
      "start_datum": "2033-05-01",
      "scope": "administratie",
      "scenario_id": null
    },
    {
      "type": "aow",
      "omschrijving": "AOW",
      "bedrag": 1450,
      "start_datum": "2033-05-01",
      "scope": "administratie",
      "scenario_id": null
    }
  ],
  "uitgaven_vast": [
    {
      "omschrijving": "Vaste woonlasten",
      "bedrag": 1800,
      "scope": "administratie",
      "scenario_id": null
    }
  ]
}
```

**Variabele items per scenario:**

Optimistisch scenario (scenario_id=1):

```json
{
  "inkomsten_scenario": [
    {
      "type": "salaris",
      "bedrag": 3850, // 10% hoger
      "scope": "scenario",
      "scenario_id": 1
    }
  ]
}
```

Pessimistisch scenario (scenario_id=2):

```json
{
  "inkomsten_scenario": [
    {
      "type": "salaris",
      "bedrag": 3150, // 10% lager
      "scope": "scenario",
      "scenario_id": 2
    }
  ]
}
```

**Resultaat bij projectie:**

- Alle scenario's berekenen automatisch met pensioen (€1200) en AOW (€1450)
- Scenario 1 rekent met salaris €3850
- Scenario 2 rekent met salaris €3150
- Geen duplicatie van vaststaande gegevens

#### Voordelen

1. **Efficiency**: Vaststaande items slechts 1x invoeren
2. **Consistentie**: Pensioen exact hetzelfde in alle scenario's
3. **Overzichtelijkheid**: Duidelijk onderscheid tussen vast en variabel
4. **Onderhoudbaarheid**: Wijziging pensioen hoeft maar 1x
5. **Flexibiliteit**: Per scenario alleen de variaties specificeren

#### UI Implicaties

De frontend moet twee invoerschermen bieden:

1. **"Vaststaande gegevens"** pagina
   - Administratie-niveau
   - Items gelden voor alle scenario's
   - Pensioen, AOW, vaste lasten, etc.

2. **"Scenario specifiek"** pagina (per scenario)
   - Scenario-niveau
   - Alleen variaties ten opzichte van vaststaand
   - Salaris variaties, extra uitgaven, etc.

Bij tonen van projectie: combineer beide lagen automatisch.

### 5. UI/UX Ontwerp Principes

#### Dashboard Weergave

- **KPI Cards**: Toon belangrijkste cijfers (netto maandelijks, verwacht saldo over X jaar)
- **Timeline Chart**: Visualiseer inkomsten vs uitgaven over tijd
- **Vermogen Chart**: Toon vermogensontwikkeling
- **Alert Indicators**: Waarschuw bij negatief saldo in de toekomst

#### Interactieve Elementen

- Drag & drop voor herschikken van items
- Quick edit: inline editing van bedragen
- Batch import: Excel import voor bulk invoer
- Scenario cloning: kopieer scenario voor variaties

#### Responsive Design

- Mobile-first benadering
- Touch-friendly inputs voor bedragen
- Swipe gestures voor navigatie tussen scenario's

### 6. Integratie met Bestaande Functionaliteit

#### Koppeling met Rubrieken

- Gebruikers kunnen geplande uitgaven koppelen aan bestaande rubrieken
- Bij aanmaken nieuwe planning, suggesties doen op basis van historische data
- Vergelijking: gepland vs werkelijk per rubriek

#### Import van Historische Data

- Analyseer gemiddelde uitgaven per rubriek over afgelopen jaren
- Gebruik als basis voor planning
- Detecteer trends en pas indexatie automatisch toe

#### Export naar Boekingen

- Optie om geplande uitgaven om te zetten naar herhalende boekingen
- "Goedkeuren en boeken" functie voor toekomstige maanden

### 7. Validaties en Business Rules

#### Validaties

- Start datum mag niet in het verleden liggen (bij nieuwe items)
- Eind datum moet na start datum zijn
- Bedragen moeten positief zijn
- Rendement percentage tussen -100% en +100%
- Belasting percentage tussen 0% en 100%
- Minimaal 1 actief scenario per administratie

#### Business Rules

- Een scenario kan alleen verwijderd worden als het niet actief is
- Wijzigingen in scenario triggeren automatisch herberekening
- Soft deletes voor alle planning data (audit trail)
- Maximum projectie periode: 50 jaar

### 8. Rechten en Security

#### Permissions

Nieuwe permissies toevoegen via Spatie Laravel Permission:

- `planning.view` - Bekijken van planning
- `planning.create` - Aanmaken scenario's en items
- `planning.edit` - Wijzigen van planning
- `planning.delete` - Verwijderen van planning
- `planning.export` - Exporteren van projecties

#### Data Isolatie

- Alle queries gefilterd op `administratie_id`
- Gebruikers kunnen alleen hun eigen planning data beheren
- Admin kan alle planning data inzien (read-only)

### 9. Testing Strategie

#### Backend Tests

```
tests/Feature/Planning/
├── ScenarioApiTest.php
├── InkomstApiTest.php
├── UitgaveApiTest.php
├── VermogenApiTest.php
└── ProjectieCalculationTest.php

tests/Unit/Services/Planning/
├── ProjectieCalculatorTest.php
├── RendementCalculatorTest.php
├── BelastingCalculatorTest.php
└── ScenarioComparatorTest.php
```

#### Frontend Tests

```
- Component unit tests voor alle planning components
- Service tests voor API communicatie
- E2E tests voor complete planning workflow
```

#### Test Scenarios

1. Simpel scenario: 1 salaris, vaste kosten, geen vermogen
2. Complex scenario: meerdere inkomstenbronnen, variabele kosten, vermogen met rendement
3. Pensioen scenario: actief inkomen stopt, AOW en pensioen starten
4. Lijfrente scenario: lijfrente kapitaal wordt afgebouwd over tijd

### 10. Implementatie Fases

#### Fase 1: Basis Functionaliteit (Sprint 1-2)

- Database migraties
- Models en relaties
- CRUD API endpoints voor scenario's, inkomsten, uitgaven
- Basis frontend componenten (lijst, detail, formulieren)
- Simple calculator zonder vermogen en indexatie

#### Fase 2: Geavanceerde Berekeningen (Sprint 3-4)

- Vermogensbeheer
- Rendement en indexatie berekeningen
- Belastingberekeningen
- Cache laag voor berekeningen
- Verbeterde calculator met alle features

#### Fase 3: Visualisaties en Rapportages (Sprint 5-6)

- Chart componenten (Chart.js of D3.js)
- Timeline visualisatie
- Dashboard met KPI's
- Scenario vergelijking
- Export functionaliteit (Excel, PDF)

#### Fase 4: Integraties en Optimalisaties (Sprint 7-8)

- Koppeling met rubrieken
- Import historische data
- Suggesties op basis van historie
- Performance optimalisaties
- Mobile optimalisaties

#### Fase 5: Polish en Extra Features (Sprint 9-10)

- UI/UX verbeteringen
- Bulk import (Excel)
- Templates voor veelvoorkomende scenario's
- Notificaties en alerts
- Uitgebreide documentatie

## Consequences

### Positieve Gevolgen

1. **Betere Financiële Planning**
   - Gebruikers kunnen toekomstige situaties voorspellen
   - Inzicht in financiële mogelijkheden op lange termijn
   - Bewuste beslissingen nemen gebaseerd op projecties

2. **Efficiency door Twee-Laags Architectuur**
   - Vaststaande items (pensioen, AOW, vaste lasten) slechts 1x invoeren
   - Automatisch meegenomen in alle scenario's
   - Geen duplicatie van gegevens
   - Snellere scenario-aanmaak
   - Makkelijker onderhoud (1 wijziging = alle scenario's bijgewerkt)

3. **Toegevoegde Waarde**
   - Onderscheidend vermogen t.o.v. eenvoudige boekhoudapps
   - Comparable met Rabo Financieel Plan
   - Mogelijk commercieel interessant

4. **Integratie met Bestaande Data**
   - Gebruik van historische data voor betere planning
   - Vergelijking werkelijk vs gepland
   - Eenduidige databron

5. **Schaalbaarheid**
   - Modulaire opzet makkelijk uit te breiden
   - Scenario's bieden flexibiliteit
   - Performance door caching geoptimaliseerd

6. **Gebruikerservaring**
   - Overzichtelijke visualisaties
   - Intuïtieve interface
   - Mobile-friendly
   - Duidelijk onderscheid tussen vast en variabel

### Negatieve Gevolgen / Uitdagingen

1. **Complexiteit**
   - Aanzienlijke toename in codebase
   - Meer database tabellen en relaties
   - Complexe berekeningslogica vereist grondige testing

2. **Performance**
   - Berekeningen over lange periodes kunnen traag zijn
   - Veel data voor visualisaties
   - Mogelijk queue workers nodig voor achtergrond berekeningen

3. **Onderhoud**
   - Nieuwe module vereist continue onderhoud
   - Fiscale regels kunnen wijzigen (belasting percentages)
   - Rendement aannames moeten actueel blijven

4. **Data Management**
   - Gebruikers moeten veel data invoeren
   - Risk van inaccurate projecties bij verkeerde input
   - Educational component nodig (tooltips, help tekst)

5. **Scope Creep Risico**
   - Functionaliteit kan snel uitbreiden (hypotheek planning, etc.)
   - Belangrijk om focus te houden op core functionaliteit
   - Feature requests goed prioriteren

### Alternativen Overwogen

#### Alternatief 1: Externe Integratie

- Gebruik maken van externe planning tools via API
- **Pro**: Geen eigen development
- **Con**: Geen controle, privacy issues, kosten, geen integratie met eigen data

#### Alternatief 2: Simpele Budget Feature

- Alleen maandbudget per rubriek zonder projecties
- **Pro**: Veel eenvoudiger te implementeren
- **Con**: Voldoet niet aan requirement voor toekomstige planning

#### Alternatief 3: Excel Export/Import

- Gebruikers doen planning in Excel, importeren resultaten
- **Pro**: Flexibiliteit voor gebruiker
- **Con**: Geen integratie, geen visualisaties, gebruikersonvriendelijk

**Keuze**: Eigen module implementeren - beste balans tussen functionaliteit, controle en gebruikerservaring

### Mitigatie Strategieën

1. **Performance**: Implementeer caching en lazy loading, gebruik queue jobs
2. **Complexiteit**: Gefaseerde implementatie, goede documentatie, unit tests
3. **Data Kwaliteit**: Validaties, tooltips, voorbeelden, templates
4. **Scope**: Strikte requirements, feature freeze na MVP, user feedback driven development
5. **Onderhoud**: Configureerbare percentages (belasting, rendement), admin panel voor instellingen

## Gerelateerde Beslissingen

- ADR kan worden uitgebreid met hypotheek planning (toekomstige ADR)
- Mogelijke integratie met externe data bronnen (CBS data, inflatie cijfers)
- Export naar financieel adviseurs (toekomstige feature)

## Referenties

- Rabo Financieel Plan: https://www.rabobank.nl/particulieren/financieel-plan
- Laravel 12 Documentation: https://laravel.com/docs/12.x
- Angular 21 Documentation: https://angular.dev/
- Chart.js: https://www.chartjs.org/

## Auteur

Peter - 13 maart 2026

**Update:** 14 mei 2026 - Toegevoegd: Twee-laags architectuur (scope veld) voor vaststaande vs variabele items. Hiermee kunnen pensioen en andere vaste inkomsten/uitgaven eenmalig worden ingevoerd en gelden ze automatisch voor alle scenario's.

## Review & Approval

_Te worden ingevuld na review door team_

- [ ] Backend Lead
- [ ] Frontend Lead
- [ ] Product Owner
- [ ] Security Review
- [ ] Performance Review

---

## Appendix A: Voorbeeld Scenario

### Scenario: Pensioenplanning Jan (60 jaar)

Dit voorbeeld toont het gebruik van de twee-laags architectuur (vaststaand + scenario-specifiek).

#### Vaststaande Gegevens (scope='administratie') - Geldt voor ALLE scenario's

**Inkomsten:**

- AOW: €1.450 netto/maand vanaf 67 jaar
- Pensioen werkgever: €1.200 netto/maand vanaf 67 jaar
- Lijfrente uitkering: €300 netto/maand vanaf 67 jaar tot 85 jaar

**Uitgaven:**

- Vaste woonlasten: €1.800/maand (hypotheek, verzekeringen, belastingen)
- Dagelijkse uitgaven: €1.200/maand (boodschappen, energie, etc.)

**Vermogen:**

- Spaarrekening: €50.000 (0,5% rente)
- Beleggingen: €120.000 (4% rendement)
- Lijfrente kapitaal: €80.000 (wordt afgebouwd via uitkeringen)

#### Scenario 1: Realistisch (scope='scenario', scenario_id=1)

**Scenario-specifieke inkomsten:**

- Salaris: €3.500 netto/maand tot 67 jaar (nog 7 jaar)

**Scenario-specifieke uitgaven:**

- Recreatie: €500/maand
- Onverwacht: €200/maand

**Projectie:**

- Tot 67: totaal inkomsten €3.500, totaal uitgaven €3.700 (incl. vast), netto -€200/maand
- Vanaf 67: totaal inkomsten €2.950 (AOW+pensioen+lijfrente), totaal uitgaven €3.500 (incl. vast), netto -€550/maand
- Vermogen groeit naar ~€195.000 bij 67 jaar
- Bij 85 jaar: vermogen ~€75.000

#### Scenario 2: Optimistisch (scope='scenario', scenario_id=2)

**Scenario-specifieke inkomsten:**

- Salaris: €3.850 netto/maand tot 67 jaar (10% hoger)
- Bijverdienste: €500/maand tot 70 jaar (3 jaar extra werken)

**Scenario-specifieke uitgaven:**

- Recreatie: €800/maand (meer vakanties)
- Onverwacht: €200/maand

**Projectie:**

- Tot 67: totaal inkomsten €4.350, totaal uitgaven €4.000 (incl. vast), netto +€350/maand
- 67-70: totaal inkomsten €3.450 (vast + bijverdienste), uitgaven €4.000, netto -€550/maand
- Vanaf 70: totaal inkomsten €2.950 (alleen vast), uitgaven €4.000, netto -€1.050/maand
- Vermogen groeit naar ~€220.000 bij 67 jaar
- Bij 85 jaar: vermogen ~€105.000

#### Scenario 3: Pessimistisch (scope='scenario', scenario_id=3)

**Scenario-specifieke inkomsten:**

- Salaris: €3.150 netto/maand tot 65 jaar (10% lager, 2 jaar eerder stoppen)

**Scenario-specifieke uitgaven:**

- Recreatie: €300/maand (bezuinigen)
- Onverwacht: €300/maand (hogere zorgkosten)
- Extra zorgkosten vanaf 75: €400/maand

**Projectie:**

- Tot 65: totaal inkomsten €3.150, totaal uitgaven €3.600 (incl. vast), netto -€450/maand
- 65-67: totaal inkomsten €0, uitgaven €3.600, netto -€3.600/maand (leven van vermogen)
- 67-75: totaal inkomsten €2.950 (vast), uitgaven €3.600, netto -€650/maand
- Vanaf 75: totaal inkomsten €2.950, uitgaven €4.000 (incl. zorgkosten), netto -€1.050/maand
- Vermogen groeit naar ~€165.000 bij 67 jaar
- Bij 85 jaar: vermogen ~€25.000 (kritiek laag!)

#### Belangrijke Observatie

- **Vaststaande gegevens** (pensioen €1200, AOW €1450, lijfrente €300, vaste woonlasten €1800, dagelijkse uitgaven €1200) zijn **slechts 1x ingevoerd**
- Deze tellen **automatisch mee in alle 3 scenario's**
- Alleen de **variaties** (salaris hoogte, recreatie budget, extra kosten) zijn per scenario ingevoerd
- Dit bespaart invoerwerk en voorkomt inconsistenties

## Appendix B: Database Schema Diagram

```
┌─────────────────────────┐
│  administraties         │
└───────────┬─────────────┘
            │
            │ 1:N (vast + scenario-specifiek)
            ▼
     ┌──────────────┐
     │              │
     │  Vaststaand  │ (scope='administratie', scenario_id=NULL)
     │              │
     └──────────────┘
            │
            │ 1:N
            ▼
┌─────────────────────────┐
│  planning_scenarios     │
│  - id                   │
│  - naam                 │
│  - is_actief            │
│  - administratie_id     │
└───────────┬─────────────┘
            │
            │ 1:N (scenario-specifiek)
      ┌─────┴─────┬─────────────┬──────────────┐
      ▼           ▼             ▼              ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐
│inkomsten │ │ uitgaven │ │ vermogen │ │ berekeningen │
│+ scope   │ │+ scope   │ │+ scope   │ │              │
└──────────┘ └──────────┘ └──────────┘ └──────────────┘

Legenda:
- scope='administratie': geldt voor ALLE scenario's (scenario_id=NULL)
- scope='scenario': geldt voor ÉÉN scenario (scenario_id gevuld)

Projectie berekening combineert:
  [Vaste items admin-level] + [Scenario-specifieke items] = Totaal per scenario
```

## Appendix C: API Response Voorbeelden

### GET /api/planning/scenarios/{id}/projectie

```json
{
  "scenario_id": 1,
  "scenario_naam": "Realistisch Scenario",
  "periode": {
    "start": "2026-01",
    "eind": "2035-12"
  },
  "projecties": [
    {
      "periode": "2026-03",
      "totaal_inkomsten": 3500.0,
      "totaal_uitgaven": 2800.0,
      "netto_maandelijks": 700.0,
      "cumulatief_saldo": 15400.0,
      "vermogen_waardering": 175230.5,
      "details": {
        "inkomsten": [{ "type": "salaris", "bedrag": 3500.0 }],
        "uitgaven": [
          { "categorie": "Vaste lasten", "bedrag": 1800.0 },
          { "categorie": "Dagelijks", "bedrag": 1000.0 }
        ]
      }
    }
  ],
  "samenvating": {
    "gemiddeld_netto_maandelijks": 650.0,
    "totaal_saldo_toename": 78000.0,
    "verwacht_eindvermogen": 268450.0
  }
}
```
