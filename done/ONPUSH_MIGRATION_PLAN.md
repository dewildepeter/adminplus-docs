# OnPush Migration Plan (Angular 22)

**Created:** 18 augustus 2026
**Status:** ✅ Fase 1 (triage), Fase 2 (Groep A), Fase 3 (Groep B) en Fase 4 (Groep C) voltooid — alle 51 bestanden zijn `Eager`-vrij. Fase 5 is optioneel/backlog. Fase 6 (build/lint/tsc-verificatie + documentatie) is uitgevoerd; `npm test` is lokaal door de gebruiker gedraaid en alle tests slagen.
**Gerelateerd:** [ANGULAR_22_UPDATE.md](./ANGULAR_22_UPDATE.md), [SIGNAL_MIGRATION_STATUS.md](../open/SIGNAL_MIGRATION_STATUS.md), [SIGNAL_MIGRATION_TEMPLATE.md](../open/SIGNAL_MIGRATION_TEMPLATE.md)

## Achtergrond: waarom `ChangeDetectionStrategy.Eager` bestaat

Angular 22 heeft de impliciete default change detection strategie omgedraaid. Uit de type-declaraties (`node_modules/@angular/core/types/_debug_node-chunk.d.ts`):

```ts
declare enum ChangeDetectionStrategy {
  /** Use the `CheckOnce` strategy... NOTE: OnPush is enabled by default. */
  OnPush = 0,
  /** the component is checked eagerly when the change detection traversal
   *  reaches it, rather than only checking under certain circumstances
   *  (e.g. markForCheck, a signal in the template changed, etc). */
  Eager = 1,
  /** @deprecated Use `Eager` instead. */
  Default = 1,
}
```

- **`OnPush` is nu de impliciete default** — dit was vroeger "CheckAlways" (`Default`).
- **`Eager` is de oude "CheckAlways"-strategie**, nu expliciet benoemd en niet meer de default.
- De `ng update` codemod heeft `changeDetection: ChangeDetectionStrategy.Eager` toegevoegd aan **51 componenten** waarvan het niet met zekerheid kon vaststellen dat ze veilig zijn onder `OnPush`, puur om het bestaande runtime-gedrag te behouden — niet omdat deze componenten het architecturaal nodig hebben.

Doel van deze migratie: per component vaststellen dat het veilig is onder `OnPush`, de `Eager`-override verwijderen, en zo profiteren van Angular 22's nieuwe default (betere performance, minder onnodige change detection cycli).

## Belangrijk inzicht: wat "OnPush-veilig" echt betekent

OnPush rendert de **volledige component-template opnieuw** zodra **één** signal die in die template gelezen wordt verandert — niet alleen de specifieke binding die aan dat signal hangt. Dat betekent:

- Een `.subscribe()`-callback hoeft niet élk veld naar een signal te converteren; het is genoeg als **één** signal die in de template gelezen wordt (bv. `isLoading.set(false)`) in diezelfde callback wordt geschreven. Alle plain-property bindings in die template worden in diezelfde re-render meegenomen.
- **`@Input()`/`@Output()` decorators blokkeren OnPush niet.** Angular markeert een OnPush component altijd als dirty wanneer een parent een nieuwe `@Input()`-referentie doorgeeft, ongeacht of het een decorator of de signal-API (`input()`) is. Conversie naar `input()`/`output()` is dus **optionele modernisering, geen vereiste** voor deze migratie.
- **Reactive Forms / `ngModel` blokkeren OnPush niet.** DOM-events die binnen de component-template plaatsvinden (zoals `(input)`, `(ngModelChange)`) triggeren altijd een lokale check, ook onder OnPush.
- Dit sluit aan bij de bestaande aanbeveling in [SIGNAL_MIGRATION_STATUS.md](../open/SIGNAL_MIGRATION_STATUS.md): "Alle `.subscribe()` calls vervangen" is expliciet **niet** aanbevolen. Deze migratie vereist dat dus ook niet.

## Audit van de 51 gemarkeerde componenten

| Patroon                                    | Aantal                    | Impact op OnPush                             |
| ------------------------------------------ | ------------------------- | -------------------------------------------- |
| Gebruikt al `signal()` voor state          | 32/51                     | ✅ grotendeels al veilig                     |
| Gebruikt `.subscribe()` (async data fetch) | 43/51                     | ⚠️ heeft een signal-write nodig per callback |
| Legacy `@Input()` decorator                | 17/51                     | ✅ blokkeert niet                            |
| Legacy `@Output()` EventEmitter            | 16/51                     | ✅ blokkeert niet                            |
| `FormGroup`/`FormControl`                  | 18/51                     | ✅ laag risico                               |
| `ngModel` two-way binding                  | 13/51                     | ✅ laag risico                               |
| Handmatige `ChangeDetectorRef`             | 1/51 (`scenario-compare`) | ⚠️ onderzoeken, waarschijnlijk verwijderbaar |
| `\| async` pipe in template                | 0/51                      | n.v.t.                                       |

