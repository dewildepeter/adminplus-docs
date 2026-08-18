# Deployment & Test Guide - Twee-Laags Planning Architectuur

## 📋 Voor Deployment

### Backend Deployment

```bash
cd /home/peter/code/fialibra/backend

# 1. Run database migratie
php artisan migrate

# Verwachte output:
# Migration table created successfully.
# Migrating: 2026_05_14_100000_add_scope_to_planning_tables
# Migrated:  2026_05_14_100000_add_scope_to_planning_tables (XX.XXms)

# 2. Verifieer dat de migratie succesvol was
php artisan migrate:status

# 3. Clear alle caches
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear

# 4. Regenerate optimized files
php artisan config:cache
php artisan route:cache

# 5. Test of de API endpoints bereikbaar zijn
php artisan route:list | grep planning

# Verwachte output toont onder andere:
# GET|HEAD   api/planning/inkomsten/vast ...
# POST       api/planning/inkomsten/vast ...
# GET|HEAD   api/planning/uitgaven/vast ...
# etc.
```

### Queue Worker Setup (Async Herberekeningen)

Vanaf mei 2026 worden scenario herberekeningen asynchroon uitgevoerd via een queue worker. Dit voorkomt lange wachttijden bij PUT requests voor vaststaande items.

#### 1. Queue Tabel Aanmaken

```bash
# Binnen de backend container
docker exec -it fialibra_backend_dev php artisan queue:table
docker exec -it fialibra_backend_dev php artisan migrate
```

#### 2. Queue Worker Container Toevoegen

De queue worker is al geconfigureerd in `docker-compose.yml`:

```yaml
# Laravel Queue Worker
queue:
  build:
    context: .
    dockerfile: backend/docker/Dockerfile
  container_name: fialibra_queue_dev
  restart: unless-stopped
  working_dir: /var/www/html
  volumes:
    - ./backend:/var/www/html
    - ./.secrets/.env:/var/www/html/.env
  environment:
    - DB_HOST=database
    - DB_DATABASE=${DB_DATABASE}
    - DB_USERNAME=${DB_USERNAME}
    - DB_PASSWORD=${DB_PASSWORD}
  command: php artisan queue:work --sleep=3 --tries=3 --max-time=3600
  networks:
    - fialibra_network
  depends_on:
    - database
    - backend
```

#### 3. Environment Variable

Verifieer in `.secrets/.env`:

```bash
QUEUE_CONNECTION=database
```

#### 4. Start/Restart Containers

```bash
# Stop alle containers
docker-compose down

# Start opnieuw (inclusief queue worker)
docker-compose up -d

# Verifieer dat queue worker draait
docker ps | grep queue

# Bekijk queue worker logs
docker logs -f fialibra_queue_dev
```

#### 5. Verificatie

**Test dat queue worker jobs verwerkt:**

```bash
# Monitor queue worker logs
docker logs -f fialibra_queue_dev

# In een andere terminal: maak een vaststaande inkomst
curl -X POST "http://localhost:8000/api/planning/inkomsten/vast" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "pensioen",
    "omschrijving": "Test pensioen",
    "bedrag": 1500,
    "frequentie": "maandelijks",
    "start_datum": "2033-05-01"
  }'

# Verwachte output in queue logs:
# [timestamp] Processing: App\Listeners\Planning\RecalculateAllScenarios
# [timestamp] Recalculating all scenarios for administratie {"administratie_id":X}
# [timestamp] Recalculated scenario {"scenario_id":Y,"scenario_naam":"..."}
# [timestamp] Processed: App\Listeners\Planning\RecalculateAllScenarios
```

**Controleer database queue tabel:**

```sql
-- Bekijk jobs in queue
SELECT * FROM jobs ORDER BY created_at DESC LIMIT 10;

-- Bekijk gefaalde jobs (indien aanwezig)
SELECT * FROM failed_jobs ORDER BY failed_at DESC LIMIT 10;
```

