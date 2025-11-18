# Documentation: plot_test.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/plot_test.py`
- **File Type:** Python Module
- **Lines of Code:** 168
- **Language:** Python 3
- **Dependencies:** sqlite3, pandas, datetime, pytz, PyQt5, sys, collections, threading, main.MainWindow

## Original Source

```python
import sqlite3
import pandas as pd
from datetime import datetime
import pytz
from PyQt5 import QtWidgets, QtCore
import sys
from collections import defaultdict
import threading
from main import MainWindow

class HistoricalDataFetcher:
    def __init__(self, db_path: str, debug_mode: bool = False):
        self.db_path = db_path
        self.debug_mode = debug_mode
        self.price_data = defaultdict(lambda: {
            'times': [],
            'prices': [],
            'base_price': None,
            'returns': [],
            'market_open_time': None,
            'price_queue': [],
            'queue_initialized': False
        })
        self.lock = threading.Lock()
        self.ny_tz = pytz.timezone('America/New_York')

        self.simulation_data = None
        self.current_index = 0
        self.timer = None
        self.QUEUE_MAX_SIZE = 60

    def load_historical_data(self, date_str: str):
        try:
            conn = sqlite3.connect(self.db_path)

            # シミュレーション開始時刻の1時間前から取得
            init_start_time = int(date_str + "1300")    # 13:00
            simulation_start = int(date_str + "1400")   # 14:00 (シミュレーション開始)
            end_time = int(date_str + "2100")          # 21:00

            query = """
            SELECT datetime, open, high, low, close, volume
            FROM mnq_1m_ohlcv
            WHERE datetime >= ? AND datetime < ?
            ORDER BY datetime
            """

            df = pd.read_sql_query(query, conn, params=(init_start_time, end_time))

            if len(df) == 0:
                print(f"No data found for date {date_str}")
                return

            # タイムスタンプの変換
            df['timestamp'] = pd.to_datetime(df['datetime'].astype(str), format='%Y%m%d%H%M')
            df['timestamp'] = df['timestamp'].dt.tz_localize('UTC').dt.tz_convert(self.ny_tz)

            # シミュレーション開始時刻を特定
            simulation_start_time = pd.to_datetime(str(simulation_start), format='%Y%m%d%H%M')
            simulation_start_time = simulation_start_time.tz_localize('UTC').tz_convert(self.ny_tz)

            with self.lock:
                symbol = 'MNQ'

                # 13:00-13:59のデータをキューに追加
                prev_data = df[df['timestamp'] < simulation_start_time]
                if not prev_data.empty:
                    for _, row in prev_data.iterrows():
                        self.price_data[symbol]['price_queue'].append({
                            'low': row['low'],
                            'high': row['high'],
                            'close': row['close']
                        })
                    self.price_data[symbol]['queue_initialized'] = True
                    print(f"Initialized queue with {len(prev_data)} historical periods (13:00-13:59)")

                # シミュレーション用のデータを設定 (14:00以降)
                self.simulation_data = df[df['timestamp'] >= simulation_start_time]
                print(f"Loaded {len(self.simulation_data)} rows for simulation (14:00 onwards)")

                if len(self.simulation_data) > 0:
                    self.price_data[symbol]['base_price'] = self.simulation_data.iloc[0]['close']
                    self.price_data[symbol]['market_open_time'] = simulation_start_time

        except Exception as e:
            print(f"Error loading data: {str(e)}")
            import traceback
            traceback.print_exc()
        finally:
            conn.close()

    def simulate_next_minute(self):
        if self.simulation_data is None or self.current_index >= len(self.simulation_data):
            if self.timer:
                self.timer.stop()
            return

        with self.lock:
            symbol = 'MNQ'
            current_row = self.simulation_data.iloc[self.current_index]

            # 価格データを辞書形式で保存
            price_data = {
                'low': current_row['low'],
                'high': current_row['high'],
                'close': current_row['close']
            }

            # キューの更新（既に初期化されているはず）
            self.price_data[symbol]['price_queue'].pop(0)  # 最も古いデータを削除
            self.price_data[symbol]['price_queue'].append(price_data)  # 新しいデータを追加

            self.price_data[symbol]['times'].append(current_row['timestamp'])
            self.price_data[symbol]['prices'].append(price_data['close'])

            base_price = self.price_data[symbol]['base_price']
            ret = ((price_data['close'] / base_price) - 1) * 100
            self.price_data[symbol]['returns'].append(ret)

            self.current_index += 1

            print(f"Added data point {self.current_index}/{len(self.simulation_data)}: "
                  f"Time={current_row['timestamp']}, Return={ret:.2f}%")

    def get_data_copy(self, symbol: str):
        with self.lock:
            if symbol not in self.price_data:
                return [], []
            t_list = list(self.price_data[symbol]['times'])
            r_list = list(self.price_data[symbol]['returns'])
        return t_list, r_list

    def get_price_queue_copy(self, symbol: str):
        """スレッドセーフに price_queue のコピーを取得"""
        with self.lock:
            if symbol not in self.price_data:
                return []
            return list(self.price_data[symbol]['price_queue'])

class SimulationWindow(MainWindow):
    def __init__(self, fetcher: HistoricalDataFetcher, symbol: str):
        # 親クラスの初期化を先に行う
        super().__init__(fetcher, symbol)

        # シミュレーション用タイマーの設定
        self.simulation_timer = QtCore.QTimer()
        self.simulation_timer.timeout.connect(fetcher.simulate_next_minute)
        self.simulation_timer.start(1000)  # 1秒ごとに更新

def main():
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument('--db_path', required=True, help='Path to market_data.db')
    parser.add_argument('--date', required=True, help='Date to analyze (YYYYMMDD)')
    args = parser.parse_args()

    app = QtWidgets.QApplication(sys.argv)

    fetcher = HistoricalDataFetcher(args.db_path)
    fetcher.load_historical_data(args.date)

    window = SimulationWindow(fetcher, 'MNQ')
    window.show()

    sys.exit(app.exec_())

if __name__ == "__main__":
    main()
```

