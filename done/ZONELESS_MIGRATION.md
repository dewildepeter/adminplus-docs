# Zoneless Change Detection (backlog)

**Status:** ✅ Voltooid (20 augustus 2026) — productie-bootstrap draait zoneless, alle 55 spec-bestanden testen zoneless-gedrag via `TestBed`, de handmatige smoke-test is door de gebruiker uitgevoerd en akkoord bevonden, `npm test` is lokaal gedraaid en geslaagd, en **`zone.js` is volledig uit het project verwijderd** (ook uit de test-target, `test.ts` en `package.json`).
**Gerelateerd:** [ONPUSH_MIGRATION_PLAN.md](../done/ONPUSH_MIGRATION_PLAN.md), [SIGNAL_MIGRATION_STATUS.md](../open/SIGNAL_MIGRATION_STATUS.md)

## Waarom dit nu relevant is

Na de OnPush/`Eager`-migratie (18 augustus 2026, zie [ONPUSH_MIGRATION_PLAN.md](../done/ONPUSH_MIGRATION_PLAN.md)) schrijft vrijwel elk async data-pad (`.subscribe()`-callback) al naar minstens één signal die in de template gelezen wordt. Dat is precies het mechanisme waarop Angular's zoneless change detection leunt (`provideZonelessChangeDetection()`): CD wordt gepland door signal-writes, `markForCheck()`, de `async` pipe en component-eigen event listeners — niet door Zone.js' patches op `setTimeout`/`Promise`/DOM-events. De app staat er dus beter voor dan gemiddeld om dit te doen, en dat is bevestigd door de audit hieronder.

## Uitgevoerd (20 augustus 2026)

### 1. Audit

Gecontroleerd met `grep` op `setTimeout`/`setInterval`/`NgZone`/`ApplicationRef`/`ChangeDetectorRef` in `frontend/src/app/**` (exclusief specs):

- **`auth.service.ts`** (`scheduleDelayedRefresh()`, kale `setTimeout`) — geeft geen enkele signal/state door die ergens reactief gelezen wordt; `refreshToken()`'s succes-pad muteert alleen de token in `localStorage`, niet `currentUser`. `nav.component.ts`'s `isAuthenticated`-computed herberekent sowieso alleen op `navigationTrigger` (routernavigatie), niet op een timer-tick — dus geen gedragsverandering onder zoneless, ook onder zone.js triggerde deze timer nooit zelf een zichtbare UI-update.
- **`scenario-list.component.ts`** (2x `setTimeout`) — beide callbacks doen direct `this.recalculationProgress.set(...)` / `this.errorMessage.set(...)`, dus zijn al zoneless-safe (signal-writes plannen zelf CD, ongeacht zone.js).
- **`vaststaand-overzicht.component.ts`** (1x `setTimeout`) — callback doet `this.loading.set(false)`, ook al zoneless-safe.
- **`scenario-compare.component.ts`** — de eerder gedocumenteerde `cdr.detectChanges()` + `setTimeout`-workaround is al verwijderd tijdens de OnPush-migratie (18 augustus); 0 treffers meer voor `setTimeout`/`ChangeDetectorRef` in dit bestand.
- **`NgZone`/`ApplicationRef`** — 0 treffers in productiecode; alleen in een paar `.spec.ts`-bestanden (`ChangeDetectorRef` als test-mock), irrelevant voor productiegedrag.

Conclusie: geen van de eerder vermoede risicopunten vereist code-aanpassingen — de eerdere signal-/OnPush-migraties hadden dit al afgedekt.

### 2. Bootstrap

- `frontend/src/app/app.module.ts` → `provideZonelessChangeDetection()` toegevoegd aan `AppModule.providers` (naast de bestaande `provideHttpClient(...)`).
- `frontend/angular.json` → `"zone.js"` verwijderd uit de **build**-target se `polyfills`-array (blijft wel staan in de **test**-target, zie hieronder).
- Geverifieerd: `tsc -p src/tsconfig.app.json --noEmit` (schoon), `npm run lint` (schoon), `ng build --configuration production` — build slaagt en de polyfills-bundle kromp van 36.29 kB naar 494 bytes (zone.js zit niet meer in de productie-bundle).

### 3. Tests

