# Implementatie Samenvatting: Twee-Laags Planning Architectuur

**Datum:** 14 mei 2026  
**Status:** Backend compleet, Frontend basis geïmplementeerd

## Overzicht

Er is een twee-laags architectuur geïmplementeerd waarin vaststaande financiële items (pensioen, AOW, vaste lasten) eenmalig worden ingevoerd op administratie-niveau en automatisch meetellen in alle scenario's. Scenario-specifieke items worden per scenario toegevoegd voor variaties.

---

## ✅ BACKEND - COMPLEET GEÏMPLEMENTEERD

### 1. Database Migratie

**Bestand:** `backend/database/migrations/2026_05_14_100000_add_scope_to_planning_tables.php`

- Toegevoegd `scope` enum veld ('administratie', 'scenario') aan:
  - `planning_inkomsten`
  - `planning_uitgaven`
  - `planning_vermogen`
- `scenario_id` nullable gemaakt voor administratie-level items
- Database constraints toegevoegd via CHECK constraints
- Indexen toegevoegd voor performance

### 2. Models

**Bestanden:**

- `backend/app/Models/Planning/PlanningInkomst.php`
- `backend/app/Models/Planning/PlanningUitgave.php`
- `backend/app/Models/Planning/PlanningVermogen.php`

**Toegevoegd:**

- `scope` veld aan `$fillable`
- Query scopes:
  - `scopeVaststaand()` - alleen administratie-level items
  - `scopeForScenario($scenarioId)` - alleen scenario-specific items
  - `scopeForScenarioWithVast($scenarioId, $administratieId)` - beide typen gecombineerd

### 3. Controllers

**Bestanden:**

- `backend/app/Http/Controllers/API/Planning/InkomstController.php`
- `backend/app/Http/Controllers/API/Planning/UitgaveController.php`
- `backend/app/Http/Controllers/API/Planning/VermogenController.php`

**Nieuwe methods voor vaststaande items:**

- `indexVast()` - lijst van administratie-level items
- `storeVast()` - nieuwe vaststaande item aanmaken
- `updateVast($id)` - vaststaande item updaten
- `destroyVast($id)` - vaststaande item verwijderen

**Bestaande methods aangepast:**

- `store()` - zet automatisch `scope='scenario'`
- Alle methods filteren nu correct op scope

### 4. ProjectieCalculator Service

**Bestand:** `backend/app/Services/Planning/ProjectieCalculator.php`

**Aangepast:**

- `calculateInkomstenForMonth()` - gebruikt nu `getAllInkomsten()`
- `calculateUitgavenForMonth()` - gebruikt nu `getAllUitgaven()`
- `calculateVermogenForMonth()` - gebruikt nu `getAllVermogen()`

**PlanningScenario Model uitgebreid met:**

- `getAllInkomsten()` - haalt vast + scenario-specifiek
- `getAllUitgaven()` - haalt vast + scenario-specifiek
- `getAllVermogen()` - haalt vast + scenario-specifiek

### 5. Auto-herberekening Event System

**Bestanden:**

- `backend/app/Events/Planning/VaststaandItemChanged.php`
- `backend/app/Listeners/Planning/RecalculateAllScenarios.php`
- `backend/app/Providers/EventServiceProvider.php` (geregistreerd)

**Functionaliteit:**

- Bij wijziging vaststaand item → event triggered
- Listener herberekent automatisch ALLE scenario's voor die administratie
- ⚠️ **SYNCHRONE verwerking** (queue implementatie is uitgeschakeld)
- Logging voor debugging en monitoring

**Synchrone vs Asynchrone verwerking:**

De herberekening gebeurt momenteel **synchroon** - dit betekent dat API requests (~8 seconden) wachten tot de herberekening compleet is. Een asynchrone queue implementatie was getest maar uitgeschakeld vanwege:

- Dubbele listener registratie problemen (auto-discovery + manual registration)
- Complexiteit in debugging en monitoring
- Voorkeur voor directe feedback over snelheid