#### 6. Queue Worker Parameters

- `--sleep=3`: Wacht 3 seconden tussen checks (lagere CPU gebruik)
- `--tries=3`: Max 3 pogingen per job bij falen
- `--max-time=3600`: Herstart worker elk uur (voorkomt memory leaks)
- `restart: unless-stopped`: Docker herstart container automatisch bij crash

#### 7. Troubleshooting Queue Worker

**Queue worker crasht:**

```bash
# Check logs voor errors
docker logs fialibra_queue_dev --tail=100

# Herstart container
docker restart fialibra_queue_dev
```

**Jobs blijven hangen:**

```bash
# Clear alle jobs in queue
docker exec -it fialibra_backend_dev php artisan queue:clear

# Herstart queue worker
docker restart fialibra_queue_dev
```

**Queue worker verwerkt geen jobs:**

```bash
# Check of QUEUE_CONNECTION correct is
docker exec -it fialibra_backend_dev php artisan config:show queue.default

# Check of jobs table bestaat
docker exec -it fialibra_backend_dev php artisan tinker
>>> DB::table('jobs')->count();

# Clear config cache en herstart
docker exec -it fialibra_backend_dev php artisan config:clear
docker restart fialibra_queue_dev
```

**Performance tuning:**

```bash
# Meerdere workers parallel (in docker-compose.yml):
# Wijzig command naar:
command: php artisan queue:work --sleep=3 --tries=3 --max-time=3600 --queue=default --memory=128

# Of voeg meerdere queue containers toe met verschillende namen
```

### Database Verificatie

Log in op MySQL/MariaDB:

```bash
mysql -u root -p fialibra
```

Verifieer de database wijzigingen:

```sql
-- Check of scope kolom bestaat
DESCRIBE planning_inkomsten;
-- Verwacht: 'scope' kolom met type enum('administratie','scenario')

DESCRIBE planning_uitgaven;
DESCRIBE planning_vermogen;

-- Check of check constraints aanwezig zijn (MySQL 8.0.16+)
SELECT * FROM INFORMATION_SCHEMA.TABLE_CONSTRAINTS
WHERE TABLE_NAME = 'planning_inkomsten'
AND CONSTRAINT_TYPE = 'CHECK';

-- Bekijk bestaande data (als aanwezig)
SELECT id, scope, scenario_id, omschrijving, bedrag
FROM planning_inkomsten
LIMIT 5;
```

### Frontend Build

```bash
cd /home/peter/code/fialibra/frontend

# 1. Voor development
npm run start
# Angular server start op http://localhost:4200

# 2. Voor productie build
npm run build
# Output naar dist/ folder

# 3. Verifieer dat er geen build errors zijn
# Check de console output voor TypeScript errors
```

## 🧪 Testing Checklist

### Backend API Tests

#### 1. Test Vaststaande Inkomst Endpoints

```bash
# Verkrijg eerst een auth token (vervang met jouw credentials)
TOKEN="your_bearer_token_here"

# Test 1: Lijst vaststaande inkomsten (moet leeg zijn of bestaande items tonen)
curl -X GET "http://localhost:8000/api/planning/inkomsten/vast" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json"

# Test 2: Maak nieuwe vaststaande inkomst
curl -X POST "http://localhost:8000/api/planning/inkomsten/vast" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "pensioen",
    "omschrijving": "Pensioen werkgever - TEST",
    "bedrag": 1200,
    "frequentie": "maandelijks",
    "start_datum": "2033-05-01",
    "heeft_belasting": false,
    "belasting_percentage": 0
  }'

# Verwacht: 201 Created met inkomst object
# Let op: Check logs voor herberekening event

# Test 3: Update vaststaande inkomst (gebruik ID uit test 2)
INKOMST_ID=1  # Vervang met daadwerkelijke ID
curl -X PUT "http://localhost:8000/api/planning/inkomsten/vast/$INKOMST_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "omschrijving": "Pensioen werkgever - UPDATED",
    "bedrag": 1250
  }'

# Verwacht: 200 OK met updated object

# Test 4: Verwijder vaststaande inkomst
curl -X DELETE "http://localhost:8000/api/planning/inkomsten/vast/$INKOMST_ID" \
  -H "Authorization: Bearer $TOKEN"

# Verwacht: 204 No Content
```

