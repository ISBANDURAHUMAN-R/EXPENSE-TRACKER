## About the Project

<p align="center">

<img src="https://github.com/ISBANDURAHUMAN-R/Expense-Tracker/actions/workflows/ci.yml/badge.svg" alt="CI">   <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">   <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white" alt="Python 3.8+">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
*No explicit structure section.*
```

❖ Key Features

*List features here.*

➵ Quick Start

*Fast start instructions.*

⬢ Technologies Used

*List tech.*

➴ System Architecture

```mermaid
graph TD
    subgraph CLI ["Console UI"]
        Menu["Interactive<br/>Menu\\nnLoop"] --> Option{"Selected Op?"}
        Option -- 1 --> AddExp["Add Expense"]
        Option -- 2 --> ViewExp["View Records"]
        Option -- 3 --> CalcTotal["Calculate Total"]
        Option -- 4 --> GroupCat["Category Summary"]
    end

    subgraph AnalyticsEngine ["Processing Engine"]
        AddExp --> InputVal["Date\n&\nAmount<br/>Validato\nr"]
        InputVal --> RecordFormat["Record\nTuple:<br/>Da\nte, Cat,\nAmt"]
        ViewExp --> TabularFormat["Tabular\nConsole<br/>\nFormatter"]
        CalcTotal --> SumAggregator["Accumulator<br/>Sum\n\nEngine"]
        GroupCat --> CatAggregator["Category<br/>Aggregat\n\nor"]
    end

    subgraph FileStore ["Data Persistence"]
        RecordFormat --> CSVWriter["CSV\nAppend<br/>Strea\nm"]
        CSVWriter --> CSV[("expenses.csv")]
        CSV --> CSVReader["CSV Read Stream"]
        CSVReader --> TabularFormat
        CSVReader --> SumAggregator
        CSVReader --> CatAggregator
    end
```

```mermaid
flowchart TD
    Start["Run python main.py"] --> Menu["Show\nExpense<br/>Men\nu\nOptions"]
    Menu --> Choice{"User Action"}
    Choice -- Add --> Validate["Validate\nDate\n&<br/>Numeric\nAmount"]
    Validate --> Append["Append\nRow\nto<br/>expenses.c\nsv"]
    Choice -- View / Totals --> Read["Read\nRecords\nfrom<br/>expe\nnses.csv"]
    Read --> Display["Print\nTable\nor<br/>Category\n\nTotals"]
    Append --> Menu
    Display --> Menu
    Choice -- Exit --> End["Exit Program"]
```

```mermaid
graph TD
    subgraph CLI ["Console UI"]
        Menu["Interactive<br/>Menu\nLoop"] --> Option{"Selected Op?"}
        Option -- 1 --> AddExp["Add Expense"]
        Option -- 2 --> ViewExp["View Records"]
        Option -- 3 --> CalcTotal["Calculate Total"]
        Option -- 4 --> GroupCat["Category Summary"]
    end

    subgraph AnalyticsEngine ["Processing Engine"]
        AddExp --> InputVal["Date &\nAmount<br/>Validator"]
        InputVal --> RecordFormat["Record\nTuple:<br/>Date, Cat,\nAmt"]
        ViewExp --> TabularFormat["Tabular\nConsole<br/>Formatter"]
        CalcTotal --> SumAggregator["Accumulator<br/>Sum\nEngine"]
        GroupCat --> CatAggregator["Category<br/>Aggregat\nor"]
    end

    subgraph FileStore ["Data Persistence"]
        RecordFormat --> CSVWriter["CSV\nAppend<br/>Stream"]
        CSVWriter --> CSV[("expenses.csv")]
        CSV --> CSVReader["CSV Read Stream"]
        CSVReader --> TabularFormat
        CSVReader --> SumAggregator
        CSVReader --> CatAggregator
    end
```

```mermaid
flowchart TD
    Start["Run python main.py"] --> Menu["Show\nExpense<br/>Menu\nOptions"]
    Menu --> Choice{"User Action"}
    Choice -- Add --> Validate["Validate Date\n&<br/>Numeric Amount"]
    Validate --> Append["Append Row\nto<br/>expenses.csv"]
    Choice -- View / Totals --> Read["Read Records\nfrom<br/>expenses.csv"]
    Read --> Display["Print Table\nor<br/>Category\nTotals"]
    Append --> Menu
    Display --> Menu
    Choice -- Exit --> End["Exit Program"]
```

⟡ Requirements

*Specify requirements.*

▲ Installation

*Installation steps.*

※ Developer

**Isbandu Rahuman R.**

## About The Project

Expense Tracker is a Python command-line utility for tracking and organizing personal financial expenditures. It allows users to record daily spending, classify transactions by category, review full transaction histories, and analyze overall spending metrics stored in a local CSV file.

## System Architecture

```mermaid
graph TD
    subgraph CLI ["Console UI"]
        Menu["Interactive<br/>Menu Loop"] --> Option{"Selected Op?"}
        Option -- 1 --> AddExp["Add Expense"]
        Option -- 2 --> ViewExp["View Records"]
        Option -- 3 --> CalcTotal["Calculate Total"]
        Option -- 4 --> GroupCat["Category Summary"]
    end

    subgraph AnalyticsEngine ["Processing Engine"]
        AddExp --> InputVal["Date & Amount<br/>Validator"]
        InputVal --> RecordFormat["Record Tuple:<br/>Date, Cat, Amt"]
        ViewExp --> TabularFormat["Tabular Console<br/>Formatter"]
        CalcTotal --> SumAggregator["Accumulator<br/>Sum Engine"]
        GroupCat --> CatAggregator["Category<br/>Aggregator"]
    end

    subgraph FileStore ["Data Persistence"]
        RecordFormat --> CSVWriter["CSV Append<br/>Stream"]
        CSVWriter --> CSV[("expenses.csv")]
        CSV --> CSVReader["CSV Read Stream"]
        CSVReader --> TabularFormat
        CSVReader --> SumAggregator
        CSVReader --> CatAggregator
    end
```

## Workflow / Execution Flow

```mermaid
flowchart TD
    Start["Run python main.py"] --> Menu["Show Expense<br/>Menu Options"]
    Menu --> Choice{"User Action"}
    Choice -- Add --> Validate["Validate Date &<br/>Numeric Amount"]
    Validate --> Append["Append Row to<br/>expenses.csv"]
    Choice -- View / Totals --> Read["Read Records from<br/>expenses.csv"]
    Read --> Display["Print Table or<br/>Category Totals"]
    Append --> Menu
    Display --> Menu
    Choice -- Exit --> End["Exit Program"]
```

## Clone The Repository

git clone https://github.com/ISBANDURAHUMAN-R/Expense-Tracker.git
cd Expense-Tracker
```
Requires Python 3.8 or higher. No external packages are required.

## Usage

```bash

## Run The Application

python main.py
```
Use the interactive menu to add expenses, view logged records, calculate total spending, or view category summaries.

## Testing

No automated test suite is configured. Verify functionality manually by running `python main.py` and testing expense entry, CSV persistence, total calculation, and category grouping.

## Future Improvements

- Add date-range filtering and monthly budget alerts.
- Support exporting summaries to JSON or formatted reports.
- Add `pytest` unit tests for CSV parsing and aggregation.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, and submit a pull request.

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: https://github.com/ISBANDURAHUMAN-R

