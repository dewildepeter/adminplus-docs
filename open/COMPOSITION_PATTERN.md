## Composition Over Inheritance

**Date Added:** February 24, 2026  
**Based On:** BankList & BankDetail migration

Modern Angular 21 favors **composition over inheritance**. Instead of base classes, use composable services that encapsulate specific behaviors.

### Why Replace Base Classes?

Traditional approach with `BaseListComponent` and `BaseDetailComponent`:

**Problems:**

- ❌ Doesn't work well with signals
- ❌ Tight coupling between parent and child
- ❌ Hard to test specific behaviors
- ❌ Inflexible - must inherit everything
- ❌ Anti-pattern in modern Angular

**Benefits of Composition:**

- ✅ Signal-friendly
- ✅ Mix and match behaviors
- ✅ Easy to test
- ✅ Tree-shakeable
- ✅ Follows Angular 21 best practices

### Composable Services

Create reusable services for common patterns:

#### 1. ModalStateService

Manages modal/dialog state for list components:

```typescript
// core/services/state/modal-state.service.ts
import { Injectable, signal } from "@angular/core";

@Injectable()
export class ModalStateService<T = any> {
  readonly showModal = signal<boolean>(false);
  readonly selectedItem = signal<T | null>(null);

  open(item?: T | null): void {
    this.selectedItem.set(item ?? null);
    this.showModal.set(true);
  }

  close(): void {
    this.showModal.set(false);
    this.selectedItem.set(null);
  }
}
```

#### 2. LoadingStateService

Manages loading and error states:

```typescript
// core/services/state/loading-state.service.ts
import { Injectable, signal } from "@angular/core";

@Injectable()
export class LoadingStateService {
  readonly isLoading = signal<boolean>(false);
  readonly errorMessage = signal<string>("");

  startLoading(): void {
    this.isLoading.set(true);
    this.errorMessage.set("");
  }

  stopLoading(error?: string): void {
    this.isLoading.set(false);
    if (error) {
      this.errorMessage.set(error);
    }
  }

  clearError(): void {
    this.errorMessage.set("");
  }
}
```

#### 3. HistoryStateService

Manages history/archive view toggle:

```typescript
// core/services/state/history-state.service.ts
import { Injectable, signal, computed } from "@angular/core";

@Injectable()
export class HistoryStateService {
  readonly showHistory = signal<boolean>(false);
  readonly historyIcon = computed(() =>
    this.showHistory() ? "arrow_back" : "history",
  );

  toggle(): void {
    this.showHistory.update((show) => !show);
  }

  getPageTitle(baseTitle: string): string {
    return this.showHistory() ? `${baseTitle} historie` : baseTitle;
  }
}
```

### Migration Example: List Component

**Before (with BaseListComponent):**

```typescript
import { Component, OnInit, ChangeDetectorRef } from "@angular/core";
import { BaseListComponent } from "@core/components/base";
import { Bank } from "app/communication/models/settings";
import { BankenService } from "app/communication/services/settings";

@Component({
  selector: "app-bank-list",
  templateUrl: "./bank-list.component.html",
  standalone: false,
})
export class BankListComponent extends BaseListComponent implements OnInit {
  banken: Bank[];
  displayedColumns = ["omschrijving", "icon", "delete"];

  constructor(
    private bankenService: BankenService,
    private cdr: ChangeDetectorRef,
  ) {
    super(Bank);
  }

  ngOnInit() {
    this.pageTitle = "Banken";
    this.getBanken();
  }

  getBanken() {
    this.subscriptions.push(
      this.bankenService.getItems({ history: this.showHistory }).subscribe({
        next: (response) => {
          this.banken = response;
          this.isLoading = false;
          this.cdr.markForCheck();
        },
        error: (err) => {
          this.isLoading = false;
          this.errorMessage = err;
          this.cdr.markForCheck();
        },
      }),
    );
  }

  createObject(object: Bank): void {
    // ... manual subscription management
  }

  updateObject(object: Bank): void {
    // ... manual subscription management
  }
}
```

**After (with composable services):**