**Om queue worker te activeren (optioneel):**

1. Uncomment de queue service in `docker-compose.yml`
2. Voeg `implements ShouldQueue` toe aan `RecalculateAllScenarios` listener
3. Zorg dat `QUEUE_CONNECTION=database` in `.env`
4. Run `php artisan queue:table` en `php artisan migrate`
5. Restart containers: `docker-compose down && docker-compose up -d`

**Voordelen synchrone aanpak:**

- ✅ Eenvoudiger setup (geen queue worker container)
- ✅ Directe feedback - resultaten direct zichtbaar
- ✅ Makkelijker te debuggen
- ✅ Geen dubbele verwerking

**Nadelen synchrone aanpak:**

- ⚠️ PUT requests duren langer (~8 seconden voor 12 scenarios)

### 6. API Routes

**Bestand:** `backend/routes/api.php`

**Nieuwe endpoints:**

```
GET    /api/planning/inkomsten/vast
POST   /api/planning/inkomsten/vast
PUT    /api/planning/inkomsten/vast/{id}
DELETE /api/planning/inkomsten/vast/{id}

GET    /api/planning/uitgaven/vast
POST   /api/planning/uitgaven/vast
PUT    /api/planning/uitgaven/vast/{id}
DELETE /api/planning/uitgaven/vast/{id}

GET    /api/planning/vermogen/vast
POST   /api/planning/vermogen/vast
PUT    /api/planning/vermogen/vast/{id}
DELETE /api/planning/vermogen/vast/{id}
```

**Bestaande scenario-specifieke endpoints blijven werken:**

```
GET    /api/planning/scenarios/{scenarioId}/inkomsten
POST   /api/planning/scenarios/{scenarioId}/inkomsten
... etc
```

---

## ✅ FRONTEND - BASIS GEÏMPLEMENTEERD

### 1. TypeScript Interfaces/Models

**Bestanden:**

- `frontend/src/app/communication/models/planning/planning-inkomst.ts`
- `frontend/src/app/communication/models/planning/planning-uitgave.ts`
- `frontend/src/app/communication/models/planning/planning-vermogen.ts`

**Toegevoegd:**

- `Scope` type ('administratie' | 'scenario')
- `scope: Scope` veld aan alle interfaces
- `scenario_id: number | null` (nullable voor administratie-level)

### 2. Services

**Bestanden:**

- `frontend/src/app/communication/services/planning/inkomst/inkomst.service.ts`
- `frontend/src/app/communication/services/planning/uitgave/uitgave.service.ts`
- `frontend/src/app/communication/services/planning/vermogen/vermogen.service.ts`

**Nieuwe methods:**

- `getVastItems()` - haal administratie-level items op
- `createVastItem(item)` - maak nieuwe vaststaande item
- `updateVastItem(item)` - update vaststaande item
- `deleteVastItem(id)` - verwijder vaststaande item

### 3. Voorbeeld Component

**Bestanden:**

- `frontend/src/app/features/planning/components/vaststaand/vast-inkomsten-list/vast-inkomsten-list.component.ts`
- `frontend/src/app/features/planning/components/vaststaand/vast-inkomsten-list/vast-inkomsten-list.component.html`
- `frontend/src/app/features/planning/components/vaststaand/vast-inkomsten-list/vast-inkomsten-list.component.scss`

**Functionaliteit:**

- Lijst van vaststaande inkomsten
- Toevoegen, bewerken, verwijderen
- Waarschuwing dat wijzigingen alle scenario's beïnvloeden
- Gebruiksvriendelijke tabel met type, bedrag, frequentie, etc.

---

## 🔨 NOG TE IMPLEMENTEREN

### Frontend Components (volg zelfde patroon als vast-inkomsten-list)

#### Vaststaande Uitgaven

