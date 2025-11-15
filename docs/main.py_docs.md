# Documentation: main.py

## File Metadata
- **File Path:** `main.py`
- **File Size:** 31,833 bytes
- **Lines of Code:** 752
- **Language:** Python 3
- **Purpose:** Main Application Entry Point - Live Market Data Visualization and Analysis

## High-Level Overview

main.py is the core application file that implements a real-time market data visualization system for NASDAQ futures (NQ) trading. It combines live data fetching, statistical analysis, and PyQt5-based GUI visualization.

### Primary Components

1. **CMELiveDataFetcher**: Async data fetcher for CME market data via Databento
2. **MainWindow**: PyQt5-based GUI with real-time charting and volatility analysis
3. **Integration Layer**: Connects data streaming with visualization

## Detailed Architecture

### Class: CMELiveDataFetcher

**Purpose:** Asynchronous market data fetcher and processor

#### Key Responsibilities:
- Connect to Databento API for live market data
- Process OHLCV (Open, High, Low, Close, Volume) messages
- Calculate real-time returns and volatility
- Manage price queue for technical analysis
- Handle market session timing (9:00 AM - 4:00 PM ET)

#### Key Methods:
- `__init__(api_key, debug_mode)` - Initialize with API credentials
- `process_bar(record)` - Process incoming market data bars
- `run_session(market_close)` - Run single trading session
- `run_async()` - Main event loop for continuous operation
- `get_data_copy(symbol)` - Thread-safe data retrieval
- `get_price_queue_copy(symbol)` - Retrieve price history queue

#### Data Structures:
```python
price_data[symbol] = {
    'times': [],           # Timestamp list
    'prices': [],          # Price history
    'base_price': float,   # Session open price
    'returns': [],         # Percentage returns
    'price_queue': [],     # 60-period rolling queue
    'queue_initialized': bool
}
```

### Class: MainWindow (PyQt5 QMainWindow)

**Purpose:** Real-time market visualization and analysis GUI

#### Key Responsibilities:
- Display real-time price returns chart
- Calculate and display volatility metrics
- Show sigma bands (1σ, 2σ) based on historical volatility
- Track price stagnation (most frequent price levels)
- Adaptive sigma lines based on extreme values
- Quarter-based volatility classification

#### Key Methods:
- `__init__(fetcher, symbol)` - Initialize GUI components
- `update_plot()` - Refresh chart data (called every second)
- `calculate_price_stagnation(price_queue)` - Find most frequent price
- `initialize_sigma_lines()` - Setup volatility bands
- `update_sigma_lines()` - Adjust sigma bands based on extremes
- `calculate_initial_volatility(returns_window)` - Determine volatility quartile
- `determine_quartile(value)` - Classify initial volatility (Q1-Q4)

#### Symbol Configuration:
```python
symbol_config = {
    'NQ': {
        'price_tick': 0.25,
        'tick_value': 5.00    # Standard NASDAQ futures
    },
    'MNQ': {
        'price_tick': 0.25,
        'tick_value': 0.50    # Micro NQ
    }
}
```

#### Volatility Quartile Boundaries:
- Q1: < 0.195%
- Q2: 0.195% - 0.249%
- Q3: 0.249% - 0.298%
- Q4: > 0.298%

### Threading Model

The application uses a dual-thread architecture:
1. **Background Thread**: Runs asyncio event loop for data fetching
2. **Main Thread**: Runs PyQt5 GUI event loop

Thread synchronization is handled via:
- `threading.Lock` for price_data access
- Periodic timer updates (1 second interval)

## Data Flow

```
Databento API
    ↓
DatabentoClient.subscribe()
    ↓
CMELiveDataFetcher.process_bar()
    ↓
price_data structure (thread-safe)
    ↓
MainWindow.update_plot() [timer-triggered]
    ↓
PyQt5 Charts (real-time display)
```

## Market Session Logic

### Session Timing (New York Time):
- **Pre-open data collection**: 8:00 AM - 9:30 AM (not displayed)
- **Regular trading display**: 9:30 AM - 4:00 PM
- **Queue initialization**: First 60 one-minute bars after 9:30 AM

### Base Price Setup:
- Base price is set at the first bar after 9:30 AM
- All returns are calculated relative to this base price
- Returns formula: `(current_price / base_price - 1) * 100`

## Technical Indicators

### Price Stagnation Calculation:
Identifies the most frequently traded price level within the 60-period queue.
- Uses tick-level granularity (0.25 for NQ/MNQ)
- Counts occurrences within high-low range of each bar
- Displays count and price level

### Sigma Lines (Volatility Bands):
- Calculated from historical volatility distribution CSV
- Adapts based on period (5min, 30min, 60min, 240min, 360min)
- Shifts dynamically when new highs/lows are reached
- Upper lines shift down on new lows
- Lower lines shift up on new highs

## Performance Characteristics

- **Update Frequency**: 1 second (GUI refresh rate)
- **Data Rate**: 1-minute OHLCV bars from Databento
- **Memory**: Price queue limited to 60 periods per symbol
- **Thread Safety**: All data access protected by locks

## Error Handling

- Databento connection errors logged and retry attempted (5-minute backoff)
- Invalid data (before 9:30 AM) is logged but skipped
- Missing CSV data for volatility analysis degrades gracefully

## Configuration Requirements

### Environment Variables:
- `DATABENTO_API_KEY` - Required for market data access

### External Data Files:
- `subsequent_volatility_distribution.csv` - Historical volatility statistics

### Audio Resources:
- `resorce/NY市場前朝礼.wav` - Morning announcement audio

## Dependencies

### Core Libraries:
- **databento-dbn**: Market data message formats
- **databento**: API client (wrapped in databento_client.py)
- **PyQt5**: GUI framework
- **pyqtgraph**: Real-time plotting
- **pandas**: Data manipulation
- **numpy**: Numerical computations
- **pytz**: Timezone handling

### Internal Modules:
- **logging_utils**: Custom logging
- **databento_client**: API wrapper
- **audio_manager**: Scheduled audio playback

## Usage

### Command Line:
```bash
python main.py --symbol NQH5
```

### Parameters:
- `--symbol`: Contract symbol to trade (default: 'NQH5')

### Debug Mode:
Set `debug_mode=True` in CMELiveDataFetcher constructor for 24-hour operation without market hours constraints.

## Related Files

- **[databento_client.py](databento_client_docs.md)** - Databento API wrapper
- **[audio_manager.py](audio_manager_docs.md)** - Audio notifications
- **[logging_utils.py](logging_utils_docs.md)** - Logging infrastructure
- **[plot_test.py](plot_test_docs.md)** - Historical data simulation
- **[fund_management/fund_management.py](fund_management/fund_management_docs.md)** - Position sizing

## Security Considerations

- API keys must be stored in environment variables, not hardcoded
- Market data is proprietary and subject to Databento terms of service
- No sensitive data should be logged

## Testing

For testing with historical data, see:
- **[plot_test.py](plot_test_docs.md)** - Simulation mode using SQLite database

## Future Enhancements

1. Multi-symbol support
2. Trading signal generation
3. Automated order execution
4. Advanced technical indicators
5. Machine learning price prediction

## Keywords

See [main.py_kw.md](main.py_kw.md) for detailed keyword index.