```typescript
import {
  Component,
  inject,
  signal,
  computed,
  HostListener,
} from "@angular/core";
import { CommonModule } from "@angular/common";
import { FormsModule } from "@angular/forms";
import { MatCardModule } from "@angular/material/card";
import { MatTableModule } from "@angular/material/table";
import { Bank } from "app/communication/models/settings";
import { BankenService } from "app/communication/services/settings";
import {
  ModalStateService,
  LoadingStateService,
  HistoryStateService,
} from "@core/services/state";

@Component({
  selector: "app-bank-list",
  templateUrl: "./bank-list.component.html",
  standalone: true,
  imports: [
    CommonModule,
    FormsModule,
    MatCardModule,
    MatTableModule,
    SharedModule,
  ],
  providers: [ModalStateService, LoadingStateService, HistoryStateService],
})
export class BankListComponent {
  private readonly bankenService = inject(BankenService);
  readonly modal = inject(ModalStateService<Bank>);
  readonly loading = inject(LoadingStateService);
  readonly history = inject(HistoryStateService);

  // Signal-based state
  readonly banken = signal<Bank[]>([]);
  readonly searchText = signal<string>("");
  readonly displayedColumns = ["omschrijving", "icon", "delete"];

  // Computed signals
  readonly pageTitle = computed(() => this.history.getPageTitle("Banken"));
  readonly showModal = computed(() => this.modal.showModal());
  readonly selectedItem = computed(() => this.modal.selectedItem());
  readonly isLoading = computed(() => this.loading.isLoading());
  readonly errorMessage = computed(() => this.loading.errorMessage());
  readonly historyIcon = computed(() => this.history.historyIcon());
  readonly showHistory = computed(() => this.history.showHistory());

  @HostListener("document:keyup.escape")
  onEscape() {
    this.modal.close();
  }

  constructor() {
    this.loadBanken();
  }

  private loadBanken(): void {
    this.loading.startLoading();

    this.bankenService
      .getItems({ history: this.history.showHistory() })
      .subscribe({
        next: (response) => {
          this.banken.set(response);
          this.loading.stopLoading();
        },
        error: (err) => {
          this.loading.stopLoading(err);
        },
      });
  }

  newObject(): void {
    this.modal.open(new Bank());
  }

  startDetail(bank: Bank): void {
    this.modal.open(bank);
  }

  switchHistory(): void {
    this.history.toggle();
    this.loadBanken();
  }

  // No more subscription management!
  // No more manual change detection!
  // No more inheritance complexity!
}
```

### Migration Example: Detail Component

**Before (with BaseDetailComponent):**

```typescript
import { Component, OnInit } from "@angular/core";
import { UntypedFormBuilder, Validators } from "@angular/forms";
import { Bank } from "app/communication/models/settings";
import { BaseDetailComponent } from "@core/components/base";

@Component({
  selector: "app-bank-detail",
  templateUrl: "./bank-detail.component.html",
  standalone: false,
})
export class BankDetailComponent extends BaseDetailComponent implements OnInit {
  constructor(private fb: UntypedFormBuilder) {
    super(Bank);

    this.validationMessages = {
      omschrijving: { required: "Omschrijving is verplicht." },
      icon: { required: "Icon is verplicht." },
    };
  }

  initForm() {
    this.pageTitle = "Bank";
    this.thisForm = this.fb.group({
      omschrijving: [this.selectedItem.omschrijving, Validators.required],
      icon: [this.selectedItem.icon, Validators.required],
      actueel: [this.selectedItem.actueel === 1 ? 1 : 0],
    });
  }
}
```

**After (with signals):**