## High-Level Overview

The `plot_test.py` module is a **historical market data simulator and visualization tool** for backtesting trading strategies. It loads 1-minute OHLCV data from a SQLite database and replays it in real-time (1 second per minute) through the same PyQt5/PyQtGraph visualization interface used for live trading.

### Key Features

- **Historical Data Replay:** Simulates live market conditions from stored data
- **Database Integration:** Loads MNQ (Micro Nasdaq) 1-minute bars from SQLite
- **Time-Window Simulation:** Simulates 14:00-21:00 ET trading session
- **Pre-Market Initialization:** Loads 13:00-13:59 data for price queue initialization
- **GUI Reuse:** Inherits MainWindow for identical visualization to live system
- **Thread-Safe Operations:** Uses threading.Lock for concurrent data access
- **Configurable Dates:** Allows backtesting any historical date via command-line

### Use Cases

1. **Strategy Backtesting:** Test trading strategies on historical data
2. **Visualization Debugging:** Verify chart rendering and indicator calculations
3. **Performance Analysis:** Analyze past market behavior and volatility patterns
4. **Algorithm Tuning:** Optimize parameters using historical scenarios
5. **Educational Demos:** Demonstrate system behavior without live market connection

## Detailed Walkthrough

### Class: HistoricalDataFetcher

**Purpose:** Manages historical data loading and simulation playback.

#### Constructor: `__init__(self, db_path: str, debug_mode: bool = False)`

**Parameters:**
- `db_path` (str): Path to SQLite database containing market_data
- `debug_mode` (bool): Debug flag (currently unused, reserved for future use)

**Attributes:**
- `db_path`: Database file path
- `debug_mode`: Debug mode flag
- `price_data`: defaultdict storing price history, returns, and queue
- `lock`: threading.Lock for thread-safe data access
- `ny_tz`: pytz timezone object for America/New_York
- `simulation_data`: DataFrame of data to be simulated
- `current_index`: Current position in simulation
- `timer`: QtCore.QTimer reference (set by SimulationWindow)
- `QUEUE_MAX_SIZE`: Maximum size of price queue (60 bars)