## Gefaseerd plan

### Fase 1 — Triage (laag risico, mechanisch)

Audit elk van de 51 bestanden: voor iedere `.subscribe()`-callback controleren of er minstens één `signal.set()`/`.update()` call gebeurt die ook in de template van dat component gelezen wordt. Belangrijke nuance ontdekt tijdens de triage: veel list/detail componenten gebruiken de composable state-services uit [COMPOSITION_PATTERN.md](../open/COMPOSITION_PATTERN.md) (`LoadingStateService`, `ModalStateService`, `HistoryStateService`) — methoden als `loading.stopLoading()`, `modal.open()` en `history.toggle()` schrijven _intern_ naar een signal, ook al bevat de call site zelf geen `.set(`/`.update(`. Dit telt dus ook als "veilig".

Verdeel in:

- **Groep A — al veilig**: geen `.subscribe()`, of elk async-pad raakt al (direct of via een state-service) een signal die in de template gelezen wordt.
- **Groep B — kleine aanpassing nodig**: `.subscribe()` muteert een plain veld zonder dat iets (direct of indirect) het component dirty maakt.
- **Groep C — speciaal geval**: `scenario-compare.component.ts`.

**Status: ✅ Fase 1 uitgevoerd (18 augustus 2026)** — resultaat via een script dat elke `.subscribe()`-callback analyseert op directe signal-writes én bekende signal-schrijvende methoden van de composable state-services, met steekproefsgewijze handmatige verificatie (`soort-list.component.ts`, `login.component.ts`).

**Resultaat: Groep A = 34, Groep B = 16, Groep C = 1 (som = 51).**

Groep B is verder onder te verdelen naar aanpak:

- **B1 — fundamentele conversie nodig (2 bestanden):** `login.component.ts` en `reset.component.ts` zijn nog `standalone: false` (NgModule-declared) en gebruiken helemaal geen signals — deze hebben eerst de volledige stappen uit [SIGNAL_MIGRATION_TEMPLATE.md](../open/SIGNAL_MIGRATION_TEMPLATE.md) nodig (standalone + signals) voordat `Eager` verwijderd kan worden.
- **B2 — gerichte fix (14 bestanden):** al standalone en grotendeels signal-based; hier hoeft alleen de specifieke `.subscribe()`-callback die een plain veld muteert een signal-touch te krijgen.

Zie de bijgewerkte appendix onderaan voor de volledige indeling per bestand.

### Fase 2 — Groep A converteren (bulk, laagste risico)

Voor elk bestand in Groep A:

1. Verwijder de `changeDetection: ChangeDetectionStrategy.Eager` regel (niet vervangen door een expliciete `OnPush` — sinds dit nu de impliciete default is, is het weglaten de idiomatische Angular 22 stijl).
2. Verwijder de nu ongebruikte `ChangeDetectionStrategy` import indien niet meer gebruikt.
3. Build + lint + bestaande spec-tests draaien.

**Status: ✅ Voltooid (18 augustus 2026).** Alle 34 Groep A-bestanden zijn bijgewerkt (scripted: `Eager`-regel verwijderd + ongebruikte `ChangeDetectionStrategy` import opgeschoond). Geverifieerd:

- `npx tsc --noEmit -p src/tsconfig.app.json` → geen fouten
- `ng build --configuration production` → succesvol, geen warnings
- `npm run lint` → geen fouten
- `git diff --stat` → exact 34 bestanden gewijzigd, 34 insertions/89 deletions, geen onverwachte bijeffecten

⚠️ Nog niet gedekt door deze verificatie: runtime/UI-gedrag (Karma-tests kunnen niet in deze sandbox draaien). Aanbevolen: lokaal `npm test` draaien en handmatig een paar geconverteerde schermen doorlopen voor de zekerheid.

### Fase 3 — Groep B converteren

Per component:

1. Voeg de ontbrekende signal-write toe (of hergebruik een bestaande `isLoading`/`errorMessage` signal die al in dezelfde callback gezet wordt).
2. Verwijder de `Eager`-override.
3. Verifieer per component: build + bijbehorende `.spec.ts` + handmatige smoke-test in de browser — dit type bug ("data is veranderd maar UI update niet") is onzichtbaar voor `tsc`/lint/`ng build`.

