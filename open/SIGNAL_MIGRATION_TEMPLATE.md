# Angular 21 Signal Migration Template

**Date Created:** February 24, 2026  
**Based on:** NavComponent & BankList/BankDetail Migration  
**Purpose:** Step-by-step guide for modernizing Angular components to signal-based architecture

---

## Table of Contents

1. [Overview](#overview)
2. [Before & After Comparison](#before--after-comparison)
3. [Composition Over Inheritance](#composition-over-inheritance)
4. [Step-by-Step Migration Process](#step-by-step-migration-process)
5. [Common Patterns & Solutions](#common-patterns--solutions)
6. [Issues Encountered & Solutions](#issues-encountered--solutions)
7. [Testing Checklist](#testing-checklist)
8. [Best Practices](#best-practices)

---

## Overview

This document provides a comprehensive template for migrating Angular components from traditional pattern to Angular 21 signal-based architecture. It's based on the successful migration of the `NavComponent` and includes all lessons learned.

### Key Benefits of Signals

- **Automatic Change Detection** - No manual `ChangeDetectorRef` needed
- **Fine-Grained Reactivity** - Only affected parts re-render
- **Explicit Dependencies** - Clear what triggers effects
- **Better Performance** - Optimized change detection
- **Improved Developer Experience** - More predictable and testable

---

## Before & After Comparison

### Before: Traditional Angular Pattern

```typescript
import {
  Component,
  OnInit,
  AfterViewInit,
  ViewChildren,
  ElementRef,
  QueryList,
  DoCheck,
  ChangeDetectorRef,
} from "@angular/core";

@Component({
  selector: "app-nav",
  templateUrl: "./nav.component.html",
  styleUrls: ["./nav.component.scss"],
  standalone: false,
})
export class NavComponent implements OnInit, AfterViewInit, DoCheck {
  @ViewChildren("button") button: QueryList<ElementRef>;

  public mainmenu: any[] = [];
  public appName: string = "";
  public isMenuFetched: boolean;
  public isLoadingMenu: boolean;
  public errorMessage: string;

  constructor(
    public auth: AuthService,
    private menu: MenuService,
    private cdr: ChangeDetectorRef,
  ) {}

  ngOnInit() {
    this.isMenuFetched = false;
    this.isLoadingMenu = false;
  }

  ngAfterViewInit() {
    if (this.auth.currentUser) {
      this.loadMenu();
    }
  }

  ngDoCheck() {
    if (
      !this.isMenuFetched &&
      !this.isLoadingMenu &&
      this.auth.isAuthenticated()
    ) {
      this.loadMenu();
    }
  }

  private loadMenu() {
    this.isLoadingMenu = true;
    this.menu.getAppName().subscribe({
      next: (value) => (this.appName = value),
      complete: () => {
        this.menu.getMenu().subscribe({
          next: (value) => {
            this.mainmenu = value;
            this.isMenuFetched = true;
            this.isLoadingMenu = false;
            this.cdr.markForCheck();
          },
        });
      },
    });
  }
}
```

**Template:**

```html
@if (isMenuFetched) { @for (menuitem of mainmenu; track menuitem.id) { {{
menuitem.item }} } }
```

### After: Signal-Based Angular 21 Pattern

```typescript
import {
  Component,
  ElementRef,
  inject,
  signal,
  effect,
  computed,
  viewChildren,
  untracked,
} from "@angular/core";
import { CommonModule } from "@angular/common";
import { MatIconModule } from "@angular/material/icon";
import { Router, NavigationEnd, RouterModule } from "@angular/router";
import { catchError, of, switchMap, tap, filter } from "rxjs";

import { AuthService } from "app/communication/services/auth/auth.service";
import { MenuService } from "app/communication/services/layout/menu/menu.service";
import { MenuItem } from "app/communication/models/menu";
import { SharedModule } from "@shared/modules";

@Component({
  selector: "app-nav",
  templateUrl: "./nav.component.html",
  styleUrls: ["./nav.component.scss"],
  standalone: true,
  imports: [CommonModule, MatIconModule, RouterModule, SharedModule],
})
export class NavComponent {
  // Modern dependency injection
  readonly auth = inject(AuthService);
  private readonly menu = inject(MenuService);
  private readonly router = inject(Router);

  // Signal-based state
  readonly mainmenu = signal<MenuItem[]>([]);
  readonly appName = signal<string>("");
  readonly isMenuFetched = signal<boolean>(false);
  readonly isLoadingMenu = signal<boolean>(false);
  readonly errorMessage = signal<string>("");
  readonly currentUserName = signal<string>("");
  readonly navigationTrigger = signal<number>(0);

  // Signal queries
  readonly buttons = viewChildren<ElementRef<HTMLButtonElement>>("button");

  // Computed signals
  readonly isAuthenticated = computed(() => {
    this.navigationTrigger();
    return this.auth.isAuthenticated();
  });

  constructor() {
    // Trigger initial check
    queueMicrotask(() => this.navigationTrigger.update((v) => v + 1));

    // Listen to router events
    this.router.events
      .pipe(filter((event) => event instanceof NavigationEnd))
      .subscribe(() => {
        this.navigationTrigger.update((v) => v + 1);
      });

    // Effect to load menu
    effect(
      () => {
        if (
          this.isAuthenticated() &&
          !this.isMenuFetched() &&
          !this.isLoadingMenu()
        ) {
          this.loadMenu();
        }
      },
      { allowSignalWrites: true },
    );
  }

  private loadMenu(): void {
    this.isLoadingMenu.set(true);
    this.errorMessage.set("");

    const userObservable = this.auth.currentUser
      ? of(this.auth.currentUser)
      : this.auth.getUser();

    userObservable
      .pipe(
        tap((user) => this.currentUserName.set(user?.name || "")),
        switchMap(() => this.menu.getAppName()),
        switchMap((response) => {
          this.appName.set(environment.appVersion + response.appname);
          return this.menu.getMenu();
        }),
        catchError((error) => {
          this.handleError(error);
          this.isLoadingMenu.set(false);
          return of([]);
        }),
      )
      .subscribe({
        next: (menuResponse: MenuItem[]) => {
          this.mainmenu.set(menuResponse);
          this.isMenuFetched.set(true);
          this.isLoadingMenu.set(false);
        },
      });
  }

  onLogout(): void {
    this.auth.onLogout().subscribe({
      complete: () => {
        untracked(() => {
          this.isMenuFetched.set(false);
          this.isLoadingMenu.set(false);
          this.mainmenu.set([]);
          this.appName.set("");
          this.currentUserName.set("");
        });
      },
    });
  }
}
```

**Template:**

```html
@if (isMenuFetched()) { @for (menuitem of mainmenu(); track menuitem.id) { {{
menuitem.item }} } }
```

---

## Composition Over Inheritance

**Date Added:** February 24, 2026  
**Based On:** BankList & BankDetail migration

Modern Angular 21 favors **composition over inheritance**. Instead of base classes, use composable services that encapsulate specific behaviors. See **[COMPOSITION_PATTERN.md](COMPOSITION_PATTERN.md)** for the complete guide.

### Quick Summary

**Replace base classes** (`BaseListComponent`, `BaseDetailComponent`) **with composable services**:

- `ModalStateService<T>` - Manages modal/dialog state
- `LoadingStateService` - Manages loading and error states
- `HistoryStateService` - Manages history/archive toggle

**Example:**

```typescript
@Component({
  standalone: true,
  providers: [ModalStateService, LoadingStateService, HistoryStateService],
})
export class BankListComponent {
  readonly modal = inject(ModalStateService<Bank>);
  readonly loading = inject(LoadingStateService);
  readonly history = inject(HistoryStateService);

  readonly pageTitle = computed(() => this.history.getPageTitle("Banken"));
  readonly isLoading = computed(() => this.loading.isLoading());
  readonly showModal = computed(() => this.modal.showModal());
}
```

**See [COMPOSITION_PATTERN.md](COMPOSITION_PATTERN.md) for:**

- Complete before/after comparisons
- Service implementations
- List and Detail component examples
- Template updates
- Migration checklist

---

## Step-by-Step Migration Process

### Step 1: Update Imports

**Remove:**

```typescript
(OnInit, AfterViewInit, DoCheck, ChangeDetectorRef);
(ViewChildren, QueryList);
```

**Add:**

```typescript
inject, signal, effect, computed, viewChildren, untracked
Router, NavigationEnd (if needed for auth checks)
```

**Update Angular imports to use standalone:**

```typescript
import { CommonModule } from "@angular/common";
import { MatIconModule } from "@angular/material/icon";
import { RouterModule } from "@angular/router";
```

### Step 2: Convert to Standalone Component

```typescript
@Component({
	selector: 'app-your-component',
	templateUrl: './your-component.html',
	styleUrls: ['./your-component.scss'],
	standalone: true,  // ← Add this
	imports: [         // ← Add explicit imports
		CommonModule,
		MatIconModule,
		RouterModule,
		// ... other modules your template uses
	]
})
```

### Step 3: Replace Constructor Injection with inject()

**Before:**

```typescript
constructor(
	private service: SomeService,
	public auth: AuthService,
	private cdr: ChangeDetectorRef
) {}
```

**After:**

```typescript
readonly service = inject(SomeService);
readonly auth = inject(AuthService);
// Remove ChangeDetectorRef - not needed with signals
```

### Step 4: Convert Properties to Signals

**Before:**

```typescript
public data: any[] = [];
public isLoading: boolean;
public errorMessage: string;
```

**After:**

```typescript
readonly data = signal<YourType[]>([]);
readonly isLoading = signal<boolean>(false);
readonly errorMessage = signal<string>('');
```

**Rules:**

- Use `signal()` for mutable state
- Use `computed()` for derived state
- Initialize with default values
- Add proper TypeScript types (avoid `any`)

### Step 5: Convert View Queries

**Before:**

```typescript
@ViewChildren('button') button: QueryList<ElementRef>;
@ViewChild('input') input: ElementRef;
```

**After:**

```typescript
readonly buttons = viewChildren<ElementRef<HTMLButtonElement>>('button');
readonly input = viewChild<ElementRef<HTMLInputElement>>('input');
```

### Step 6: Replace Lifecycle Hooks with Effects

**Before:**

```typescript
ngOnInit() {
	// initialization
}

ngAfterViewInit() {
	// view-dependent logic
}

ngDoCheck() {
	if (some condition) {
		this.doSomething();
	}
}
```

**After:**

```typescript
constructor() {
	// Effects replace lifecycle hooks
	effect(() => {
		// This runs when tracked signals change
		if (this.someSignal() && this.otherSignal()) {
			this.doSomething();
		}
	}, { allowSignalWrites: true });
}
```

**Important:** Use `{ allowSignalWrites: true }` when the effect needs to write to signals.

### Step 7: Handle Non-Reactive Dependencies

For methods like `auth.isAuthenticated()` that read from localStorage (non-reactive):

```typescript
readonly navigationTrigger = signal<number>(0);

readonly isAuthenticated = computed(() => {
	// Track the trigger to make this reactive
	this.navigationTrigger();
	return this.auth.isAuthenticated();
});

constructor() {
	// Trigger on navigation
	this.router.events
		.pipe(filter(event => event instanceof NavigationEnd))
		.subscribe(() => {
			this.navigationTrigger.update(v => v + 1);
		});

	// Initial trigger
	queueMicrotask(() => this.navigationTrigger.update(v => v + 1));
}
```

### Step 8: Update RxJS Subscriptions

**Before (nested subscriptions):**

```typescript
this.service1.getData().subscribe({
  next: (data1) => {
    this.service2.getData().subscribe({
      next: (data2) => {
        this.result = data2;
        this.cdr.markForCheck();
      },
    });
  },
});
```

**After (with signals and operators):**

```typescript
this.service1
  .getData()
  .pipe(
    switchMap((data1) => this.service2.getData()),
    catchError((error) => {
      this.errorMessage.set(error);
      return of([]);
    }),
  )
  .subscribe({
    next: (data2) => {
      this.result.set(data2);
    },
  });
```

### Step 9: Use untracked() for Cleanup Operations

When you need to update signals without triggering effects (like during logout):

```typescript
onLogout(): void {
	this.auth.onLogout().subscribe({
		complete: () => {
			// Wrap in untracked to prevent effect triggers
			untracked(() => {
				this.isDataLoaded.set(false);
				this.data.set([]);
				this.errorMessage.set('');
			});
		}
	});
}
```

### Step 10: Update Template References

**Find all property references and add `()`:**

**Before:**

```html
@if (isLoading) {
<div>{{ message }}</div>
} @for (item of items; track item.id) { {{ item.name }} }
```

**After:**

```html
@if (isLoading()) {
<div>{{ message() }}</div>
} @for (item of items(); track item.id) { {{ item.name }} }
```

### Step 11: Extract Interfaces to Separate Files

**Create model file:**

```typescript
// app/communication/models/your-feature/your-model.ts
export interface YourModel {
  id: number;
  name: string;
  // ... other properties
}
```

**Create barrel export:**

```typescript
// app/communication/models/your-feature/index.ts
export * from "./your-model";
```

**Update service to use the type:**

```typescript
import { YourModel } from 'app/communication/models/your-feature';

getYourData(): Observable<YourModel[]> {
	return this.http.get<YourModel[]>(this.apiUrl);
}
```

### Step 12: Update Module Configuration

If the component is still in an NgModule:

**Before:**

```typescript
@NgModule({
	declarations: [YourComponent],
	// ...
})
```

**After:**

```typescript
@NgModule({
	declarations: [],  // Remove from declarations
	imports: [YourComponent],  // Add to imports
	// ...
})
```

---

## Common Patterns & Solutions

### Pattern 1: Loading Data on Authentication

```typescript
readonly navigationTrigger = signal<number>(0);
readonly isAuthenticated = computed(() => {
	this.navigationTrigger();
	return this.auth.isAuthenticated();
});

constructor() {
	// Trigger on navigation
	this.router.events
		.pipe(filter(event => event instanceof NavigationEnd))
		.subscribe(() => this.navigationTrigger.update(v => v + 1));

	// Effect to load data
	effect(() => {
		if (this.isAuthenticated() && !this.isDataLoaded()) {
			this.loadData();
		}
	}, { allowSignalWrites: true });
}
```

### Pattern 2: Computed Values

```typescript
readonly items = signal<Item[]>([]);
readonly searchTerm = signal<string>('');

readonly filteredItems = computed(() => {
	const term = this.searchTerm().toLowerCase();
	return this.items().filter(item =>
		item.name.toLowerCase().includes(term)
	);
});
```

### Pattern 3: Chaining API Calls

```typescript
private loadData(): void {
	this.isLoading.set(true);

	this.service1.getData().pipe(
		tap(data => this.firstData.set(data)),
		switchMap(() => this.service2.getData()),
		tap(data => this.secondData.set(data)),
		catchError(error => {
			this.errorMessage.set(error);
			this.isLoading.set(false);
			return of(null);
		})
	).subscribe({
		next: () => {
			this.isLoading.set(false);
		}
	});
}
```

### Pattern 4: User Input Signals

```typescript
// Component
readonly searchInput = signal<string>('');

onSearchChange(value: string): void {
	this.searchInput.set(value);
}

// Template
<input (input)="onSearchChange($event.target.value)" />
```

### Pattern 5: Conditional Effects

```typescript
effect(
  () => {
    // Only run if both conditions are met
    if (this.isAuthenticated() && this.hasPermission()) {
      this.loadSensitiveData();
    }
  },
  { allowSignalWrites: true },
);
```

---

## Issues Encountered & Solutions

### Issue 1: Menu Not Appearing After Login

**Problem:** Computed signal based on `auth.isAuthenticated()` doesn't react to localStorage changes.

**Solution:** Add navigation trigger signal:

```typescript
readonly navigationTrigger = signal<number>(0);

readonly isAuthenticated = computed(() => {
	this.navigationTrigger();
	return this.auth.isAuthenticated();
});

constructor() {
	this.router.events
		.pipe(filter(event => event instanceof NavigationEnd))
		.subscribe(() => this.navigationTrigger.update(v => v + 1));
}
```

### Issue 2: 401 Error After Logout

**Problem:** Signal changes in logout callback trigger effects before auth state is cleared.

**Solution:** Use `untracked()` to prevent triggering effects:

```typescript
onLogout(): void {
	this.auth.onLogout().subscribe({
		complete: () => {
			untracked(() => {
				this.isDataLoaded.set(false);
				this.data.set([]);
			});
		}
	});
}
```

### Issue 3: Cannot Declare Standalone Component in NgModule

**Error:** `Component X is standalone, and cannot be declared in an NgModule`

**Solution:** Import instead of declare:

```typescript
@NgModule({
	declarations: [],  // Remove component
	imports: [YourStandaloneComponent],  // Add here
	exports: [YourStandaloneComponent]  // Must export if used by other modules
})
```

### Issue 4: User Properties Not Available in Template

**Problem:** Non-reactive service properties don't update template.

**Solution:** Create dedicated signals:

```typescript
readonly userName = signal<string>('');

private loadUser(): void {
	const userObservable = this.auth.currentUser
		? of(this.auth.currentUser)
		: this.auth.getUser();

	userObservable.pipe(
		tap(user => this.userName.set(user?.name || ''))
	).subscribe();
}
```

### Issue 5: Template Missing Required Directives

**Error:** `Can't bind to 'ngIf' since it isn't a known property`

**Solution:** Add CommonModule to imports:

```typescript
imports: [CommonModule, MatIconModule, RouterModule];
```

---

## Testing Checklist

After migration, verify the following:

### Build & Compilation

- [ ] `ng build` completes without errors
- [ ] No TypeScript errors
- [ ] No template errors

### Component Functionality

- [ ] Component renders correctly
- [ ] Data loads on initialization
- [ ] Data reloads after login
- [ ] Logout clears data without errors
- [ ] Navigation between routes works
- [ ] All user interactions function correctly

### Signal Behavior

- [ ] Signals update when data changes
- [ ] Template reflects signal changes immediately
- [ ] Computed signals recalculate correctly
- [ ] Effects run at appropriate times
- [ ] No infinite effect loops

### Error Handling

- [ ] API errors display correctly
- [ ] Loading states show/hide properly
- [ ] Error messages are user-friendly
- [ ] No console errors in browser

### Performance

- [ ] No excessive re-renders
- [ ] Animation/transitions are smooth
- [ ] No memory leaks (check with DevTools)

---

## Best Practices

### DO's ✅

1. **Always initialize signals with default values**

   ```typescript
   readonly data = signal<Item[]>([]);  // Good
   readonly data = signal<Item[]>();     // Bad - no default
   ```

2. **Use proper TypeScript types**

   ```typescript
   readonly items = signal<Item[]>([]);     // Good
   readonly items = signal<any[]>([]);      // Bad - avoid any
   ```

3. **Use readonly for signals**

   ```typescript
   readonly count = signal<number>(0);      // Good
   count = signal<number>(0);               // Bad - not readonly
   ```

4. **Extract interfaces to separate files**

   ```typescript
   import { MenuItem } from 'app/communication/models/menu';  // Good
   interface MenuItem { ... }  // Bad - keep in component only if truly private
   ```

5. **Use RxJS operators for complex flows**

   ```typescript
   // Good - clean and maintainable
   this.service1
     .getData()
     .pipe(
       switchMap(() => this.service2.getData()),
       catchError(this.handleError),
     )
     .subscribe();
   ```

6. **Add { allowSignalWrites: true } when effects write to signals**
   ```typescript
   effect(
     () => {
       if (this.condition()) {
         this.data.set(newValue);
       }
     },
     { allowSignalWrites: true },
   ); // Necessary!
   ```

### DON'Ts ❌

1. **Don't use any type**

   ```typescript
   readonly data = signal<any[]>([]);  // ❌ Bad
   readonly data = signal<Item[]>([]);  // ✅ Good
   ```

2. **Don't forget to call signals in templates**

   ```typescript
   {
     {
       userName;
     }
   } // ❌ Bad
   {
     {
       userName();
     }
   } // ✅ Good
   ```

3. **Don't create infinite effect loops**

   ```typescript
   // ❌ Bad - infinite loop
   effect(() => {
     this.counter.set(this.counter() + 1);
   });
   ```

4. **Don't manually trigger change detection**

   ```typescript
   this.cdr.detectChanges(); // ❌ Not needed with signals
   ```

5. **Don't mix signals with lifecycle hooks unnecessarily**

   ```typescript
   // ❌ Bad - mixing patterns
   ngOnInit() {
     this.someSignal.set(value);
   }

   // ✅ Good - use effects
   constructor() {
     effect(() => {
       this.someSignal.set(value);
     }, { allowSignalWrites: true });
   }
   ```

6. **Don't forget untracked() for cleanup operations**

   ```typescript
   // ❌ Bad - triggers effects
   onLogout() {
     this.data.set([]);
   }

   // ✅ Good
   onLogout() {
     untracked(() => this.data.set([]));
   }
   ```

---

## Quick Reference Card

### Signal Operations

| Operation | Syntax                        | Use Case                |
| --------- | ----------------------------- | ----------------------- |
| Create    | `signal<T>(initialValue)`     | State that changes      |
| Read      | `mySignal()`                  | Get current value       |
| Write     | `mySignal.set(newValue)`      | Replace value           |
| Update    | `mySignal.update(v => v + 1)` | Transform current value |
| Computed  | `computed(() => ...)`         | Derived state           |

### Effect Options

| Option              | Default | Use When                 |
| ------------------- | ------- | ------------------------ |
| `allowSignalWrites` | `false` | Effect writes to signals |
| `manualCleanup`     | `false` | Custom cleanup needed    |

### Common Imports

```typescript
// Core Angular
import { Component, inject, signal, effect, computed } from "@angular/core";

// Queries
import { viewChild, viewChildren } from "@angular/core";

// Utilities
import { untracked } from "@angular/core";

// RxJS
import { catchError, of, switchMap, tap, filter } from "rxjs";

// Router
import { Router, NavigationEnd } from "@angular/router";

// Standalone
import { CommonModule } from "@angular/common";
import { RouterModule } from "@angular/router";
```

---

## Migration Checklist Template

Copy this checklist for each component migration:

```markdown
## [ComponentName] Migration

- [ ] Step 1: Updated imports
- [ ] Step 2: Converted to standalone
- [ ] Step 3: Replaced constructor injection with inject()
- [ ] Step 4: Converted properties to signals
- [ ] Step 5: Converted view queries to signal queries
- [ ] Step 6: Replaced lifecycle hooks with effects
- [ ] Step 7: Handled non-reactive dependencies
- [ ] Step 8: Updated RxJS subscriptions
- [ ] Step 9: Added untracked() for cleanup
- [ ] Step 10: Updated template with signal calls
- [ ] Step 11: Extracted interfaces to separate files
- [ ] Step 12: Updated module configuration
- [ ] Testing: Build passes
- [ ] Testing: No console errors
- [ ] Testing: Component renders correctly
- [ ] Testing: All functionality works
- [ ] Testing: Login/logout works
- [ ] Testing: Navigation works
- [ ] Code Review: Completed
```

---

## Example: Complete Migration of a List Component

### Before

```typescript
@Component({
  selector: "app-user-list",
  templateUrl: "./user-list.component.html",
  standalone: false,
})
export class UserListComponent implements OnInit {
  users: User[] = [];
  isLoading: boolean = false;
  searchTerm: string = "";

  constructor(private userService: UserService) {}

  ngOnInit() {
    this.loadUsers();
  }

  loadUsers() {
    this.isLoading = true;
    this.userService.getUsers().subscribe({
      next: (users) => {
        this.users = users;
        this.isLoading = false;
      },
    });
  }

  get filteredUsers() {
    return this.users.filter((u) => u.name.includes(this.searchTerm));
  }
}
```

### After

```typescript
import { Component, inject, signal, computed } from "@angular/core";
import { CommonModule } from "@angular/common";
import { UserService } from "./user.service";
import { User } from "app/communication/models/user";

@Component({
  selector: "app-user-list",
  templateUrl: "./user-list.component.html",
  standalone: true,
  imports: [CommonModule],
})
export class UserListComponent {
  private readonly userService = inject(UserService);

  readonly users = signal<User[]>([]);
  readonly isLoading = signal<boolean>(false);
  readonly searchTerm = signal<string>("");

  readonly filteredUsers = computed(() =>
    this.users().filter((u) => u.name.includes(this.searchTerm())),
  );

  constructor() {
    this.loadUsers();
  }

  loadUsers(): void {
    this.isLoading.set(true);
    this.userService.getUsers().subscribe({
      next: (users) => {
        this.users.set(users);
        this.isLoading.set(false);
      },
    });
  }

  onSearchChange(term: string): void {
    this.searchTerm.set(term);
  }
}
```

---

## Conclusion

This template provides a complete guide for migrating Angular components to signal-based architecture. Follow these steps systematically, test thoroughly, and refer to the patterns and solutions sections when you encounter issues.

### Key Takeaways

1. **Signals replace manual change detection** - No more `ChangeDetectorRef`
2. **Effects replace lifecycle hooks** - More reactive and explicit
3. **Computed signals for derived state** - Automatic caching and recalculation
4. **Standalone components** - Better tree-shaking and modern architecture
5. **Type safety matters** - Extract interfaces, avoid `any`
6. **Test thoroughly** - Verify login, logout, navigation, and error cases

### Next Steps

1. Start with simple components (presentational components)
2. Move to components with moderate complexity (list/table components)
3. Tackle complex components with multiple data sources
4. Update services to return properly typed observables
5. Document component-specific patterns as you discover them

---

**Document Version:** 1.0  
**Last Updated:** February 24, 2026  
**Based On:** NavComponent migration in Fialibra project
