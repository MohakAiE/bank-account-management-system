# Bank Account Management System (Team T05)

A menu-driven command line banking program written in Python using OOP.
All data is stored in a JSON file. Standard library only (`json`, `datetime`, `os`).

## Requirements
- Python 3.10 or newer
- No external packages

## How to run
```
cd bank
python main.py                 # start the program
python -m unittest -v          # run the tests
```

## Features
- Two account types: **Account** (basic) and **SavingsAccount** (inherits from Account)
- Deposit, withdraw and transfer between accounts
- Custom `InsufficientBalance` exception with balance and requested amount
- Savings accounts: minimum balance of Rs.500 and simple interest
- Mini statement (last 5 transactions plus current balance)
- Every operation is logged: type, amount, date, balance_after, note
- Data is saved to `data/accounts.json` after every change

## Project structure
```
bank/
├── main.py            # menu-driven command line interface
├── models.py          # Account, SavingsAccount
├── exceptions.py      # InsufficientBalance
├── storage.py         # load and save JSON
├── test_bank.py       # unit tests
├── README.md
└── data/
    └── accounts.json  # 8 sample customers (4 basic, 4 savings)
```

## Key ideas (useful for the viva)
- **Inheritance:** `SavingsAccount(Account)` reuses everything and adds `interest_rate`.
- **Method overriding:** `SavingsAccount.withdraw()` adds the minimum-balance check,
  then calls `super().withdraw()` for the normal work.
- **Transfer reuses withdraw and deposit:** because of overriding, a savings account
  also cannot transfer below the minimum. If withdraw fails, nothing is deposited.
- **Simple interest:** `balance x rate / 100 x months / 12`
- **Custom exception:** `InsufficientBalance` stores `balance`, `requested`
  and `minimum_balance`, and builds a clear message.
- **JSON storage:** each account is saved with a `"type"` field
  (`"basic"` or `"savings"`) so `load_accounts()` can rebuild the correct class.
  A missing file returns an empty dict.

## Sample accounts (data/accounts.json)
| Acc no  | Holder        | Type    | Balance (Rs.) |
|---------|---------------|---------|---------------|
| ACC1001 | Aarav Sharma  | savings | 25,250.00     |
| ACC1002 | Priya Verma   | basic   | 18,500.00     |
| ACC1003 | Rohan Gupta   | savings | 47,137.08     |
| ACC1004 | Sneha Reddy   | basic   | 11,500.00     |
| ACC1005 | Mohammed Faiz | savings | 87,791.67     |
| ACC1006 | Ananya Iyer   | basic   | 19,000.00     |
| ACC1007 | Vikram Singh  | savings | 31,591.88     |
| ACC1008 | Kavita Nair   | basic   | 5,000.00      |

## Sample output
```
Mini statement - Aarav Sharma (ACC1001)
Date                Type                Amount       Balance
------------------------------------------------------------
2026-08-05 10:30:00 deposit           25000.00      25000.00
2026-08-20 14:15:00 deposit            5000.00      30000.00
2026-09-03 11:05:00 withdraw           3000.00      27000.00
2026-09-15 16:40:00 transfer_out       2000.00      25000.00
2026-10-01 09:00:00 interest            250.00      25250.00
------------------------------------------------------------
Current balance: Rs.25250.00

Transaction failed. Insufficient balance: requested Rs.25000.00, balance is Rs.25250.00
and a minimum balance of Rs.500.00 must be kept (you can withdraw up to Rs.24750.00).

Transferred Rs.2000.00 from ACC1001 to ACC1002.
ACC1001 balance: Rs.23250.00

Interest of Rs.412.45 added. New balance: Rs.47549.53
Error: Interest is only available for savings accounts.
```


## Data Analysis and Visualizations

Install the analysis libraries:

```bash
pip install -r requirements.txt
```

Run the banking application:

```bash
python main.py
```

Run the data analysis module:

```bash
python analytics.py
```

The analysis module reads the existing `data/accounts.json` file, cleans and
processes account and transaction records using Pandas and NumPy, prints
summary statistics and three data-backed insights, and saves three charts in
the `visualizations/` folder.
