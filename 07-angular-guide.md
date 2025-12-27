# Angular 2025 Complete Developer Guide

## Table of Contents
1. [Angular Fundamentals](#fundamentals)
2. [Components & Directives](#components)
3. [Standalone Components](#standalone)
4. [Signals & Reactivity](#signals)
5. [Dependency Injection](#di)
6. [Reactive Forms](#forms)
7. [Routing](#routing)
8. [Services & HTTP](#services)
9. [Testing](#testing)
10. [Interview Questions](#interview-questions)

---

## Angular Fundamentals {#fundamentals}

### Angular Architecture

**Angular** is a complete TypeScript-based framework for building scalable, robust web applications with strong tooling, large ecosystem, and enterprise support.

**Key Features:**
- Component-based architecture
- Dependency Injection system
- Reactive programming with RxJS
- Strong typing with TypeScript
- Built-in testing utilities
- CLI for scaffolding and building

### Project Structure (v17+)

```
my-angular-app/
├── src/
│   ├── app/
│   │   ├── components/
│   │   ├── services/
│   │   ├── models/
│   │   ├── app.component.ts
│   │   └── app.routes.ts
│   ├── main.ts
│   ├── styles.css
│   └── index.html
├── angular.json
├── tsconfig.json
├── package.json
└── karma.conf.js
```

### Bootstrap Application

```typescript
// main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { provideRouter } from '@angular/router';
import { AppComponent } from './app/app.component';
import { routes } from './app/app.routes';

bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes)]
}).catch(err => console.error(err));
```

---

## Components & Directives {#components}

### Component Basics

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-hello',
  template: `<h1>{{ greeting }}</h1>`,
  styles: ['h1 { color: blue; }']
})
export class HelloComponent {
  greeting = 'Hello, Angular!';
}
```

### Property Binding

```typescript
@Component({
  selector: 'app-example',
  template: `
    <!-- Property binding -->
    <img [src]="imageUrl" [alt]="altText" />
    
    <!-- Attribute binding -->
    <button [attr.aria-label]="buttonLabel">Click</button>
    
    <!-- Class binding -->
    <div [class.active]="isActive">Content</div>
    <div [ngClass]="{ active: isActive, error: hasError }">Content</div>
    
    <!-- Style binding -->
    <div [style.color]="textColor">Styled text</div>
    <div [ngStyle]="{ color: textColor, fontSize: size + 'px' }">Styled</div>
  `
})
export class ExampleComponent {
  imageUrl = 'assets/image.png';
  altText = 'Description';
  buttonLabel = 'Click me';
  isActive = true;
  hasError = false;
  textColor = 'red';
  size = 16;
}
```

### Event Binding

```typescript
@Component({
  selector: 'app-counter',
  template: `
    <p>Count: {{ count }}</p>
    <button (click)="increment()">+</button>
    <button (click)="decrement()">-</button>
    
    <input (keyup.enter)="onEnter($event)" />
    <input (change)="onChange($event)" />
  `
})
export class CounterComponent {
  count = 0;

  increment() {
    this.count++;
  }

  decrement() {
    this.count--;
  }

  onEnter(event: Event) {
    const input = event.target as HTMLInputElement;
    console.log(input.value);
  }

  onChange(event: Event) {
    // Handle change
  }
}
```

### Two-Way Data Binding

```typescript
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-form',
  template: `
    <input [(ngModel)]="name" placeholder="Enter name" />
    <p>Hello, {{ name }}!</p>
  `,
  imports: [FormsModule]
})
export class FormComponent {
  name = '';
}
```

### Directives

```typescript
@Component({
  selector: 'app-directives',
  template: `
    <!-- Structural directives (modify DOM) -->
    @if (isLoggedIn) {
      <p>Welcome back!</p>
    } @else {
      <p>Please log in</p>
    }
    
    @for (item of items; track item.id) {
      <div>{{ item.name }}</div>
    }
    
    <!-- Attribute directives -->
    <div [ngClass]="{ highlight: isHighlighted }">Content</div>
    <div [ngStyle]="{ color: color }">Styled</div>
    
    <!-- Built-in directives -->
    <div *ngIf="showContent">Conditional content</div>
    <div *ngFor="let item of items; let i = index">
      {{ i }}: {{ item }}
    </div>
  `
})
export class DirectivesComponent {
  isLoggedIn = true;
  items = [{ id: 1, name: 'Item 1' }, { id: 2, name: 'Item 2' }];
  isHighlighted = false;
  color = 'red';
  showContent = true;
}
```

---

## Standalone Components {#standalone}

### Creating Standalone Components (Angular 14+)

Standalone components are the new best practice:

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-user-profile',
  standalone: true, // Mark as standalone
  imports: [CommonModule, FormsModule], // Declare dependencies
  template: `
    <div>
      <h1>{{ user.name }}</h1>
      <input [(ngModel)]="user.email" />
      <p *ngIf="user.email">Email: {{ user.email }}</p>
    </div>
  `,
  styles: ['h1 { color: blue; }']
})
export class UserProfileComponent {
  user = { name: 'John Doe', email: '' };
}
```

### Standalone vs NgModule

| Aspect | Standalone | NgModule |
|--------|-----------|----------|
| Complexity | Simpler | More boilerplate |
| Tree-shaking | Better | Standard |
| Testing | Easier | More setup |
| Learning curve | Lower | Steeper |
| Best practice | Angular 14+ | Legacy |

### Advantages of Standalone

```typescript
// 1. No NgModule wrapper needed
// 2. Smaller bundle size
// 3. Easier testing
// 4. Component-scoped dependencies
// 5. Can mix with NgModule applications

@Component({
  standalone: true,
  imports: [CommonModule, HttpClientModule],
  providers: [MyService], // Component-scoped provider
  // ...
})
export class MyComponent {
  // ...
}
```

---

## Signals & Reactivity {#signals}

### Signals (Angular 16+)

Modern reactive primitive for fine-grained updates:

```typescript
import { Component, signal, computed, effect } from '@angular/core';

@Component({
  selector: 'app-signals-demo',
  template: `
    <p>Count: {{ count() }}</p>
    <p>Doubled: {{ doubled() }}</p>
    <button (click)="increment()">+</button>
  `
})
export class SignalsDemoComponent {
  // Signal - reactive value
  count = signal(0);

  // Computed - derived value (auto-memoized)
  doubled = computed(() => this.count() * 2);

  increment() {
    this.count.update(value => value + 1);
  }

  ngOnInit() {
    // Effect - run side effect when signal changes
    effect(() => {
      console.log('Count changed to:', this.count());
    });
  }
}
```

### Benefits of Signals

```typescript
// 1. No Zone.js needed (opt-out)
// 2. Fine-grained reactivity
// 3. Better performance
// 4. Simpler change detection

import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-list',
  template: `
    @for (item of items(); track item.id) {
      <div>{{ item.name }}</div>
    }
  `
})
export class ListComponent {
  items = signal([
    { id: 1, name: 'Item 1' },
    { id: 2, name: 'Item 2' }
  ]);

  addItem() {
    this.items.update(current => [
      ...current,
      { id: 3, name: 'Item 3' }
    ]);
  }
}
```

---

## Dependency Injection {#di}

### Dependency Injection Fundamentals

Angular's DI system manages service instances and their dependencies:

```typescript
// 1. Create a service
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root' // Available app-wide
})
export class UserService {
  getUser() {
    return { id: 1, name: 'John' };
  }
}

// 2. Inject into component
import { Component, inject } from '@angular/core';

@Component({
  selector: 'app-profile',
  template: '<p>{{ user.name }}</p>'
})
export class ProfileComponent {
  // Modern way with inject()
  private userService = inject(UserService);
  user = this.userService.getUser();
}
```

### Providing Services at Different Levels

```typescript
// Application level (root injector)
@Injectable({ providedIn: 'root' })
export class AppService {}

// Feature module level
@NgModule({
  providers: [FeatureService]
})
export class FeatureModule {}

// Component level (new instance per component)
@Component({
  providers: [ComponentService]
})
export class MyComponent {}

// Route level
const routes: Routes = [
  {
    path: 'admin',
    component: AdminComponent,
    providers: [AdminService]
  }
];
```

### Advanced DI Patterns

```typescript
import { InjectionToken } from '@angular/core';

// Using InjectionToken for non-class dependencies
export const API_URL = new InjectionToken<string>('API_URL');

// Factory providers
export const apiProvider = {
  provide: API_URL,
  useFactory: (config: ConfigService) => config.apiUrl,
  deps: [ConfigService]
};

// Value providers
const authProvider = { provide: AUTH_CONFIG, useValue: { timeout: 3600 } };

// Multi providers (multiple services with same token)
const loggerProvider = {
  provide: 'LOGGER',
  useClass: ConsoleLogger,
  multi: true
};
```

---

## Reactive Forms {#forms}

### Reactive Forms with FormBuilder

```typescript
import { Component } from '@angular/core';
import { FormBuilder, FormGroup, Validators, ReactiveFormsModule } from '@angular/forms';

@Component({
  selector: 'app-registration',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <input formControlName="username" placeholder="Username" />
      <span *ngIf="form.get('username')?.hasError('required')">
        Username is required
      </span>
      
      <input type="email" formControlName="email" placeholder="Email" />
      <span *ngIf="form.get('email')?.hasError('email')">
        Invalid email
      </span>
      
      <input type="password" formControlName="password" />
      
      <button [disabled]="form.invalid">Register</button>
    </form>
  `
})
export class RegistrationComponent {
  form: FormGroup;

  constructor(private fb: FormBuilder) {
    this.form = this.fb.group({
      username: ['', [Validators.required, Validators.minLength(3)]],
      email: ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(8)]]
    });
  }

  onSubmit() {
    if (this.form.valid) {
      console.log(this.form.value);
    }
  }
}
```

### Custom Validators

```typescript
import { AbstractControl, ValidationErrors, ValidatorFn } from '@angular/forms';

// Function validator
export function passwordStrengthValidator(): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const value = control.value;
    if (!value) return null;

    const hasUpperCase = /[A-Z]/.test(value);
    const hasLowerCase = /[a-z]/.test(value);
    const hasNumeric = /[0-9]/.test(value);

    const passwordValid = hasUpperCase && hasLowerCase && hasNumeric;
    return passwordValid ? null : { weakPassword: true };
  };
}

