# Architecture Documentation

This document provides technical details about the Money Manager application architecture, design patterns, and implementation details.

## Application Architecture

### High-Level Overview

Money Manager follows Angular 2's component-based architecture with a modular design pattern:

```
┌─────────────────────────────────────────────────────┐
│                   index.html                         │
│               (Bootstrap & SystemJS)                 │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│                  AppModule                           │
│            (Root Module)                             │
└──────────────────────┬──────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
┌──────────────┐ ┌──────────┐ ┌────────────────┐
│ Tax          │ │Transaction│ │   Utilities    │
│ Calculator   │ │ Management│ │  (CSV Conv.)   │
│   Module     │ │   Module  │ │    Module      │
└──────────────┘ └──────────┘ └────────────────┘
```

### Module System

#### Core Modules

1. **AppModule** (`app/app.module.ts`)
   - Root module that bootstraps the application
   - Imports: BrowserModule, FormsModule, HttpModule, AppRoutingModule, SharedModule
   - Declares all components
   - Configures application-wide providers

2. **AppRoutingModule** (`app/app-routing.module.ts`)
   - Defines application routes
   - Exports routable components
   - Uses RouterModule.forRoot() for root-level routing

3. **SharedModule** (`app/shared/shared.module.ts`)
   - Contains shared components, pipes, and directives
   - Currently exports CurrencyFormatter pipe

### Component Architecture

#### Component Hierarchy

```
AppComponent (Root)
├── TaxCalculator
│   └── CheckboxContainer (UI component)
├── Transactions
│   └── TransactionsList
│       └── TransactionDetail
└── CsvConverter
```

#### Key Components

##### 1. Tax Calculator
**File**: `app/calculators/tax-calculator.component.ts`

**Responsibility**: Calculate income tax based on NZ tax bands

**Dependencies**:
- TaxCalculatorService (injected)

**Data Flow**:
```
User Input (income) → calculateTax() → TaxCalculatorService
                                     ↓
                          TaxCalculation (tax + breakdowns)
                                     ↓
                            View updates via binding
```

**Key Features**:
- Two-way data binding with `[(ngModel)]`
- Real-time calculation on keyup events
- Displays tax breakdown table

##### 2. Transaction Management
**Files**:
- `app/transactions/mm-transactions.component.ts`
- `app/transactions/mm-transactions-list.component.ts`
- `app/transactions/mm-transaction-detail.component.ts`

**Responsibility**: Display and filter financial transactions

**Dependencies**:
- TransactionService (injected)
- HttpModule for API calls

**Data Flow**:
```
Component Init → TransactionService.getTransactions()
                          ↓
                 HTTP GET to localhost:3004/transactions
                          ↓
                 mapTransactions() - Parse and transform
                          ↓
                 filter() - Apply user filters
                          ↓
                 Observable<Transaction[]>
                          ↓
                 View (async pipe or subscription)
```

**Filtering Mechanism**:
- Uses RxJS operators (map, filter)
- Filters applied on Observable stream
- Supports description and date range filtering

##### 3. CSV Converter
**File**: `app/utilities/csv-converter.component.ts`

**Responsibility**: Convert CSV/QIF files to JSON

**Key Methods**:

1. `csvJSON(csv: string)`
   - Splits CSV by newlines
   - Parses headers from first line
   - Maps data rows to JSON objects
   - Handles type conversion (numbers, dates, strings)

2. `qifJSON(qif: string)`
   - Parses QIF format line by line
   - Uses state machine pattern for transaction parsing
   - Handles QIF control codes (D=Date, T=Amount, P=Payee, etc.)
   - Supports split transactions

3. `parseDate(str: string, format: string)`
   - Normalizes various date formats
   - Handles 2-digit years with intelligent century detection
   - Supports US and international date formats
   - Returns ISO 8601 format (YYYY-MM-DD)

### Services

#### 1. TaxCalculatorService
**File**: `app/calculators/tax-calculator.service.ts`

