# DatabentoNQ Documentation Index

## Repository Overview

**DatabentoNQ** is a real-time market data visualization and trading analysis system for NASDAQ futures (NQ) contracts. The system integrates live data streaming from Databento, statistical analysis, risk management, and PyQt5-based visualization.

## Repository Structure

### Root Level Files

#### Core Application
- **[main.py](main.py_docs.md)** - Main application entry point with live data visualization
- **[plot_test.py](plot_test.py_docs.md)** - Historical data simulation mode

#### API Integration
- **[databento_client.py](databento_client.py_docs.md)** - Databento API wrapper and client

#### Infrastructure
- **[logging_utils.py](logging_utils.py_docs.md)** - Custom logging with rotation
- **[log_handler.py](log_handler.py_docs.md)** - Multiprocess log handling
- **[audio_manager.py](audio_manager.py_docs.md)** - Scheduled audio notifications

#### Configuration
- **[.gitignore](.gitignore_docs.md)** - Git ignore patterns
- **[README.md](README_docs.md)** - Project README

### Subdirectories

#### [fund_management/](fund_management/index.md)
Risk management, position sizing, and trading analysis tools:
- **[fund_management.py](fund_management/fund_management.py_docs.md)** - Position sizing optimizer (Kelly Criterion)
- **[monte_carlo.py](fund_management/monte_carlo.py_docs.md)** - Monte Carlo simulation for prop firm evaluation
- **[insert_db.py](fund_management/insert_db.py_docs.md)** - Trade database management
- **[check.py](fund_management/check.py_docs.md)** - Database schema validation
- **[gamma_T.py](fund_management/gamma_T.py_docs.md)** - Options gamma analysis
- **[ganma.py](fund_management/ganma.py_docs.md)** - Gamma comparison visualization
- **[position_timemanegment.py](fund_management/position_timemanegment.py_docs.md)** - Position timer notifications
- **[create_db.ipynb](fund_management/create_db_docs.md)** - Database setup notebook

#### [resorce/](resorce/doc.md)
Audio resources for market notifications

## Documentation Structure

Each source file has two documentation files:
- **`{filename}_docs.md`** - Comprehensive documentation with code analysis
- **`{filename}_kw.md`** - Keyword index and terminology

## Quick Links

- **[Comprehensive Book](comprehensive_book.md)** - Full documentation in single file
- **[Global Keywords](keywords.md)** - A-Z keyword index across all files
- **[Verification Report](verification_report.md)** - Link validation and file verification
- **[Manifest](manifest.json)** - Repository metadata and checksums

## Key Features

1. **Real-Time Data Streaming** - Live market data via Databento API
2. **Statistical Analysis** - Volatility quartiles, sigma bands, stagnation tracking
3. **Risk Management** - Kelly Criterion, Optimal F, Monte Carlo simulation
4. **Visualization** - PyQt5/PyQtGraph real-time charts
5. **Audio Notifications** - Scheduled market event announcements
6. **Historical Simulation** - Test mode using SQLite database

## Technology Stack

- **Language:** Python 3.x
- **GUI:** PyQt5, PyQtGraph
- **Data:** Pandas, NumPy, SciPy
- **API:** Databento (market data)
- **Database:** SQLite
- **Async:** Asyncio
- **Timezone:** Pytz (America/New_York)

## Getting Started

1. Set up environment variables: `DATABENTO_API_KEY`
2. Install dependencies: `pip install -r requirements.txt` (if available)
3. Run main application: `python main.py --symbol NQH5`
4. For simulation mode: `python plot_test.py --db_path data.db --date 20250104`

## See Also

- **[doc.md](doc.md)** - Detailed architecture and concepts
- **[sub.md](sub.md)** - Aggregated keywords from all files
