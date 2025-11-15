# DatabentoNQ - Architecture and Concepts

## System Architecture

### Overview

DatabentoNQ is a sophisticated real-time trading analysis system built with a multi-layered architecture:

```
┌─────────────────────────────────────────────┐
│           User Interface (PyQt5)            │
│  - Real-time charts                         │
│  - Volatility visualization                 │
│  - Price stagnation tracking                │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         Application Layer (main.py)          │
│  - CMELiveDataFetcher                       │
│  - MainWindow                               │
│  - Data processing & analysis               │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│       Integration Layer                      │
│  - DatabentoClient (API wrapper)            │
│  - AudioManager (notifications)             │
│  - CustomLogger (logging)                   │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│         External Services                    │
│  - Databento API (market data)              │
│  - SQLite (historical data)                 │
│  - File system (audio, logs, CSV)           │
└─────────────────────────────────────────────┘
```

### Threading Model

**Dual-Thread Architecture:**
1. **Background Thread** - Asyncio event loop for non-blocking I/O
   - Market data streaming
   - Audio scheduling
   - Network operations

2. **Main Thread** - PyQt5 GUI event loop
   - User interface rendering
   - Chart updates (1s timer)
   - User interactions

**Synchronization:** `threading.Lock` protects shared `price_data` structure

### Data Flow

```
Databento Streaming API
        ↓
DatabentoClient.subscribe()
        ↓
CMELiveDataFetcher.process_bar()
        ↓
price_data[symbol] (thread-safe dict)
        ↓
MainWindow.update_plot() (timer callback)
        ↓
PyQtGraph visualization
```

## Core Concepts

### Market Data Processing

#### 1. Session Management
- **Trading Hours:** 9:30 AM - 4:00 PM ET
- **Pre-open Collection:** 8:00 AM - 9:30 AM (for queue initialization)
- **Base Price:** First close price ≥ 9:30 AM

#### 2. Return Calculation
```python
return_pct = (current_price / base_price - 1) * 100
```

#### 3. Price Queue
- **Size:** 60 one-minute bars (1 hour)
- **Purpose:** Technical analysis, stagnation detection
- **Update:** FIFO (First-In-First-Out)

### Statistical Analysis

#### Volatility Quartiles
Initial 5-minute volatility determines quartile:
- **Q1:** < 0.195% (low volatility)
- **Q2:** 0.195% - 0.249% (moderate)
- **Q3:** 0.249% - 0.298% (elevated)
- **Q4:** ≥ 0.298% (high volatility)

#### Sigma Bands
- Calculated from historical volatility distribution CSV
- Adapts to quartile classification
- Shifts dynamically with new extremes

### Risk Management (fund_management/)

#### Position Sizing
- **Kelly Criterion:** Optimal bet sizing based on edge
- **Optimal F:** Maximizes geometric growth rate
- **Safety Factors:** Conservative adjustments for real trading

#### Monte Carlo Simulation
- Simulates prop firm evaluation scenarios
- Tests success probability across different lot sizes
- Models 20-day challenges with profit targets and drawdown limits

## Design Patterns

### 1. Async/Await Pattern
- Non-blocking market data operations
- Concurrent audio scheduling
- Clean resource management with context managers

### 2. Observer Pattern
- Qt signals/slots for GUI updates
- Timer-based periodic updates
- Event-driven data processing

### 3. Strategy Pattern
- Different volatility calculation strategies per quartile
- Adaptive sigma line positioning

### 4. Factory Pattern
- Dynamic symbol configuration (NQ vs MNQ)
- Flexible data structure initialization

## Security & Best Practices

### API Key Management
```python
# Correct: Environment variable
api_key = os.environ.get('DATABENTO_API_KEY')

# Incorrect: Hardcoded (never do this)
api_key = "your-key-here"  # ❌
```

### Error Handling
- Graceful degradation on missing data
- Retry logic with exponential backoff
- Comprehensive logging

### Data Integrity
- Thread-safe access to shared data
- Transaction-based database operations
- Validation before insertion

## Performance Characteristics

- **Update Latency:** < 100ms (GUI refresh)
- **Data Rate:** 1-minute bars (60 per hour)
- **Memory Footprint:** ~60 data points per symbol (limited queue)
- **CPU Usage:** Low (event-driven, not polling)

## Extensibility Points

1. **New Symbols:** Add to `symbol_config` dict
2. **New Indicators:** Extend `MainWindow` class
3. **New Data Sources:** Implement fetcher interface
4. **New Strategies:** Add to fund_management module

## Dependencies Graph

```
main.py
  ├── databento_client.py
  │     └── databento (external)
  ├── audio_manager.py
  │     └── winsound
  ├── logging_utils.py
  │     └── logging
  ├── PyQt5
  └── pyqtgraph

fund_management/
  ├── insert_db.py
  ├── fund_management.py
  │     └── monte_carlo.py
  ├── gamma_T.py
  └── ganma.py
```

## Configuration Files

- **subsequent_volatility_distribution.csv** - Historical volatility stats
- **.env** - Environment variables (not in repo)
- **trades.db** - SQLite trade history

## Future Architecture Improvements

1. **Microservices:** Separate data fetching from visualization
2. **WebSocket Streaming:** Lower latency than REST polling
3. **Distributed Processing:** Scale to multiple symbols
4. **Cloud Deployment:** AWS/Azure for 24/7 operation
5. **Machine Learning:** Predictive models for signals

## Related Documentation

- **[index.md](index.md)** - Documentation index
- **[comprehensive_book.md](comprehensive_book.md)** - Complete reference
- **[keywords.md](keywords.md)** - Global keyword index
