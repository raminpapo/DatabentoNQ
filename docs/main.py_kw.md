# Keywords: main.py

## A

#### **Asyncio**
- **Type:** Python Library
- **Description:** Asynchronous I/O framework used for non-blocking market data operations
- **Usage:** Event loop management, async/await patterns
- **References:** main.py:2, main.py:210-234

#### **AudioManager**
- **Type:** Class (External)
- **Description:** Manages scheduled audio playback for market events
- **Source:** [audio_manager.py](audio_manager_docs.md)
- **Usage:** Morning announcement scheduling

## C

#### **CMELiveDataFetcher**
- **Type:** Class
- **Description:** Main class for fetching and processing live CME market data via Databento
- **Methods:** __init__, process_bar, run_session, run_async, get_data_copy, get_price_queue_copy
- **Line:** 22-244

#### **CustomLogger**
- **Type:** Class (External)
- **Description:** Custom logging implementation with file rotation
- **Source:** [logging_utils.py](logging_utils_docs.md)

## D

#### **Databento**
- **Type:** Service/API
- **Description:** Market data provider offering real-time and historical financial data
- **Documentation:** databento.com
- **Usage:** Live OHLCV data streaming for NQ futures

#### **DatabentoClient**
- **Type:** Class (External)
- **Description:** Wrapper for Databento API providing subscription management
- **Source:** [databento_client.py](databento_client_docs.md)

## G

#### **GUI**
- **Type:** Component
- **Description:** Graphical User Interface built with PyQt5 for real-time market visualization
- **Implementation:** MainWindow class

## M

#### **MainWindow**
- **Type:** Class (PyQt5.QtWidgets.QMainWindow)
- **Description:** Main GUI window for market data visualization and analysis
- **Line:** 250-699
- **Key Features:** Real-time charts, volatility analysis, sigma bands, price stagnation tracking

## N

#### **NASDAQ Futures (NQ)**
- **Type:** Financial Instrument
- **Description:** E-mini NASDAQ-100 futures contract
- **Symbols:** NQ (standard), MNQ (micro)
- **Tick Size:** 0.25
- **Tick Value:** $5.00 (NQ), $0.50 (MNQ)

## O

#### **OHLCV**
- **Type:** Data Format
- **Description:** Open, High, Low, Close, Volume - standard bar data format
- **Message Type:** OHLCVMsg from databento-dbn
- **Usage:** 1-minute bars for market data

## P

#### **Price Queue**
- **Type:** Data Structure
- **Description:** 60-period rolling queue of recent price data for technical analysis
- **Size:** 60 one-minute bars (1 hour of data)
- **Purpose:** Price stagnation calculation, pattern detection

#### **PyQt5**
- **Type:** GUI Framework
- **Description:** Python bindings for Qt5 GUI framework
- **Components:** QtWidgets, QtCore
- **Usage:** Main application GUI

#### **PyQtGraph**
- **Type:** Plotting Library
- **Description:** Fast real-time 2D plotting library built on PyQt5
- **Usage:** Real-time price and volatility charts

## Q

#### **Quartile**
- **Type:** Statistical Measure
- **Description:** Volatility classification into four quartiles (Q1-Q4) based on initial 5-minute range
- **Boundaries:** Q1<0.195%, Q2<0.249%, Q3<0.298%, Q4≥0.298%
- **Purpose:** Determines sigma band calculations

## R

#### **Returns**
- **Type:** Metric
- **Description:** Percentage price change from session base price
- **Formula:** (current_price / base_price - 1) × 100
- **Display:** Real-time on main chart

## S

#### **Sigma Lines**
- **Type:** Technical Indicator
- **Description:** Volatility-based bands showing 1σ and 2σ levels
- **Calculation:** Based on historical volatility distributions per quartile
- **Adaptive:** Shifts when new highs/lows are reached

#### **Symbol Mapping**
- **Type:** Data Processing
- **Description:** Maps instrument IDs to human-readable symbols
- **Message Type:** SymbolMappingMsg
- **Storage:** instrument_id_map dictionary

## T

#### **Threading**
- **Type:** Concurrency Model
- **Description:** Dual-thread architecture: asyncio background + PyQt5 main thread
- **Synchronization:** threading.Lock for price_data access

#### **Timezone**
- **Type:** Configuration
- **Description:** America/New_York (Eastern Time) for market hours
- **Library:** pytz
- **Critical:** All timestamps converted to NY time

## V

#### **Volatility**
- **Type:** Statistical Metric
- **Description:** Measure of price fluctuation range
- **Calculation:** max(returns) - min(returns) over window
- **Usage:** Quartile classification, sigma band generation

## Statistics
- **Total Keywords:** 24
- **Classes:** 2 (CMELiveDataFetcher, MainWindow)
- **Methods:** 24
- **Lines of Code:** 752
- **Dependencies:** 13 imports
