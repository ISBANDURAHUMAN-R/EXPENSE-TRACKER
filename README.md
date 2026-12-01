# ◈ EXPENSE TRACKER — Personal Finance CLI

<p align="center">
  <img src="assets/banner.png" alt="EXPENSE-TRACKER Banner" width="100%">
</p>

<p align="center">
  A lightweight Python command-line application for recording, organizing, and analyzing personal expenses.
</p>

<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/Expense-Tracker/actions/workflows/ci.yml">
    <img src="https://github.com/ISBANDURAHUMAN-R/Expense-Tracker/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Interface-CLI-333333?style=for-the-badge" alt="CLI">
  <img src="https://img.shields.io/badge/Storage-CSV-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="CSV Storage">
</p>

---

## ✴︎ About

Expense Tracker is a Python command-line utility for tracking and organizing personal financial expenditures. It allows users to record daily spending, classify transactions by category, review transaction histories, and analyze spending metrics.

All expense records are stored locally in a CSV file, providing a simple and persistent way to manage financial data without requiring a database.

## ❖ Key Features

- **Add Expenses:** Record transactions with timestamps, categories, amounts, and descriptions.
- **Transaction History:** Display all recorded expenses in a tabular format.
- **Total Spending:** Calculate cumulative expenditure automatically.
- **Category Analysis:** Group expenses by category and generate summaries.
- **CSV Persistence:** Store and retrieve records using `expenses.csv`.
- **Command-Line Interface:** Manage expenses through an interactive menu.

## ➴ System Architecture

```mermaid
flowchart TD
    A["User"] --> B["Interactive CLI Menu"]
    B --> C{"Select Operation"}

    C -->|Add Expense| D["Expense Input"]
    C -->|View Records| E["View Expenses"]
    C -->|Calculate Total| F["Total Calculator"]
    C -->|Category Summary| G["Category Aggregator"]

    D --> H["Input Validation"]
    H --> I["Format Expense Record"]
    I --> J["CSV Writer"]
    J --> K[("expenses.csv")]

    K --> L["CSV Reader"]
    L --> E
    L --> F
    L --> G

    E --> M["Tabular Display"]
    F --> N["Total Spending"]
    G --> O["Category-wise Summary"]
```

## ⬢ Technologies Used

- **Python 3** — Application logic and data processing
- **CSV Module** — Local expense storage and retrieval
- **Datetime Module** — Transaction timestamps
- **Python Standard Library** — Core functionality without external dependencies

## ⟡ Requirements

- Python 3.8 or higher
- Terminal or command prompt

## ▲ Installation

**1. Clone the repository**

```bash
git clone https://github.com/ISBANDURAHUMAN-R/Expense-Tracker.git
cd Expense-Tracker
```

**2. Run the application**

```bash
python main.py
```

The application uses `expenses.csv` for local data storage.

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

Expense Tracker is an independently developed Python project focused on simple personal expense management and spending analysis.
