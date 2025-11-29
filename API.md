# API Documentation

This document describes the external API requirements and internal service APIs used in the Money Manager application.

## External API Requirements

### Transaction API

The application expects a REST API to be running locally for transaction management features.

#### Base URL
```
http://localhost:3004
```

#### Endpoints

##### GET /transactions

Retrieves all transactions.

**Request**
```http
GET http://localhost:3004/transactions
```

**Response**
```json
HTTP/1.1 200 OK
Content-Type: application/json

[
  {
    "Date": "2024-01-15",
    "Payee": "Grocery Store",
    "Amount": -125.50
  },
  {
    "Date": "2024-01-16",
    "Payee": "Salary Deposit",
    "Amount": 5000.00
  },
  {
    "Date": "15/1/24",
    "Payee": "Coffee Shop",
    "Amount": -4.50
  }
]
```

**Field Descriptions**

| Field | Type | Description | Format |
|-------|------|-------------|--------|
| Date | String | Transaction date | Flexible format (ISO, DD/MM/YY, etc.) |
| Payee | String | Transaction description or merchant name | Free text |
| Amount | Number | Transaction amount | Negative for expenses, positive for income |

**Date Format Notes**
- The API can return dates in various formats
- The application normalizes dates using `parseDate()` function
- Supported formats:
  - ISO 8601: `YYYY-MM-DD`
  - Short format: `DD/MM/YY` or `MM/DD/YY`
  - With separators: `/`, `-`, or space
  - 2-digit years are automatically converted to 4-digit years (20xx)

### Setting Up a Mock API