```typescript
import {
  Component,
  Input,
  Output,
  EventEmitter,
  OnInit,
  inject,
  signal,
  HostListener,
} from "@angular/core";
import { CommonModule } from "@angular/common";
import {
  ReactiveFormsModule,
  FormBuilder,
  FormGroup,
  Validators,
} from "@angular/forms";
import { MatCardModule } from "@angular/material/card";
import { Bank } from "app/communication/models/settings";
import { GenericValidator } from "@shared/helpers";

@Component({
  selector: "app-bank-detail",
  templateUrl: "./bank-detail.component.html",
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule, MatCardModule],
})
export class BankDetailComponent implements OnInit {
  private readonly fb = inject(FormBuilder);

  @Input() selectedItem!: Bank | null;
  @Output() isDetail = new EventEmitter<boolean>();
  @Output() create = new EventEmitter<Bank>();
  @Output() update = new EventEmitter<Bank>();

  @HostListener("document:keyup.escape")
  onEscape() {
    this.closeModal();
  }

  // Signal-based state
  readonly isLoading = signal<boolean>(false);
  readonly pageTitle = signal<string>("Bank");
  readonly displayMessage = signal<{ [key: string]: string }>({});

  thisForm!: FormGroup;
  private readonly validationMessages = {
    omschrijving: { required: "Omschrijving is verplicht." },
    icon: { required: "Icon is verplicht." },
  };
  private genericValidator!: GenericValidator;

  constructor() {
    this.genericValidator = new GenericValidator(this.validationMessages);
  }

  ngOnInit(): void {
    this.initForm();

    this.thisForm.valueChanges.subscribe(() => {
      this.displayMessage.set(
        this.genericValidator.processMessages(this.thisForm),
      );
    });
  }

  private initForm(): void {
    const item = this.selectedItem || new Bank();

    this.thisForm = this.fb.group({
      omschrijving: [item.omschrijving, Validators.required],
      icon: [item.icon, Validators.required],
      actueel: [item.actueel === 1 ? 1 : 0],
    });
  }

  saveObject(): void {
    if (this.thisForm.valid && this.thisForm.dirty) {
      const bankData = { ...this.selectedItem, ...this.thisForm.value } as Bank;

      if (bankData.id === undefined) {
        this.create.emit(bankData);
      } else {
        this.update.emit(bankData);
      }
    }
    this.closeModal();
  }

  closeModal(): void {
    this.isDetail.emit(false);
  }
}
```

### Template Updates

**List Template:**

```html
<!-- Use signals with () -->
<mat-card-title>{{ pageTitle() }}</mat-card-title>

@if (!showHistory()) {
<button (click)="newObject()">Add</button>
}

<button (click)="switchHistory()">
  <mat-icon>{{ historyIcon() }}</mat-icon>
</button>

@if (isLoading()) {
<div class="loader"></div>
}

<mat-table [dataSource]="banken() | commonSearch: searchText()">
  <!-- ... -->
</mat-table>

@if (showModal()) {
<app-bank-detail
  [selectedItem]="selectedItem()"
  (isDetail)="modal.close()"
  (create)="createObject($event)"
  (update)="updateObject($event)"
>
</app-bank-detail>
} @if (errorMessage()) {
<app-error-message [ErrorMessage]="errorMessage()"></app-error-message>
}
```

**Detail Template:**

```html
<mat-card-title>{{ pageTitle() }}</mat-card-title>

@if (isLoading()) {
<div class="loader"></div>
}

<form [formGroup]="thisForm" (ngSubmit)="saveObject()">
  <mat-form-field>
    <input matInput formControlName="omschrijving" />
    @if (displayMessage().omschrijving) {
    <mat-error>{{ displayMessage().omschrijving }}</mat-error>
    }
  </mat-form-field>
  <!-- ... -->
</form>
```

### Module Configuration

When migrating to standalone components:

**Before:**

```typescript
@NgModule({
  declarations: [BankListComponent, BankDetailComponent]
  // ...
})
```

**After:**

```typescript
@NgModule({
  imports: [
    // Import standalone components
    BankListComponent,
    BankDetailComponent
  ],
  declarations: [
    // Remove from declarations
  ]
  // ...
})
```

### Migration Checklist for Base Components

When replacing base classes with composition:

- [ ] Create composable services (ModalState, LoadingState, HistoryState)
- [ ] Remove `extends BaseXxxComponent`
- [ ] Replace inherited properties with service injections
- [ ] Convert to standalone component
- [ ] Add service providers in component metadata
- [ ] Create computed signals from service signals
- [ ] Update template with signal syntax
- [ ] Remove manual subscription management
- [ ] Remove `ChangeDetectorRef` usage
- [ ] Update module to import (not declare) component
- [ ] Test all CRUD operations
- [ ] Test keyboard shortcuts (Escape key)
- [ ] Test history toggle
- [ ] Test modal open/close

### Benefits Realized

After migration from base classes to composition:

1. **No Manual Subscription Management** - Services handle lifecycle
2. **No Manual Change Detection** - Signals handle reactivity
3. **Reusable Services** - Use same services across multiple components
4. **Type Safety** - Generic `ModalStateService<T>` provides type safety
5. **Easier Testing** - Test services independently
6. **Better Performance** - Signals optimize change detection
7. **Modern Architecture** - Follows Angular 21 best practices

---
