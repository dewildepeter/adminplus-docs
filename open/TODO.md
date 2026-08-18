# TODO — Openstaande punten uit docs/open

**Datum:** 18 augustus 2026
**Gebaseerd op:** [SIGNAL_MIGRATION_STATUS.md](SIGNAL_MIGRATION_STATUS.md), [COMPOSITION_PATTERN.md](COMPOSITION_PATTERN.md), [SIGNAL_MIGRATION_TEMPLATE.md](SIGNAL_MIGRATION_TEMPLATE.md)

## Stap 0 — Status-doc opschonen (~5 min)

- [ ] In [SIGNAL_MIGRATION_STATUS.md](SIGNAL_MIGRATION_STATUS.md) punt "2. Base Components Refactoring" markeren als ✅ voltooid — `BaseReportComponent`/`BaseDetailComponent` bestaan niet meer in `frontend/src/` (geverifieerd via grep, 0 hits).
- [ ] In [SIGNAL_MIGRATION_STATUS.md](SIGNAL_MIGRATION_STATUS.md) punt "4. Router Events" markeren als ✅ voltooid — enige overgebleven plek (`nav.component.ts`) gebruikt al het `navigationTrigger`-signal-patroon.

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

- [ ] `frontend/src/app/features/admin/components/accounts/account-form/account-form.component.ts`
- [ ] `frontend/src/app/features/registration/components/documenten/document-detail/document-detail.component.ts`
- [ ] `frontend/src/app/features/settings/components/administraties/administratie-detail/administratie-detail.component.ts`
- [ ] `frontend/src/app/features/settings/components/banken/bank-detail/bank-detail.component.ts`
- [ ] `frontend/src/app/features/settings/components/dagboeken/dagboek-detail/dagboek-detail.component.ts`
- [ ] `frontend/src/app/features/settings/components/kostenplaatsen/kostenplaats-detail/kostenplaats-detail.component.ts`
- [ ] `frontend/src/app/features/settings/components/rubrieken/rubriek-detail/rubriek-detail.component.ts`
- [ ] `frontend/src/app/features/settings/components/soorten/soort-detail/soort-detail.component.ts`

**Veld-specifieke conditionele subscribes:**

- [ ] `frontend/src/app/features/planning/components/inkomsten/inkomst-detail/inkomst-detail.component.ts`
- [ ] `frontend/src/app/features/planning/components/uitgaven/uitgave-detail/uitgave-detail.component.ts`
- [ ] `frontend/src/app/features/planning/components/vaststaand/vast-inkomsten-detail/vast-inkomsten-detail.component.ts`
- [ ] `frontend/src/app/auth/components/reset/reset.component.ts`

**Verificatie na elke groep:**

- [ ] `tsc --noEmit`
- [ ] `ng build --configuration production`
- [ ] `npm run lint`
- [ ] `npm test` (lokaal door gebruiker — Karma draait niet in de sandbox)

## Stap 2 — Data-fetching `.subscribe()` (Prioriteit Laag)

- [ ] Geen actie — bewust niet migreren naar signals, huidige aanpak werkt prima (besluit uit [SIGNAL_MIGRATION_STATUS.md](SIGNAL_MIGRATION_STATUS.md)).

## Stap 3 — Zoneless change detection (grote vervolgstap, apart traject)

- [ ] Zie het al uitgewerkte gefaseerde plan in [ZONELESS_MIGRATION.md](../backlog/ZONELESS_MIGRATION.md) (audit → bootstrap-config → tests → smoke-test → documentatie). Nog niet gestart, vereist apart akkoord vanwege de grotere impact.
