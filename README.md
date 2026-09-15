# Nani_Portifolio_Tracker

# Wealth Terminal — Nagababu

> A personal wealth and portfolio tracking dashboard built as a lightweight web application with automatic portfolio calculations and Google Sheets synchronization.

**Wealth Terminal** is a personal portfolio management system designed to track investments, monitor wealth allocation, and stay focused on a long-term financial goal.

The application provides a centralized dashboard for recording investment transactions, calculating portfolio performance, tracking individual holdings, and monitoring progress toward a predefined wealth target.

---

## ✨ Features

### 📊 Dashboard

The dashboard provides an overview of the complete portfolio, including:

* Total invested amount
* Current portfolio value
* Total profit / loss
* Portfolio return percentage
* Total number of transactions
* Portfolio goal progress
* Remaining amount required to reach the goal
* Amount required to reach the next 10% milestone
* Category allocation charts

The dashboard automatically calculates the portfolio status from the stored transaction data.

---

### 💰 Investment Categories

Transactions are automatically organized into investment categories.

Supported categories include:

* Mutual Funds
* Stocks / Equity
* Fixed Deposits
* Gold
* Bonds
* Cash
* Savings
* EPF / PPF
* NPS
* Other Investments

Each category displays:

* Current value
* Portfolio allocation %
* Invested amount
* Profit / Loss
* Return %
* Percentage contribution toward the overall goal

---

### 📈 Portfolio Holdings

The Holdings section provides a consolidated view of individual investments.

It tracks:

* Investment / security name
* Category
* Quantity / units
* Average cost
* Total invested amount
* Current value
* Profit / Loss
* Return %
* Portfolio allocation %

Holdings are calculated automatically from the recorded transactions.

---

### 📊 Mutual Funds & Stocks

Dedicated sections are available for:

* Mutual Funds
* Stocks
* ETFs

These sections provide a focused view of the corresponding holdings and their:

* Total invested value
* Current portfolio value
* Profit / Loss
* Individual holdings

The application navigation includes dedicated views for Mutual Funds and Stocks.

---

### 🎯 Goal Tracker

The Goal Tracker is designed around a long-term wealth target.

The current configuration uses:

**Target:** ₹1.19 Crore
**Target Date:** 1 April 2035

The tracker automatically calculates:

* Current portfolio value
* Remaining amount
* Completion percentage
* Required monthly contribution
* Required weekly contribution
* Required daily contribution

The target date can also be updated from the Goal Tracker.

---

### 📈 Progress History

The Progress History section visualizes portfolio growth over time.

It provides:

* Starting invested value
* Current portfolio value
* Portfolio growth
* Growth percentage
* Historical portfolio growth chart

---

### 🧾 Transaction Management

Transactions can be added, edited, filtered, and deleted.

Supported transaction types:

* `BUY`
* `SELL`
* `SIP`
* `DIVIDEND`
* `INTEREST`
* `DEPOSIT`
* `WITHDRAWAL`

Transaction records can contain:

* Asset type
* Investment / security name
* Symbol / ISIN
* Category
* Transaction type
* Date
* Time
* Quantity / units
* Price per unit
* Transaction amount
* Current price
* Current total value
* Brokerage / charges
* Taxes / other charges
* Notes

---

## 🧮 Automatic Portfolio Calculations

The application calculates portfolio values directly from transaction history.

For unit-based investments such as Mutual Funds, Stocks, ETFs, Gold and Bonds, the system tracks quantities and investment cost.

It calculates:

* Average cost
* Current value
* Unrealized profit / loss
* Realized profit / loss
* Dividends and interest
* Portfolio-level profit / loss
* Category-level allocation
* Goal completion percentage

Sell transactions also reduce the corresponding holding quantity and calculate realized profit / loss based on the average cost.

---

## 🔄 Google Sheets Synchronization

The application supports automatic synchronization with a connected Google Sheet.

When a transaction is saved:

1. The transaction is stored locally.
2. The application sends the transaction to the connected Google Apps Script endpoint.
3. The transaction receives a sync status.
4. The dashboard displays the current synchronization state.

The application can also pull transaction data back from Google Sheets using the refresh functionality.

> **Important:** The Google Apps Script endpoint is configured inside the HTML application. If you fork this project, replace it with your own endpoint rather than using another user's endpoint.

---

## 💾 Local Data Storage