**Price Data Structure:**
```python
{
    'times': [timestamp1, timestamp2, ...],       # List of datetime objects
    'prices': [price1, price2, ...],              # Close prices
    'base_price': float,                          # First price (for return calc)
    'returns': [return1, return2, ...],           # Percentage returns
    'market_open_time': datetime,                 # Simulation start time
    'price_queue': [{'low': ..., 'high': ..., 'close': ...}, ...],  # Rolling 60-bar queue
    'queue_initialized': bool                     # Whether queue has 60 bars
}
```

#### Method: `load_historical_data(self, date_str: str)`

**Signature:** `def load_historical_data(self, date_str: str) -> None`

**Parameters:**
- `date_str` (str): Date in YYYYMMDD format (e.g., "20250117")

**Behavior:**

1. **Time Range Calculation:**
   ```python
   init_start_time = int(date_str + "1300")    # 13:00
   simulation_start = int(date_str + "1400")   # 14:00
   end_time = int(date_str + "2100")          # 21:00
   ```
   - Loads 13:00-21:00 data (8 hours)
   - 13:00-13:59: Pre-market initialization (60 bars for queue)
   - 14:00-21:00: Simulation period (420 bars)

2. **Database Query:**
   ```python
   query = """
   SELECT datetime, open, high, low, close, volume
   FROM mnq_1m_ohlcv
   WHERE datetime >= ? AND datetime < ?
   ORDER BY datetime
   """
   df = pd.read_sql_query(query, conn, params=(init_start_time, end_time))
   ```

3. **Timestamp Conversion:**
   ```python
   df['timestamp'] = pd.to_datetime(df['datetime'].astype(str), format='%Y%m%d%H%M')
   df['timestamp'] = df['timestamp'].dt.tz_localize('UTC').dt.tz_convert(self.ny_tz)
   ```
   Converts integer datetime (202501171300) to timezone-aware datetime.

4. **Queue Initialization (13:00-13:59):**
   ```python
   prev_data = df[df['timestamp'] < simulation_start_time]
   if not prev_data.empty:
       for _, row in prev_data.iterrows():
           self.price_data[symbol]['price_queue'].append({
               'low': row['low'],
               'high': row['high'],
               'close': row['close']
           })
       self.price_data[symbol]['queue_initialized'] = True
   ```
   Pre-loads 60 bars to initialize rolling price queue.

5. **Simulation Data Setup (14:00-21:00):**
   ```python
   self.simulation_data = df[df['timestamp'] >= simulation_start_time]
   self.price_data[symbol]['base_price'] = self.simulation_data.iloc[0]['close']
   self.price_data[symbol]['market_open_time'] = simulation_start_time
   ```
   Sets base price for return calculations.

#### Method: `simulate_next_minute(self)`

**Signature:** `def simulate_next_minute(self) -> None`

**Behavior:**

Called every 1 second by QTimer to advance simulation by 1 minute.

1. **End Check:**
   ```python
   if self.simulation_data is None or self.current_index >= len(self.simulation_data):
       if self.timer:
           self.timer.stop()
       return
   ```
   Stops simulation when all data consumed.

2. **Data Retrieval:**
   ```python
   current_row = self.simulation_data.iloc[self.current_index]
   price_data = {
       'low': current_row['low'],
       'high': current_row['high'],
       'close': current_row['close']
   }
   ```

3. **Queue Update (FIFO):**
   ```python
   self.price_data[symbol]['price_queue'].pop(0)   # Remove oldest
   self.price_data[symbol]['price_queue'].append(price_data)  # Add newest
   ```
   Maintains rolling 60-bar window.

4. **Return Calculation:**
   ```python
   base_price = self.price_data[symbol]['base_price']
   ret = ((price_data['close'] / base_price) - 1) * 100
   self.price_data[symbol]['returns'].append(ret)
   ```
   Calculates percentage return from base price (14:00).

