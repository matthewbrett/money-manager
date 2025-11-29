# Money Manager

A web-based financial management application built with Angular 2, designed to help manage personal finances with tax calculations, transaction tracking, and data conversion utilities.

## Overview

Money Manager is a single-page application (SPA) that provides tools for:
- **Tax Calculation**: Calculate New Zealand income tax based on official tax bands
- **Transaction Management**: Track and filter financial transactions
- **Data Conversion**: Convert CSV and QIF (Quicken Interchange Format) files to JSON

## Features

### 1. Tax Calculator
- Calculate income tax based on New Zealand tax bands (2016 rates)
- Real-time tax calculation as you type
- Detailed tax breakdown by tax band
- Shows effective tax rate and net income
- Tax bands:
  - $0 - $14,000: 10.5%
  - $14,001 - $48,000: 17.5%
  - $48,001 - $70,000: 30%
  - $70,001+: 33%

### 2. Transaction Management
- View and manage financial transactions
- Filter transactions by:
  - Description/Payee
  - Date range (from/to dates)
- View detailed transaction information
- Connects to a REST API for transaction data

### 3. CSV/QIF Converter
- Convert CSV files to JSON format
- Convert QIF (Quicken Interchange Format) files to JSON
- Automatically parses dates and numeric values
- Useful for importing financial data from various sources

### 4. Custom Components
- Currency formatter pipe (NZ format)
- Checkbox container component with custom styling
- Reusable transaction list component

## Technology Stack

- **Framework**: Angular 2.0.0
- **Language**: TypeScript 2.0.2
- **UI**: Bootstrap 3.3.6
- **Module Loader**: SystemJS
- **Build Tool**: TypeScript Compiler (tsc)
- **Dev Server**: lite-server
- **Locale**: en-NZ (New Zealand)

## Project Structure

```
money-manager/
├── app/
│   ├── calculators/          # Tax calculator components and services
│   │   ├── tax-calculator.component.ts
│   │   ├── tax-calculator.component.html
│   │   ├── tax-calculator.component.css
│   │   └── tax-calculator.service.ts
│   ├── transactions/         # Transaction management components
│   │   ├── mm-transactions.component.ts
│   │   ├── mm-transactions-list.component.ts
│   │   ├── mm-transaction-detail.component.ts
│   │   └── mm-transaction.service.ts
│   ├── utilities/           # Utility components (CSV converter)
│   │   ├── csv-converter.component.ts
│   │   └── csv-converter.component.html
│   ├── models/              # Data models
│   │   ├── transaction.ts
│   │   ├── tax-band.ts
│   │   ├── tax-breakdown.ts
│   │   └── tax-calculation.ts
│   ├── shared/              # Shared components and pipes
│   │   ├── shared.module.ts
│   │   └── mm-currency-formatter.pipe.ts
│   ├── ui/                  # UI components
│   │   └── checkbox-container.component.ts
│   ├── app.module.ts        # Main application module
│   ├── app-routing.module.ts # Routing configuration
│   ├── app.component.ts     # Root component
│   └── main.ts              # Application entry point
├── index.html               # Main HTML file
├── package.json             # Dependencies and scripts
├── tsconfig.json            # TypeScript configuration
├── systemjs.config.js       # SystemJS module loader configuration
└── tslint.json             # TypeScript linting rules
```

## Getting Started

### Prerequisites

- Node.js (with npm)
- A modern web browser

### Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd money-manager
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

   This will:
   - Install all npm packages defined in `package.json`
   - Run `typings install` to install TypeScript type definitions

### Running the Application

Start the development server:
```bash
npm start
```

This command will:
1. Compile TypeScript files
2. Start the TypeScript compiler in watch mode (auto-recompiles on changes)
3. Start lite-server
4. Open the application in your default browser (typically at `http://localhost:3000`)

### Available Scripts

- `npm start` - Compile TypeScript and start development server
- `npm run tsc` - Compile TypeScript files once
- `npm run tsc:w` - Compile TypeScript in watch mode
- `npm run lint` - Run TSLint on TypeScript files
- `npm run lite` - Start lite-server only
- `npm run typings` - Manage TypeScript type definitions

## API Requirements

The transaction management feature expects a REST API running at:
```
http://localhost:3004/transactions
```

The API should return JSON with the following structure:
```json
[
  {
    "Date": "2024-01-15",
    "Payee": "Example Store",
    "Amount": 49.99
  }
]
```

You can use tools like [json-server](https://github.com/typicode/json-server) to create a mock API for development.

## Routes

The application includes the following routes:

- `/` - Redirects to `/tax-calculator`
- `/tax-calculator` - Tax calculation tool
- `/transactions` - Transaction list and filters
- `/transactions/:id` - Individual transaction details
- `/csv-converter` - CSV/QIF to JSON converter

## Browser Support

This application uses Angular 2 and requires:
- Modern browsers with ES6 support
- Polyfills are included for older browsers (via core-js)

## Development Notes

### TypeScript Configuration
- Target: ES5
- Module: CommonJS
- Source maps enabled for debugging
- Strict null checks disabled (Angular 2 era)

### Linting
Run `npm run lint` to check code quality. The project uses TSLint with verbose output.

### Date Handling
The application includes custom date parsing logic that handles various date formats:
- Supports both US and international date formats
- Automatically handles 2-digit years (assumes 2000s, adjusts for future dates)
- Normalizes dates to ISO 8601 format (YYYY-MM-DD)

## Known Limitations

1. **Legacy Angular Version**: This project uses Angular 2.0.0, which is significantly outdated. Consider upgrading to a modern Angular version for production use.
2. **Hard-coded Tax Bands**: Tax bands are hard-coded for New Zealand (2016 rates) and would need updating for current rates or other jurisdictions.
3. **Local API Dependency**: Transaction features require a local API server running on port 3004.
4. **No Data Persistence**: The CSV converter only provides conversion output; it doesn't save or persist data.
5. **Limited Browser Testing**: Primarily tested in modern Chrome/Firefox browsers.

## Future Enhancements

Potential improvements for the project:
- Upgrade to modern Angular (17+)
- Add user authentication and data persistence
- Support multiple tax jurisdictions
- Add budget tracking and financial reporting
- Implement charts and visualizations
- Add export functionality for reports
- Mobile-responsive design improvements
- Unit and integration tests

## Author

Matthew Brett

## License

ISC