The application uses browser `localStorage` for local persistence.

It stores:

* Transactions
* Application settings

This allows the application to restore previously stored information when reopened.

---

## ⚙️ Settings

The Settings section allows configuration of:

* Name
* Target amount
* Target date

The default profile is configured for **Nagababu**, with a ₹1.19 Crore target and a target date of April 1, 2035.

---

## 📱 Responsive Design

The interface is designed to work across:

* Desktop
* Tablet
* Mobile

On smaller screens, the sidebar changes to a mobile bottom navigation bar and a floating action button is provided for quickly adding transactions.

---

## 🎨 Design

The application uses a dark financial-terminal inspired interface featuring:

* Dark UI
* Gold accent colors
* Responsive cards
* Portfolio progress indicators
* Data tables
* Interactive charts
* Responsive navigation

The UI uses **Fraunces** for display typography and **IBM Plex Mono** for the terminal/data interface.

---

## 🛠️ Technology Stack

This project is intentionally lightweight and does not require a frontend framework.

### Frontend

* HTML5
* CSS3
* JavaScript
* CSS Grid
* Responsive CSS

### Charts

* Chart.js

### Storage

* Browser LocalStorage

### Backend / Data Sync

* Google Apps Script
* Google Sheets

## The application loads Chart.js from its CDN and communicates with the Google Apps Script web app for synchronization.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/wealth-terminal.git
cd wealth-terminal
```

### 2. Open the application

Since the project is a standalone HTML application, you can open:

```text
Updated_webpage_data.html
```

directly in a modern browser.

For local development, you can also use a simple HTTP server:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

---

## 🔗 Google Sheets Setup

To use automatic Google Sheets synchronization:

1. Create a Google Sheet for your portfolio data.
2. Create a Google Apps Script project connected to the sheet.
3. Implement the required transaction API endpoints.
4. Deploy the Apps Script as a Web App.
5. Copy the Web App URL.
6. Replace the existing `DEFAULT_SHEET_URL` in the HTML file with your own endpoint.

## The application sends transaction actions together with relevant goal settings to the configured endpoint.

## 📂 Project Structure

```text
wealth-terminal/
│
├── Updated_webpage_data.html
└── README.md
```

The current application is packaged as a single HTML file containing:

* HTML structure
* CSS styling
* JavaScript logic
* Portfolio calculations
* UI rendering
* Chart configuration
* Local storage
* Google Sheets synchronization

---

## 🔐 Privacy & Security

This project is intended for personal portfolio tracking.

Before publishing the project publicly:

* Replace the configured Google Apps Script endpoint with your own.
* Do not commit private API keys or credentials.
* Do not store sensitive financial credentials inside the HTML.
* Review Google Sheet sharing permissions.
* Avoid publishing personal transaction data.

---

## 📌 Current Navigation

```text
Dashboard
Categories
Holdings
Mutual Funds
Stocks
Goal Tracker
Progress History
Transactions
Settings
```

---

## 📊 Supported Asset Types

```text
Mutual Fund
Stock
ETF
Gold
FD
Bond
PPF
EPF
NPS
Cash
Savings
Other
```

---

## 📝 Roadmap

Possible future improvements:

* [ ] Automatic live stock prices
* [ ] Automatic mutual fund NAV updates
* [ ] Import transactions from CSV
* [ ] Export portfolio reports
* [ ] Advanced portfolio analytics
* [ ] XIRR calculation
* [ ] CAGR calculation
* [ ] SIP tracking
* [ ] Dividend tracking dashboard
* [ ] Asset allocation targets
* [ ] Multiple financial goals
* [ ] Monthly investment recommendations
* [ ] Authentication and multi-user support
* [ ] PWA / installable mobile application
* [ ] Automated backups

---

## ⚠️ Disclaimer

This application is a **personal portfolio tracking and visualization tool**.

It is not intended to provide financial, investment, tax, or legal advice.

All investment decisions should be made independently after considering your own financial situation and, where appropriate, consulting a qualified financial professional.

---

## 👤 Author

**Nagababu**

### Wealth Terminal

> **Track the money. Understand the growth. Stay focused on the goal.**

---

## ⭐ Contributing

This project is primarily designed as a personal wealth-management application.

If you fork or extend it, feel free to improve the calculations, UI, integrations, analytics, or reporting capabilities.

If you find the project useful, consider giving it a ⭐ on GitHub.