// Class validator
export class CustomValidators {
  static uniqueUsername(control: AbstractControl): Promise<ValidationErrors | null> {
    return new Promise(resolve => {
      setTimeout(() => {
        // Check with server
        resolve(null);
      }, 1000);
    });
  }
}

// Usage
form = this.fb.group({
  password: ['', [Validators.required, passwordStrengthValidator()]],
  username: ['', [Validators.required], [CustomValidators.uniqueUsername]]
});
```

---

## Routing {#routing}

### Standalone Routing

```typescript
// app.routes.ts
import { Routes } from '@angular/router';
import { HomeComponent } from './components/home.component';
import { NotFoundComponent } from './components/not-found.component';

export const routes: Routes = [
  { path: '', component: HomeComponent },
  {
    path: 'dashboard',
    loadComponent: () => import('./dashboard/dashboard.component')
      .then(m => m.DashboardComponent),
    canActivate: [authGuard]
  },
  { path: '**', component: NotFoundComponent }
];

// app.component.ts
import { Component } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet],
  template: '<router-outlet></router-outlet>'
})
export class AppComponent {}
```

### Guards for Route Protection

```typescript
import { Injectable } from '@angular/core';
import { Router, CanActivateFn, ActivatedRouteSnapshot, RouterStateSnapshot } from '@angular/router';

