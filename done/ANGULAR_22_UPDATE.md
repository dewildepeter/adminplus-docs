# Angular 22 Update Report

**Date:** August 13, 2026
**Project:** Fialibra Frontend
**Previous Version:** Angular 21.2.19
**Updated Version:** Angular 22.1.1 (Material/CDK 22.1.2)

## Overview

This document summarizes the Angular 22 update, including all Angular and Material dependency updates, the automated migrations applied, the manual fixes required to keep the build/lint/compile green, and the verification steps performed.

## Angular Framework Updates

| Package                           | Previous Version | Updated Version |
| --------------------------------- | ---------------- | --------------- |
| @angular/animations               | 21.1.5           | 22.1.1          |
| @angular/cdk                      | 21.1.5           | 22.1.2          |
| @angular/cli                      | 21.1.4           | 22.1.3          |
| @angular/common                   | 21.1.5           | 22.1.1          |
| @angular/compiler                 | 21.1.5           | 22.1.1          |
| @angular/core                     | 21.1.5           | 22.1.1          |
| @angular/forms                    | 21.1.5           | 22.1.1          |
| @angular/localize                 | 21.1.5           | 22.1.1          |
| @angular/material                 | 21.1.5           | 22.1.2          |
| @angular/material-moment-adapter  | 21.1.5           | 22.1.2          |
| @angular/platform-browser         | 21.1.5           | 22.1.1          |
| @angular/platform-browser-dynamic | 21.1.5           | 22.1.1          |
| @angular/router                   | 21.1.5           | 22.1.1          |
| @angular/service-worker           | 21.1.5           | 22.1.1          |

## Development Dependencies Updates

| Package                       | Previous Version | Updated Version |
| ----------------------------- | ---------------- | --------------- |
| @angular-devkit/build-angular | 21.1.4           | 22.1.3          |
| @angular/compiler-cli         | 21.1.5           | 22.1.1          |
| @angular/language-service     | 21.1.5           | 22.1.1          |
| typescript                    | ~5.9.3           | ~6.0.3          |
| istanbul-lib-instrument       | not installed    | ^6.0.3 (added)  |

## Version Number Update

- **File:** `package.json`
- **Change:** Updated version string from `12.2 F21.1.5` to `12.2 F22.1.1`
- **Reason:** Reflects the new Angular core version in the project version tag

## Migration Process

The update was performed using Angular CLI's automated update tooling:

```bash
npx ng update @angular/cli@22 @angular/core@22
npx ng update @angular/material@22 @angular/cdk@22 --allow-dirty
```

### Automated migrations applied by `ng update`

- **`@angular/cli`**
  - Added `istanbul-lib-instrument` to `devDependencies` (required for Karma coverage)
  - Flagged `trustProxyHeaders` guidance for `AngularNodeAppEngine`/`AngularAppEngine` (no change needed, SSR not used)
- **`@angular/core`**
  - Added `ChangeDetectionStrategy.Eager` to all components not using signals-based change detection (51 files)
  - Added `withXhr()` to `provideHttpClient()` calls that rely on `HttpXhrBackend` (39 files, mostly test specs and `app.module.ts`)
  - Wrapped optional-chaining expressions in `$safeNavigationMigration()` in templates (11 `.html` files)
  - Disabled the `nullishCoalescingNotNullable` / `optionalChainNotNullable` extended template diagnostics and added `strictTemplates: false` to `src/tsconfig.app.json` and `src/tsconfig.spec.json` (kept prior non-strict-templates behavior)
- **`@angular/cdk`** — updated CDK to v22 (no source changes required)
- **`@angular/material`** — updated Material to v22 (no source changes required)

## Manual Fixes Required After Update

### 1. TypeScript 6.0 strict-by-default fallout

- **Files:** `tsconfig.json`
- **Change:** Added `"strict": false` explicitly
- **Reason:** TypeScript 6.0 enables strict-family checks (`strictNullChecks`, `strictPropertyInitialization`, `noImplicitAny`) by default when `strict` isn't explicitly set. This surfaced ~80 pre-existing type errors across the codebase that were previously suppressed. Setting `strict: false` restores the project's prior (non-strict) compile behavior without touching unrelated application code.