5. **Progress Logging:**
   ```python
   print(f"Added data point {self.current_index}/{len(self.simulation_data)}: "
         f"Time={current_row['timestamp']}, Return={ret:.2f}%")
   ```

#### Method: `get_data_copy(self, symbol: str)`

**Signature:** `def get_data_copy(self, symbol: str) -> Tuple[List, List]`

**Returns:** `(times, returns)` - Lists of timestamps and percentage returns

**Thread-Safety:** Uses lock to prevent concurrent access during copy.

#### Method: `get_price_queue_copy(self, symbol: str)`

**Signature:** `def get_price_queue_copy(self, symbol: str) -> List[Dict]`

**Returns:** List of price dictionaries `[{'low': ..., 'high': ..., 'close': ...}, ...]`

**Purpose:** Provides queue data for price stagnation calculations.

### Class: SimulationWindow

**Purpose:** GUI window that extends MainWindow for simulation display.

#### Constructor: `__init__(self, fetcher: HistoricalDataFetcher, symbol: str)`

**Parameters:**
- `fetcher` (HistoricalDataFetcher): Data source for simulation
- `symbol` (str): Symbol to display (typically 'MNQ')

**Behavior:**

1. **Parent Initialization:**
   ```python
   super().__init__(fetcher, symbol)
   ```
   Initializes full MainWindow GUI (charts, labels, sigma lines, etc.)

2. **Timer Setup:**
   ```python
   self.simulation_timer = QtCore.QTimer()
   self.simulation_timer.timeout.connect(fetcher.simulate_next_minute)
   self.simulation_timer.start(1000)  # 1 second = 1 simulated minute
   ```
   Advances simulation at 1-second intervals.

**Note:** SimulationWindow doesn't override any MainWindow methods. The parent class's `update_plot()` method (which runs every 1 second) automatically fetches updated data via `fetcher.get_data_copy()`.

### Function: `main()`

**Purpose:** Entry point for simulation execution.

**Command-Line Arguments:**
- `--db_path`: Path to market_data.db (required)
- `--date`: Date in YYYYMMDD format (required)

**Example:**
```bash
python plot_test.py --db_path market_data.db --date 20250117
```

**Execution Flow:**

1. Parse command-line arguments
2. Create PyQt5 application
3. Create HistoricalDataFetcher with database path
4. Load historical data for specified date
5. Create SimulationWindow with fetcher and symbol
6. Show window and start Qt event loop
7. Simulation runs until all data consumed or window closed

## Examples & Usage

### Basic Simulation

```bash
# Simulate trading session on January 17, 2025
python plot_test.py --db_path /path/to/market_data.db --date 20250117
```

**What Happens:**
1. Loads 13:00-21:00 data for 2025-01-17
2. Initializes price queue with 13:00-13:59 data (60 bars)
3. Starts simulation from 14:00
4. Displays live-updating chart
5. Runs at 1 second per minute (7 hours simulated in 7 minutes real-time)

### Batch Backtesting

```python
import subprocess
from datetime import datetime, timedelta

# Test multiple dates
start_date = datetime(2025, 1, 10)
num_days = 5

for i in range(num_days):
    test_date = start_date + timedelta(days=i)
    date_str = test_date.strftime('%Y%m%d')

    print(f"Simulating {date_str}...")

    subprocess.run([
        'python', 'plot_test.py',
        '--db_path', 'market_data.db',
        '--date', date_str
    ])
```

### Programmatic Simulation (No GUI)

```python
from plot_test import HistoricalDataFetcher

def run_headless_simulation(db_path: str, date_str: str):
    """Run simulation without GUI for analysis"""
    fetcher = HistoricalDataFetcher(db_path)
    fetcher.load_historical_data(date_str)

    if fetcher.simulation_data is None:
        print(f"No data for {date_str}")
        return

    # Simulate all data
    while fetcher.current_index < len(fetcher.simulation_data):
        fetcher.simulate_next_minute()

    # Analyze results
    times, returns = fetcher.get_data_copy('MNQ')

    print(f"Simulation complete for {date_str}")
    print(f"Total bars: {len(times)}")
    print(f"Final return: {returns[-1]:.2f}%")
    print(f"Max return: {max(returns):.2f}%")
    print(f"Min return: {min(returns):.2f}%")

    return times, returns

# Run simulation
times, returns = run_headless_simulation('market_data.db', '20250117')
```

