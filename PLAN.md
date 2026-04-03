# FuFuFinance — iOS Financial Management App

## Context

The user wants a personal iOS app to manage their complete financial picture: daily spending, income, taxes, and investments. They're not a finance expert, so the app should be straightforward and easy to use. The app should support **multiple data sources**: manual entry, CSV bank imports, and JSON file imports. Investment prices are updated via JSON import — the user will write external scripts to fetch market data and convert to the app's JSON format. All data is stored locally with SwiftData; no backend server or live API fetching.

## Tech Stack

- **iOS 17+** / **SwiftUI** / **SwiftData** (local storage)
- **Swift Charts** for reports
- **Zero third-party dependencies** — Apple frameworks only
- No backend server; user handles market data via external scripts → JSON import

## App Structure — 4 Tabs

```
Tab 1: Daily Spending    — Log & categorize expenses, set budgets
Tab 2: Income & Tax      — Track income sources, tax payments, deductible expenses
Tab 3: Investments       — Portfolio with manual entry + price updates via JSON import
Tab 4: Reports           — Charts & summaries across all financial data
```

Plus a Settings/Import area accessible from the toolbar for data import/export.

---

## Data Models (SwiftData)

### Transaction
- `id: UUID`, `title: String`, `amount: Decimal`, `date: Date`, `note: String`
- `type: TransactionType` — enum: `.expense`, `.income`, `.taxPayment`, `.taxDeductible`
- `category: Category?` — relationship

### Category
- `id: UUID`, `name: String`, `icon: String` (SF Symbol), `colorHex: String`
- `group: CategoryGroup` — enum: `.spending`, `.income`, `.tax`
- Inverse relationships to Transaction and Budget

### Budget
- `id: UUID`, `monthYear: Date` (normalized to 1st), `limit: Decimal`
- `category: Category?` — relationship

### Investment
- `id: UUID`, `symbol: String` (e.g. "AAPL", "bitcoin")
- `name: String`, `assetType: AssetType` — enum: `.stock`, `.crypto`, `.realEstate`, `.other`
- `shares: Double`, `costBasisPerShare: Double`
- `currentPrice: Double?`, `lastPriceUpdate: Date?`
- Computed: `totalCostBasis`, `currentValue`, `gainLoss`, `gainLossPercent`

### ImportRecord (audit trail)
- `id: UUID`, `importDate: Date`, `sourceType: String` (csv/json)
- `fileName: String`, `itemCount: Int`, `status: String`, `notes: String?`

---

## Import/Export System

### Canonical JSON Format
Scripts and the export feature produce this format:
```json
{
  "version": 1,
  "exportDate": "2026-04-03T12:00:00Z",
  "transactions": [
    { "date": "2026-03-15", "amount": 42.50, "type": "expense", "categoryName": "Groceries", "note": "Whole Foods" }
  ],
  "investments": [
    { "symbol": "AAPL", "name": "Apple Inc.", "assetType": "stock", "shares": 10, "costBasisPerShare": 178.25 }
  ],
  "categories": [...],
  "budgets": [...]
}
```
All arrays optional. A script that only produces transactions omits the other keys.

### CSV Import for Bank Statements
- State-machine CSV tokenizer (handles quoted fields, embedded commas)
- Header auto-detection with synonym matching (e.g. "Transaction Date" → date, "Debit" → amount)
- User confirmation screen for column mapping
- Preview before committing
- Duplicate detection: (date + amount + note) tuple

### File Picker
- SwiftUI `.fileImporter` (iOS 17+), supports `.csv` and `.json`
- `.fileExporter` for JSON backup export

### Import Flow
1. User taps Import → chooses CSV or JSON
2. File picker opens
3. For CSV: column mapping screen → preview → commit
4. For JSON: preview → commit
5. ImportRecord created for audit trail

---

## Investment Price Updates

No live API fetching in the app. The user will write external scripts that:
1. Fetch stock/crypto prices from APIs (Yahoo Finance, CoinGecko, etc.)
2. Convert to the canonical JSON format
3. Import into the app via the JSON import flow

The JSON format supports a `priceUpdates` array specifically for this use case:
```json
{
  "version": 1,
  "priceUpdates": [
    { "symbol": "AAPL", "currentPrice": 185.50, "asOf": "2026-04-03T16:00:00Z" },
    { "symbol": "bitcoin", "currentPrice": 65432.10, "asOf": "2026-04-03T16:00:00Z" }
  ]
}
```
The app matches by `symbol` and updates `currentPrice` + `lastPriceUpdate`.