// Functional guard (new approach)
export const authGuard: CanActivateFn = (
  route: ActivatedRouteSnapshot,
  state: RouterStateSnapshot
) => {
  const authService = inject(AuthService);
  
  if (authService.isLoggedIn()) {
    return true;
  }
  
  return inject(Router).createUrlTree(['/login']);
};

// Guard that checks permissions
export const adminGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  
  if (authService.user()?.role === 'admin') {
    return true;
  }
  
  return false;
};
```

### Nested Routes

```typescript
export const routes: Routes = [
  {
    path: 'admin',
    component: AdminLayoutComponent,
    canActivate: [adminGuard],
    children: [
      { path: 'dashboard', component: DashboardComponent },
      { path: 'users', component: UsersComponent },
      { path: 'settings', component: SettingsComponent }
    ]
  }
];
```

---

## Services & HTTP {#services}

### Creating Services

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';

interface User {
  id: number;
  name: string;
  email: string;
}

@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }

  getUser(id: number): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }

  createUser(user: Omit<User, 'id'>): Observable<User> {
    return this.http.post<User>('/api/users', user);
  }

  updateUser(id: number, user: User): Observable<User> {
    return this.http.put<User>(`/api/users/${id}`, user);
  }

  deleteUser(id: number): Observable<void> {
    return this.http.delete<void>(`/api/users/${id}`);
  }
}
```

