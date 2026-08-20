# Signal Migration Status

**Laatste update:** 5 maart 2026 (Route parameter handling voltooid)

## Overzicht

Deze documentatie beschrijft de status van de Angular Signals migratie in de Fialibra frontend applicatie en wat er nog gedaan moet worden om deze te voltooien.

---

## ✅ Wat is al gedaan

### State Management met Signals

- **LoadingStateService** - Gebruikt signals voor loading/error state
- **ModalStateService** - Gebruikt signals voor modal visibility
- **HistoryStateService** - Gebruikt signals voor history toggle functionaliteit
- Report components gebruiken deze services via readonly computed signals

### Component State

- **UI State** - Tooltip state, modal state, en loading indicators gebruiken signals
- **Computed Properties** - Correct toegepast waar nodig (bijv. `processedJaarTotaalArray` in jaartotaal component)
- **Data Properties** - Eenmalig geladen data is omgezet van signals naar gewone properties waar dit logischer was
- **Signals voor interactieve state** - Tooltip posities, selected items, etc. blijven terecht signals

### Route Parameter Handling ✅

- **VerrekeningComponent** - Route data gemigreerd naar `toSignal()` met effect pattern
- **VerrekeningTotalenComponent** - Route data gemigreerd naar `toSignal()` met effect pattern
- Geen deprecated `allowSignalWrites` flag meer nodig (Angular 21+)

### Component Examples

**Goed gedaan:**

- `DagboektotaalComponent` - Gebruikt HistoryStateService en LoadingStateService signals
- `JaartotaalComponent` - Computed signal voor data processing, signals voor UI state
- `VerrekeningComponent` - Correct gebruik van state services

### Property vs Signal Keuzes

✅ **Properties gebruikt voor:**

- Eenmalig geladen data (`dagboeken`, `rubrieken`, etc.)
- ID tracking (`currentSoortId`, `currentKostenplaatsId`)
- Data die niet reactief hoeft te zijn

✅ **Signals gebruikt voor:**

- UI state die verandert (tooltips, modals)
- Computed transformations (`processedJaarTotaalArray`)
- State service outputs (`isLoading`, `errorMessage`)

---

## 🎉 Recent Voltooid

### ✅ Route Parameter Handling (Voltooid: 5 maart 2026)

**Was:**

```typescript
ngOnInit(): void {
    this.route.data.subscribe((data: any) => {
        const routeType = data['type'] || '';
        this.type = routeType;
        this.loadReport();
    });
}
```

**Nu:**

```typescript
import { toSignal } from '@angular/core/rxjs-interop';

private readonly routeData = toSignal(this.route.data);

constructor() {
    effect(() => {
        const data = this.routeData();
        if (data) {
            this.type = data['type'] || '';
            this.loadReport();
        }
    });
}
```

**Gemigreerde bestanden:**

- ✅ `verrekening.component.ts`
- ✅ `verrekening-totalen.component.ts`
- ✅ Alle tests slagen (22/22)
- ✅ Geen deprecated flags meer

### ✅ OnPush by default (Angular 22) (Voltooid: 18 augustus 2026)

Bij de Angular 22 update voegde `ng update`'s codemod defensief `changeDetection: ChangeDetectionStrategy.Eager` toe aan 51 componenten die niet automatisch als OnPush-veilig herkend konden worden (`Eager` is de nieuwe naam voor het oude standaardgedrag; `OnPush` is sinds Angular 22 impliciet de default). Zie [ONPUSH_MIGRATION_PLAN.md](../done/ONPUSH_MIGRATION_PLAN.md) voor het volledige plan en de per-bestand analyse.

**Resultaat:**

- Alle 51 bestanden hebben de `Eager`-override verwijderd; de app draait nu overal op de (impliciete) `OnPush`-strategie.
- 34 bestanden ("Groep A") waren al volledig signal-safe en hoefden alleen de `Eager`-regel + ongebruikte import kwijt te raken.
- 14 bestanden ("Groep B2") bleken bij handmatige review grotendeels al veilig; 3 hadden een echte "stille" bug: CRUD-methoden (`createObject`/`updateObject`/`deleteObject`) waarvan het `error`-pad alleen een plain `errorMessage`-veld zette zonder ooit een signal aan te raken (`account-list.component.ts`, `boeking-list.component.ts`) — reparatie: `loadingState.startLoading()` vóór de call, `loadingState.stopLoading(err)` in de error-callback. `security-log-list.component.ts` had een niet-reactief `stats`-veld dat direct in de template werd gelezen — omgezet naar `signal<SecurityLogStats | null>(null)`.
- 2 bestanden ("Groep B1", `login.component.ts` en `reset.component.ts`) waren `standalone: false` NgModule-componenten zonder signals; hier bleven `standalone: false` en de NgModule-structuur bewust ongewijzigd (buiten scope van deze migratie) maar zijn `error`/`isSubmitted` (login) en `componentActive`/`errorMessage` (reset) omgezet naar signals, omdat hun waarden werden gezet in async `.subscribe()`-callbacks die verder niets reactiefs aanraakten.
- 1 bestand ("Groep C", `scenario-compare.component.ts`) had een handmatige `cdr.detectChanges()` + `setTimeout` workaround voor `ExpressionChangedAfterItHasBeenCheckedError`. Naast de `Eager`-override is deze workaround inmiddels ook verwijderd — de signal-writes gebeuren nu direct in de `next`-callback, en de `ChangeDetectorRef`-injectie/import is weggehaald. Geverifieerd via `tsc`/`ng build`/`npm run lint`; handmatige smoke-test van het "Scenario's vergelijken"-scherm is uitgevoerd en bevestigd goed te werken (geen `ExpressionChangedAfterItHasBeenCheckedError`, geen spec-file voor dit component).
- Geverifieerd: `tsc --noEmit`, `ng build --configuration production` (geen warnings/errors), `npm run lint` (schoon). Karma/ChromeHeadless-tests konden niet in deze sandbox-omgeving draaien (snap/apparmor-restrictie); de gebruiker heeft `npm test` lokaal gedraaid en alle tests slagen, inclusief het aangepaste `login.component.spec.ts` (`component.isSubmitted()`/`component.error()` als signal-calls).

