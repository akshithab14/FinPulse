# FinPulse – Personal Finance Tracker

## Tech Stack
Python, Flask, PostgreSQL/MySQL, bcrypt

## Description
FinPulse is a backend application for young users to track income, expenses, budgets, and financial health. It provides secure login, financial summaries, and overspending alerts.

## How to Run
1. Clone repository
2. Install dependencies: `pip install -r requirements.txt`
3. Set up database using `finpulse_schema.sql`
4. Run the server: `python app.py`

## API Endpoints
- /register [POST] – Register user
- /login [POST] – Login user
- /add_expense [POST] – Add expense
- /financial_summary/<user_id> [GET] – Financial summary[app.py](https://github.com/user-attachments/files/25514993/app.py)
[requirements.txt](https://github.com/user-attachments/files/25514992/requirements.txt)
[finpulse_schema.sql](https://github.com/user-attachments/files/25514991/finpulse_schema.sql)