For development and testing, you can use [json-server](https://github.com/typicode/json-server):

#### 1. Install json-server
```bash
npm install -g json-server
```

#### 2. Create a data file
Create `db.json` in your project root:

```json
{
  "transactions": [
    {
      "Date": "2024-01-01",
      "Payee": "Opening Balance",
      "Amount": 1000.00
    },
    {
      "Date": "2024-01-05",
      "Payee": "Supermarket",
      "Amount": -150.00
    },
    {
      "Date": "2024-01-10",
      "Payee": "Rent Payment",
      "Amount": -1200.00
    },
    {
      "Date": "2024-01-15",
      "Payee": "Salary",
      "Amount": 5000.00
    },
    {
      "Date": "2024-01-18",
      "Payee": "Electricity Bill",
      "Amount": -85.50
    },
    {
      "Date": "2024-01-20",
      "Payee": "Restaurant",
      "Amount": -65.00
    },
    {
      "Date": "2024-01-25",
      "Payee": "Online Shopping",
      "Amount": -120.00
    }
  ]
}
```

#### 3. Start the server
```bash
json-server --watch db.json --port 3004
```

The API will be available at `http://localhost:3004/transactions`.

## Internal Service APIs

### TaxCalculatorService

**File**: `app/calculators/tax-calculator.service.ts`

Service for calculating New Zealand income tax.

#### Methods

##### getTaxBands()

Returns the current tax band configuration.

```typescript
getTaxBands(): TaxBand[]
```

**Returns**
```typescript
[
  TaxBand { start: 0, end: 14000, rate: 0.105 },
  TaxBand { start: 14001, end: 48000, rate: 0.175 },
  TaxBand { start: 48001, end: 70000, rate: 0.30 },
  TaxBand { start: 70001, end: null, rate: 0.33 }
]
```

##### calculateTax(income: number)

Calculates total tax and breakdown by tax band.

```typescript
calculateTax(income: number): TaxCalculation
```

**Parameters**
- `income` (number): Annual income in NZD

**Returns**
```typescript
TaxCalculation {
  tax: number,              // Total tax owed
  taxBreakdowns: [          // Breakdown by band
    TaxBreakdown {
      taxBand: TaxBand,
      taxPayable: number    // Tax owed in this band
    },
    ...
  ]
}
```

**Example**
```typescript
const service = new TaxCalculatorService();
const result = service.calculateTax(75000);

// result.tax ≈ 14020
// result.taxBreakdowns = [
//   { taxBand: TaxBand(0-14000, 10.5%), taxPayable: 1470 },
//   { taxBand: TaxBand(14001-48000, 17.5%), taxPayable: 5950 },
//   { taxBand: TaxBand(48001-70000, 30%), taxPayable: 6600 },
//   { taxBand: TaxBand(70001+, 33%), taxPayable: 1650 }
// ]
```

**Tax Calculation Algorithm**
```
For each tax band:
  If income exceeds band.end:
    Tax in band = (band.end - band.start) × band.rate
  Else if income > band.start:
    Tax in band = (income - band.start) × band.rate
  Else:
    Tax in band = 0

Total tax = Sum of tax in all bands
```

### TransactionService

**File**: `app/transactions/mm-transaction.service.ts`

Service for fetching and filtering transactions.

#### Methods

##### getTransactions(filter?: Function)

Fetches transactions from the API with optional filtering.

```typescript
getTransactions(
  filter?: (transaction: Transaction) => boolean
): Observable<Transaction[]>
```

**Parameters**
- `filter` (optional): Filter function applied to each transaction

**Returns**
- `Observable<Transaction[]>`: Stream of filtered transactions

**Example**
```typescript
// Get all transactions
this.transactionService.getTransactions()
  .subscribe(transactions => {
    console.log(transactions);
  });

// Get only expenses
this.transactionService.getTransactions(
  t => t.amount < 0
).subscribe(expenses => {
  console.log(expenses);
});
```

##### getTransaction(id: number)

Fetches a single transaction by ID.

```typescript
getTransaction(id: number): Observable<Transaction>
```

**Parameters**
- `id` (number): Transaction ID

**Returns**
- `Observable<Transaction>`: Single transaction or undefined

**Example**
```typescript
this.transactionService.getTransaction(5)
  .subscribe(transaction => {
    if (transaction) {
      console.log(transaction.payee);
    }
  });
```

##### parseDate(str: string, format: string)

Parses and normalizes date strings.

```typescript
parseDate(str: string, format: string): string
```

**Parameters**
- `str` (string): Date string to parse
- `format` (string): Date format hint ('us' for US format, '' for international)

**Returns**
- `string`: Normalized date in ISO 8601 format (YYYY-MM-DD)

**Examples**
```typescript
parseDate('15/1/24', '') // → '2024-01-15'
parseDate('1/15/24', 'us') // → '2024-01-15'
parseDate('2024-01-15', '') // → '2024-01-15' (already ISO)
parseDate('15-1-2024', '') // → '2024-01-15'
```

**Format Detection**
- If year is 4 digits and first, assumes ISO format
- If day/month is single digit, pads with zero
- If year is 2 digits:
  - Assumes 20xx
  - If resulting year > current year, subtracts 100 (assumes 19xx)
- US format: MM/DD/YYYY
- International format: DD/MM/YYYY

## Data Models

### Transaction

```typescript
class Transaction {
  id: number;        // Unique identifier (assigned by service)
  date: Date;        // Transaction date
  payee: string;     // Description or merchant
  amount: number;    // Amount (negative = expense)

  constructor(id: number, date: Date, payee: string, amount: number)
}
```

### TaxBand

```typescript
class TaxBand {
  start: number;      // Lower income threshold
  end: number | null; // Upper threshold (null = no upper limit)
  rate: number;       // Tax rate as decimal (0.105 = 10.5%)

  constructor(start: number, end: number | null, rate: number)
}
```

### TaxBreakdown

```typescript
class TaxBreakdown {
  taxBand: TaxBand;     // Associated tax band
  taxPayable: number;   // Tax owed in this band

  constructor(taxBand: TaxBand, taxPayable: number)
}
```

### TaxCalculation

```typescript
class TaxCalculation {
  tax: number;                      // Total tax
  taxBreakdowns: TaxBreakdown[];    // Per-band breakdown

  constructor(tax: number, taxBreakdowns: TaxBreakdown[])
}
```

## HTTP Integration

### Request Pipeline

```
Component
   ↓
Service.getTransactions()
   ↓
Http.get('http://localhost:3004/transactions')
   ↓
Observable<Response>
   ↓
.map(mapTransactions) → Transform response to Transaction[]
   ↓
.map(filter) → Apply user filter
   ↓
Observable<Transaction[]>
   ↓
Component (subscription or async pipe)
```

### Response Transformation

The `mapTransactions` method:
1. Parses JSON response
2. Assigns sequential IDs (starting at 1)
3. Parses date strings to Date objects
4. Creates Transaction instances

```typescript
// API Response
{
  "Date": "15/1/24",
  "Payee": "Store",
  "Amount": -50.00
}

// Transformed to
Transaction {
  id: 1,
  date: Date('2024-01-15'),
  payee: "Store",
  amount: -50.00
}
```

## Error Handling

### Current Implementation

The application has minimal error handling:
- No HTTP error interceptors
- No user-facing error messages
- Errors logged to console only

### Recommended Improvements

```typescript
// Add error handling to service
getTransactions(filter) {
  return this.http.get(url)
    .map(this.mapTransactions)
    .catch(error => {
      console.error('Failed to fetch transactions', error);
      return Observable.of([]); // Return empty array on error
    });
}

// Or in component
this.transactionService.getTransactions()
  .subscribe(
    transactions => this.transactions = transactions,
    error => this.errorMessage = 'Failed to load transactions'
  );
```

## CORS Considerations

If deploying the application to a different domain than the API:

1. **API Configuration**: Enable CORS headers
   ```
   Access-Control-Allow-Origin: *
   Access-Control-Allow-Methods: GET, POST, OPTIONS
   Access-Control-Allow-Headers: Content-Type
   ```

2. **json-server**: CORS is enabled by default

3. **Production API**: Configure CORS middleware appropriately

## Future API Enhancements

Potential additions for a production system:

1. **Authentication**
   ```
   GET /transactions
   Authorization: Bearer <token>
   ```

2. **Pagination**
   ```
   GET /transactions?page=1&limit=50
   ```

3. **Filtering**
   ```
   GET /transactions?from=2024-01-01&to=2024-12-31&payee=store
   ```

4. **Sorting**
   ```
   GET /transactions?sort=date&order=desc
   ```

5. **CRUD Operations**
   ```
   POST /transactions          # Create
   PUT /transactions/:id       # Update
   DELETE /transactions/:id    # Delete
   ```

6. **Categories/Tags**
   ```json
   {
     "id": 1,
     "date": "2024-01-15",
     "payee": "Grocery Store",
     "amount": -125.50,
     "category": "Food",
     "tags": ["groceries", "weekly-shop"]
   }
   ```

7. **Bulk Import**
   ```
   POST /transactions/import
   Content-Type: application/json

   { "transactions": [...] }
   ```