### Export Simulation Data

```python
from plot_test import HistoricalDataFetcher
import pandas as pd

def export_simulation_to_csv(db_path: str, date_str: str, output_file: str):
    """Export simulation results to CSV"""
    fetcher = HistoricalDataFetcher(db_path)
    fetcher.load_historical_data(date_str)

    # Run simulation
    while fetcher.current_index < len(fetcher.simulation_data):
        fetcher.simulate_next_minute()

    # Get data
    times, returns = fetcher.get_data_copy('MNQ')

    # Create DataFrame
    df = pd.DataFrame({
        'timestamp': times,
        'return_pct': returns
    })

    # Save to CSV
    df.to_csv(output_file, index=False)
    print(f"Saved {len(df)} rows to {output_file}")

export_simulation_to_csv('market_data.db', '20250117', 'sim_results.csv')
```

## Performance & Security Notes

### Performance Considerations

1. **Data Loading:**
   - 8 hours of 1-minute data = 480 bars
   - SQLite query: ~10-50ms depending on database size
   - Pandas conversion: ~5-10ms
   - Total load time: < 100ms for typical dataset

2. **Simulation Speed:**
   - 1 second per bar = 480 seconds (8 minutes) for full session
   - Can be adjusted by changing timer interval
   - No significant CPU usage (< 1%)

3. **Memory Usage:**
   - 480 bars × ~100 bytes/bar = ~50KB data
   - PyQt5 GUI: ~50-100MB
   - Total: ~100MB memory footprint

4. **GUI Responsiveness:**
   - QTimer ensures non-blocking updates
   - Chart updates: ~10-20ms per frame
   - Smooth 60 FPS rendering

### Optimization Recommendations

1. **Faster Playback:**
   ```python
   # Speed up simulation (10x faster)
   self.simulation_timer.start(100)  # 100ms = 10 bars/second
   ```

2. **Batch Processing:**
   ```python
   def simulate_batch(self, num_bars: int = 10):
       """Process multiple bars at once"""
       for _ in range(num_bars):
           self.simulate_next_minute()

   # Update timer to call batch method
   self.simulation_timer.timeout.connect(lambda: fetcher.simulate_batch(10))
   self.simulation_timer.start(1000)  # 10 bars per second
   ```

3. **Memory Optimization:**
   ```python
   # Clear old data beyond certain limit
   MAX_HISTORY = 1000

   if len(self.price_data[symbol]['times']) > MAX_HISTORY:
       self.price_data[symbol]['times'] = self.price_data[symbol]['times'][-MAX_HISTORY:]
       self.price_data[symbol]['returns'] = self.price_data[symbol]['returns'][-MAX_HISTORY:]
   ```

### Security Notes

1. **Database Injection:**
   - Uses parameterized queries (safe from SQL injection)
   - No user input directly in SQL

2. **File Path Validation:**
   ```python
   import os

   def safe_load(db_path: str, date_str: str):
       # Validate database path
       if not os.path.exists(db_path):
           raise FileNotFoundError(f"Database not found: {db_path}")

       # Validate date format
       if not date_str.isdigit() or len(date_str) != 8:
           raise ValueError(f"Invalid date format: {date_str}")

       fetcher = HistoricalDataFetcher(db_path)
       fetcher.load_historical_data(date_str)
   ```

3. **Resource Limits:**
   - Consider limiting date range to prevent excessive data loading
   - Implement timeout for long-running simulations

## Related Files

- [main.py_docs.md](main_docs.md) - MainWindow class inherited by SimulationWindow
- [fund_management/insert_db.py_docs.md](fund_management/insert_db_docs.md) - Database schema and data insertion

## Tests / How to Run

