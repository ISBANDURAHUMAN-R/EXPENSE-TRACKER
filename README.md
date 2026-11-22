<p align="center">
  <img src="assets/banner.png" alt="EXPENSE-TRACKER Banner" width="100%">
</p>

# ◈ Expense Tracker

[![CI](https://github.com/ISBANDURAHUMAN-R/Expense-Tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/ISBANDURAHUMAN-R/Expense-Tracker/actions/workflows/ci.yml)

## ◆ About the Project
Expense Tracker is a Python command-line utility for tracking and organizing personal financial expenditures. It allows users to record daily spending, classify transactions by category, review full transaction histories, and analyze overall spending metrics stored in a local CSV file.

## ❖ Key Features
- Add new expense records with timestamps, categories, amounts, and descriptions.
- Tabular display of all logged expenditures.
- Automated calculation of cumulative spending.
- Category-wise expense grouping and summary generation.
- Persistent local storage using `expenses.csv`.

## ◆ System Architecture
```mermaid
graph TD
    subgraph CLI ["&nbsp; Console User Interface &nbsp;"]
        Menu["&nbsp; Interactive &nbsp;<br/>&nbsp; Menu Loop &nbsp;"] --> Option{"&nbsp; Selected Op? &nbsp;"}
        Option -- 1 --> AddExp["&nbsp; Add Expense &nbsp;"]
        Option -- 2 --> ViewExp["&nbsp; View Records &nbsp;"]
        Option -- 3 --> CalcTotal["&nbsp; Calculate &nbsp;<br/>&nbsp; Total &nbsp;"]
        Option -- 4 --> GroupCat["&nbsp; Category Summary &nbsp;"]
    end

    subgraph AnalyticsEngine ["&nbsp; Expenditure Processing Engine &nbsp;"]
        AddExp --> InputVal["&nbsp; Date &amp; Amount &nbsp;<br/>&nbsp; Validator &nbsp;"]
        InputVal --> RecordFormat["&nbsp; Record Tuple: &nbsp;<br/>&nbsp; Date • Cat • Amt &nbsp;"]
        ViewExp --> TabularFormat["&nbsp; Tabular Console &nbsp;<br/>&nbsp; Formatter &nbsp;"]
        CalcTotal --> SumAggregator["&nbsp; Accumulator &nbsp;<br/>&nbsp; Sum Engine &nbsp;"]
        GroupCat --> CatAggregator["&nbsp; Category &nbsp;<br/>&nbsp; Aggregator &nbsp;"]
    end

    subgraph FileStore ["&nbsp; Data Persistence Layer &nbsp;"]
        RecordFormat --> CSVWriter["&nbsp; CSV Append &nbsp;<br/>&nbsp; Stream &nbsp;"]
        CSVWriter --> CSV[("&nbsp; expenses.csv &nbsp;")]
        CSV --> CSVReader["&nbsp; CSV Read Stream &nbsp;"]
        CSVReader --> TabularFormat
        CSVReader --> SumAggregator
        CSVReader --> CatAggregator
    end
```

## ⬢ Technologies Used
- Python 3
- Python Standard Library (`csv`, `datetime`)

## § Requirements
- Python 3.8 or higher

## ▲ Installation & Execution
```bash
# Run the application
python main.py
```

## ※ Developer
Developer: ISBANDU RAHUMAN R  
GitHub: https://github.com/ISBANDURAHUMAN-R
