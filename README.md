# MBS Prepayment

End-to-end pipeline for cleaning Fannie Mae CAS loan-level data and modeling monthly prepayment rates.

## Contents
- **Fannie Mae Cleaned Data.ipynb** — data ingestion & cleaning (Supabase/Postgres), type casting, null handling.
- **Fannie Mae Modeling Codes.ipynb** — feature engineering (rate_spread_proxy, prepayment_rate, buckets, one-hot), baseline models (XGBoost / Linear / Random Forest), evaluation & plots.

## How to run
1. Python 3.10+ with conda or venv  
2. Install deps:
   ```bash
   pip install sqlalchemy psycopg2-binary pandas scikit-learn xgboost matplotlib
