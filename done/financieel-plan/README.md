# Financieel Plan Module Documentatie

Deze map bevat alle documentatie met betrekking tot de Financieel Plan module van Fialibra.

## 📚 Documenten

### Architectuur & Design

- **[ADR-001-FINANCIEEL_PLAN_MODULE.md](ADR-001-FINANCIEEL_PLAN_MODULE.md)**  
  Architecture Decision Record voor de financieel plan module. Beschrijft de architectuurkeuzes, datamodel, en implementatiestrategie.

### Status & Voortgang

- **[PLANNING_MODULE_STATUS.md](PLANNING_MODULE_STATUS.md)**  
  Statusoverzicht van de planning module ontwikkeling. Bevat historische voortgang en openstaande taken.

### Implementatie Documentatie

- **[IMPLEMENTATIE_SAMENVATTING.md](IMPLEMENTATIE_SAMENVATTING.md)**  
  Technische samenvatting van de two-tier planning architectuur implementatie. Beschrijft database wijzigingen, backend API's, event systeem, en frontend componenten.

- **[README_COMPLEET.md](README_COMPLEET.md)**  
  Complete overzichtsdocument met productie-ready status, features, API endpoints, en troubleshooting informatie.

### Deployment & Testing

- **[DEPLOYMENT_TEST_GUIDE.md](DEPLOYMENT_TEST_GUIDE.md)**  
  Stap-voor-stap deployment en test instructies. Bevat bash commando's, SQL queries, API tests, en acceptance criteria.

## 🎯 Module Features

De Financieel Plan module implementeert een **two-tier planning architectuur**:

### Vaststaande Gegevens (Administratie-niveau)

- Inkomsten, uitgaven en vermogen die voor **alle scenario's** gelden
- Eenmalig invoeren, overal toepassen
- Voorbeelden: pensioen, AOW, vaste woonlasten
- Scope: `administratie`, `scenario_id: null`

### Scenario-specifieke Gegevens

- Unieke gegevens per scenario
- Voorbeelden: salaris variaties, extra vakantiebudget
- Scope: `scenario`, `scenario_id: gevuld`

### Auto-recalculation

- Event-driven systeem met asynchrone verwerking
- Wijzigingen aan vaststaande gegevens triggeren herberekening van **alle** scenario's
- Queue worker container verwerkt herberekeningen in de achtergrond
- Projecties worden automatisch bijgewerkt zonder blocking API responses
- Configuratie: `QUEUE_CONNECTION=database` met dedicated worker container

## 🚀 Snelle Links

- **Queue Worker Setup**: Zie [DEPLOYMENT_TEST_GUIDE.md#queue-worker-setup](DEPLOYMENT_TEST_GUIDE.md#queue-worker-setup-async-herberekeningen)
- **API Endpoints**: Zie [README_COMPLEET.md#api-endpoints](README_COMPLEET.md#api-endpoints)
- **Database Schema**: Zie [ADR-001-FINANCIEEL_PLAN_MODULE.md#datamodel](ADR-001-FINANCIEEL_PLAN_MODULE.md#datamodel)
- **Deployment**: Zie [DEPLOYMENT_TEST_GUIDE.md](DEPLOYMENT_TEST_GUIDE.md)
- **Troubleshooting**: Zie [README_COMPLEET.md#troubleshooting](README_COMPLEET.md#troubleshooting)

## 📊 Technische Stack

- **Backend**: Laravel 12, MySQL 8.0.16+, Spatie Permissions, Laravel Queue (database driver)
- **Frontend**: Angular 21 (standalone components), RxJS, Material Design
- **Architecture**: Event-driven, RESTful API, Two-tier scope pattern, Async job processing
- **Infrastructure**: Docker Compose (webserver, backend, queue worker, database)

---

_Laatste update: 14 mei 2026_