**Status: ✅ Voltooid (18 augustus 2026).** Alle 16 Groep B-bestanden (B1 + B2) zijn handmatig gereviewd en bijgewerkt:

- **Groep B2 (14 bestanden)** — 3 hadden een echte ontbrekende signal-write in een async error-pad, gerepareerd door `loadingState.startLoading()`/`stopLoading(err)` toe te voegen: `account-list.component.ts`, `boeking-list.component.ts` (beide: `createObject`/`updateObject`/`deleteObject`), en `security-log-list.component.ts` (bleek een niet-signal `stats`-veld te zijn, omgezet naar `signal()`). De overige 11 bleken bij handmatige review al volledig signal-safe (vaak via `loadingState.startLoading()`/`stopLoading()` rond elke subscribe, of via directe signal-writes) — alleen `Eager` + ongebruikte import verwijderd: `inkomst-detail`, `uitgave-detail`, `vast-inkomsten-detail`, `boeking-detail`, `dagboektotaal`, `document-list`, `itemjaardetail`, `itemmaanddetail`, `jaartotaal`, `verrekening-totalen`, `verrekening`.
- **Groep B1 (2 bestanden, `login.component.ts` en `reset.component.ts`)** — beide `standalone: false` NgModule-componenten zonder signals. De volledige standalone-conversie is bewust **niet** uitgevoerd (buiten scope, zie Fase 5); in plaats daarvan zijn alleen de plain fields die in async `.subscribe()`-callbacks gezet werden zonder ander signal-contact omgezet naar signals: `error`/`isSubmitted` (login), `componentActive`/`errorMessage` (reset). Templates en `login.component.spec.ts` zijn meegewerkt.
- **Belangrijke terugkerende bevinding:** de automatische Fase 1-heuristiek gaf zowel valse positieven (FormGroup `valueChanges.subscribe()` is altijd DOM-getriggerd en dus veilig) als valse negatieven (variabelenaam-afhankelijke regex miste `loadingState`/`loadingStateService`-instanties die wél correct signals aanraken) — de handmatige review per bestand was noodzakelijk en betrouwbaarder.

### Fase 4 — Groep C opschonen

`scenario-compare.component.ts`: onderzoek of de handmatige `cdr.detectChanges()` + `setTimeout` workaround (bedoeld om `ExpressionChangedAfterItHasBeenCheckedError` te vermijden) nog nodig is zodra vertrouwd wordt op signal-writes om change detection te plannen. Waarschijnlijk verwijderbaar. Extra zorgvuldig handmatig testen.

**Status: ✅ Voltooid (18 augustus 2026), incl. opschoning van de workaround.** De `Eager`-override en de nu ongebruikte `ChangeDetectionStrategy`-import zijn verwezen. **Update:** de `cdr.detectChanges()` + `setTimeout`-workaround is alsnog verwijderd — de signal-writes (`comparison1.set(...)`, `comparison2.set(...)`, `isLoading.set(false)`) gebeuren nu direct in de `next`-callback, en ook de `ChangeDetectorRef`-injectie/import zijn weggehaald. Geverifieerd via `tsc --noEmit`, `ng build --configuration production` en `npm run lint` (alle drie schoon); er is geen `scenario-compare.component.spec.ts` om automatisch te testen. ✅ **Handmatige smoke-test uitgevoerd:** het scherm "Scenario's vergelijken" is getest met twee scenario's, geen `ExpressionChangedAfterItHasBeenCheckedError` of stale-UI-gedrag waargenomen. De workaround-verwijdering is hiermee volledig bevestigd.

### Fase 5 — Optionele modernisering (backlog, niet vereist)

`@Input()`/`@Output()` → `input()`/`output()`, `FormGroup.valueChanges` → `toSignal()`. Sluit aan bij de bestaande "optioneel, geen haast"-houding in [SIGNAL_MIGRATION_STATUS.md](../open/SIGNAL_MIGRATION_STATUS.md). Niet nodig voor deze OnPush-migratie.

### Fase 6 — Verificatie & documentatie

- Volledige `ng build --configuration production` + `npm run lint`. ✅
- `npm test` lokaal laten draaien door de gebruiker (Karma/ChromeHeadless kan niet in deze sandbox-omgeving draaien). ✅ Alle tests slagen.
- Update [SIGNAL_MIGRATION_STATUS.md](../open/SIGNAL_MIGRATION_STATUS.md) met een nieuwe "Fase 4 — OnPush by default (Angular 22)" sectie. ✅
- Update `/memories/repo/fialibra-frontend.md` met de `Eager`/`OnPush` bevinding. ✅