### Using Services with Observables

```typescript
import { Component, OnInit } from '@angular/core';
import { CommonModule } from '@angular/common';
import { UserService } from './services/user.service';

@Component({
  selector: 'app-user-list',
  standalone: true,
  imports: [CommonModule],
  template: `
    <div *ngIf="loading">Loading...</div>
    <ul *ngIf="!loading && users$ | async as users">
      <li *ngFor="let user of users">
        {{ user.name }} ({{ user.email }})
      </li>
    </ul>
    <p *ngIf="error$ | async as error" class="error">
      Error: {{ error }}
    </p>
  `
})
export class UserListComponent {
  users$ = this.userService.getUsers();
  loading = false;
  error$ = this.userService.error$;

  constructor(private userService: UserService) {}
}
```

---

## Testing {#testing}

### Unit Testing Services

```typescript
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { UserService } from './user.service';

describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService]
    });
    
    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  it('should fetch users', () => {
    const mockUsers = [{ id: 1, name: 'John' }];
    
    service.getUsers().subscribe(users => {
      expect(users.length).toBe(1);
      expect(users[0].name).toBe('John');
    });

    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    req.flush(mockUsers);
  });

  afterEach(() => {
    httpMock.verify();
  });
});
```

### Testing Components

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { UserListComponent } from './user-list.component';
import { UserService } from './user.service';

describe('UserListComponent', () => {
  let component: UserListComponent;
  let fixture: ComponentFixture<UserListComponent>;
  let userService: UserService;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [UserListComponent],
      providers: [UserService]
    }).compileComponents();

    fixture = TestBed.createComponent(UserListComponent);
    component = fixture.componentInstance;
    userService = TestBed.inject(UserService);
  });

  it('should display users', () => {
    const mockUsers = [{ id: 1, name: 'John', email: 'john@example.com' }];
    spyOn(userService, 'getUsers').and.returnValue(of(mockUsers));

    fixture.detectChanges();

    const list = fixture.nativeElement.querySelector('ul');
    expect(list.children.length).toBe(1);
  });
});
```

---

## Interview Questions {#interview-questions}

**Q: What's the difference between standalone components and NgModule?**

A: Standalone components eliminate the need for NgModule wrappers. They declare imports directly and can be used independently. NgModule groups related components, directives, pipes. Standalone is now the recommended approach in Angular 14+.

**Q: Explain Angular's dependency injection system.**

A: DI injects dependencies into classes via constructor or inject() function. Angular maintains injectors at different levels (root, feature, component) providing hierarchy of providers. Supports tokens, factories, and multi-providers.

**Q: What are Signals and when would you use them?**

A: Signals are fine-grained reactive primitives (Angular 16+) that track dependencies and update efficiently. Use them for performance-sensitive state. Computed signals auto-memoize, effects run side effects automatically.

**Q: How do guards protect routes?**

A: Guards (CanActivateFn) check conditions before navigating. authGuard prevents unauthorized access. canDeactivateFn warns before leaving. They're injectable functions that return true/false or navigate elsewhere.

**Q: Explain reactive forms vs template-driven forms.**

A: Reactive forms build form structure in TypeScript with FormBuilder, more testable and powerful. Template-driven forms use NgModel in template, simpler but less flexible. Reactive is preferred for complex validation.

---

## Best Practices Checklist

- [ ] Use standalone components
- [ ] Leverage signals for state
- [ ] Implement proper guards
- [ ] Use reactive forms
- [ ] Unsubscribe from observables
- [ ] Extract services for logic
- [ ] Test services and components
- [ ] Use trackBy in *ngFor
- [ ] Avoid memory leaks
- [ ] Use OnPush change detection
- [ ] Lazy load routes
- [ ] Provide at root level