# Fund Management Module - Index

## Overview

The `fund_management/` directory contains advanced position sizing, risk management, and options analysis tools for the DatabentoNQ trading system.

## Directory Contents

### Python Modules

| File | Description | Documentation |
|------|-------------|---------------|
| **check.py** | Database schema verification and initialization | [check_docs.md](check_docs.md) |
| **fund_management.py** | Optimal f position sizing with statistical validation | [fund_management_docs.md](fund_management_docs.md) |
| **gamma_T.py** | Put option gamma and time decay analysis | [gamma_T_docs.md](gamma_T_docs.md) |
| **ganma.py** | Gamma comparison across volatilities and time periods | [ganma_docs.md](ganma_docs.md) |
| **insert_db.py** | Safe trade data insertion with validation | [insert_db_docs.md](insert_db_docs.md) |
| **monte_carlo.py** | Monte Carlo simulations for prop firm evaluation | [monte_carlo_docs.md](monte_carlo_docs.md) |
| **position_timemanegment.py** | Time-based audio notifications for trading discipline | [position_timemanegment_docs.md](position_timemanegment_docs.md) |

### Notebooks

| File | Description | Documentation |
|------|-------------|---------------|
| **create_db.ipynb** | Jupyter notebook for CSV to SQLite ETL pipeline | [create_db_ipynb_docs.md](create_db_ipynb_docs.md) |

### Audio Resources

| File | Size | Purpose | Documentation |
|------|------|---------|---------------|
| **4minutes.wav** | 448 KB | 4-minute timer notification | [4minutes_wav_docs.md](4minutes_wav_docs.md) |
| **5minutes.wav** | 595 KB | 5-minute interval timer | [5minutes_wav_docs.md](5minutes_wav_docs.md) |

## Module Categories

### Position Sizing & Risk Management
- **fund_management.py** - Core position sizing engine using Optimal f methodology
- **monte_carlo.py** - Risk simulation for prop firm challenge evaluation

### Database Management
- **check.py** - Schema validation and initialization
- **insert_db.py** - Production-grade data insertion
- **create_db.ipynb** - Initial database creation and ETL

### Options Analytics
- **gamma_T.py** - Put option analysis with time decay
- **ganma.py** - Multi-scenario gamma visualization

### Trading Tools
- **position_timemanegment.py** - Timer notifications for discipline

## Key Concepts

### Optimal f Position Sizing
Calculates optimal position size to maximize long-term growth using Kelly Criterion principles. Implements:
- Statistical significance testing
- Confidence interval analysis
- Conservative adjustments for limited sample sizes

### Monte Carlo Simulation
Evaluates trading strategies through randomized trials to estimate:
- Probability of hitting profit targets
- Risk of drawdown violations
- Expected equity curves

### Options Gamma Analysis
Analyzes gamma behavior across:
- Different volatility scenarios
- Various time to expiration periods
- Multiple strike prices

## Dependencies

```python
# Core scientific computing
numpy, pandas, scipy, matplotlib

# Database
sqlite3

# Options pricing
scipy.stats.norm  # Black-Scholes calculations

# Audio playback (Windows)
winsound

# Multi-threading
threading
```

## Quick Start

### Position Sizing Analysis

```bash
python fund_management.py
```

### Monte Carlo Simulation

```bash
python monte_carlo.py
```

### Database Setup

```bash
# Initialize database
python check.py

# Insert trade data
python insert_db.py
```

### Timer System

```bash
python position_timemanegment.py
```

## Workflow

1. **Data Collection:** Import trades via `create_db.ipynb` or `insert_db.py`
2. **Validation:** Run `check.py` to verify schema
3. **Analysis:** Execute `fund_management.py` for position sizing
4. **Simulation:** Run `monte_carlo.py` for risk assessment
5. **Options Analysis:** Use `gamma_T.py` or `ganma.py` for derivatives insights

## Related Documentation

- [Root Index](../index.md) - Main project documentation
- [Main Application](../main_docs.md) - Live trading system
- [Data Client](../databento_client_docs.md) - Market data integration

---

**Module Path:** `/home/user/DatabentoNQ/fund_management/`
**Last Updated:** 2025-11-18