**Status: ✅ Volledig afgerond (18 augustus 2026).**

## Appendix: alle 51 bestanden, ingedeeld per groep (Fase 1 resultaat)

### Groep A — al veilig, alleen `Eager` verwijderen (34)

```
app/app.component.ts
app/auth/components/logout/logout.component.ts
app/core/components/layout/nav.component.ts
app/features/admin/components/accounts/account-form/account-form.component.ts
app/features/planning/components/inkomsten/inkomst-list/inkomst-list.component.ts
app/features/planning/components/projectie/projectie-overzicht/projectie-overzicht.component.ts
app/features/planning/components/scenarios/scenario-detail/scenario-detail.component.ts
app/features/planning/components/scenarios/scenario-list/scenario-list.component.ts
app/features/planning/components/uitgaven/uitgave-list/uitgave-list.component.ts
app/features/planning/components/vaststaand/vast-inkomsten-list/vast-inkomsten-list.component.ts
app/features/planning/components/vaststaand/vast-uitgaven-detail/vast-uitgaven-detail.component.ts
app/features/planning/components/vaststaand/vast-uitgaven-list/vast-uitgaven-list.component.ts
app/features/planning/components/vaststaand/vast-vermogen-detail/vast-vermogen-detail.component.ts
app/features/planning/components/vaststaand/vast-vermogen-list/vast-vermogen-list.component.ts
app/features/planning/components/vaststaand/vaststaand-overzicht/vaststaand-overzicht.component.ts
app/features/planning/components/vermogen/vermogen-detail/vermogen-detail.component.ts
app/features/planning/components/vermogen/vermogen-list/vermogen-list.component.ts
app/features/registration/components/documenten/document-detail/document-detail.component.ts
app/features/registration/components/documenten/document-view/document-view.component.ts
app/features/reports/components/itemtotalen/itemtotaal/itemtotaal.component.ts
app/features/settings/components/administraties/administratie-detail/administratie-detail.component.ts
app/features/settings/components/administraties/administratie-list/administratie-list.component.ts
app/features/settings/components/banken/bank-detail/bank-detail.component.ts
app/features/settings/components/banken/bank-list/bank-list.component.ts
app/features/settings/components/dagboeken/dagboek-detail/dagboek-detail.component.ts
app/features/settings/components/dagboeken/dagboek-list/dagboek-list.component.ts
app/features/settings/components/kostenplaatsen/kostenplaats-detail/kostenplaats-detail.component.ts
app/features/settings/components/kostenplaatsen/kostenplaats-list/kostenplaats-list.component.ts
app/features/settings/components/rubrieken/rubriek-detail/rubriek-detail.component.ts
app/features/settings/components/rubrieken/rubriek-list/rubriek-list.component.ts
app/features/settings/components/soorten/soort-detail/soort-detail.component.ts
app/features/settings/components/soorten/soort-list/soort-list.component.ts
app/shared/components/dagboek-tabs/dagboek-tabs.component.ts
app/shared/components/error-message/error-message.component.ts
```

### Groep B1 — fundamentele conversie nodig (nog niet standalone / geen signals) (2)

```
app/auth/components/login/login.component.ts
app/auth/components/reset/reset.component.ts
```

### Groep B2 — gerichte fix: ontbrekende signal-touch in specifieke `.subscribe()` (14)

```
app/features/admin/components/accounts/account-list/account-list.component.ts
app/features/admin/components/security-logs/security-log-list/security-log-list.component.ts
app/features/planning/components/inkomsten/inkomst-detail/inkomst-detail.component.ts
app/features/planning/components/uitgaven/uitgave-detail/uitgave-detail.component.ts
app/features/planning/components/vaststaand/vast-inkomsten-detail/vast-inkomsten-detail.component.ts
app/features/registration/components/boekingen/boeking-detail/boeking-detail.component.ts
app/features/registration/components/boekingen/boeking-list/boeking-list.component.ts
app/features/registration/components/documenten/document-list/document-list.component.ts
app/features/reports/components/dagboektotalen/dagboektotaal/dagboektotaal.component.ts
app/features/reports/components/itemdetails/itemjaardetail/itemjaardetail.component.ts
app/features/reports/components/itemdetails/itemmaanddetail/itemmaanddetail.component.ts
app/features/reports/components/jaartotalen/jaartotaal/jaartotaal.component.ts
app/features/reports/components/verrekening/verrekening-totalen/verrekening-totalen.component.ts
app/features/reports/components/verrekening/verrekening/verrekening.component.ts
```

### Groep C — speciaal geval (1)

```
app/features/planning/components/scenarios/scenario-compare/scenario-compare.component.ts
```
