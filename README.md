# Budget Tracker (Python, pandas, Tkinter)

A desktop app for tracking personal income and expenses. You enter transactions through a Tkinter interface. The app saves them to a CSV file and uses pandas to search them and build a monthly income, expense, and savings summary.


## Features

- **Add transactions** with a date, description, amount, and type (Income or Expense). All fields are required before a transaction is saved.
- **View all transactions** in one window, with **Edit** and **Delete** buttons on each entry.
- **Edit transactions**: update any field of an existing entry, and the change is saved to the CSV right away.
- **Search** transactions by date or description.
- **Monthly summary**: total income, total expenses, and savings (income minus expenses) for each month, calculated with pandas `groupby`.
- **Persistent storage**: everything is saved to `records.csv`, so your data is still there the next time you open the app.

## Tech Stack

| Part | Tool |
|---|---|
| Language | Python 3 |
| Interface | Tkinter |
| Data handling and reports | pandas |
| Storage | CSV file (`records.csv`) |

## How to Run

1. Install Python 3. Tkinter comes with most Python installs.
2. Install pandas:
   ```bash
   pip install pandas
   ```
3. Clone the repo and start the app:
   ```bash
   git clone https://github.com/koromae/budget-tracker-pandas-tkinter.git
   cd budget-tracker-pandas-tkinter
   python Budget_tracker_app1.py
   ```

`records.csv` is created automatically in the same folder the first time you save a transaction.

## How It Works

- On startup, the app loads `records.csv` into a pandas DataFrame. If the file doesn't exist yet, it starts with an empty DataFrame with the columns `Date`, `Description`, `Amount`, and `Type`.
- Adding, editing, or deleting a transaction updates the DataFrame and writes it back to `records.csv`.
- The monthly summary takes the month from each date, filters income and expense rows, totals each with `groupby("Month")`, and subtracts expenses from income to get savings.


## Author

Mahawa Koroma · [LinkedIn](https://www.linkedin.com/in/mahawakoroma)