#### 2. Test Event System (Auto-herberekening)

```bash
# Check Laravel logs voor event dispatching
tail -f /home/peter/code/fialibra/backend/storage/logs/laravel.log

# Verwachte log entries na het aanmaken/updaten van vast item:
# [timestamp] local.INFO: Recalculating all scenarios for administratie {"administratie_id":X}
# [timestamp] local.INFO: Recalculated scenario {"scenario_id":Y,"scenario_naam":"..."}
# [timestamp] local.INFO: Finished recalculating all scenarios for administratie {"administratie_id":X,"scenarios_count":N}
```

#### 3. Test ProjectieCalculator

```bash
# In tinker of een test file
php artisan tinker

# Maak test data aan
$scenario = \App\Models\Planning\PlanningScenario::first();

# Test dat calculator beide types items ophaalt
$inkomsten = $scenario->getAllInkomsten();
echo "Totaal inkomsten: " . $inkomsten->count() . "\n";

$uitgaven = $scenario->getAllUitgaven();
echo "Totaal uitgaven: " . $uitgaven->count() . "\n";

$vermogen = $scenario->getAllVermogen();
echo "Totaal vermogen: " . $vermogen->count() . "\n";

# Test projectie
$calculator = new \App\Services\Planning\ProjectieCalculator();
$startYear = now()->year;
$endYear = $startYear + 1;
$projecties = $calculator->calculateProjecties($scenario, $startYear, $endYear);
echo "Projecties berekend: " . count($projecties) . "\n";
```

### Frontend Tests

#### 1. Visuele Tests in Browser

Open: `http://localhost:4200/planning/vaststaand`

**Vaststaand Overzicht:**

- [ ] Dashboard laadt zonder errors
- [ ] KPI cards tonen correcte totalen
- [ ] Action cards zijn klikbaar en navigeren correct
- [ ] Help sectie is zichtbaar

**Vaststaande Inkomsten:**

- [ ] Navigeer naar `/planning/vaststaand/inkomsten`
- [ ] Lege state toon correct als geen items
- [ ] "Nieuwe vaststaande inkomst" knop werkt
- [ ] Formulier opent op `/planning/vaststaand/inkomsten/nieuw`
- [ ] Alle velden zijn aanwezig en valideren correct
- [ ] Waarschuwing "Let op" is zichtbaar
- [ ] Opslaan werkt en toont succes melding
- [ ] Auto-redirect naar lijst na succes
- [ ] Items tonen in tabel met correcte data
- [ ] Bewerken knop opent edit form met pre-filled data
- [ ] Verwijderen toont confirm dialog
- [ ] Na verwijderen wordt lijst herladen

**Vaststaande Uitgaven:**

- [ ] Navigeer naar `/planning/vaststaand/uitgaven`
- [ ] Lijst toont correcte uitgaven
- [ ] Totaal maandelijkse vaste lasten card toont correct bedrag
- [ ] CRUD operaties werken zoals verwacht

**Vaststaand Vermogen:**

- [ ] Navigeer naar `/planning/vaststaand/vermogen`
- [ ] Lijst toont correcte vermogensitems
- [ ] Totaal vermogen card toont correct bedrag
- [ ] CRUD operaties werken zoals verwacht

#### 2. Console Errors Check

Open browser DevTools (F12) en check:

- [ ] Geen JavaScript errors in console
- [ ] Geen 404 errors voor API calls
- [ ] Geen TypeScript compilation errors
- [ ] Network tab toont succesvolle API responses (200/201/204)

#### 3. Responsive Design Check