### 2. TypeScript 6.0 `baseUrl` deprecation

- **File:** `tsconfig.json`
- **Change:** Added `"ignoreDeprecations": "6.0"`
- **Reason:** `baseUrl` is deprecated ahead of removal in TypeScript 7.0; this silences the warning-as-error until the path-mapping config is migrated.

### 3. Conflicting `extendedDiagnostics` + `strictTemplates: false`

- **Files:** `src/tsconfig.app.json`, `src/tsconfig.spec.json`
- **Change:** Removed the `extendedDiagnostics` block that the `ng update` migration left behind
- **Reason:** Angular 22 build fails with `NG4003` when `extendedDiagnostics` is configured while `strictTemplates` is disabled. Since `strictTemplates: false` was already applied by the migration, the extended diagnostics config had to be removed.

### 4. Untyped `moment/locale/nl` side-effect import

- **File:** `src/app/shared/modules/material.module.ts`
- **Change:** Added `// @ts-expect-error` above `import 'moment/locale/nl';`
- **Reason:** TypeScript 6.0 introduces diagnostic `TS2882` for side-effect imports that resolve to a module without type declarations. `moment` ships no `.d.ts` for its locale submodules, so the import is suppressed at this single call site.

## Post-Upgrade Follow-up: HTTP Client Backend (XHR → Fetch)

After the initial update, `provideHttpClient()` calls across the codebase still explicitly opted in to the legacy `HttpXhrBackend` via `withXhr()`, as added by the `ng update` migration (see above). This was revisited and changed:

- **Why:** Angular 22 made the Fetch API (`FetchBackend`) the **default** `HttpBackend` used by `provideHttpClient()`. `withXhr()` exists only for apps that still need `XMLHttpRequest` (e.g. for upload progress reporting) and is itself deprecated — Angular's `platform-server` XHR support is planned for removal in Angular 23.
- **Initial (incorrect) approach:** `withXhr()` was replaced with an explicit `withFetch()` call in all 39 files. This built successfully, but `withFetch()` is **also marked `@deprecated`** in the Angular type declarations, with the note: _"`withFetch` is not required anymore. `FetchBackend` is the default `HttpBackend`."_
- **Final approach:** Removed the backend feature function entirely from every `provideHttpClient(...)` call (and the corresponding `withFetch`/`withXhr` import). `provideHttpClient()` now relies on the Fetch backend implicitly, e.g.:

  ```typescript
  // Before
  provideHttpClient(withXhr(), withInterceptorsFromDi());

  // After
  provideHttpClient(withInterceptorsFromDi());
  ```

- **Files affected:** 39 files — `app.module.ts` plus 38 test spec files across `auth`, `communication/services/*`, `core`, and `features/*`.
- **Verification:** `npx ng build --configuration production` completed successfully with no remaining `withXhr`/`withFetch` references in `src/`.

## Post-Upgrade Follow-up: Removed `provideAnimationsAsync()`

`provideAnimationsAsync()` (from `@angular/platform-browser/animations/async`) was still used in `app.module.ts` and 11 test spec files, added before the upgrade to support Material component animations. This is deprecated as of Angular 20.2 (_"Use `animate.enter` or `animate.leave` instead. Intent to remove in v23"_).

- **Why it could simply be removed (not migrated to `animate.enter`/`animate.leave`):** The codebase has no custom Angular animation triggers (no `@Component({ animations: [...] })` usage). `provideAnimationsAsync()` was only present to satisfy Angular Material's animation needs. Angular Material 22 no longer lists `@angular/animations` as a peer dependency and now controls its own animations via the independent `MATERIAL_ANIMATIONS` injection token (CSS-driven), so no animations provider is required at all.
- **Change:** Removed `provideAnimationsAsync()` (and its import) from `app.module.ts` and the 11 spec files that used it.
- **Verification:** `npx tsc --noEmit -p src/tsconfig.spec.json` and `npx ng build --configuration production` both succeed with no `provideAnimationsAsync` references left in `src/`.
- **Correction (code review, 2026-08-18):** `@angular/animations` was initially also removed from `package.json` via `npm uninstall`, on the assumption it was purely transitive. That's true for `@angular/material` (no peer dependency on it in v22), but `@angular/platform-browser` still lists `@angular/animations` as an **optional peer dependency**. Optional peers aren't guaranteed to be installed by every package manager/install flag (e.g. `--omit=optional`), so relying on it implicitly is fragile. Re-added `"@angular/animations": "^22.1.1"` to `package.json` `dependencies` to guarantee it's always present.