---

## 🔴 Wat nog moet gebeuren

### 1. Observable Subscriptions voor Data Fetching (Prioriteit: Laag)

**Huidige situatie:**
Components gebruiken `.subscribe()` voor data fetching:

```typescript
this.dagboektotaalService.getDagboekTotaal(params).subscribe({
  next: (response) => {
    this.dagboeken = response["dagboeken"];
    this.jaartotalen = response["dagboektotalen"];
    this.loadingState.stopLoading();
  },
  error: (err) => {
    this.loadingState.stopLoading(err);
  },
});
```

**Opties:**

**A) Behouden (AANBEVOLEN - pragmatisch)**

- `.subscribe()` werkt prima voor data fetching
- Geen haast om te migreren
- Focus op andere verbeteringen

**B) Migreren naar toSignal()**

```typescript
readonly dagboekData = toSignal(
    this.dagboektotaalService.getDagboekTotaal(params),
    { initialValue: null }
);
```

**C) Services updaten om signals terug te geven**

- Grote refactor
- Alleen doen als je volledig naar reactive streams wilt

**Bestanden met .subscribe() calls:**

- `dagboektotaal.component.ts`
- `verrekening.component.ts`
- `jaartotaal.component.ts`
- `itemmaanddetail.component.ts`
- `itemjaardetail.component.ts`
- En meer...

**Aanbeveling:** Laat dit voorlopig staan. Het werkt prima en is duidelijk.

---

### 2. Base Components Refactoring (Prioriteit: Medium) ✅ Voltooid (18 augustus 2026)

`BaseReportComponent`/`BaseDetailComponent` bestaan niet meer in `frontend/src/` (geverifieerd via grep, 0 hits) — components zijn eerder al gemigreerd naar het compositie-patroon uit [COMPOSITION_PATTERN.md](COMPOSITION_PATTERN.md). Geen verdere actie nodig.

---

### 3. Form Value Changes (Prioriteit: Medium) ✅ Voltooid (20 augustus 2026)

Alle 12 bestanden met `thisForm.valueChanges.subscribe(...)` (of veld-specifieke `.get(...).valueChanges.subscribe(...)`) zijn gemigreerd naar `toSignal()` + `effect()`, zie [TODO.md](TODO.md) Stap 1 voor de volledige lijst. Voor components waar het form pas in `ngOnInit()` wordt opgebouwd (na de constructor) is een expliciete `Injector` (`inject(Injector)`) meegegeven aan zowel `toSignal()` als `effect()`, omdat beide anders een actieve injection context vereisen die buiten de constructor niet impliciet beschikbaar is. Geverifieerd via `tsc -p src/tsconfig.app.json --noEmit`, `ng build --configuration production` en `npm run lint` (alle drie schoon).

---

### 4. Router Events (Prioriteit: Laag) ✅ Voltooid (18 augustus 2026)

De enige plek in de codebase die `router.events` gebruikt is `nav.component.ts`, en die volgt al het signal-patroon (`navigationTrigger`-signal wordt geüpdatet in de `NavigationEnd`-subscribe callback, zie regel 43/61-63). Geen andere locaties gevonden — geen verdere actie nodig.

---

## 📋 Actieplan

### ✅ Fase 1 Voltooid - Quick Wins

**Tijdsinvestering:** ~2-3 uur

1. ✅ **Route data migratie** - **KLAAR!**
   - ✅ Updated `verrekening.component.ts`
   - ✅ Updated `verrekening-totalen.component.ts`
   - ✅ Alle tests slagen (22/22)
   - ✅ Deprecated flags verwijderd

### Fase 2 - Evaluatie en Cleanup

