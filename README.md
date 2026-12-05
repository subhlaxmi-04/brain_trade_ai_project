# BrainTrade AI — Historical Equity Performance & Risk Analysis

An AI-assisted stock market analytics platform built with **React**, **Python** (Pandas, NumPy), **Supabase**, and **IBM Bob** to visualize historical equity performance, evaluate risk metrics, compare stocks, and generate AI chart insights.

## Key Features
- **Historical Stock Performance:** Tracks closing price trends, period returns, period highs/lows, and daily returns (e.g., `TCS.NS`, `RELIANCE.NS`, `INFY.NS`, `HDFCBANK.NS`).
- **Risk & Return Evaluation:** Computes annualized return, annualized volatility, Sharpe and Sortino ratios, cumulative return, and positive vs. negative trading days.
- **Stock Comparisons:** Benchmarks multiple stocks simultaneously on a normalized `Base = 100` scale.
- **Drawdown Analysis:** Tracks peak-to-trough declines, current drawdown, recovery cycles, and underwater drawdown charts.
- **Volatility Analysis:** Measures rolling annualized volatility, full-period dispersion, and peak price fluctuations.
- **AI Graph Insights:** Provides plain-language analytical summaries alongside charts and modules.

## Tech Stack
- **Frontend:** React, TypeScript, Vite
- **Backend & Data:** Python, Pandas, NumPy, Supabase (`database_service.py`, `schema.sql`)
- **AI & Tooling:** IBM Bob

## Project Structure
- `frontend/` — React UI, routing (`App.tsx`), and quantitative analysis panel components
- `backend/` — Python data processing, Supabase helpers (`database_service.py`), and API/service modules
- `schema.sql` — Database schema definitions
- `audit_database_integrity.py`, `audit_full.py`, `test.py`, `test_api.py` — Database integrity audits and test scripts
- `.env.example` — Environment variable template

## Setup & Verification
1. Configure environment variables based on `.env.example` (do not commit `.env` secrets).
2. Set up the database tables using `schema.sql` and verify data integrity with the audit/test scripts.
3. Install frontend/backend dependencies and start the dev server (`localhost:5173`) and production build (`vite build`).
                  