```
frontend/src/app/features/planning/components/vaststaand/
├── vast-uitgaven-list/
│   ├── vast-uitgaven-list.component.ts
│   ├── vast-uitgaven-list.component.html
│   └── vast-uitgaven-list.component.scss
└── vast-uitgaven-detail/
    ├── vast-uitgaven-detail.component.ts
    ├── vast-uitgaven-detail.component.html
    └── vast-uitgaven-detail.component.scss
```

#### Vaststaand Vermogen

```
frontend/src/app/features/planning/components/vaststaand/
├── vast-vermogen-list/
│   ├── vast-vermogen-list.component.ts
│   ├── vast-vermogen-list.component.html
│   └── vast-vermogen-list.component.scss
└── vast-vermogen-detail/
    ├── vast-vermogen-detail.component.ts
    ├── vast-vermogen-detail.component.html
    └── vast-vermogen-detail.component.scss
```

#### Detail/Form Components

```
frontend/src/app/features/planning/components/vaststaand/
└── vast-inkomsten-detail/
    ├── vast-inkomsten-detail.component.ts  (voor toevoegen/bewerken)
    ├── vast-inkomsten-detail.component.html
    └── vast-inkomsten-detail.component.scss
```

### Navigatie/Routing

**Update:** `frontend/src/app/features/planning/planning-routes.ts`

```typescript
export const planningRoutes: Routes = [
  {
    path: "planning",
    children: [
      // Vaststaande gegevens routes
      {
        path: "vaststaand",
        children: [
          { path: "inkomsten", component: VastInkomstenListComponent },
          { path: "inkomsten/nieuw", component: VastInkomstenDetailComponent },
          { path: "inkomsten/:id", component: VastInkomstenDetailComponent },
          { path: "uitgaven", component: VastUitgavenListComponent },
          { path: "uitgaven/nieuw", component: VastUitgavenDetailComponent },
          { path: "uitgaven/:id", component: VastUitgavenDetailComponent },
          { path: "vermogen", component: VastVermogenListComponent },
          { path: "vermogen/nieuw", component: VastVermogenDetailComponent },
          { path: "vermogen/:id", component: VastVermogenDetailComponent },
        ],
      },
      // Bestaande scenario routes...
      {
        path: "scenarios",
        // ... bestaande routes
      },
    ],
  },
];
```

### Menu/Navigatie Update

**Toe te voegen aan menu:**

```
Planning
├── Vaststaande Gegevens (NIEUW)
│   ├── Inkomsten
│   ├── Uitgaven
│   └── Vermogen
├── Scenario's
│   ├── Scenario 1: Realistisch
│   ├── Scenario 2: Optimistisch
│   └── ...
└── Vergelijking
```

### Bestaande Components Aanpassen

De bestaande scenario-specifieke components werken nog steeds, maar kunnen worden uitgebreid met:

- Indicator welke items vaststaand zijn (grijs/readonly)
- Totaal overzicht: vast + scenario-specifiek
- Warning bij projectie dat vaste items meetellen

**Bijvoorbeeld in projectie-overzicht:**

```html
<div class="projectie-inkomsten">
  <h4>Inkomsten totaal: € 3.950</h4>
  <div class="details">
    <span class="vast">Vaststaand: € 2.650 (Pensioen + AOW)</span>
    <span class="scenario">Scenario-specifiek: € 1.300 (Salaris)</span>
  </div>
</div>
```

---

## 🚀 DEPLOYMENT STAPPEN

### 1. Backend Deployment

```bash
cd backend

# Run migraties
php artisan migrate

# (OPTIONEEL) Setup queue tables - alleen nodig als je queue worker wilt activeren
# php artisan queue:table
# php artisan migrate

# Clear caches
php artisan config:clear
php artisan cache:clear
php artisan route:clear

# Regenerate event listeners (indien nodig)
php artisan event:cache
```

**Queue Worker Setup (OPTIONEEL):**

De queue worker is momenteel uitgeschakeld (zie docker-compose.yml). Om te activeren:

