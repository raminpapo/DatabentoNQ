# Documentation: plot_test.py

## File Metadata
- **File Path:** `plot_test.py`
- **File Size:** 6,781 bytes
- **Lines of Code:** 168
- **Language:** Python 3
- **Purpose:** Historical Data Simulation and Testing

## High-Level Overview

plot_test.py implements a simulation mode for testing and analyzing the market visualization system using historical data from a SQLite database instead of live market feeds.

## Key Components

### Class: HistoricalDataFetcher

**Purpose:** Fetches and replays historical market data from SQLite database

#### Key Features:
- Loads historical OHLCV data from SQLite
- Simulates real-time data feed at 1-second intervals
- Pre-loads 1-hour of data before simulation start
- Compatible with MainWindow for visualization
- Thread-safe data access

#### Database Schema:
```sql
SELECT datetime, open, high, low, close, volume
FROM mnq_1m_ohlcv
WHERE datetime >= ? AND datetime < ?
ORDER BY datetime
```

### Class: SimulationWindow

**Purpose:** Extended MainWindow for simulation mode

**Inheritance:** Inherits from MainWindow (main.py)

## Usage

```bash
python plot_test.py --db_path market_data.db --date 20250104
```

### Parameters:
- `--db_path`: Path to SQLite database file (required)
- `--date`: Date to simulate in YYYYMMDD format (required)

## Data Flow

```
SQLite Database
    ↓
HistoricalDataFetcher.load_historical_data()
    ↓
Simulation timer (1 second interval)
    ↓
simulate_next_minute()
    ↓
price_data structure
    ↓
MainWindow.update_plot()
```

## Related Files

- **[main.py](main_docs.md)** - MainWindow class
- **[fund_management/create_db.ipynb](fund_management/create_db_docs.md)** - Database creation

## Keywords

See [plot_test.py_kw.md](plot_test.py_kw.md)