**Responsibility**: Business logic for tax calculations

**Methods**:

- `getTaxBands()`: Returns array of TaxBand objects
- `calculateTax(income: number)`: Calculates tax using progressive tax bands

**Algorithm**:
```typescript
For each tax band:
  If income exceeds band.end:
    tax += (band.end - band.start) × band.rate
  Else if income > band.start:
    tax += (income - band.start) × band.rate
  Create TaxBreakdown for this band
Return TaxCalculation (total tax + breakdowns)
```

#### 2. TransactionService
**File**: `app/transactions/mm-transaction.service.ts`

**Responsibility**: Fetch and transform transaction data

**Methods**:

- `getTransactions(filter)`: Returns Observable<Transaction[]>
- `getTransaction(id)`: Returns Observable<Transaction> for single transaction
- `mapTransactions(response)`: Transforms HTTP response to Transaction objects
- `parseDate(str, format)`: Converts date strings to ISO format

**HTTP Integration**:
- Uses Angular's HttpModule
- Endpoint: `http://localhost:3004/transactions`
- Returns RxJS Observable
- Applies transformation pipeline (map → filter)

### Data Models

#### Transaction
**File**: `app/models/transaction.ts`

```typescript
class Transaction {
  id: number
  date: Date
  payee: string
  amount: number
}
```

#### TaxBand
**File**: `app/models/tax-band.ts`

```typescript
class TaxBand {
  start: number      // Lower bound of income range
  end: number | null // Upper bound (null for highest band)
  rate: number       // Tax rate (decimal, e.g., 0.105 for 10.5%)
}
```

#### TaxBreakdown
**File**: `app/models/tax-breakdown.ts`

```typescript
class TaxBreakdown {
  taxBand: TaxBand
  taxPayable: number  // Tax owed in this band
}
```

#### TaxCalculation
**File**: `app/models/tax-calculation.ts`

```typescript
class TaxCalculation {
  tax: number                    // Total tax
  taxBreakdowns: TaxBreakdown[]  // Per-band breakdown
}
```

### Routing Strategy

**Configuration**: `app/app-routing.module.ts`

```typescript
Routes:
- '' → redirectTo: 'tax-calculator'
- 'tax-calculator' → TaxCalculator component
- 'csv-converter' → CsvConverter component
- 'transactions' → Transactions component
- 'transactions/:id' → TransactionDetail component (parameterized)
```

**Navigation**:
- Uses `RouterModule.forRoot(routes)` for hash-based routing
- `<router-outlet>` in AppComponent renders active route
- `[routerLink]` directives for navigation

### Dependency Injection

Angular's DI system is used throughout:

```typescript
AppModule providers:
├── LOCALE_ID → 'en-NZ'
├── TaxCalculatorService
└── TransactionService

Component-level injection:
- Constructor injection pattern
- Services marked with @Injectable()
```

### Data Binding Patterns

#### One-Way Binding
```html
<!-- Property binding -->
<span>{{tax | currency:'NZD':true}}</span>

<!-- Attribute binding -->
<mm-transactions-list [transactions]="transactions">
```

#### Two-Way Binding
```html
<!-- NgModel directive -->
<input [(ngModel)]="income" (keyup)="calculateTax()" />
```

#### Event Binding
```html
<!-- Click events -->
<button (click)="calculateTax()">Calculate</button>
```

### Pipes (Custom)

#### CurrencyFormatter
**File**: `app/shared/mm-currency-formatter.pipe.ts`

**Usage**: `{{value | mycurrency}}`

**Implementation**:
- Uses Angular's DecimalPipe internally
- Configured for 'en-NZ' locale
- Formats to 2 decimal places

### RxJS Integration

**File**: `app/rxjs-extensions.ts`

Imports commonly used RxJS operators:
- `map` - Transform observable values
- `filter` - Filter observable streams
- Observable utilities

**Usage Pattern**:
```typescript
this.http.get(url)
  .map(response => this.transform(response))
  .filter(items => this.filterLogic(items))
```

