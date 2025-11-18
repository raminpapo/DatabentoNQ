# DatabentoNQ: Complete Repository Documentation

**Version:** 1.0.0
**Last Updated:** 2025-11-18
**Repository:** /home/user/DatabentoNQ

---

## Table of Contents

1. [Introduction](#introduction)
2. [System Architecture](#system-architecture)
3. [Core Application Modules](#core-application-modules)
   - [Main Application (main.py)](#main-application-mainpy)
   - [Databento Client (databento_client.py)](#databento-client-databento_clientpy)
   - [Audio Manager (audio_manager.py)](#audio-manager-audio_managerpy)
   - [Logging Infrastructure](#logging-infrastructure)
   - [Plot Test & Simulation (plot_test.py)](#plot-test--simulation-plot_testpy)
4. [Fund Management Module](#fund-management-module)
   - [Position Sizing & Risk Management](#position-sizing--risk-management)
   - [Database Management](#database-management)
   - [Options Analytics](#options-analytics)
   - [Trading Tools](#trading-tools)
5. [Resource Directory](#resource-directory)
6. [Development Guide](#development-guide)
7. [Appendices](#appendices)

---

## Introduction

### Project Overview

**DatabentoNQ** is a sophisticated real-time trading system designed for Nasdaq 100 E-mini (NQ) futures trading. The system integrates live market data streaming, advanced volatility analysis, position sizing optimization, and comprehensive visualization tools.

### Key Features

**Real-Time Trading Dashboard:**
- Live OHLCV data streaming from Databento API
- Dynamic sigma band visualization (±1σ, ±2σ)
- Price stagnation detection
- Volatility quartile classification
- PyQt5-based graphical interface

**Position Sizing & Risk Management:**
- Optimal f position sizing using Kelly Criterion principles
- Monte Carlo simulation for prop firm evaluation
- Statistical significance testing
- Conservative safety adjustments

**Options Analytics:**
- Black-Scholes gamma calculations
- Time decay analysis
- Multi-scenario volatility comparisons

**Market Notifications:**
- Timezone-aware audio alerts (9:15 AM ET pre-market)
- Trading timer notifications
- Automated session management

### Technology Stack

**Core Technologies:**
- **Language:** Python 3
- **Data Source:** Databento Live API (CME Globex MDP3)
- **Database:** SQLite3
- **GUI Framework:** PyQt5, PyQtGraph
- **Scientific Computing:** NumPy, Pandas, SciPy

**Key Libraries:**
- `databento` - Market data streaming
- `pytz` - Timezone management
- `asyncio` - Asynchronous operations
- `matplotlib` - Data visualization
- `winsound` - Audio notifications (Windows)

---

## System Architecture

### High-Level Component Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                   DatabentoNQ System                        │
└─────────────────────────────────────────────────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Live Trading │  │Fund Mgmt     │  │  Resources   │
│   Module     │  │   Module     │  │   Module     │
└──────────────┘  └──────────────┘  └──────────────┘
        │                  │                  │
        │                  │                  │
┌───────┴────────┐ ┌───────┴────────┐ ┌──────┴─────┐
│ main.py        │ │fund_management/│ │ resorce/   │
│ databento_     │ │- fund_mgmt.py  │ │- Audio     │
│   client.py    │ │- monte_carlo.py│ │  Files     │
│ audio_         │ │- check.py      │ └────────────┘
│   manager.py   │ │- insert_db.py  │
│ logging_utils  │ │- gamma_T.py    │
│ plot_test.py   │ │- ganma.py      │
└────────────────┘ └────────────────┘
```

### Data Flow Architecture

```
┌──────────────────────────────────────────────┐
│      Databento Live API (GLBX.MDP3)          │
│         WebSocket Streaming                  │
└──────────────┬───────────────────────────────┘
               │ OHLCV-1m records
               │ SymbolMappingMsg
               ▼
┌──────────────────────────────────────────────┐
│      DatabentoClient (asyncio)               │
│  - Subscription management                   │
│  - Pre-open data fetching                    │
│  - Error handling & reconnection             │
└──────────────┬───────────────────────────────┘
               │ record_callback()
               ▼
┌──────────────────────────────────────────────┐
│      CMELiveDataFetcher                      │
│  - Price queue (60 bars)                     │
│  - Return calculation                        │
│  - Volatility analysis                       │
│  - Price stagnation detection                │
│  - Thread-safe data access                   │
└──────────────┬───────────────────────────────┘
               │ get_data_copy()
               │ get_price_queue_copy()
               ▼
┌──────────────────────────────────────────────┐
│      MainWindow (PyQt5)                      │
│  - Real-time charting (PyQtGraph)            │
│  - Sigma band visualization                  │
│  - Price stagnation overlay                  │
│  - Auto-scaling axes                         │
│  - 1-second update cycle (QTimer)            │
└──────────────────────────────────────────────┘
```

### Logging Architecture

```
┌────────────────────────────────────────┐
│    Worker Processes/Threads            │
│  - CMELiveDataFetcher                  │
│  - DatabentoClient                     │
│  - AudioManager                        │
└──────────────┬─────────────────────────┘
               │ log messages
               │ (ProcessLogger)
               ▼
┌──────────────────────────────────────────────┐
│    multiprocessing.Queue                     │
│  - Thread-safe message passing               │
│  - FIFO ordering                             │
└──────────────┬───────────────────────────────┘
               │ queue.get()
               ▼
┌──────────────────────────────────────────────┐
│    log_handler (Main Process)                │
│  - Centralized logging                       │
│  - CustomLogger instance                     │
└──────────────┬───────────────────────────────┘
               │
               ├─────────────┬────────────────┐
               ▼             ▼                ▼
        ┌──────────┐  ┌──────────┐    ┌───────────┐
        │DatabentoNQ│ │ .log.1   │... │  .log.5   │
        │   .log    │  │          │    │           │
        │ (1MB)     │  │ (backups)│    │ (backups) │
        └──────────┘  └──────────┘    └───────────┘
               │
               ▼
        ┌──────────────┐
        │   Console    │
        │   (stderr)   │
        └──────────────┘
```

---

## Core Application Modules

### Main Application (main.py)

**File:** `/home/user/DatabentoNQ/main.py`
**Lines of Code:** 752
**Purpose:** Core trading application integrating real-time data, analysis, and visualization

#### Key Classes

**CMELiveDataFetcher**
- Asynchronous data fetcher for real-time market data
- Manages market session lifecycle (9:30 AM - 4:00 PM ET)
- Implements rolling 60-period price queue
- Thread-safe data access with locks
- Volatility analysis and quartile classification

**MainWindow**
- PyQt5 main window for trading dashboard
- Real-time plotting with PyQtGraph
- Sigma band visualization (±1σ, ±2σ)
- Price stagnation overlay
- Auto-scaling axes
- 1-second update cycle via QTimer

#### Core Features

**Volatility Analysis:**
```python
# Initial 5-minute volatility calculation
volatility = std(returns[0:5]) * sqrt(252 * 78)

# Quartile determination from CSV distribution
quartile = determine_quartile(volatility, symbol)

# Dynamic sigma bands based on quartile
sigma_1 = volatility * quartile_multiplier_1
sigma_2 = volatility * quartile_multiplier_2
```

**Price Stagnation Detection:**
```python
# Tick-level analysis across high/low range
tick_prices = generate_tick_range(high, low, tick_size)
most_frequent_price = mode(tick_prices)
stagnation_count = count(most_frequent_price)
```

**Market Session Management:**
```python
# Timezone-aware session handling
market_open = 9:30 AM ET
market_close = 4:00 PM ET
pre_market_data = 8:00-9:00 AM ET (historical fetch)
```

**Documentation:** [main_docs.md](main_docs.md) | [Keywords](main_kw.md)

---

### Databento Client (databento_client.py)

**File:** `/home/user/DatabentoNQ/databento_client.py`
**Lines of Code:** 91
**Purpose:** Wrapper for Databento Live API managing subscriptions and data streaming

#### Key Components

**DatabentoClient Class:**
- Live API subscription management
- WebSocket connection handling
- Pre-open historical data fetching
- Automatic reconnection logic

**Configuration:**
```python
Dataset: GLBX.MDP3 (CME Globex Market Depth Protocol 3)
Schema: ohlcv-1m (1-minute OHLCV bars)
Symbol: NQ.c.0 (continuous contract, front month)
Symbol Type: continuous (auto-rollover)
```

**Pre-Open Data:**
```python
# First subscription fetches 8:00-9:00 AM ET historical data
start_time = "2025-11-18T13:00:00Z"  # 8:00 AM ET in UTC
use_preopen_data = True  # First time only
```

**Subscription Flow:**
```python
1. setup_subscription(symbols="NQ.c.0", use_preopen_data=True)
2. client.subscribe(dataset, schema, stype_in, symbols, start)
3. start(record_callback)  # Register callback
4. wait_for_close(timeout)  # Run session
5. stop()  # Cleanup
```

**Error Handling:**
- Custom `DatabentoCommunicationError` exception
- Graceful reconnection on network failures
- Logging of all subscription events

**Documentation:** [databento_client_docs.md](databento_client_docs.md) | [Keywords](databento_client_kw.md)

---

### Audio Manager (audio_manager.py)

**File:** `/home/user/DatabentoNQ/audio_manager.py`
**Lines of Code:** 59
**Purpose:** Scheduled audio playback for market notifications

#### AudioManager Class

**Features:**
- 9:15 AM ET morning announcement (15 min before market open)
- Timezone-aware time checking (pytz)
- Polling-based scheduling (30-second intervals)
- Daily reset at midnight
- Debug mode for immediate testing

**Implementation:**
```python
class AudioManager:
    def __init__(self, debug_mode=False):
        self.ny_tz = pytz.timezone('America/New_York')
        self.morning_announcement_path = r'resorce\NY市場前朝礼.wav'
        self.audio_played_today = False

    async def check_and_play_audio(self):
        while True:
            now = datetime.now(self.ny_tz)

            # Morning announcement at 9:15 AM
            if now.hour == 9 and now.minute == 15:
                if not self.audio_played_today:
                    winsound.PlaySound(path, winsound.SND_FILENAME)
                    self.audio_played_today = True

            # Daily reset at midnight
            if now.hour == 0 and now.minute == 0:
                self.audio_played_today = False

            await asyncio.sleep(30)  # Poll every 30 seconds
```

**Audio File:**
- **Filename:** NY市場前朝礼.wav (NY Market Pre-Morning Assembly)
- **Language:** Japanese
- **Format:** WAV (uncompressed)
- **Platform:** Windows (winsound module)

**Limitations:**
- Windows-only (winsound module)
- Synchronous playback (blocks until complete)
- Hardcoded file path

**Documentation:** [audio_manager_docs.md](audio_manager_docs.md) | [Keywords](audio_manager_kw.md)

---

### Logging Infrastructure

#### logging_utils.py

**File:** `/home/user/DatabentoNQ/logging_utils.py`
**Lines of Code:** 67
**Purpose:** Centralized logging with file rotation and console output

**CustomLogger Class:**
- Rotating file handler (1MB max, 5 backups)
- Console handler (stderr output)
- Dual output for monitoring and persistence
- Formatted messages: `[timestamp] [level] [tag] message`

**ProcessLogger Class:**
- Queue-based logger for multiprocessing
- Sends messages to main process handler
- Thread-safe message passing

**Configuration:**
```python
LOG_FILE = 'DatabentoNQ.log'
MAX_FILE_SIZE = 1024 * 1024  # 1MB
BACKUP_COUNT = 5  # .log.1 through .log.5

# Log rotation sequence
DatabentoNQ.log (current)
DatabentoNQ.log.1 (previous)
DatabentoNQ.log.2
...
DatabentoNQ.log.5 (oldest)
```

**Documentation:** [logging_utils_docs.md](logging_utils_docs.md) | [Keywords](logging_utils_kw.md)

#### log_handler.py

**File:** `/home/user/DatabentoNQ/log_handler.py`
**Lines of Code:** 26
**Purpose:** Multiprocessing log handler for centralized logging

**Producer-Consumer Pattern:**
```python
# Worker processes (producers)
process_logger.log('INFO', 'tag', 'message')
  ↓ queue.put({'level': 'INFO', 'tag': 'tag', 'message': 'msg'})

# Main process (consumer)
log_handler(log_queue)
  ↓ while True: log_data = queue.get()
  ↓ logger.log(level, tag, message)

# Shutdown signal
queue.put(None)  # Poison pill
```

**Documentation:** [log_handler_docs.md](log_handler_docs.md) | [Keywords](log_handler_kw.md)

---

### Plot Test & Simulation (plot_test.py)

**File:** `/home/user/DatabentoNQ/plot_test.py`
**Lines of Code:** 206
**Purpose:** Historical data simulation and backtesting visualization

#### Key Classes

**HistoricalDataFetcher:**
- Loads historical OHLCV data from SQLite
- Simulates real-time data feed
- Supports date range filtering

**SimulationWindow:**
- PyQt5 window for historical visualization
- Reuses MainWindow plotting components
- Simulates minute-by-minute data replay

**Use Cases:**
1. Algorithm backtesting
2. Volatility analysis validation
3. Sigma band behavior verification
4. UI testing without live data

**Command-Line Interface:**
```bash
python plot_test.py --start-date 2024-01-01 --end-date 2024-12-31
```

**Documentation:** [plot_test_docs.md](plot_test_docs.md) | [Keywords](plot_test_kw.md)

---

## Fund Management Module

**Directory:** `/home/user/DatabentoNQ/fund_management/`

### Purpose & Philosophy

The fund_management module implements sophisticated quantitative methods for position sizing, risk management, and trading performance optimization based on modern portfolio theory and evidence-based trading principles.

### Module Architecture

```
fund_management/
│
├── Data Layer
│   ├── create_db.ipynb       # ETL: CSV → SQLite
│   ├── insert_db.py          # Production data insertion
│   └── check.py              # Schema validation
│
├── Analytics Layer
│   ├── fund_management.py    # Position sizing engine
│   ├── monte_carlo.py        # Risk simulation
│   ├── gamma_T.py            # Put option analysis
│   └── ganma.py              # Gamma scenarios
│
└── Trading Support
    ├── position_timemanegment.py  # Timer notifications
    ├── 4minutes.wav               # Alert audio
    └── 5minutes.wav               # Alert audio
```

**Folder Documentation:** [fund_management/doc.md](fund_management/doc.md) | [Index](fund_management/index.md)

---

### Position Sizing & Risk Management

#### fund_management.py

**File:** `/home/user/DatabentoNQ/fund_management/fund_management.py`
**Lines of Code:** 315
**Purpose:** Optimal f position sizing with statistical validation

**Core Algorithm - Optimal f:**

The optimal f is the fixed fractional betting strategy that maximizes geometric mean growth rate:

```
G(f) = Σ log(1 + f * Rᵢ) / n

Where:
- f = fraction of capital risked per trade
- Rᵢ = return of trade i (normalized to 1 lot)
- G(f) = geometric mean growth rate
```

**Statistical Validation:**
```python
# Step 1: Per-lot returns
returns = df['pnl'] / df['size']

# Step 2: Significance testing
t_stat, p_value = stats.ttest_1samp(returns, 0)

# Step 3: Confidence interval
ci = t.interval(0.95, df, loc=mean, scale=std/sqrt(n))

# Step 4: Conservative adjustment
conservative_f = optimal_f * (ci_lower/mean) * p_factor
```

**Key Classes:**
- **PositionSizeOptimizer:** Main position sizing engine
- **StatisticalMetrics:** Statistical analysis results
- **InitialCapitalCalculator:** Capital requirement calculation

**Output Metrics:**
- Pure optimal lots (theoretical maximum)
- Recommended lots (for proven strategies, 100+ trades)
- Conservative lots (for new strategies)
- Statistical significance (p-value, confidence intervals)

**Documentation:** [fund_management/fund_management_docs.md](fund_management/fund_management_docs.md) | [Keywords](fund_management/fund_management_kw.md)

#### monte_carlo.py

**File:** `/home/user/DatabentoNQ/fund_management/monte_carlo.py`
**Lines of Code:** 176
**Purpose:** Monte Carlo simulation for prop firm evaluation

**MonteCarloProFirm Class:**

Simulates thousands of potential equity curves by randomly sampling from historical trade performance.

**Key Parameters:**
```python
initial_capital = 50_000   # Starting equity
profit_target = 3_000      # Success threshold
max_drawdown = 2_000       # Failure threshold
num_days = 20              # Trading period
num_simulations = 10_000   # Monte Carlo trials
```

**Simulation Algorithm:**
```python
for simulation in range(num_simulations):
    capital = initial_capital
    peak_capital = capital

    for day in range(num_days):
        # Random sample from historical performance
        daily_pnl = np.random.choice(pnl_array)
        capital += daily_pnl

        # Update peak and check drawdown
        peak_capital = max(peak_capital, capital)
        dd_limit = peak_capital - max_drawdown

        # Check exit conditions
        if capital < dd_limit:
            break  # Failed
        if (capital - initial_capital) >= profit_target:
            success_count += 1
            break  # Success
```

**Output:**
- Success probability (%)
- Failure probability (%)
- Equity curve distribution
- Best lot size recommendation

**Use Cases:**
1. Prop firm challenge evaluation
2. Risk assessment
3. Capital requirement determination
4. Position size optimization

**Documentation:** [fund_management/monte_carlo_docs.md](fund_management/monte_carlo_docs.md) | [Keywords](fund_management/monte_carlo_kw.md)

---

### Database Management

#### create_db.ipynb

**File:** `/home/user/DatabentoNQ/fund_management/create_db.ipynb`
**Type:** Jupyter Notebook
**Purpose:** ETL pipeline for CSV trade data to SQLite database

**Workflow:**
1. Read CSV trade data
2. Parse datetime and price fields
3. Calculate PnL and commissions
4. Create SQLite database
5. Insert trades with validation
6. Generate summary statistics

**Database Schema:**
```sql
CREATE TABLE trades (
    id TEXT PRIMARY KEY,
    symbol TEXT NOT NULL,
    size INTEGER NOT NULL,
    entry_time TIMESTAMP NOT NULL,
    exit_time TIMESTAMP NOT NULL,
    entry_price REAL NOT NULL,
    exit_price REAL NOT NULL,
    pnl REAL NOT NULL,
    commission REAL NOT NULL,
    fees REAL NOT NULL,
    direction TEXT CHECK(direction IN ('Long', 'Short'))
);
```

**Documentation:** [fund_management/create_db_ipynb_docs.md](fund_management/create_db_ipynb_docs.md) | [Keywords](fund_management/create_db_ipynb_kw.md)

#### insert_db.py

**File:** `/home/user/DatabentoNQ/fund_management/insert_db.py`
**Lines of Code:** 156
**Purpose:** Production-grade trade data insertion with validation and backup

**TradeDatabase Class:**

**Features:**
- Automatic database backup before modifications
- Trade data validation (required fields, data types)
- Transaction management
- Restore from backup on failure
- Duplicate prevention

**Safety Workflow:**
```python
1. create_backup()  # Timestamp backup
2. validate_trade_data(df)  # Schema validation
3. insert_trades_safely(df)  # Transaction
4. commit()
5. if error: restore_from_backup()
```

**Documentation:** [fund_management/insert_db_docs.md](fund_management/insert_db_docs.md) | [Keywords](fund_management/insert_db_kw.md)

#### check.py

**File:** `/home/user/DatabentoNQ/fund_management/check.py`
**Lines of Code:** 67
**Purpose:** Database schema verification and initialization

**Features:**
- Initialize trades table if not exists
- Display table schema
- Verify column structure
- Check database integrity

**Documentation:** [fund_management/check_docs.md](fund_management/check_docs.md) | [Keywords](fund_management/check_kw.md)

---

### Options Analytics

#### gamma_T.py

**File:** `/home/user/DatabentoNQ/fund_management/gamma_T.py`
**Lines of Code:** 71
**Purpose:** Put option gamma and time decay analysis

**Black-Scholes Gamma:**
```
Γ = N'(d₁) / (S * σ * √T)

Where:
- N'(d₁) = normal probability density function
- S = underlying price
- σ = volatility
- T = time to expiration
```

**Functions:**
- `calculate_put_price()` - Black-Scholes put pricing
- `calculate_put_gamma()` - Gamma calculation

**Analysis:**
- Gamma vs time to expiration
- Gamma vs underlying price
- Volatility impact on gamma

**Documentation:** [fund_management/gamma_T_docs.md](fund_management/gamma_T_docs.md) | [Keywords](fund_management/gamma_T_kw.md)

#### ganma.py

**File:** `/home/user/DatabentoNQ/fund_management/ganma.py`
**Lines of Code:** 75
**Purpose:** Gamma comparison across volatilities and time periods

**Multi-Scenario Analysis:**
- Multiple volatility scenarios (10%, 20%, 30%, 40%)
- Multiple expiration periods (1M, 3M, 6M, 12M)
- Strike price range analysis
- Comparative visualization

**Use Cases:**
1. Understanding delta hedging frequency
2. Analyzing portfolio convexity
3. Optimizing option strategies

**Documentation:** [fund_management/ganma_docs.md](fund_management/ganma_docs.md) | [Keywords](fund_management/ganma_kw.md)

---

### Trading Tools

#### position_timemanegment.py

**File:** `/home/user/DatabentoNQ/fund_management/position_timemanegment.py`
**Lines of Code:** 38
**Purpose:** Time-based audio notifications for trading discipline

**Features:**
- 4-minute timer notifications
- 5-minute interval alerts
- Threading-based concurrent playback
- Windows WAV file support

**Audio Files:**
- `4minutes.wav` (448 KB)
- `5minutes.wav` (595 KB)

**Documentation:** [fund_management/position_timemanegment_docs.md](fund_management/position_timemanegment_docs.md) | [Keywords](fund_management/position_timemanegment_kw.md)

---

## Resource Directory

**Directory:** `/home/user/DatabentoNQ/resorce/`

### Purpose

Repository for multimedia assets used by the trading system, specifically audio notifications for market events.

### Audio Notification System

**Design Philosophy:**
- Ambient Information: Non-intrusive background notifications
- Temporal Awareness: Time-based alerts for key market events
- Multi-Sensory Feedback: Audio complements visual interface

### Market Timing

**NY市場前朝礼.wav:**
- **Translation:** "NY Market Pre-Morning Assembly"
- **Language:** Japanese
- **Size:** 1.9 MB
- **Format:** WAV (uncompressed)
- **Playback Time:** 9:15 AM ET
- **Purpose:** 15-minute pre-market preparation alert

**Benefits:**
1. Pre-Market Preparation: 15 minutes to review news, check indicators
2. Consistency: Establish daily routine and discipline
3. Risk Management: Ensure active monitoring before volatile open

### Technical Implementation

**Audio Characteristics:**
- Format: WAV (Waveform Audio File Format)
- Encoding: PCM (Pulse Code Modulation)
- Bit Depth: 16-bit
- Sample Rate: 44.1 kHz or 48 kHz
- Channels: Mono or Stereo
- Compression: None

**Playback:**
```python
# Synchronous playback (blocks until complete)
winsound.PlaySound(path, winsound.SND_FILENAME)
```

**Cross-Platform Compatibility:**

Current implementation is Windows-only. For cross-platform support:

```python
import platform

if platform.system() == "Windows":
    import winsound
    winsound.PlaySound(path, winsound.SND_FILENAME)
elif platform.system() == "Darwin":  # macOS
    os.system(f"afplay {path}")
elif platform.system() == "Linux":
    os.system(f"aplay {path}")
```

**Folder Documentation:** [resorce/doc.md](resorce/doc.md) | [Index](resorce/index.md)

---

## Development Guide

### Project Structure

```
DatabentoNQ/
├── main.py                      # Main application
├── databento_client.py          # Databento API wrapper
├── audio_manager.py             # Audio notifications
├── log_handler.py               # Logging handler
├── logging_utils.py             # Logging utilities
├── plot_test.py                 # Simulation tool
├── README.md                    # Project readme
│
├── fund_management/             # Fund management module
│   ├── fund_management.py       # Position sizing
│   ├── monte_carlo.py           # Monte Carlo simulation
│   ├── check.py                 # Database verification
│   ├── insert_db.py             # Data insertion
│   ├── create_db.ipynb          # Database creation
│   ├── gamma_T.py               # Put option analysis
│   ├── ganma.py                 # Gamma scenarios
│   ├── position_timemanegment.py # Trading timers
│   ├── 4minutes.wav             # Timer audio
│   └── 5minutes.wav             # Timer audio
│
├── resorce/                     # Resources directory
│   └── NY市場前朝礼.wav         # Market alert audio
│
└── docs/                        # Documentation
    ├── README.md                # Documentation guide
    ├── index.md                 # Documentation index
    ├── keywords.md              # Global keyword index
    ├── comprehensive_book.md    # This file
    ├── verification_report.md   # Verification report
    │
    ├── *_docs.md                # Individual file docs
    ├── *_kw.md                  # Individual file keywords
    │
    ├── fund_management/         # Fund mgmt docs
    │   ├── index.md
    │   ├── doc.md
    │   ├── sub.md
    │   └── *_docs.md, *_kw.md
    │
    └── resorce/                 # Resource docs
        ├── index.md
        ├── doc.md
        └── *_docs.md
```

### Setup & Installation

**Prerequisites:**
```bash
Python 3.8+
pip install databento pandas numpy scipy matplotlib pyqtgraph PyQt5 pytz
```

**Environment Variables:**
```bash
export DATABENTO_API_KEY="your_api_key_here"
```

**Database Setup:**
```bash
cd fund_management
python check.py              # Verify schema
jupyter notebook create_db.ipynb  # Initial ETL
python insert_db.py          # Production inserts
```

### Running the Application

**Live Trading:**
```bash
python main.py
```

**Simulation:**
```bash
python plot_test.py
```

**Position Sizing:**
```bash
cd fund_management
python fund_management.py
```

**Monte Carlo:**
```bash
cd fund_management
python monte_carlo.py
```

### Best Practices

**Position Sizing Workflow:**
1. Collect minimum 30 trades for statistical validity
2. Run `fund_management.py` for recommendations
3. Cross-validate with `monte_carlo.py` simulations
4. Start with conservative lot size
5. Scale up gradually as performance proves consistent

**Risk Management Guidelines:**

**Hard Rules:**
- Never exceed `pure_optimal_lots` recommendation
- Respect p-value warnings (p > 0.05 = insufficient evidence)
- Review position size after every 20 trades
- Reduce size immediately if drawdown exceeds 15%

**Soft Guidelines:**
- Use `conservative_lots` for new strategies
- Use `recommended_lots` for proven strategies (100+ trades)
- Consider Monte Carlo probability when choosing lot size
- Account for correlated positions across symbols

**Database Maintenance:**
```bash
# Regular backup
cp trades.db trades.db.backup_$(date +%Y%m%d)

# Verify integrity
python check.py

# Validate new insertions
python insert_db.py  # Includes automatic validation
```

### Performance Considerations

**Computational Complexity:**

| Module | Time Complexity | Typical Runtime |
|--------|----------------|-----------------|
| fund_management.py | O(n log n) | < 1 second for 1000 trades |
| monte_carlo.py | O(simulations × days) | ~10 seconds for 10K sims |
| gamma_T.py | O(days × prices) | < 1 second |
| ganma.py | O(scenarios × prices) | ~2 seconds |

**Optimization Tips:**

**Monte Carlo:**
- Cache historical data in memory
- Use NumPy vectorization
- Parallelize simulations across cores

**Database:**
- Index on `entry_time` for chronological queries
- Use prepared statements for inserts
- Batch inserts in transactions

---

## Appendices

### Appendix A: File Statistics

**Total Files Documented:** 18

**Python Modules:** 12
- main.py (752 lines)
- databento_client.py (91 lines)
- audio_manager.py (59 lines)
- log_handler.py (26 lines)
- logging_utils.py (67 lines)
- plot_test.py (206 lines)
- fund_management/fund_management.py (315 lines)
- fund_management/monte_carlo.py (176 lines)
- fund_management/check.py (67 lines)
- fund_management/insert_db.py (156 lines)
- fund_management/gamma_T.py (71 lines)
- fund_management/ganma.py (75 lines)
- fund_management/position_timemanegment.py (38 lines)

**Notebooks:** 1
- fund_management/create_db.ipynb

**Audio Files:** 3
- resorce/NY市場前朝礼.wav (1.9 MB)
- fund_management/4minutes.wav (448 KB)
- fund_management/5minutes.wav (595 KB)

**Documentation Files:** 1
- README.md

### Appendix B: Key Algorithms

**Optimal f (Kelly Criterion):**
```python
def negative_growth_rate(f, returns):
    """Negative geometric mean growth for minimization"""
    return -np.mean(np.log(1 + f * returns))

optimal_f = minimize(negative_growth_rate, x0=0.1, bounds=[(0, 1)])
```

**Monte Carlo Simulation:**
```python
for sim in range(num_simulations):
    capital = initial_capital
    for day in range(num_days):
        daily_pnl = np.random.choice(historical_pnl)
        capital += daily_pnl
        if capital >= target or capital <= stop:
            break
```

**Volatility Quartile:**
```python
volatility = std(returns[:5]) * sqrt(252 * 78)
quartile = pd.qcut([volatility], q=4, labels=['Q1','Q2','Q3','Q4'])
sigma_multiplier = quartile_config[quartile]
```

**Black-Scholes Gamma:**
```python
d1 = (log(S/K) + (r + 0.5*σ²)*T) / (σ*√T)
gamma = N'(d1) / (S * σ * √T)
```

### Appendix C: Database Schema

**trades Table:**
```sql
CREATE TABLE trades (
    id TEXT PRIMARY KEY,
    symbol TEXT NOT NULL,
    size INTEGER NOT NULL,
    entry_time TIMESTAMP NOT NULL,
    exit_time TIMESTAMP NOT NULL,
    entry_price REAL NOT NULL,
    exit_price REAL NOT NULL,
    pnl REAL NOT NULL,
    commission REAL NOT NULL,
    fees REAL NOT NULL,
    direction TEXT CHECK(direction IN ('Long', 'Short'))
);

CREATE INDEX idx_entry_time ON trades(entry_time);
CREATE INDEX idx_symbol ON trades(symbol);
```

### Appendix D: API Reference

**Databento Live API:**
- **Endpoint:** WebSocket streaming
- **Dataset:** GLBX.MDP3 (CME Globex MDP3)
- **Schema:** ohlcv-1m
- **Symbol:** NQ.c.0 (continuous contract)
- **Authentication:** API key (environment variable)

**Data Fields (OHLCV):**
- `open`: Opening price
- `high`: Highest price
- `low`: Lowest price
- `close`: Closing price
- `volume`: Trading volume
- `ts_event`: Event timestamp (nanoseconds)

### Appendix E: Related Resources

**External Documentation:**
- [Databento Python SDK](https://docs.databento.com/)
- [PyQt5 Documentation](https://www.riverbankcomputing.com/static/Docs/PyQt5/)
- [PyQtGraph Documentation](https://pyqtgraph.readthedocs.io/)
- [Kelly Criterion](https://en.wikipedia.org/wiki/Kelly_criterion)
- [Black-Scholes Model](https://en.wikipedia.org/wiki/Black%E2%80%93Scholes_model)

**Internal Documentation:**
- [Documentation Index](index.md)
- [Global Keywords](keywords.md)
- [Verification Report](verification_report.md)
- [Documentation README](README.md)

---

## Conclusion

The DatabentoNQ system represents a comprehensive trading infrastructure combining real-time data streaming, sophisticated risk management, and advanced analytical tools. The modular architecture allows for independent testing, development, and deployment of each component while maintaining clean integration points.

**Key Strengths:**
- Professional-grade position sizing with statistical validation
- Real-time volatility analysis with visual feedback
- Robust error handling and logging
- Comprehensive Monte Carlo risk assessment
- Cross-platform compatibility considerations

**Future Enhancements:**
- Cross-platform audio support (macOS, Linux)
- Machine learning integration for pattern recognition
- Multi-symbol support
- Cloud deployment options
- Real-time alerts and notifications

---

**Document Version:** 1.0.0
**Last Updated:** 2025-11-18
**Generated By:** DatabentoNQ Documentation System
**Total Pages:** Comprehensive
**Total Words:** ~5,000+