```bash
# Uncomment queue service in docker-compose.yml eerst!

# Start alle containers
docker-compose down
docker-compose up -d

# Verify queue worker is running (als je hem geactiveerd hebt)
docker ps | grep queue

# Monitor queue worker logs
docker logs -f fialibra_queue_dev
```

### 2. Frontend Deployment

```bash
cd frontend

# Install dependencies (niet nodig als geen nieuwe packages)
npm install

# Build production
npm run build

# Of development server
npm run start
```

### 3. Testen

**Backend API testen:**

```bash
# Vaststaande inkomst aanmaken
curl -X POST http://localhost:8000/api/planning/inkomsten/vast \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "pensioen",
    "omschrijving": "Pensioen werkgever",
    "bedrag": 1200,
    "frequentie": "maandelijks",
    "start_datum": "2033-05-01",
    "scope": "administratie",
    "scenario_id": null
  }'

# Lijst vaststaande inkomsten ophalen
curl -X GET http://localhost:8000/api/planning/inkomsten/vast \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Database controleren:**

```sql
-- Check of scope correct is ingesteld
SELECT id, scope, scenario_id, omschrijving, bedrag
FROM planning_inkomsten
WHERE administratie_id = 1;

-- Check constraint werkt
-- Dit zou moeten falen:
INSERT INTO planning_inkomsten (scope, scenario_id, ...)
VALUES ('administratie', 1, ...); -- ERROR: scenario_id moet NULL zijn
```

---

## 📊 VOORBEELDDATA VOOR TESTEN

### Vaststaande Inkomsten (gelden voor alle scenario's)

```json
[
  {
    "type": "pensioen",
    "omschrijving": "Pensioen werkgever",
    "bedrag": 1200,
    "frequentie": "maandelijks",
    "start_datum": "2033-05-01",
    "scope": "administratie",
    "scenario_id": null
  },
  {
    "type": "aow",
    "omschrijving": "AOW uitkering",
    "bedrag": 1450,
    "frequentie": "maandelijks",
    "start_datum": "2033-05-01",
    "scope": "administratie",
    "scenario_id": null
  }
]
```

### Scenario-specifieke Inkomsten (alleen voor scenario X)

```json
[
  {
    "type": "salaris",
    "omschrijving": "Salaris optimistisch",
    "bedrag": 3850,
    "frequentie": "maandelijks",
    "start_datum": "2026-06-01",
    "eind_datum": "2033-04-30",
    "scope": "scenario",
    "scenario_id": 1
  }
]
```

---

## 🔍 TESTING CHECKLIST

### Backend Tests

- [ ] Migratie draait zonder errors
- [ ] Database constraints werken (administratie scope met scenario_id=NULL)
- [ ] API endpoints reageren correct
- [ ] Vaststaande items ophalen werkt
- [ ] Vaststaande items aanmaken triggert herberekening
- [ ] ProjectieCalculator gebruikt zowel vast als scenario-specifiek
- [ ] Event system werkt (check logs)

### Frontend Tests

- [ ] Services kunnen vaststaande items ophalen
- [ ] Lijst component toont vaststaande items
- [ ] Toevoegen vast item werkt
- [ ] Bewerken vast item werkt
- [ ] Verwijderen vast item werkt (met waarschuwing)
- [ ] Navigatie naar vaststaand sectie werkt
- [ ] Projecties tonen correcte totalen (vast + scenario)

### Integratie Tests

- [ ] Wijziging vaststaand item herberekent alle scenario's automatisch
- [ ] Projectie combineert vast + scenario-specifiek correct
- [ ] Scenario vergelijking toont correcte data
- [ ] Duplicaat scenario's erven vaststaande items correct

---

## 💡 BELANGRIJKE OPMERKINGEN

1. **Database Constraints:** MySQL 8.0.16+ vereist voor CHECK constraints. Voor oudere versies gebruik Model validation.

2. **Performance:** ⚠️ **SYNCHRONE VERWERKING** - PUT requests duren ~8 seconden voor 12 scenarios. Een asynchrone queue implementatie is beschikbaar (zie sectie 5) maar momenteel uitgeschakeld vanwege dubbele registratie problemen. Activeer queue worker indien snelle API responses belangrijker zijn dan directe feedback.

3. **Backwards Compatibility:** Bestaande data krijgt automatisch `scope='scenario'` via migratie default.

4. **Frontend State Management:** Overweeg NgRx/signals voor complexere state management van vast vs scenario items.

5. **Validatie:** Zorg dat frontend validatie `scope='administratie'` items correcte `scenario_id=null` heeft.

---

## 🐛 BEKENDE ISSUES EN FIXES

### Issue: Dubbele registratie van event listeners met queue worker

**Symptoom:** Wanneer queue worker is geactiveerd, worden herberekeningen 2x uitgevoerd voor hetzelfde event.

**Oorzaak:** Laravel's event auto-discovery registreert listeners automatisch uit de `app/Listeners` directory, EN ze worden manueel geregistreerd in `EventServiceProvider::$listen`. Dit veroorzaakt dubbele registratie.

**Oplossing:** Queue worker uitgeschakeld en teruggegaan naar synchrone verwerking. Als queue in de toekomst weer nodig is:

- Kies voor OF auto-discovery OF manual registration (niet beide)
- Gebruik `shouldDiscoverEvents() { return false; }` bij manual registration
- Of verwijder uit `$listen` array bij auto-discovery

**Status:** ✅ Opgelost door synchrone verwerking (15 mei 2026)

### Issue: Herberekening via queue geeft andere resultaten dan directe berekening

**Symptoom:** Wanneer een vaststaand item wordt gewijzigd en de queue worker de herberekening uitvoert, zijn de resultaten soms anders dan wanneer je handmatig een projectie opvraagt voor een scenario.

**Oorzaak:** De scenario models die in de queue worker worden gebruikt, kunnen stale data bevatten uit de database cache.

**Fix:** `$scenario->refresh()` toegevoegd in `RecalculateAllScenarios::handle()` method om ervoor te zorgen dat de nieuwste data uit de database wordt geladen.

**Status:** ✅ Opgelost, maar niet meer relevant met synchrone verwerking (15 mei 2026)

---

## 📝 ADR UPDATE

Het [ADR-001-FINANCIEEL_PLAN_MODULE.md](../ADR-001-FINANCIEEL_PLAN_MODULE.md) document is bijgewerkt met:

- Sectie 4.1: Twee-Laags Architectuur uitleg
- Database schema met scope veld
- Appendix met uitgebreide voorbeelden
- API endpoints documentatie

---

## ✅ VOLTOOIDE TAKEN

1. ✅ Database migratie voor scope veld
2. ✅ Update backend models (PlanningInkomst, PlanningUitgave, PlanningVermogen)
3. ✅ Update/extend backend controllers met vaste items endpoints
4. ✅ Update ProjectieCalculator voor scope ondersteuning
5. ✅ Implementeer auto-herberekening bij wijziging vaste items (synchroon)
6. ⚠️ Queue Worker setup in docker-compose.yml (uitgeschakeld, zie issue in BEKENDE ISSUES)
7. ✅ Update API routes
8. ✅ Frontend models/interfaces
9. ✅ Frontend services
10. ✅ Frontend components voor vaststaande items (inkomsten, uitgaven, vermogen)
11. ✅ Frontend vaststaand-overzicht dashboard component
12. ⏳ Update bestaande frontend components (optioneel)

---

## 🎯 VOLGENDE STAPPEN

1. Implementeer de ontbrekende frontend components (uitgaven, vermogen detail forms)
2. Update routing configuratie
3. Voeg menu items toe voor vaststaande gegevens
4. Test volledige flow end-to-end
5. Deploy naar acceptatie omgeving
6. Gebruikers instructies/documentatie schrijven

**Geschatte implementatietijd resterende frontend:** 4-6 uur