Test in verschillende schermformaten:

- [ ] Desktop (>1200px) - alle kolommen tonen correct
- [ ] Tablet (768px-1199px) - grid past aan
- [ ] Mobile (<768px) - cards stapelen verticaal

### Integratie Tests

#### 1. End-to-End Workflow Test

**Scenario: Pensioen toevoegen en effect zien in projectie**

1. [ ] Ga naar Vaststaande Inkomsten
2. [ ] Voeg Pensioen toe (€1200/maand vanaf 2033-05-01)
3. [ ] Ga naar Scenario's
4. [ ] Open een bestaand scenario
5. [ ] Ga naar Projectie tab
6. [ ] Verifieer dat pensioen €1200 meetelt in projectie vanaf mei 2033
7. [ ] Ga terug naar Vaststaande Inkomsten
8. [ ] Wijzig pensioen naar €1300
9. [ ] Ga terug naar Projectie
10. [ ] Verifieer dat projectie nu €1300 toont (herberekend)

#### 2. Multi-Scenario Test

**Scenario: Vaststaand item geldt voor alle scenario's**

1. [ ] Voeg vaststaande uitgave toe (€500/maand woonlasten)
2. [ ] Open Scenario 1 → Projectie
3. [ ] Noteer totale uitgaven
4. [ ] Open Scenario 2 → Projectie
5. [ ] Verifieer dat dezelfde €500 woonlasten meetelt
6. [ ] Open Scenario 3 → Projectie
7. [ ] Verifieer dat dezelfde €500 woonlasten meetelt
8. [ ] Alle 3 scenario's tonen dezelfde vaststaande uitgave

#### 3. Scenario-Specifiek vs Vast Test

**Scenario: Onderscheid tussen vast en scenario-specifiek**

1. [ ] Voeg vaststaande inkomst toe: AOW €1450/maand
2. [ ] Open Scenario 1 ("Realistisch")
3. [ ] Ga naar Inkomsten tab (scenario-specifiek)
4. [ ] Voeg scenario-specifieke inkomst toe: Salaris €3500
5. [ ] Ga naar Projectie
6. [ ] Verifieer totaal inkomsten = €4950 (AOW €1450 + Salaris €3500)
7. [ ] Open Scenario 2 ("Optimistisch")
8. [ ] Ga naar Inkomsten tab
9. [ ] Voeg scenario-specifieke inkomst toe: Salaris €4000
10. [ ] Ga naar Projectie
11. [ ] Verifieer totaal inkomsten = €5450 (AOW €1450 + Salaris €4000)
12. [ ] Beide scenario's tonen dezelfde AOW maar verschillend salaris

## 🐛 Debugging

### Common Issues

**Issue 1: Migratie faalt met "Check constraint" error**

```bash
# Oorzaak: MySQL versie < 8.0.16 ondersteunt geen CHECK constraints
# Oplossing: Check MySQL versie
mysql --version

# Als < 8.0.16, verwijder CHECK constraint uit migratie
# Of upgrade naar MySQL 8.0.16+ / MariaDB 10.2.1+
```

**Issue 2: Event listener wordt niet getriggerd**

```bash
# Check of EventServiceProvider correct is
cat backend/app/Providers/EventServiceProvider.php | grep VaststaandItemChanged

# Clear event cache
php artisan event:clear

# Check logs
tail -f backend/storage/logs/laravel.log
```

**Issue 3: Frontend component niet gevonden**

```typescript
// Error: "Cannot find module './components/vaststaand/...'"
// Oplossing: Verifieer pad in planning-routes.ts
// Check of alle component files bestaan
ls -la frontend/src/app/features/planning/components/vaststaand/
```

**Issue 4: API endpoint 404**

```bash
# Verifieer route registratie
php artisan route:list | grep vaststaand

# Clear route cache
php artisan route:clear
php artisan route:cache
```

**Issue 5: "scenario_id cannot be null" error**