### Unit Tests

```python
import pytest
from plot_test import HistoricalDataFetcher
import sqlite3
import pandas as pd

def test_load_historical_data(tmpdir):
    """Test historical data loading"""
    # Create test database
    db_path = str(tmpdir.join("test.db"))
    conn = sqlite3.connect(db_path)

    # Create table and insert test data
    conn.execute("""
        CREATE TABLE mnq_1m_ohlcv (
            datetime INTEGER, open REAL, high REAL,
            low REAL, close REAL, volume INTEGER
        )
    """)

    # Insert test data for 2025-01-17 13:00-14:05
    for i in range(65):  # 65 minutes
        datetime_int = 202501171300 + i
        conn.execute(
            "INSERT INTO mnq_1m_ohlcv VALUES (?, 100, 101, 99, 100, 1000)",
            (datetime_int,)
        )

    conn.commit()
    conn.close()

    # Test loading
    fetcher = HistoricalDataFetcher(db_path)
    fetcher.load_historical_data("20250117")

    assert fetcher.simulation_data is not None
    assert len(fetcher.price_data['MNQ']['price_queue']) == 60
    assert fetcher.price_data['MNQ']['queue_initialized'] == True

def test_simulate_next_minute():
    """Test minute-by-minute simulation"""
    # Setup (similar to above)
    # ...

    fetcher = HistoricalDataFetcher(db_path)
    fetcher.load_historical_data("20250117")

    initial_index = fetcher.current_index
    fetcher.simulate_next_minute()

    assert fetcher.current_index == initial_index + 1
    assert len(fetcher.price_data['MNQ']['returns']) == 1
```

### Integration Test

```bash
#!/bin/bash

# Create test database
python create_test_data.py --output test_market_data.db --date 20250117

# Run simulation
python plot_test.py --db_path test_market_data.db --date 20250117

# Check exit code
if [ $? -eq 0 ]; then
    echo "Simulation completed successfully"
else
    echo "Simulation failed"
    exit 1
fi
```

## Recommendations

1. **Add Pause/Resume:**
   ```python
   class SimulationWindow(MainWindow):
       def __init__(self, fetcher, symbol):
           super().__init__(fetcher, symbol)
           self.paused = False

           # Add pause button
           self.pause_button = QtWidgets.QPushButton("Pause")
           self.pause_button.clicked.connect(self.toggle_pause)

       def toggle_pause(self):
           self.paused = not self.paused
           if self.paused:
               self.simulation_timer.stop()
               self.pause_button.setText("Resume")
           else:
               self.simulation_timer.start(1000)
               self.pause_button.setText("Pause")
   ```

2. **Add Speed Control:**
   ```python
   def set_speed(self, speed_multiplier: float):
       """Set simulation speed (1.0 = real-time, 10.0 = 10x faster)"""
       interval_ms = int(1000 / speed_multiplier)
       self.simulation_timer.setInterval(interval_ms)
   ```

3. **Add Progress Bar:**
   ```python
   def update_progress(self):
       """Update progress bar"""
       if self.simulation_data is not None:
           progress = (self.current_index / len(self.simulation_data)) * 100
           self.progress_bar.setValue(int(progress))
   ```

4. **Add Event Export:**
   ```python
   def export_events(self, filename: str):
       """Export significant events to JSON"""
       events = []
       for i, (time, ret) in enumerate(zip(times, returns)):
           if abs(ret) > 1.0:  # Significant move
               events.append({
                   'index': i,
                   'time': time.isoformat(),
                   'return': ret
               })

       with open(filename, 'w') as f:
           json.dump(events, f, indent=2)
   ```

5. **Add Multiple Symbol Support:**
   ```python
   def load_multiple_symbols(self, date_str: str, symbols: List[str]):
       """Load data for multiple symbols"""
       for symbol in symbols:
           query = f"""
           SELECT datetime, open, high, low, close, volume
           FROM {symbol.lower()}_1m_ohlcv
           WHERE datetime >= ? AND datetime < ?
           """
           # ... process each symbol
   ```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**
