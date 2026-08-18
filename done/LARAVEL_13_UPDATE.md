# Laravel 13 Update Report

**Date:** August 18, 2026
**Project:** Fialibra Backend
**Previous Version:** Laravel 12.60.2
**Updated Version:** Laravel 13.25.0

## Overview

This document summarizes the Laravel 13 update, including all composer dependency updates, the review performed against Laravel's official upgrade guide, the code changes required to keep static analysis clean, and the verification steps performed.

## Environment

- PHP 8.4.21 (already satisfies Laravel 13's requirement)
- Updated inside the actual `fialibra_backend_dev` dev container (not a throwaway image), matching how the project's CI/local environment runs.

## Direct Dependency Updates (`composer.json`)

| Package           | Previous Version | Updated Version |
| ----------------- | ---------------- | --------------- |
| laravel/framework | ^12.0            | ^13.0           |
| laravel/tinker    | ^2.10            | ^3.0            |
| phpunit/phpunit   | ^11.5            | ^12.0           |
| pestphp/pest      | ^3.7             | ^4.0            |

`laravel/sanctum` (^4.0), `laravel/ui` (^4.5), and `spatie/laravel-permission` (^6.1) required no constraint changes — they already support Laravel 13.

## Notable Resolved (Transitive) Package Versions

| Package                    | Previous | Updated  |
| -------------------------- | -------- | -------- |
| laravel/framework          | v12.60.2 | v13.25.0 |
| laravel/tinker             | v2.11.1  | v3.0.2   |
| laravel/sanctum            | v4.3.2   | v4.3.3   |
| laravel/pint               | v1.29.1  | v1.30.5  |
| laravel/sail               | v1.60.0  | v1.66.0  |
| larastan/larastan          | v3.9.6   | v3.10.0  |
| phpunit/phpunit            | 11.5.50  | 12.5.33  |
| pestphp/pest               | v3.8.6   | v4.7.8   |
| pestphp/pest-plugin-arch   | v3.1.1   | v4.0.2   |
| pestphp/pest-plugin-mutate | v3.0.5   | v4.0.1   |
| nunomaduro/collision       | v8.9.4   | v8.9.5   |
| brianium/paratest          | v7.8.5   | v7.20.0  |
| nesbot/carbon              | 3.11.4   | 3.13.2   |

The `symfony/*` components (console, http-kernel, mailer, mime, translation, etc.) were also bumped from the 7.x line to 8.x as part of Laravel 13's dependency graph; `composer update --with-all-dependencies` resolved these automatically with no conflicts.

New dev packages installed as part of the Pest 4 upgrade: `pestphp/pest-plugin-profanity`, `composer/xdebug-handler`.

## Migration Process

```bash
# composer.json bumped: laravel/framework ^13.0, laravel/tinker ^3.0,
# phpunit/phpunit ^12.0, pestphp/pest ^4.0
composer update --with-all-dependencies
```

`composer update` reported **no security vulnerability advisories** for the resulting dependency set.

## Breaking Changes Reviewed (Laravel 12 → 13 Upgrade Guide)

Every change listed in the official upgrade guide was checked against this codebase. None required code changes because the affected APIs/config aren't used here:

- **CSRF middleware rename** (`VerifyCsrfToken` → `PreventRequestForgery`): the app's custom `App\Http\Middleware\VerifyCsrfToken` extends the (still supported) deprecated alias; no other direct references to the old class exist outside of that file.
- **Cache/session key prefix defaults**: `config/cache.php` (`CACHE_PREFIX`) and `config/session.php` (`SESSION_COOKIE`) already define explicit values, so the changed framework fallback format doesn't apply.
- **Session `serialization` config**: left unset (defaults to `php`), so no active sessions are invalidated by this upgrade.
- **`array_first()` / `array_last()` polyfill conflicts**, **`QueueBusy`/`JobAttempted` event property renames**, **pagination view name changes**: no usages found in `app/`, `config/`, `routes/`, or `tests/`.

## Manual Fixes Required After Update

### Larastan model stub covariance errors

- **Files:** `app/Models/Planning/PlanningInkomst.php`, `PlanningUitgave.php`, `PlanningVermogen.php`, `PlanningScenario.php`, `PlanningBerekening.php`
- **Change:** Updated `@var` docblocks — `$fillable` from `array<int, string>` to `list<string>`, and `PlanningScenario::$attributes` from `array` to `array<string, mixed>`.
- **Reason:** Larastan 3.10 (pulled in transitively by the Laravel 13 upgrade) tightened `Illuminate\Database\Eloquent\Model`'s stub types for these properties, causing `property.phpDocType` covariance errors at the previous, looser annotations.

## Known Pre-Existing Issue (Not Caused By This Upgrade)

`app/Http/Resources/Rapportage/ItemTotaalResource.php:33` reports `Invalid array key type array` (`offsetAccess.invalidOffset`) under PHPStan. This finding is unrelated to the Laravel 13 upgrade and was left untouched.

## Verification

- `php artisan test` (Pest) — **80 passed**, 640 assertions.
- `php artisan --version` — `Laravel Framework 13.25.0`.
- `vendor/bin/phpstan analyse --memory-limit=512M` — clean except for the pre-existing `ItemTotaalResource` finding noted above (the container's default 128M memory limit is insufficient for the parallel workers and must be raised).