## Post-Upgrade Follow-up: Resolved `$safeNavigationMigration()` placeholders

The `ng update` migration (see "Automated migrations applied by `ng update`" above) wrapped optional-chaining expressions in templates with a `$safeNavigationMigration()` call wherever it detected that Angular 22's native JS-semantics optional chaining (`a?.b` short-circuiting to `undefined`) could differ from the old Angular template compiler's behavior (which coerced a short-circuited chain to `null`). This function is only a **migration placeholder** — it is never defined anywhere in this codebase (or by Angular itself), and calling it at runtime would throw `$safeNavigationMigration is not a function`.

- **Why this went unnoticed for so long:** this repo's `src/tsconfig.app.json`/`src/tsconfig.spec.json` have `strictTemplates: false` (see "Manual Fixes Required After Update" #3 above), so Angular's template type-checker does not validate that expressions/functions referenced in templates actually exist. `ng build` and `tsc --noEmit` therefore both succeed even though 98 call sites across 11 templates referenced an undefined function — the error would only surface at runtime, the first time a user's browser actually evaluated one of those bindings (e.g. opening the affected report/list page).
- **Files affected (11, 98 occurrences):** `scenario-compare.component.html`, `boeking-detail.component.html`, `boeking-list.component.html`, `document-list.component.html`, `itemjaardetail.component.html`, `itemtotaal.component.html`, `jaartotaal.component.html`, `verrekening.component.html`, `dagboek-list.component.html`, `kostenplaats-list.component.html`, `rubriek-list.component.html`.
- **Fix:** Replaced every `$safeNavigationMigration(EXPR)` with `(EXPR ?? null)`, e.g. `getSoort($safeNavigationMigration(element?.soort_id))` → `getSoort(element?.soort_id ?? null)`. This preserves the pre-v22 safe-navigation-to-`null` behavior explicitly via the nullish coalescing operator, rather than relying on the placeholder.
- **Verification:** `npx ng build --configuration production` and `npm run lint` both succeed with zero remaining `$safeNavigationMigration` references in `src/`.

## Verification Steps

### 1. TypeScript compilation

```bash
npx tsc --noEmit -p src/tsconfig.app.json
npx tsc --noEmit -p src/tsconfig.spec.json
```

- **Status:** ✅ Success, no errors

### 2. Linting

```bash
npm run lint
```

- **Status:** ✅ Success, no errors or warnings

### 3. Production build

```bash
ng build --configuration production
```

- **Status:** ✅ Success
- **Warnings:** One pre-existing SCSS budget warning (`scenario-list.component.scss` exceeds budget by 750 bytes), unrelated to this update

### 4. Unit tests

```bash
npm run test
```

- **Status:** ⚠️ Not verified in this environment
- **Reason:** Karma/ChromeHeadless could not launch in the sandboxed terminal used for this update (`snap-confine` refuses to run under the sandbox, and the Chrome `SingletonLock` file can't be created under the tool's temp directory). This is an environment limitation of the automated update session, not a regression from the Angular upgrade.
- **Action:** Run `npm run test` locally to confirm the unit test suite still passes.

## Not Updated

The following packages were intentionally left untouched since they are unrelated to Angular/Material and were outdated independently of this update: `@eslint/js`, `@types/jasmine`, `@types/node`, `@typescript-eslint/*`, `eslint`, `jasmine-core`, `ngx-mat-select-search`, `zone.js`.