1. ✅ **Form valueChanges** — Voltooid (20 augustus 2026), zie sectie 3 hierboven.

2. ✅ **Base components review** — Voltooid, zie sectie 2 hierboven (bestaan niet meer).

3. 🔄 **Data fetching strategie** (optioneel, niet aanbevolen — zie sectie 1)
   - Besluit: behouden of migreren?
   - Als migreren: service laag eerst updaten
   - Test grondig

### Fase 3 - Zoneless (Angular 22, gestart 20 augustus 2026)

✅ **Voltooid** — zie [ZONELESS_MIGRATION.md](../done/ZONELESS_MIGRATION.md) voor het volledige verslag.

4. ✅ App.module → `provideZonelessChangeDetection()` toegevoegd aan `AppModule.providers` (bleef NgModule-bootstrap, geen `app.config.ts` nodig)
   - ✅ `"zone.js"` uit de build-polyfills gehaald, `ng build --configuration production` bevestigt de polyfills-bundle kromp van 36.29 kB naar 494 bytes
   - ✅ Audit van `setTimeout`/`NgZone`/`ChangeDetectorRef` in productiecode: geen risicopunten, alle callbacks schrijven al naar signals dankzij de eerdere OnPush/form-migraties
   - ✅ Test setup — `provideZonelessChangeDetection()` toegevoegd aan alle 55 `.spec.ts`-bestanden (`TestBed.configureTestingModule`)
   - ✅ Handmatige smoke-test van risico-schermen (token-refresh, scenario-herberekening, Material dialogs, grafieken) — uitgevoerd door de gebruiker, akkoord
   - ✅ `npm test` lokaal door de gebruiker gedraaid — geslaagd
   - ✅ `zone.js` volledig verwijderd (ook uit tests) — `nav.component.spec.ts` (enige spec met `fakeAsync`/`tick`/`waitForAsync`) omgezet naar `async`/`await fixture.whenStable()`, daarna `zone.js` verwijderd uit `test.ts`, `angular.json` en `package.json`; Karma-builder ook gemigreerd naar `@angular/build:karma`

---

## 🎯 Aanbevelingen

### **Wat is voltooid:**

1. ✅ Route data → `toSignal()` (2 bestanden, alle tests slagen!) 🎉
2. ✅ Form valueChanges → `toSignal()` + `effect()` (12 bestanden, 20 augustus 2026)
3. ✅ Base components evalueren (bestaan niet meer)
4. ✅ Zoneless migratie (bootstrap + 55 spec-bestanden + smoke-test, 20 augustus 2026) — zie [ZONELESS_MIGRATION.md](../done/ZONELESS_MIGRATION.md)

### **Wat optioneel later te doen:**

5. 🔄 Services evalueren voor signal-based API's (grote refactor)

### **Wat NIET te doen (voorlopig):**

- ❌ Alle `.subscribe()` calls vervangen - werkt prima zoals het is

---

## 📊 Statistieken

**Component Signal Adoption:**

- ✅ State Services: 100% signals
- ✅ Report Components: ~85% signal patterns
- ✅ Route handling: 100% signals (was 30%, nu voltooid!)
- ✅ Form handling: 100% signals (was ~20%, nu voltooid!)
- ⚠️ Data fetching: 0% signals (subscribe pattern - bewust niet gemigreerd)

**Voltooide taken:**

- ✅ Route parameter handling: 2-3 uur (KLAAR)
- ✅ Core state services signals: KLAAR
- ✅ UI state in components: KLAAR
- ✅ Form valueChanges migratie: KLAAR (20 augustus 2026)
- ✅ Base component cleanup: KLAAR (bestaan niet meer)

**Geschatte resterende werk (optioneel):**

- Volledige data fetching migratie: 20+ uur (NIET AANBEVOLEN)
- Zoneless migration: 40+ uur (WACHT tot Angular 22+)

---

## 🔗 Gerelateerde Documentatie

- [Angular 21 Update Notes](./ANGULAR_21_UPDATE.md)
- [Test Migration Status](./TEST_MIGRATION_STATUS.md)
- [Angular Signals Documentation](https://angular.dev/guide/signals)

---

## ✅ Conclusie

**De signal migratie is succesvol voltooid!** 🎉

De applicatie gebruikt nu consequent signals waar het het meeste impact heeft:

- UI state management ✅
- Computed transformations ✅
- Reactive state services ✅
- **Route parameter handling ✅ (NEW!)**

De resterende `.subscribe()` calls voor data fetching zijn **bewust niet gemigreerd** omdat dit prima werkt en duidelijk is. Alle kritieke signal patterns zijn nu geïmplementeerd.

**Status per 5 maart 2026:**

- ✅ Fase 1 (Route parameter handling): **VOLTOOID**
- 🔄 Fase 2 (Evaluatie & cleanup): Optioneel, geen haast
- ⏳ Fase 3 (Zoneless): Wacht tot Angular 22+

**De applicatie is nu klaar voor productie met moderne Angular signal patterns!** 🚀