```bash
# Oorzaak: Oude code probeert scenario-specifiek item aan te maken zonder scope
# Oplossing: Verifieer dat alle controllers scope='scenario' zetten bij create
# Check InkomstController, UitgaveController, VermogenController
```

## 📊 Verificatie Queries

```sql
-- Controleer data integriteit
SELECT
    scope,
    COUNT(*) as count,
    SUM(CASE WHEN scenario_id IS NULL THEN 1 ELSE 0 END) as null_scenario_count,
    SUM(CASE WHEN scenario_id IS NOT NULL THEN 1 ELSE 0 END) as filled_scenario_count
FROM planning_inkomsten
GROUP BY scope;

-- Verwacht resultaat:
-- scope='administratie': alle hebben scenario_id=NULL
-- scope='scenario': alle hebben scenario_id gevuld

-- Check voor data inconsistenties
SELECT * FROM planning_inkomsten
WHERE (scope = 'administratie' AND scenario_id IS NOT NULL)
   OR (scope = 'scenario' AND scenario_id IS NULL);

-- Verwacht: 0 rows (geen inconsistenties)

-- Bekijk scenario met alle items (vast + scenario-specifiek)
SELECT
    i.scope,
    i.type,
    i.omschrijving,
    i.bedrag,
    i.scenario_id
FROM planning_inkomsten i
WHERE i.administratie_id = 1
  AND (i.scope = 'administratie' OR i.scenario_id = 1)
ORDER BY i.scope, i.omschrijving;
```

## ✅ Acceptance Criteria

Systeem is production-ready wanneer:

### Backend

- [x] Migratie draait zonder errors
- [x] Alle API endpoints reageren correct (200/201/204)
- [x] Event system triggert herberekening
- [x] Queue worker container draait en verwerkt jobs
- [x] Jobs tabel bestaat en bevat processed jobs
- [x] ProjectieCalculator combineert vast + scenario items
- [x] Database constraints voorkomen ongeldige data
- [x] Logs tonen geen errors

### Frontend

- [x] Alle components laden zonder errors
- [x] Routing werkt correct
- [x] Forms valideren en tonen errors
- [x] CRUD operaties werken voor alle item types
- [x] Dashboard toont correcte totalen
- [x] Responsive design werkt op mobile/tablet/desktop

### Integratie

- [ ] Vaststaand item toevoegen → alle scenario's gebruiken het
- [ ] Vaststaand item wijzigen → auto-herberekening werkt
- [ ] Vaststaand item verwijderen → verdwijnt uit alle scenario's
- [ ] Projectie toont correcte totalen (vast + scenario)
- [ ] Scenario vergelijking werkt met vaste items

### Performance

- [ ] API responses < 500ms voor normale queries
- [ ] Projectie berekening < 3 seconden voor 10 jaar
- [ ] Herberekening alle scenarios < 10 seconden
- [ ] Frontend load time < 2 seconden

## 🚀 Go-Live Checklist

- [ ] Backup database voor deployment
- [ ] Run migratie op productie
- [ ] Deploy backend code
- [ ] Deploy frontend build
- [ ] Verifieer dat API bereikbaar is
- [ ] Test critical user flows
- [ ] Monitor error logs eerste uur
- [ ] Informeer gebruikers over nieuwe functionaliteit
- [ ] Update gebruikersdocumentatie

## 📞 Support

Bij problemen:

1. Check Laravel logs: `backend/storage/logs/laravel.log`
2. Check browser console voor frontend errors
3. Check database met verificatie queries hierboven
4. Check API responses in Network tab (DevTools)

## 📚 Documentatie

Zie ook:

- [ADR-001-FINANCIEEL_PLAN_MODULE.md](ADR-001-FINANCIEEL_PLAN_MODULE.md) - Architectuur beslissingen
- [IMPLEMENTATIE_SAMENVATTING.md](IMPLEMENTATIE_SAMENVATTING.md) - Technische implementatie details
