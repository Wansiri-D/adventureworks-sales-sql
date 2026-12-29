# Sales follow-up – AdventureWorks (SQL)

Individual assignment, SQL course, EC Utbildning.

## Which file to open
Open **`adventureworks_sales_sql.ipynb`**. It is both the program and the report.

## What you need
- SQL Server with the backup `AdventureWorks2025.bak` restored as the database **AdventureWorks2025**
- **ODBC Driver 18 for SQL Server**
- Python 3.14.7 (the version I used; requirements.txt is made for this version)

## Install the Python packages
```bash
py -m venv .venv
source .venv/Scripts/activate      # Git Bash on Windows
pip install -r requirements.txt
```
Main packages: pandas, matplotlib, SQLAlchemy, pyodbc, ipykernel.

## Set up the connection
In the first code cell of the notebook, fill in:
- `server` – for example `"localhost"` (no port in this field)
- `port` – `None`, or the port number if you use Docker
- `auth` – `"windows"` for Windows login, or `"sql"` for SQL login (you will be asked for the password, hidden)
- `trust_local_certificate` – `True` only for your own local server with a self-signed certificate

No passwords are saved in this repo.

## Run
Select the `.venv` kernel and choose **Restart → Run All**.