---

## Project Structure

```
FuFuFinance/
├── FuFuFinanceApp.swift
├── ContentView.swift
├── Models/
│   ├── Transaction.swift
│   ├── Category.swift
│   ├── Budget.swift
│   ├── Investment.swift
│   └── ImportRecord.swift
├── Services/
│   ├── Import/
│   │   ├── ImportService.swift
│   │   ├── CSVParser.swift
│   │   ├── JSONImporter.swift
│   │   └── ColumnMapper.swift
│   └── Export/
│       └── JSONExporter.swift
├── ViewModels/
│   ├── SpendingViewModel.swift
│   ├── IncomeTaxViewModel.swift
│   ├── InvestmentViewModel.swift
│   ├── ReportViewModel.swift
│   └── ImportViewModel.swift
├── Views/
│   ├── Spending/
│   │   ├── SpendingListView.swift
│   │   ├── AddExpenseView.swift
│   │   ├── BudgetSectionView.swift
│   │   └── AddBudgetView.swift
│   ├── IncomeTax/
│   │   ├── IncomeTaxView.swift
│   │   ├── IncomeListView.swift
│   │   ├── AddIncomeView.swift
│   │   ├── TaxListView.swift
│   │   └── AddTaxPaymentView.swift
│   ├── Investments/
│   │   ├── PortfolioView.swift
│   │   ├── InvestmentDetailView.swift
│   │   └── AddInvestmentView.swift
│   ├── Reports/
│   │   ├── ReportsView.swift
│   │   ├── SpendingByCategoryChart.swift
│   │   ├── IncomeVsExpenseChart.swift
│   │   ├── SavingsTrendChart.swift
│   │   └── InvestmentPerformanceChart.swift
│   ├── Import/
│   │   ├── ImportMenuView.swift
│   │   ├── CSVColumnMappingView.swift
│   │   ├── ImportPreviewView.swift
│   │   └── ExportView.swift
│   └── Shared/
│       ├── CategoryPickerView.swift
│       ├── CurrencyTextField.swift
│       └── EmptyStateView.swift
├── Utilities/
│   ├── CurrencyFormatter.swift
│   ├── DateHelpers.swift
│   ├── ErrorTypes.swift
│   └── SeedData.swift
└── Assets.xcassets/
```

---

## Implementation Phases

### Phase 1: Foundation + Manual Entry
- Create project, SwiftData ModelContainer, all 5 models
- ContentView with 4-tab TabView
- Spending tab: full CRUD (list, add, edit, delete, search)
- Budget management with progress bars
- Category system with seed data
- CurrencyTextField, CategoryPickerView

### Phase 2: Income, Tax & Investment Tabs
- Income/Tax tab with segmented control, CRUD for both
- Tax summary card (income, deductions, tax paid)
- Investment tab: add/edit/delete holdings (manual price entry)
- Portfolio summary card

### Phase 3: Import/Export System
- JSON Codable structs (separate from @Model for testability)
- JSONImporter: parse + commit with duplicate detection
- CSVParser: state-machine tokenizer
- ColumnMapper: header synonym matching
- ImportMenuView + file picker integration
- CSVColumnMappingView for column confirmation
- ImportPreviewView with duplicate flagging
- JSONExporter + ExportView with .fileExporter
- ImportRecord audit trail

### Phase 4: Reports & Charts
- Spending by category donut chart (SectorMark)
- Income vs expenses bar chart
- Savings trend line chart
- Investment performance chart
- Date range filtering
- Tax yearly summary

### Phase 5: Polish
- Empty state views
- Delete confirmations
- Accessibility labels
- Unit tests for CSVParser, JSONImporter, ColumnMapper
- Unit tests for JSON price update import flow

---

## Verification Plan

1. **Build & run**: App compiles and launches in iOS 17 Simulator
2. **Manual entry**: Add expense → appears in list → budget progress updates
3. **Income/Tax**: Add income + tax payment → summary card correct
4. **Investment manual**: Add holding → shows in portfolio
5. **CSV import**: Import a sample bank CSV → column mapping → preview → commit → transactions appear
6. **JSON import**: Import a sample JSON → preview → commit → data appears
7. **JSON export**: Export all data → re-import → data matches
8. **Price update via JSON**: Import a `priceUpdates` JSON → investment prices update correctly
9. **Reports**: All charts render with real data, date filtering works
10. **Duplicate detection**: Import same CSV twice → duplicates flagged in preview
