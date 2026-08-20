# Zoneless Change Detection (backlog)

**Status:** 🟡 Deels voltooid (20 augustus 2026) — productie-bootstrap draait zoneless; test-infrastructuur draait nog op `zone.js` (bewust, zie onderaan).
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

## Bewust nog niet gedaan: test-infrastructuur

`src/test.ts` importeert nog `zone.js/testing` en `angular.json`'s **test**-target polyfills bevat nog `"zone.js"`; `package.json` behoudt de `zone.js`-dependency. Reden om dit nu niet aan te pakken:

- Zoneless `TestBed`-tests vereisen `provideZonelessChangeDetection()` in de `providers`-array van **elke individuele** `TestBed.configureTestingModule(...)`-call — dat raakt tientallen `.spec.ts`-bestanden, niet alleen `test.ts`.
- Karma/ChromeHeadless kan sowieso niet in deze sandbox-omgeving draaien (snap/apparmor-restrictie, zie repo-memory) — een wijziging van deze omvang kan hier niet per-bestand geverifieerd worden voordat die wordt vastgelegd.
- Een zoneless productie-app met zone.js-gebaseerde tests is een geldige, veelgebruikte tussenfase: `TestBed`'s `fixture.detectChanges()` triggert CD altijd handmatig ongeacht zone/zoneless, dus bestaande tests blijven werken zolang ze niet impliciet op automatische zone-detectie leunen.

**Vervolgstap (aparte sessie, met de gebruiker die lokaal `npm test` kan draaien):** `provideZonelessChangeDetection()` toevoegen per spec-bestand (of een gedeelde test-helper/`TestBed`-wrapper), dan `zone.js/testing` uit `test.ts` en `"zone.js"` uit de test-polyfills en `package.json` verwijderen, en de hele suite lokaal laten draaien om regressies te vinden.

## Nog te doen: handmatige smoke-test

De volgende schermen zijn **niet** geverifieerd door een build/lint/tsc-run (dat soort regressies — "UI update niet" — is daar onzichtbaar voor) en verdienen een korte handmatige controle door de gebruiker in de draaiende dev-omgeving:

1. Login + stilzwijgende token-refresh (laat de sessie een tijdje open staan, of verkort de refresh-drempel tijdelijk, en check dat uitloggen/redirect bij verlopen token nog steeds werkt).
2. Scenario's herberekenen (`scenario-list.component.ts`) — voortgangsbericht en foutmeldingen moeten nog steeds live bijwerken.
3. Vaststaand overzicht — laadindicator moet nog steeds verdwijnen na het laden.
4. Angular Material dialogs/overlays (CDK `_ngZone.run()` wordt een no-op onder zoneless) — positionering/openen/sluiten van modals controleren.
5. Grafieken (`chart.js`/`ng2-charts`) — check dat interactieve chart-updates nog steeds de rest van de UI verversen indien nodig.

Resultaten hier documenteren zodra uitgevoerd.

## Oorspronkelijke risicoanalyse (voor de audit hierboven, ter referentie)

- `angular.json` had `"polyfills": ["zone.js", "@angular/localize/init"]` in zowel de `build`- als `test`-configuratie (nu alleen nog in `test`).
- `package.json` had (en heeft nog) de `"zone.js": "^0.16.2"` dependency (nodig voor de test-target).
- `src/main.ts` bootstrapt via `platformBrowserDynamic().bootstrapModule(AppModule)` (klassieke NgModule-stijl, geen `bootstrapApplication()`/`app.config.ts`) — `provideZonelessChangeDetection()` is daarom in `AppModule.providers` gezet in plaats van in een `ApplicationConfig`.
- Angular Material/CDK-internals die nog `_ngZone.run()` aanroepen worden onder zoneless een no-op (`NoopNgZone`); dit zou geen probleem moeten geven maar staat op de handmatige smoke-test-lijst hierboven.
- Router-navigatie loopt via `RouterOutlet`'s eigen `markForCheck()`-aanroepen, zoneless-compatibel.
- `chart.js`/`ng2-charts` beheren hun eigen render-loop buiten Angular's CD om; zolang chart-events geen Angular-state direct muteren zonder signal-write, geeft dit geen probleem.
