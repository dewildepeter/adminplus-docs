# Financieel Plan Module - Implementatie Status

## ✅ Voltooid (Fase 1 - Basis Functionaliteit)

### Backend

#### Database Migraties ✓

- `planning_scenarios` - Scenario's beheer
- `planning_inkomsten` - Inkomsten planning
- `planning_uitgaven` - Uitgaven planning
- `planning_vermogen` - Vermogensbeheer
- `planning_berekeningen` - Projectie berekeningen (cache)

**Migraties uitvoeren:**

```bash
cd backend
php artisan migrate
```

#### Models ✓

- `PlanningScenario` - met relaties en businesslogica
- `PlanningInkomst` - met netto bedrag berekening
- `PlanningUitgave` - met rubriek koppeling
- `PlanningVermogen` - met rendement calculatie
- `PlanningBerekening` - voor projecties

#### Controllers ✓

- `ScenarioController` - CRUD + activate + clone
- `InkomstController` - CRUD voor inkomsten
- `UitgaveController` - CRUD voor uitgaven
- `VermogenController` - CRUD voor vermogen
- `ProjectieController` - Berekeningen en projecties

#### Services ✓

- `ProjectieCalculator` - Complexe berekeningslogica
  - Maandelijkse inkomsten/uitgaven berekening
  - Rendement calculatie
  - Indexatie toepassing
  - Belasting berekening

#### API Routes ✓

Alle endpoints beschikbaar onder `/api/planning/`:

- `/scenarios` - Scenario management
- `/scenarios/{id}/inkomsten` - Inkomsten per scenario
- `/scenarios/{id}/uitgaven` - Uitgaven per scenario
- `/scenarios/{id}/vermogen` - Vermogen per scenario
- `/scenarios/{id}/projectie` - Financiële projecties
- `/scenarios/{id}/herbereken` - Force recalculatie

### Frontend

#### Models/Interfaces ✓

- `PlanningScenario`
- `PlanningInkomst` met types en frequenties
- `PlanningUitgave`
- `PlanningVermogen`
- `PlanningProjectie` met response types

#### Services ✓

- `ScenarioService` - API communicatie
- `InkomstService`
- `UitgaveService`
- `VermogenService`
- `ProjectieService`

#### Componenten ✓

- `ScenarioListComponent` - Overzicht met kaarten layout
- `ScenarioDetailComponent` - Detail/edit formulier

#### Routing ✓

- Routes geconfigureerd in `planning-routes.ts`
- Lazy loading geïmplementeerd
- Geïntegreerd in core routing module

## 🚧 Nog Te Doen

### Fase 2 - CRUD Componenten ✅ VOLTOOID

#### Inkomsten Management ✓

- ✅ `InkomstListComponent` - Tabel met alle inkomsten
- ✅ `InkomstDetailComponent` - Formulier voor inkomst
- ✅ Type dropdown (salaris, AOW, pensioen, etc.)
- ✅ Frequentie selector
- ✅ Datum range picker
- ✅ Indexatie en belasting inputs
- ✅ Netto bedrag preview met belasting berekening
- ✅ Maandelijks totaal overzicht

#### Uitgaven Management ✓

- ✅ `UitgaveListComponent` - Tabel met uitgaven
- ✅ `UitgaveDetailComponent` - Formulier voor uitgave
- ✅ Rubriek selector (koppeling met bestaande rubrieken)
- ✅ Vast/variabel toggle
- ✅ Maandelijks equivalent berekening
- ✅ Vaste lasten vs variabele kosten overzicht

#### Vermogen Management ✓

- ✅ `VermogenListComponent` - Tabel met vermogensitems
- ✅ `VermogenDetailComponent` - Formulier voor vermogen
- ✅ Type selector (spaarrekening, belegging, lijfrente, pensioen, eigen woning)
- ✅ Rendement calculator preview
- ✅ Projecties voor 5, 10, 20 jaar
- ✅ Gemiddeld rendement berekening

#### Routing & Navigatie ✓

- ✅ Nested routes geconfigureerd
- ✅ ScenarioDetailComponent met router-outlet
- ✅ Navigatiekaarten naar sub-modules
- ✅ Breadcrumb navigatie met terugknop

#### TypeScript Configuratie ✓

- ✅ @communication pad toegevoegd aan tsconfig.json

### Fase 3 - Visualisaties & Rapportages ✅ VOLTOOID

#### Projectie Visualisatie ✓

- ✅ `ProjectieOverzichtComponent` - Hoofdcomponent met dashboard en grafieken
- ✅ Chart.js 4.5 geïntegreerd met ng2-charts
- ✅ Line chart met multiple datasets:
  - Inkomsten lijn (groen)
  - Uitgaven lijn (rood)
  - Netto per maand lijn (blauw)
  - Cumulatief vermogen lijn (oranje, gevuld)
- ✅ Responsive chart met 400px hoogte
- ✅ Collapsible tabel en chart secties

#### KPI Dashboard ✓

- ✅ 4 KPI cards met iconen en kleuren:
  - Totaal Inkomsten (groen accent)
  - Totaal Uitgaven (rood accent)
  - Gemiddeld Netto/maand
  - Verwacht Eindvermogen met groei indicatie (oranje accent)
- ✅ Hover effecten voor betere UX
- ✅ Responsive grid layout

#### Data Tabel ✓

- ✅ Maandelijks overzicht tabel met:
  - Periode (YYYY-MM formaat)
  - Inkomsten (groen)
  - Uitgaven (rood)
  - Netto per maand (kleurdynamisch)
  - Cumulatief saldo
  - Vermogen waardering (oranje)
- ✅ Sticky header voor lange tabellen
- ✅ Max hoogte 600px met scroll

#### Periode Selectie & Herberekening ✓

