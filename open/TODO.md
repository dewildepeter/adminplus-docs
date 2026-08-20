# TODO — Openstaande punten uit docs/open

**Datum:** 18 augustus 2026
**Gebaseerd op:** [SIGNAL_MIGRATION_STATUS.md](SIGNAL_MIGRATION_STATUS.md), [COMPOSITION_PATTERN.md](COMPOSITION_PATTERN.md), [SIGNAL_MIGRATION_TEMPLATE.md](SIGNAL_MIGRATION_TEMPLATE.md)

## Stap 0 — Status-doc opschonen (~5 min)

- [x] In [SIGNAL_MIGRATION_STATUS.md](SIGNAL_MIGRATION_STATUS.md) punt "2. Base Components Refactoring" markeren als ✅ voltooid — `BaseReportComponent`/`BaseDetailComponent` bestaan niet meer in `frontend/src/` (geverifieerd via grep, 0 hits).
- [x] In [SIGNAL_MIGRATION_STATUS.md](SIGNAL_MIGRATION_STATUS.md) punt "4. Router Events" markeren als ✅ voltooid — enige overgebleven plek (`nav.component.ts`) gebruikt al het `navigationTrigger`-signal-patroon.

## Stap 1 — Form `valueChanges.subscribe()` → `toSignal()` + `effect()` (Prioriteit Medium, ~2-4u)

Patroon (zie [SIGNAL_MIGRATION_TEMPLATE.md](SIGNAL_MIGRATION_TEMPLATE.md)):

```typescript
readonly formChanges = toSignal(this.thisForm.valueChanges);
constructor() {
  effect(() => {
    if (this.formChanges()) {
      this.displayMessage.set(this.genericValidator.processMessages(this.thisForm));
    }
  });
}
```

**Generieke validatie-pattern** (`thisForm.valueChanges.subscribe(...)`):

- [x] `frontend/src/app/features/admin/components/accounts/account-form/account-form.component.ts`
- [x] `frontend/src/app/features/registration/components/documenten/document-detail/document-detail.component.ts`
- [x] `frontend/src/app/features/settings/components/administraties/administratie-detail/administratie-detail.component.ts`
- [x] `frontend/src/app/features/settings/components/banken/bank-detail/bank-detail.component.ts`
- [x] `frontend/src/app/features/settings/components/dagboeken/dagboek-detail/dagboek-detail.component.ts`
- [x] `frontend/src/app/features/settings/components/kostenplaatsen/kostenplaats-detail/kostenplaats-detail.component.ts`
- [x] `frontend/src/app/features/settings/components/rubrieken/rubriek-detail/rubriek-detail.component.ts`
- [x] `frontend/src/app/features/settings/components/soorten/soort-detail/soort-detail.component.ts`

**Veld-specifieke conditionele subscribes:**

- [x] `frontend/src/app/features/planning/components/inkomsten/inkomst-detail/inkomst-detail.component.ts`
- [x] `frontend/src/app/features/planning/components/uitgaven/uitgave-detail/uitgave-detail.component.ts`
- [x] `frontend/src/app/features/planning/components/vaststaand/vast-inkomsten-detail/vast-inkomsten-detail.component.ts`
- [x] `frontend/src/app/auth/components/reset/reset.component.ts`

**Verificatie na elke groep:**

- [x] `tsc --noEmit`
- [x] `ng build --configuration production`
- [x] `npm run lint`
- [ ] `npm test` (lokaal door gebruiker — Karma draait niet in de sandbox)

## Stap 2 — Data-fetching `.subscribe()` (Prioriteit Laag)

- [ ] Geen actie — bewust niet migreren naar signals, huidige aanpak werkt prima (besluit uit [SIGNAL_MIGRATION_STATUS.md](SIGNAL_MIGRATION_STATUS.md)).

## Stap 3 — Zoneless change detection (grote vervolgstap, apart traject)

Zie [ZONELESS_MIGRATION.md](../backlog/ZONELESS_MIGRATION.md) voor het volledige verslag.

- [x] Audit (setTimeout/NgZone/ChangeDetectorRef-scan) — geen risicopunten gevonden, eerdere signal-/OnPush-migraties dekten dit al af.
- [x] Bootstrap-config — `provideZonelessChangeDetection()` toegevoegd aan `AppModule.providers`, `"zone.js"` uit de build-polyfills gehaald. Geverifieerd via `tsc`, `ng build --configuration production` (polyfills-bundle 36.29 kB → 494 bytes) en `npm run lint`.
- [ ] Tests — `zone.js/testing` blijft bewust nog in `test.ts`/`package.json` staan; zoneless `TestBed`-tests vereisen `provideZonelessChangeDetection()` per spec-bestand (tientallen bestanden), dit is een aparte sessie met de gebruiker die `npm test` lokaal kan draaien.
- [ ] Smoke-test (handmatig, door gebruiker) — login/token-refresh, scenario's herberekenen, vaststaand overzicht, Material dialogs/overlays, grafieken. Zie checklist in [ZONELESS_MIGRATION.md](../backlog/ZONELESS_MIGRATION.md).
