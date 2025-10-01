## Data Analytics Capstone Project

### Overview
This repository contains a data analytics capstone project focused on exploring and analyzing stock market data and derived trade/portfolio insights. It includes:
- A large historical dataset (`data/all_stocks_5yr.csv`)
- Jupyter notebooks for data generation and analysis (`notebooks/01_data_generation.ipynb`)
- A local SQLite database artifact (`notebooks/tradepulse_analytics.db`)
- A place for dashboards and SQL artifacts (`dashboards/`, `sql/`)

### Project structure
```
data-analytics-capstone-project/
  dashboards/                 # Optional: reports/dashboards you create
  data/
    all_stocks_5yr.csv        # Historical stock OHLCV data (5-year window)
  notebooks/
    01_data_generation.ipynb  # Data generation/EDA/feature prep
    tradepulse_analytics.db    # SQLite database generated/used by notebooks
  sql/                        # Optional: saved SQL queries / DDL / views
  venv/                       # Local Python virtual environment (Python 3.12)
  .gitignore
  README.md
```

### Prerequisites
- Python 3.12 (recommended to match the existing `venv`)
- JupyterLab or Jupyter Notebook

If you prefer not to use the checked-in `venv/`, create your own environment.

### Environment setup
Create a fresh virtual environment:
```
cd path\to\data-analytics-capstone-project
python -m venv .venv
.venv\Scripts\activate
```

Then install the project dependencies from `requirements.txt`:
```
pip install -r requirements.txt
python -m ipykernel install --user --name data-analytics-capstone-project
```

### Data
- `data/all_stocks_5yr.csv` is a large CSV (600k+ lines).

### Notebooks
Run the primary notebook:
```
jupyter notebook notebooks/01_data_generation.ipynb
```
or
```
jupyter lab notebooks/01_data_generation.ipynb
```

The notebook may read from `data/all_stocks_5yr.csv` and write intermediate tables to `notebooks/tradepulse_analytics.db` (SQLite). Ensure the relative paths are correct when running from the repository root.

### SQLite database
- File: `notebooks/tradepulse_analytics.db`
- You can inspect it using DB Browser for SQLite or via Python/SQLAlchemy. Example connection string:
```
from sqlalchemy import create_engine

engine = create_engine("sqlite:///notebooks/tradepulse_analytics.db")
```

### Dashboards and SQL assets
- Place BI artifacts (Tableau) in `dashboards/`.
- Store reusable SQL (DDL, views, analysis queries) in `sql/`.