### Build System

#### TypeScript Compilation

**Configuration**: `tsconfig.json`

```json
{
  "target": "es5",           // Output ES5 for browser compatibility
  "module": "commonjs",      // Use CommonJS modules
  "moduleResolution": "node",
  "sourceMap": true,         // Enable debugging
  "emitDecoratorMetadata": true,  // Required for Angular
  "experimentalDecorators": true, // Enable decorators
  "removeComments": false,
  "noImplicitAny": false    // Lenient type checking
}
```

#### Module Loading

**SystemJS Configuration**: `systemjs.config.js`

- Maps module names to file paths
- Configures package locations for Angular modules
- Transpiles TypeScript in browser (development mode)

**Bootstrap Process**:
1. Load polyfills (core-js, zone.js, reflect-metadata)
2. Load SystemJS
3. Configure SystemJS (systemjs.config.js)
4. `System.import('app')` loads main.ts
5. main.ts bootstraps AppModule
6. Angular renders AppComponent

### Development Workflow

```
Code Change (*.ts)
      ↓
TypeScript Compiler (tsc -w)
      ↓
JavaScript Output (*.js)
      ↓
lite-server detects change
      ↓
Browser auto-refresh
      ↓
SystemJS loads updated modules
```

### Performance Considerations

1. **Change Detection**
   - Default change detection strategy
   - Runs on every browser event
   - Consider OnPush strategy for optimization

2. **HTTP Caching**
   - No caching implemented
   - Each navigation re-fetches data
   - Could benefit from service-level caching

3. **Bundle Size**
   - SystemJS loads modules individually
   - No bundling/minification in development
   - Production would benefit from ahead-of-time (AOT) compilation

### Security Considerations

1. **API Communication**
   - Uses HTTP (not HTTPS) for local development
   - No authentication/authorization implemented
   - API endpoint is hard-coded

2. **Input Validation**
   - Limited input sanitization
   - Angular provides XSS protection via template sanitization
   - CSV/QIF parsing could be vulnerable to malformed input

3. **Date Parsing**
   - Custom date parsing logic
   - Could fail on unexpected formats
   - No timezone handling

### Testing Strategy

**Current State**: No tests implemented

**Recommended Approach**:
- Unit tests with Jasmine/Karma
- Component tests with TestBed
- Service tests with HttpTestingController
- E2E tests with Protractor (or modern alternative like Cypress)

## Code Patterns and Conventions

### Naming Conventions

- **Components**: PascalCase (e.g., `TaxCalculator`)
- **Services**: PascalCase with "Service" suffix (e.g., `TaxCalculatorService`)
- **Files**: kebab-case (e.g., `tax-calculator.component.ts`)
- **Component prefix**: `mm-` for Money Manager (e.g., `<mm-app>`)

### File Organization

```
feature.component.ts    // Component logic
feature.component.html  // Template
feature.component.css   // Styles
feature.service.ts      // Business logic/API
```

### TypeScript Usage

- ES6 arrow functions for callbacks
- `var` instead of `let`/`const` (older style)
- Limited use of TypeScript strict features
- Decorators for Angular metadata (@Component, @Injectable, etc.)

## Migration Path

For modernizing this application:

1. **Upgrade Angular**: 2.0 → 17+ (incremental upgrades recommended)
2. **Replace SystemJS**: Use Angular CLI with webpack
3. **Update TypeScript**: Enable strict mode, use modern syntax
4. **Add Testing**: Implement unit and E2E tests
5. **State Management**: Consider NgRx for complex state
6. **Reactive Forms**: Replace template-driven forms
7. **Lazy Loading**: Implement route-based code splitting
8. **PWA Features**: Add service workers for offline support

## Resources

- [Angular 2 Documentation (archived)](https://v2.angular.io/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [RxJS Documentation](https://rxjs.dev/)
- [SystemJS Documentation](https://github.com/systemjs/systemjs)
