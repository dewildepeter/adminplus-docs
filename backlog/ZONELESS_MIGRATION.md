# Zoneless Change Detection (backlog)

**Status:** 📋 Backlog — niet gestart. Geen harde noodzaak, wel een logische vervolgstap na de OnPush-migratie.
**Gerelateerd:** [ONPUSH_MIGRATION_PLAN.md](../done/ONPUSH_MIGRATION_PLAN.md), [SIGNAL_MIGRATION_STATUS.md](../open/SIGNAL_MIGRATION_STATUS.md)

## Waarom dit nu relevant is

Na de OnPush/`Eager`-migratie (18 augustus 2026, zie [ONPUSH_MIGRATION_PLAN.md](../done/ONPUSH_MIGRATION_PLAN.md)) schrijft vrijwel elk async data-pad (`.subscribe()`-callback) al naar minstens één signal die in de template gelezen wordt. Dat is precies het mechanisme waarop Angular's zoneless change detection leunt (`provideZonelessChangeDetection()`): CD wordt gepland door signal-writes, `markForCheck()`, de `async` pipe en component-eigen event listeners — niet door Zone.js' patches op `setTimeout`/`Promise`/DOM-events. De app staat er dus beter voor dan gemiddeld om dit te doen, maar het is nog niet gedaan.

## Huidige staat

- `angular.json` → `"polyfills": ["zone.js", "@angular/localize/init"]` in zowel de `build`- als (vermoedelijk) `test`-configuratie.
- `package.json` → `"zone.js": "^0.16.2"` dependency.
- `src/test.ts` → `import 'zone.js/testing';`.
- `src/main.ts` → bootstrapt via `platformBrowserDynamic().bootstrapModule(AppModule)` (klassieke NgModule-stijl, geen `bootstrapApplication()` met een `ApplicationConfig`/`app.config.ts`).
- Geen `provideZonelessChangeDetection()` of `NgZone`-gerelateerde configuratie aanwezig.

## Bekende risicopunten (gevonden tijdens een korte scan, nog niet geverifieerd)

1. **`auth.service.ts`** — `scheduleDelayedRefresh()` gebruikt een kale `setTimeout(...)` om `refreshToken().subscribe(...)` te triggeren. Moet gecontroleerd worden of het resultaat van deze refresh ooit een signal/template raakt (bv. ingelogde status, token-vervaldatum in de UI) — zo ja, dan moet die state expliciet naar een signal.
2. **`scenario-compare.component.ts`** — de `setTimeout` + handmatige `cdr.detectChanges()` workaround (voor `ExpressionChangedAfterItHasBeenCheckedError`) moet opnieuw beoordeeld worden. De `signal.set()`-calls binnen dezelfde callback plannen zelf al een CD-cyclus onder zoneless, dus `detectChanges()` is dan vermoedelijk overbodig (maar onschadelijk om te laten staan).
3. **`scenario-list.component.ts`** (2x) en **`vaststaand-overzicht.component.ts`** (1x) gebruiken ook `setTimeout(...)` — nog niet geaudit of hun callbacks een signal raken.
4. **NgModule-bootstrap** — `provideZonelessChangeDetection()` moet toegevoegd worden aan `AppModule`'s `providers`, niet aan een `app.config.ts` (die bestaat niet in dit project).
5. **Karma/`test.ts`** — moet omgezet worden naar een zoneless test-setup (`provideZonelessChangeDetection()` in de `TestBed`-configuratie i.p.v. `zone.js/testing` importeren). Let op: Karma/ChromeHeadless kan sowieso niet in de huidige sandbox-omgeving draaien (zie repo-memory) — dit moet lokaal door de gebruiker geverifieerd worden.
6. **Angular Material/CDK** — sommige CDK-internals roepen nog `_ngZone.run()` aan; dit wordt een no-op onder zoneless (`NoopNgZone`) en zou geen probleem moeten zijn, maar overlay/dialog-positionering, drag-drop en dergelijke interactieve CDK-features verdienen een handmatige smoke-test.
7. **Router** — navigatie-getriggerde change detection loopt via `RouterOutlet`'s eigen `markForCheck()`-aanroepen, dit zou zoneless-compatibel moeten zijn, maar nog niet expliciet getest.
8. **Derde partijen** (`chart.js`/`ng2-charts`) — beheren hun eigen render-loop buiten Angular's CD om; zolang chart-events geen Angular-signal/state direct muteren zonder `markForCheck()`/signal-write, zou dit geen probleem moeten geven. Nog niet geverifieerd.

## Voorgestelde aanpak (gefaseerd, naar analogie van de OnPush-migratie)

1. **Audit**: grep op `setTimeout`/`setInterval`/`addEventListener`/raw `Promise` buiten Angular's eigen event-binding, en controleer per treffer of het resultaat een signal/`markForCheck()` raakt.
2. **Bootstrap**: voeg `provideZonelessChangeDetection()` toe aan `AppModule.providers`, verwijder `"zone.js"` uit `angular.json`'s `polyfills` (build + test config) en uit `package.json`.
3. **Tests**: vervang `zone.js/testing` in `test.ts` door de juiste zoneless `TestBed`-configuratie; laat de gebruiker `npm test` lokaal draaien (kan niet in deze sandbox).
4. **Smoke-test**: handmatig de belangrijkste schermen doorlopen (login/token-refresh, scenario-compare, scenario-list, vaststaand-overzicht, Material dialogs/overlays, charts) — dit type regressie ("UI update niet") is onzichtbaar voor `tsc`/`ng build`/lint.
5. **Documentatie**: resultaten vastleggen in dit bestand en in [SIGNAL_MIGRATION_STATUS.md](../open/SIGNAL_MIGRATION_STATUS.md) zodra uitgevoerd.

## Niet nu gedaan omdat

Dit is een cross-cutting wijziging (bootstrap + test-infrastructuur + een aantal specifieke call sites) met een grotere blast radius dan de per-component OnPush-migratie, en verdient een eigen expliciet akkoord en aparte verificatieronde in plaats van "en passant" meegenomen te worden.
