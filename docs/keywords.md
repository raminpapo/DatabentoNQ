# DatabentoNQ - Global Keywords Index

This document provides an A-Z index of all keywords, concepts, classes, and terminology used throughout the DatabentoNQ repository.

## A

### **API Key**
- **Category:** Security / Configuration
- **Description:** Databento authentication credential required for market data access
- **Storage:** Environment variable `DATABENTO_API_KEY`
- **Files:** [databento_client.py](databento_client.py_docs.md), [main.py](main.py_docs.md)
- **Security:** Never commit to version control

### **Asyncio**
- **Category:** Python Library
- **Description:** Asynchronous I/O framework for concurrent operations
- **Usage:** Event loops, async/await patterns, non-blocking I/O
- **Files:** [main.py](main.py_docs.md), [audio_manager.py](audio_manager.py_docs.md), [databento_client.py](databento_client.py_docs.md)

### **AudioManager**
- **Category:** Class
- **Description:** Manages scheduled audio playback for market event notifications
- **File:** [audio_manager.py](audio_manager.py_docs.md)
- **Features:** NY timezone scheduling, debug mode, async operation

## B

### **Base Price**
- **Category:** Trading Concept
- **Description:** Session opening price used as reference for return calculations
- **Formula:** First close price at or after 9:30 AM ET
- **Files:** [main.py](main.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **Black-Scholes Model**
- **Category:** Financial Mathematics
- **Description:** Option pricing model for European options
- **Files:** [fund_management/gamma_T.py](fund_management/gamma_T.py_docs.md), [fund_management/ganma.py](fund_management/ganma.py_docs.md)

## C

### **CME (Chicago Mercantile Exchange)**
- **Category:** Exchange
- **Description:** Major derivatives and futures exchange
- **Products:** NQ (E-mini NASDAQ-100 futures), MNQ (Micro NQ)
- **Files:** [main.py](main.py_docs.md)

### **CMELiveDataFetcher**
- **Category:** Class
- **Description:** Async market data fetcher and processor for CME data via Databento
- **File:** [main.py](main.py_docs.md)
- **Lines:** 22-244
- **Key Methods:** process_bar, run_session, run_async

### **CSV (Comma-Separated Values)**
- **Category:** File Format
- **Description:** Text-based data exchange format
- **Usage:** Trade exports, volatility distributions
- **Files:** Excluded via [.gitignore](.gitignore_docs.md)

### **CustomLogger**
- **Category:** Class
- **Description:** Custom logging implementation with file rotation and multiprocess support
- **File:** [logging_utils.py](logging_utils.py_docs.md)
- **Features:** Rotating files, console/file output, structured formatting

## D

### **Database**
- **Category:** Technology
- **Description:** SQLite database for persistent trade storage
- **Files:** [fund_management/insert_db.py](fund_management/insert_db.py_docs.md), [fund_management/check.py](fund_management/check.py_docs.md)
- **Schema:** trades table with ACID compliance

### **Databento**
- **Category:** Service
- **Description:** Financial market data API provider
- **Website:** databento.com
- **Products:** Live streaming, historical data
- **Files:** [databento_client.py](databento_client.py_docs.md), [main.py](main.py_docs.md)

### **DatabentoClient**
- **Category:** Class
- **Description:** Wrapper for Databento Live API
- **File:** [databento_client.py](databento_client.py_docs.md)
- **Methods:** setup_subscription, start, stop, wait_for_close

## E

### **Event Loop**
- **Category:** Async Pattern
- **Description:** Asyncio event loop for concurrent task execution
- **Usage:** Background thread for data fetching
- **Files:** [main.py](main.py_docs.md)

## F

### **FIFO (First-In-First-Out)**
- **Category:** Data Structure Pattern
- **Description:** Queue update pattern for price history
- **Usage:** 60-period price queue management
- **Files:** [main.py](main.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **Fund Management**
- **Category:** Module
- **Description:** Risk management and position sizing tools
- **Directory:** fund_management/
- **Documentation:** [fund_management/index.md](fund_management/index.md)

## G

### **Gamma (Γ)**
- **Category:** Options Greek
- **Description:** Rate of change of delta with respect to underlying price
- **Formula:** Γ = N'(d₁) / (S × σ × √T)
- **Files:** [fund_management/gamma_T.py](fund_management/gamma_T.py_docs.md), [fund_management/ganma.py](fund_management/ganma.py_docs.md)

### **Git**
- **Category:** Tool
- **Description:** Distributed version control system
- **Configuration:** [.gitignore](.gitignore_docs.md)

### **GUI (Graphical User Interface)**
- **Category:** Component
- **Description:** PyQt5-based visual interface for market data
- **Implementation:** MainWindow class
- **File:** [main.py](main.py_docs.md)

## H

### **HistoricalDataFetcher**
- **Category:** Class
- **Description:** Loads and replays historical data from SQLite
- **File:** [plot_test.py](plot_test.py_docs.md)
- **Usage:** Simulation and backtesting

## K

### **Kelly Criterion**
- **Category:** Mathematical Formula
- **Description:** Optimal bet sizing formula: f* = (bp - q) / b
- **Purpose:** Maximize long-term capital growth
- **Files:** [fund_management/fund_management.py](fund_management/fund_management.py_docs.md)

## L

### **Lock (threading.Lock)**
- **Category:** Synchronization Primitive
- **Description:** Thread-safe mutex for protecting shared data
- **Usage:** price_data dictionary access
- **Files:** [main.py](main.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **Logs**
- **Category:** Runtime Data
- **Description:** Application execution logs
- **Format:** Rotating files with timestamps
- **Files:** [logging_utils.py](logging_utils.py_docs.md), [log_handler.py](log_handler.py_docs.md)

## M

### **MainWindow**
- **Category:** Class (PyQt5)
- **Description:** Primary GUI window with real-time charts and analysis
- **File:** [main.py](main.py_docs.md)
- **Lines:** 250-699
- **Features:** Charts, volatility, sigma bands, stagnation tracking

### **MNQ (Micro NASDAQ-100 Futures)**
- **Category:** Financial Instrument
- **Description:** 1/10 size of standard NQ contract
- **Tick Size:** 0.25 points
- **Tick Value:** $0.50
- **Files:** [main.py](main.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **Monte Carlo Simulation**
- **Category:** Statistical Method
- **Description:** Random sampling technique for probability estimation
- **Usage:** Prop firm challenge success rate estimation
- **File:** [fund_management/monte_carlo.py](fund_management/monte_carlo.py_docs.md)

## N

### **NASDAQ**
- **Category:** Stock Exchange
- **Description:** American stock exchange, second-largest by market cap
- **Futures:** NQ (E-mini NASDAQ-100), MNQ (Micro)

### **NQ (E-mini NASDAQ-100 Futures)**
- **Category:** Financial Instrument
- **Description:** Futures contract based on NASDAQ-100 index
- **Tick Size:** 0.25 points
- **Tick Value:** $5.00
- **Symbol Example:** NQH5 (March 2025 contract)
- **Files:** [main.py](main.py_docs.md)

## O

### **OHLCV**
- **Category:** Data Format
- **Description:** Open, High, Low, Close, Volume - standard bar data
- **Message Type:** OHLCVMsg from databento-dbn
- **Frequency:** 1-minute bars
- **Files:** [main.py](main.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **Optimal F**
- **Category:** Position Sizing Method
- **Description:** Ralph Vince's optimal fraction for maximizing geometric growth
- **Formula:** max E[ln(1 + f × R)]
- **File:** [fund_management/fund_management.py](fund_management/fund_management.py_docs.md)

## P

### **Pandas**
- **Category:** Python Library
- **Description:** Data manipulation and analysis library
- **Usage:** DataFrames, time series, statistical operations
- **Files:** Throughout repository

### **Position Sizing**
- **Category:** Risk Management Concept
- **Description:** Determining optimal trade size based on capital and risk
- **Methods:** Kelly Criterion, Optimal F
- **File:** [fund_management/fund_management.py](fund_management/fund_management.py_docs.md)

### **Price Queue**
- **Category:** Data Structure
- **Description:** 60-period rolling buffer of recent price data
- **Size:** 60 one-minute bars (1 hour)
- **Purpose:** Technical analysis, stagnation detection
- **Files:** [main.py](main.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **ProcessLogger**
- **Category:** Class
- **Description:** Multiprocess-safe logger using message queue
- **File:** [logging_utils.py](logging_utils.py_docs.md)

### **Prop Firm (Proprietary Trading Firm)**
- **Category:** Business Entity
- **Description:** Trading firm that trades with own capital
- **Evaluation:** Often uses challenge format ($50k account, $3k target, $2k max DD)
- **File:** [fund_management/monte_carlo.py](fund_management/monte_carlo.py_docs.md)

### **PyQt5**
- **Category:** GUI Framework
- **Description:** Python bindings for Qt5 application framework
- **Components:** QtWidgets, QtCore
- **Files:** [main.py](main.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **PyQtGraph**
- **Category:** Plotting Library
- **Description:** Fast real-time 2D plotting for PyQt/PySide
- **Usage:** Real-time price and volatility charts
- **Files:** [main.py](main.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **Pytz**
- **Category:** Python Library
- **Description:** World timezone definitions for Python
- **Usage:** America/New_York timezone conversion
- **Files:** [main.py](main.py_docs.md), [databento_client.py](databento_client.py_docs.md), [audio_manager.py](audio_manager.py_docs.md), [plot_test.py](plot_test.py_docs.md)

## Q

### **Quartile**
- **Category:** Statistical Measure
- **Description:** Division of data into four equal parts
- **Usage:** Volatility classification (Q1-Q4)
- **Boundaries:** Q1<0.195%, Q2<0.249%, Q3<0.298%, Q4≥0.298%
- **File:** [main.py](main.py_docs.md)

### **Queue**
- **Category:** Data Structure / Concurrency
- **Description:** FIFO data structure; also multiprocessing.Queue for inter-process communication
- **Usage:** Price history, log message passing
- **Files:** [main.py](main.py_docs.md), [log_handler.py](log_handler.py_docs.md)

## R

### **Returns**
- **Category:** Financial Metric
- **Description:** Percentage change in price from base price
- **Formula:** (current_price / base_price - 1) × 100
- **Display:** Real-time on main chart
- **Files:** [main.py](main.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **Risk Management**
- **Category:** Trading Discipline
- **Description:** Strategies to control trading risk
- **Components:** Position sizing, stop losses, diversification
- **Module:** [fund_management/](fund_management/index.md)

## S

### **Sigma (σ)**
- **Category:** Statistical Symbol
- **Description:** Standard deviation, measure of volatility
- **Usage:** Sigma bands (1σ, 2σ) on charts
- **Files:** [main.py](main.py_docs.md)

### **Sigma Bands**
- **Category:** Technical Indicator
- **Description:** Volatility-based bands showing ±1σ and ±2σ levels
- **Calculation:** Based on historical volatility per quartile
- **Adaptive:** Shifts with new price extremes
- **File:** [main.py](main.py_docs.md)

### **SimulationWindow**
- **Category:** Class (PyQt5)
- **Description:** Extended MainWindow for historical data replay
- **File:** [plot_test.py](plot_test.py_docs.md)

### **SQLite**
- **Category:** Database Engine
- **Description:** Self-contained, serverless SQL database engine
- **Usage:** Trade history storage, historical market data
- **Files:** [fund_management/insert_db.py](fund_management/insert_db.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **Stagnation**
- **Category:** Market Concept
- **Description:** Price level where market spends most time (most frequent price)
- **Calculation:** Tick-level frequency analysis over price queue
- **Display:** Count and price level
- **File:** [main.py](main.py_docs.md)

### **Symbol Mapping**
- **Category:** Data Processing
- **Description:** Translation from instrument ID to human-readable symbol
- **Message Type:** SymbolMappingMsg
- **Storage:** instrument_id_map dictionary
- **File:** [main.py](main.py_docs.md)

## T

### **Threading**
- **Category:** Concurrency Model
- **Description:** Concurrent execution model
- **Architecture:** Dual-thread (asyncio background + PyQt5 main)
- **Synchronization:** threading.Lock
- **Files:** [main.py](main.py_docs.md), [fund_management/position_timemanegment.py](fund_management/position_timemanegment.py_docs.md)

### **Tick**
- **Category:** Market Concept
- **Description:** Minimum price movement
- **NQ/MNQ:** 0.25 points
- **NQ Value:** $5.00 per tick
- **MNQ Value:** $0.50 per tick
- **Files:** [main.py](main.py_docs.md)

### **Timer (QtCore.QTimer)**
- **Category:** Qt Component
- **Description:** Periodic callback mechanism
- **Interval:** 1000ms (1 second) for GUI updates
- **Usage:** Chart refresh
- **Files:** [main.py](main.py_docs.md), [plot_test.py](plot_test.py_docs.md)

### **TradeDatabase**
- **Category:** Class
- **Description:** Database management for trade history
- **File:** [fund_management/insert_db.py](fund_management/insert_db.py_docs.md), [fund_management/check.py](fund_management/check.py_docs.md)
- **Features:** Validation, backup/restore, ACID transactions

### **Trading Session**
- **Category:** Time Period
- **Description:** Regular market hours
- **Hours:** 9:30 AM - 4:00 PM Eastern Time
- **Pre-open:** 8:00 AM - 9:30 AM (data collection only)
- **Files:** [main.py](main.py_docs.md)

## V

### **Volatility**
- **Category:** Statistical Measure
- **Description:** Magnitude of price fluctuations
- **Calculation:** Range of returns over window
- **Usage:** Quartile classification, sigma bands
- **Files:** [main.py](main.py_docs.md), [fund_management/gamma_T.py](fund_management/gamma_T.py_docs.md)

## W

### **WAV (Waveform Audio Format)**
- **Category:** File Format
- **Description:** Audio file format for Windows
- **Files:** 4minutes.wav, 5minutes.wav, NY市場前朝礼.wav
- **Usage:** Audio notifications
- **Size:** 458KB - 1.9MB
- **Documentation:** [resorce/NY市場前朝礼.wav_docs.md](resorce/NY市場前朝礼.wav_docs.md)

### **Winsound**
- **Category:** Python Module
- **Description:** Windows audio playback module
- **Usage:** Play WAV files for notifications
- **Files:** [audio_manager.py](audio_manager.py_docs.md), [fund_management/position_timemanegment.py](fund_management/position_timemanegment.py_docs.md)

## Statistics

- **Total Unique Keywords:** 70+
- **Categories:** Classes (15), Libraries (12), Concepts (25), Financial Terms (10), Data Structures (8)
- **Most Referenced:** main.py (24 keywords), fund_management module (18 keywords)
- **Languages:** Python (primary), SQL (databases), Markdown (docs)

## Cross-References

### By Category

**Classes:**
CMELiveDataFetcher, MainWindow, DatabentoClient, AudioManager, CustomLogger, ProcessLogger, HistoricalDataFetcher, SimulationWindow, TradeDatabase, MonteCarloProFirm, PositionSizeOptimizer

**Libraries:**
Asyncio, Pandas, NumPy, SciPy, PyQt5, PyQtGraph, Pytz, SQLite3, Databento, Matplotlib

**Financial Concepts:**
Kelly Criterion, Optimal F, Gamma, Volatility, Returns, Position Sizing, Risk Management, OHLCV, Tick, Sigma Bands

**Data Structures:**
Price Queue, Lock, Queue, Dictionary, DataFrame

## See Also

- **[index.md](index.md)** - Main documentation index
- **[comprehensive_book.md](comprehensive_book.md)** - Complete documentation book
- **[verification_report.md](verification_report.md)** - Link validation report