`TestBed`-tests draaien standaard nog zone-based zolang `zone.js` geladen is via de polyfills. Om ze echt zoneless te laten testen (i.p.v. te vertrouwen op `zone.js`'s automatische change-detection-triggers, wat productie niet meer doet), is aan **elke** `TestBed.configureTestingModule(...)`-call in alle 55 `.spec.ts`-bestanden `provideZonelessChangeDetection()` toegevoegd als eerste entry in de `providers`-array (conform de officiele Angular-aanbeveling: "To force zoneless mode when zone.js is loaded, add `provideZonelessChangeDetection()`").

- Aanvankelijk bleven `zone.js`/`zone.js/testing` bewust in `angular.json`'s **test**-polyfills, `src/test.ts` en `package.json` staan, omdat `nav.component.spec.ts` `fakeAsync`/`tick`/`waitForAsync` gebruikte — helpers die hard afhankelijk zijn van `zone.js/testing` (ze gooien een expliciete runtime-error zonder). Zie sectie 5 hieronder voor hoe dit is opgelost.
- Uitgevoerd met een eenmalig codemod-script (TypeScript compiler API) dat automatisch de provider en de bijbehorende `@angular/core`-import in alle 55 bestanden invoegde, gevolgd door `npx prettier -w` op diezelfde bestanden om de codestijl te herstellen.
- Geverifieerd: `tsc -p src/tsconfig.spec.json --noEmit` (schoon) en `npm run lint` (schoon). Karma/ChromeHeadless kan niet in deze sandbox draaien (snap/apparmor-restrictie) — `npm test` is lokaal door de gebruiker gedraaid en geslaagd.

### 4. Smoke-test

Handmatig door de gebruiker uitgevoerd en akkoord bevonden (login/token-refresh, scenario's herberekenen, vaststaand overzicht, Material dialogs/overlays, grafieken).

### 5. Karma-builder migratie en volledige verwijdering van zone.js

- **Karma-builder:** `angular.json`'s **test**-target gebruikte nog de gedeprecieerde `@angular-devkit/build-angular:karma` builder. Vervangen door `@angular/build:karma` (esbuild-based, al aanwezig als transitieve dependency van `@angular-devkit/build-angular`). `karma.conf.js`'s `frameworks`/`plugins`-arrays opgeschoond (het `@angular-devkit/build-angular`-framework-entry werd door de nieuwe builder genegeerd met een waarschuwing).
- **`nav.component.spec.ts` omgezet naar zoneless-compatibele patronen:** dit was het enige spec-bestand (van de 55) met `fakeAsync`/`tick`/`waitForAsync` (37 treffers). Omdat `isAuthenticated` een `computed()`-signal is (synchroon/pull-based herberekend bij lezen), zijn de `tick()`-calls in de "authentication computed signal"-tests simpelweg verwijderd (geen `fakeAsync` meer nodig — gewone synchrone `it()`-blokken). Voor de tests die op de `effect()`-gebaseerde thema- en menu-laadlogica leunen (die via een microtask gepland worden), is `fakeAsync(() => { ...; tick(); })` vervangen door `async () => { ...; await fixture.whenStable(); }` — de door Angular's zoneless-testdocumentatie aanbevolen manier om te wachten tot alle pending effecten/taken zijn afgerond. De buitenste `beforeEach(waitForAsync(() => {...}))` is omgezet naar `beforeEach(async () => { ...; await TestBed.configureTestingModule({...}).compileComponents(); ...});`.
- **Volledige verwijdering:** `import 'zone.js/testing';` verwijderd uit `src/test.ts`, `"zone.js"` verwijderd uit `angular.json`'s **test**-target `polyfills`-array, en de `"zone.js": "^0.16.2"`-dependency verwijderd uit `package.json` (+ `npm install` om `package-lock.json` te synchroniseren). De losstaande, uitgecommentarieerde `zone.js/plugins/zone-error`-referentie in `src/environments/environment.ts` is ook opgeruimd.
- Geverifieerd: `tsc -p src/tsconfig.app.json --noEmit` (schoon), `tsc -p src/tsconfig.spec.json --noEmit` (schoon), `npm run lint` (schoon), en `npm run test -- --watch=false` — de test-bundle bouwt succesvol zonder enige zone.js-gerelateerde fout of waarschuwing (geverifieerd door de volledige build-output te doorzoeken op "zone"); alleen de bekende sandbox-only ChromeHeadless-launchfout resteert. `npm test` is nadien lokaal door de gebruiker gedraaid en geslaagd — de `fakeAsync`→`async`/`whenStable()`-conversie in `nav.component.spec.ts` is hiermee bevestigd zonder regressies.

## Oorspronkelijke risicoanalyse (voor de audit hierboven, ter referentie)

- `angular.json` had `"polyfills": ["zone.js", "@angular/localize/init"]` in zowel de `build`- als `test`-configuratie (nu alleen nog in `test`).
- `package.json` had (en heeft nog) de `"zone.js": "^0.16.2"` dependency (nodig voor de test-target).
- `src/main.ts` bootstrapt via `platformBrowserDynamic().bootstrapModule(AppModule)` (klassieke NgModule-stijl, geen `bootstrapApplication()`/`app.config.ts`) — `provideZonelessChangeDetection()` is daarom in `AppModule.providers` gezet in plaats van in een `ApplicationConfig`.
- Angular Material/CDK-internals die nog `_ngZone.run()` aanroepen worden onder zoneless een no-op (`NoopNgZone`); dit zou geen probleem moeten geven maar staat op de handmatige smoke-test-lijst hierboven.
- Router-navigatie loopt via `RouterOutlet`'s eigen `markForCheck()`-aanroepen, zoneless-compatibel.
- `chart.js`/`ng2-charts` beheren hun eigen render-loop buiten Angular's CD om; zolang chart-events geen Angular-state direct muteren zonder signal-write, geeft dit geen probleem.