- ✅ Dropdown voor periode selectie (1, 2, 3, 5, 10, 20 jaar)
- ✅ Herbereken knop voor force recalculatie
- ✅ Export knop (functionaliteit: placeholder)
- ✅ Loading state met spinner en bericht

#### Routing & Navigatie ✓

- ✅ Projectie route toegevoegd aan planning-routes.ts
- ✅ Genest onder scenario/:id/projectie
- ✅ Breadcrumb navigatie met terugknop

### Fase 4 - Integraties & Optimalisaties

#### Historische Data Integratie

- [ ] Analyseer gemiddelde uitgaven per rubriek
- [ ] Suggesties doen bij nieuwe uitgave
- [ ] Trend detectie
- [ ] Auto-indexatie voorstellen

#### Import/Export

- [ ] Excel template voor bulk import
- [ ] Import validatie en error handling
- [ ] Scenario templates (standaard templates)

#### Performance

- [ ] Queue jobs voor lange berekeningen
- [ ] Caching strategie verfijnen
- [ ] Lazy loading van projectie data
- [ ] Progress indicator bij berekeningen

### Fase 5 - Polish & Extra Features

#### UI/UX Verbeteringen

- [ ] Mobile responsive design testen en verbeteren
- [ ] Drag & drop voor items herschikken
- [ ] Inline editing in tabellen
- [ ] Tooltips en helptext toevoegen
- [ ] Loading states verbeteren
- [ ] Error handling verbeteren

#### Notificaties & Alerts

- [ ] Waarschuwing bij negatief toekomstig saldo
- [ ] Alert bij onrealistische aannames
- [ ] Email notificaties (optioneel)

#### Testing

- [ ] Backend unit tests
- [ ] Backend feature tests
- [ ] Frontend component tests
- [ ] Frontend service tests
- [ ] E2E tests
- [ ] Test coverage > 80%

## 🔒 Security & Permissions

### Te Implementeren Permissions

```php
'planning.view'    // Bekijken van planning
'planning.create'  // Aanmaken scenario's
'planning.edit'    // Wijzigen van planning
'planning.delete'  // Verwijderen van planning
'planning.export'  // Exporteren
```

**Stappen:**

1. Voeg permissions toe aan seeder
2. Koppel aan rollen (basis user, admin)
3. Middleware toevoegen aan routes
4. Frontend permission checks

## 📝 Documentatie

### Gebruikershandleiding

- [ ] Scenario's aanmaken en beheren
- [ ] Inkomsten en uitgaven invoeren
- [ ] Vermogen configureren
- [ ] Projecties interpreteren
- [ ] Best practices voor planning

### Technische Documentatie

- [x] ADR (Architecture Decision Record)
- [ ] API documentatie (Swagger/OpenAPI)
- [ ] Database schema diagram
- [ ] Deployment guide
- [ ] Troubleshooting guide

## 🚀 Deployment Checklist

### Development

- [x] Database migraties
- [x] Models en relaties
- [x] API endpoints
- [x] Frontend routes
- [ ] Test data seeder
- [ ] Development menu item

### Staging

- [ ] Migraties testen
- [ ] Performance tests
- [ ] Security audit
- [ ] User acceptance testing
- [ ] Bug fixes

### Production

- [ ] Database backup
- [ ] Run migrations
- [ ] Deploy backend
- [ ] Deploy frontend
- [ ] Monitoring setup
- [ ] Documentation live

## 📊 Test Scenarios

### Scenario 1: Werkend persoon

- Salaris €3000/maand
- Vaste lasten €1500/maand
- Variabele kosten €800/maand
- Spaargeld €10000
- Periode: 5 jaar

### Scenario 2: Pensioen planning

- Huidige leeftijd: 60
- Salaris tot 67: €4000/maand
- AOW vanaf 67: €1400/maand
- Pensioen vanaf 67: €1800/maand
- Vermogen: €150000 (4% rendement)
- Uitgaven: €2500/maand
- Periode: 25 jaar (tot 85)

### Scenario 3: Lijfrente afbouw

- Lijfrente kapitaal: €200000
- Lijfrente uitkering: €800/maand (20 jaar)
- Andere inkomsten: €2000/maand
- Uitgaven: €2500/maand
- Periode: 30 jaar

## 🐛 Bekende Issues / TODO

- [ ] Vermogen berekening moet per item, niet totaal
- [ ] Kwartaal frequentie moet configureerbare maand
- [ ] Indexatie moet instelbaar per jaar vs elke N jaar
- [ ] Export functionaliteit mist in backend
- [ ] Frontend validatie messages in Nederlands
- [ ] Loading states consistent maken
- [ ] Error toast messages implementeren

## 📖 Referenties

- ADR: `/docs/ADR-001-FINANCIEEL_PLAN_MODULE.md`
- Backend: `/backend/app/Models/Planning/`
- Frontend: `/frontend/src/app/features/planning/`
- API Routes: `/backend/routes/api.php` (planning prefix)

## 🎯 Volgende Acties

1. Test de basis implementatie:

   ```bash
   # Backend
   cd backend
   php artisan migrate
   php artisan test --filter Planning

   # Frontend
   cd frontend
   npm run test
   ```

2. Maak test data aan via Tinker:

   ```php
   php artisan tinker
   $scenario = \App\Models\Planning\PlanningScenario::create([
       'naam' => 'Test Scenario',
       'omschrijving' => 'Voor testen',
       'is_actief' => true,
       'administratie_id' => 1
   ]);
   ```

3. Toegang tot frontend: `http://localhost:4200/planning/scenarios`

4. Begin met Fase 2: CRUD componenten voor inkomsten, uitgaven, vermogen

---

**Laatst bijgewerkt:** 13 maart 2026  
**Status:** Fase 1 voltooid, Fase 2-5 in planning
