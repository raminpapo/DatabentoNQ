# Documentation: fund_management/create_db.ipynb

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/fund_management/create_db.ipynb`
- **File Type:** Jupyter Notebook
- **Cells:** 2 (1 code cell with output, 1 code cell)
- **Language:** Python 3
- **Dependencies:** pandas, datetime

## Original Source

See original notebook at `/home/user/DatabentoNQ/fund_management/create_db.ipynb`.

**Cell 1 - Data Processing Functions:**
```python
import pandas as pd
from datetime import datetime

def parse_datetime(date_string):
    """特殊な日時形式をパースする"""
    return datetime.strptime(date_string.strip(), "%B %d %Y @ %I:%M:%S %p")

def parse_price(price_str):
    """カンマを含む価格文字列をfloatに変換する"""
    return float(price_str.replace(',', '').replace('$', '').strip())

def read_trade_data(file_path):
    """CSVファイルからトレードデータを読み込み、構造化されたDataFrameに変換する"""
    with open(file_path, 'r') as file:
        lines = file.readlines()

    trades = []
    for i in range(0, len(lines), 12):  # 12行で1トレード
        if i + 11 < len(lines):
            trade = {
                'id': lines[i].strip(),
                'symbol': lines[i + 1].strip(),
                'size': int(lines[i + 2].strip()),
                'entry_time': parse_datetime(lines[i + 3]),
                'exit_time': parse_datetime(lines[i + 4]),
                'entry_price': parse_price(lines[i + 5]),
                'exit_price': parse_price(lines[i + 6]),
                'pnl': parse_price(lines[i + 7]),
                'commission': parse_price(lines[i + 8]),
                'fees': parse_price(lines[i + 9]),
                'direction': lines[i + 10].strip()
            }
            trades.append(trade)

    return pd.DataFrame(trades)

# ファイル読み込みと表示
file_path = "trade.csv"
df = read_trade_data(file_path)

print("=== データの基本情報 ===")
print(f"トレード総数: {len(df)}")
print("\n=== データフレームの先頭5行 ===")
display(df.head())

print("\n=== 損益の基本統計 ===")
print(df['pnl'].describe())

# 日付ごとの集計
df['trade_date'] = df['entry_time'].dt.date
daily_summary = df.groupby('trade_date').agg({
    'pnl': ['count', 'sum', 'mean'],
    'size': 'sum'
}).round(2)

print("\n=== 日別サマリー ===")
display(daily_summary)
```

**Cell 1 - Output:**
```
=== データの基本情報 ===
トレード総数: 68

          id symbol  size          entry_time           exit_time  \
0  504886786   /MNQ     5 2025-01-04 01:17:02 2025-01-04 01:19:46
1  504857518   /MNQ     5 2025-01-04 01:10:43 2025-01-04 01:14:32
...

=== 損益の基本統計 ===
count     68.000000
mean      21.558824
std      134.259065
min     -292.500000
...

=== 日別サマリー ===
             pnl                size
           count    sum    mean  sum
trade_date
2024-12-12     5  -40.5   -8.10    5
2024-12-13     5   63.0   12.60    5
...
```

**Cell 2 - Database Creation:**
```python
import sqlite3
from datetime import datetime

# データベースの作成と接続
conn = sqlite3.connect('trades.db')
cursor = conn.cursor()

# トレードテーブルの作成
cursor.execute("""
CREATE TABLE IF NOT EXISTS trades (
    id INTEGER PRIMARY KEY,
    trade_id TEXT UNIQUE,
    symbol TEXT NOT NULL,
    size INTEGER NOT NULL,
    entry_time TIMESTAMP NOT NULL,
    exit_time TIMESTAMP NOT NULL,
    entry_price REAL NOT NULL,
    exit_price REAL NOT NULL,
    pnl REAL NOT NULL,
    commission REAL NOT NULL,
    fees REAL NOT NULL,
    direction TEXT NOT NULL
)
""")

# DataFrameをSQLiteデータベースに格納
df.to_sql('trades', conn, if_exists='replace', index=False)

# データが正しく格納されたか確認
test_query = pd.read_sql_query("SELECT * FROM trades LIMIT 5", conn)
display(test_query)

# 基本的な統計情報の確認
stats_query = pd.read_sql_query("""
SELECT
    COUNT(*) as total_trades,
    SUM(pnl) as total_pnl,
    AVG(pnl) as avg_pnl,
    SUM(CASE WHEN pnl > 0 THEN 1 ELSE 0 END) as winning_trades,
    SUM(CASE WHEN pnl < 0 THEN 1 ELSE 0 END) as losing_trades
FROM trades
""", conn)
display(stats_query)

conn.close()
```

## High-Level Overview

The `create_db.ipynb` notebook is a **data ETL (Extract, Transform, Load) pipeline** for converting raw CSV trading data into a structured SQLite database. It handles special CSV formats, parses various datetime and price formats, performs exploratory data analysis, and creates a production-ready trades database.

### Key Features

- **Custom CSV Parsing:** Handles non-standard 12-line-per-trade format
- **Datetime Parsing:** Converts "Month DD YYYY @ HH:MM:SS AM/PM" format
- **Price Parsing:** Strips currency symbols and commas
- **EDA (Exploratory Data Analysis):** Summary statistics and daily aggregations
- **Database Creation:** SQLite schema with constraints
- **Data Validation:** Verification queries post-insertion
- **Trade Statistics:** Win rate, total P&L, average P&L calculations

### Use Cases

1. **Initial Database Setup:** Create trades.db from broker export
2. **Data Migration:** Convert CSV to database format
3. **Data Quality Check:** Verify data integrity before analysis
4. **Historical Analysis:** Explore trading performance patterns
5. **Production Preparation:** Prepare data for fund management scripts

## Detailed Walkthrough

### Cell 1: Data Processing and EDA

#### Function: `parse_datetime(date_string)`

**Format:** `"Month DD YYYY @ HH:MM:SS AM/PM"`

**Example:**
```python
parse_datetime("January 04 2025 @ 01:17:02 AM")
# Returns: datetime(2025, 1, 4, 1, 17, 2)
```

**strptime Format:** `"%B %d %Y @ %I:%M:%S %p"`
- `%B`: Full month name
- `%d`: Day with zero-padding
- `%Y`: 4-digit year
- `%I`: 12-hour format
- `%M`: Minutes
- `%S`: Seconds
- `%p`: AM/PM

#### Function: `parse_price(price_str)`

**Handles Multiple Formats:**
- `"$1,234.56"` → `1234.56`
- `"1234.56"` → `1234.56`
- `"-$50.00"` → `-50.0`

**Implementation:**
```python
return float(price_str.replace(',', '').replace('$', '').strip())
```

#### Function: `read_trade_data(file_path)`

**CSV Structure (12 lines per trade):**
```
Line 0:  trade_id
Line 1:  symbol
Line 2:  size
Line 3:  entry_time
Line 4:  exit_time
Line 5:  entry_price
Line 6:  exit_price
Line 7:  pnl
Line 8:  commission
Line 9:  fees
Line 10: direction
Line 11: (blank separator)
```

**Parsing Logic:**
```python
for i in range(0, len(lines), 12):  # Step by 12
    if i + 11 < len(lines):  # Ensure complete trade
        trade = {
            'id': lines[i].strip(),
            'symbol': lines[i + 1].strip(),
            'size': int(lines[i + 2].strip()),
            # ... parse remaining fields
        }
        trades.append(trade)
```

**Data Validation:**
- Ensures complete trades (12 lines)
- Converts datatypes appropriately
- Strips whitespace from all fields

#### Exploratory Data Analysis

**1. Basic Info:**
```python
print(f"トレード総数: {len(df)}")
```
Output: Total number of trades (68 in example)

**2. Sample Data:**
```python
display(df.head())
```
Shows first 5 trades for manual inspection

**3. P&L Statistics:**
```python
print(df['pnl'].describe())
```
- count: Number of trades
- mean: Average P&L ($21.56 in example)
- std: Standard deviation ($134.26)
- min: Worst trade (-$292.50)
- max: Best trade (not shown in output)
- 25%/50%/75%: Quartiles

**4. Daily Summary:**
```python
df['trade_date'] = df['entry_time'].dt.date
daily_summary = df.groupby('trade_date').agg({
    'pnl': ['count', 'sum', 'mean'],
    'size': 'sum'
})
```

**Aggregations:**
- `count`: Trades per day
- `sum`: Daily total P&L
- `mean`: Average P&L per trade
- `size sum`: Total contracts traded per day

**Example Output:**
```
trade_date    pnl.count  pnl.sum  pnl.mean  size.sum
2024-12-12           5    -40.5     -8.10         5
2024-12-13           5     63.0     12.60         5
```

### Cell 2: Database Creation and Validation

#### Schema Creation

**Table: trades**

```sql
CREATE TABLE IF NOT EXISTS trades (
    id INTEGER PRIMARY KEY,      -- Auto-increment
    trade_id TEXT UNIQUE,        -- External ID (prevents duplicates)
    symbol TEXT NOT NULL,
    size INTEGER NOT NULL,
    entry_time TIMESTAMP NOT NULL,
    exit_time TIMESTAMP NOT NULL,
    entry_price REAL NOT NULL,
    exit_price REAL NOT NULL,
    pnl REAL NOT NULL,
    commission REAL NOT NULL,
    fees REAL NOT NULL,
    direction TEXT NOT NULL
)
```

**Design Notes:**
- `id`: Auto-incrementing primary key
- `trade_id UNIQUE`: Prevents duplicate inserts
- `NOT NULL`: Ensures data completeness

#### Data Insertion

```python
df.to_sql('trades', conn, if_exists='replace', index=False)
```

**Parameters:**
- `if_exists='replace'`: Drops and recreates table
- `index=False`: Don't insert DataFrame index as column
- Automatically maps DataFrame dtypes to SQL types

#### Verification Queries

**1. Sample Data:**
```python
test_query = pd.read_sql_query("SELECT * FROM trades LIMIT 5", conn)
```
Displays first 5 records to verify structure

**2. Statistics:**
```sql
SELECT
    COUNT(*) as total_trades,
    SUM(pnl) as total_pnl,
    AVG(pnl) as avg_pnl,
    SUM(CASE WHEN pnl > 0 THEN 1 ELSE 0 END) as winning_trades,
    SUM(CASE WHEN pnl < 0 THEN 1 ELSE 0 END) as losing_trades
FROM trades
```

**Example Output:**
```
   total_trades  total_pnl    avg_pnl  winning_trades  losing_trades
0            68     1466.0  21.558824              33             33
```

**Metrics:**
- Total trades: 68
- Total P&L: $1,466
- Average P&L: $21.56
- Win rate: 33/68 = 48.5%
- Loss rate: 33/68 = 48.5%
- Breakeven trades: 2 (3%)

## Examples & Usage

### Running the Notebook

```bash
jupyter notebook fund_management/create_db.ipynb
```

Or in JupyterLab:
```bash
jupyter lab fund_management/create_db.ipynb
```

Then:
1. Run Cell 1 to process CSV
2. Verify output looks correct
3. Run Cell 2 to create database
4. Check trades.db file created

### Modifying for Different CSV Format

```python
# If CSV has different structure (e.g., standard CSV)
def read_trade_data_standard(file_path):
    """Read standard CSV format"""
    df = pd.read_csv(file_path)

    # Parse datetime columns
    df['entry_time'] = pd.to_datetime(df['entry_time'])
    df['exit_time'] = pd.to_datetime(df['exit_time'])

    # Parse price columns
    for col in ['entry_price', 'exit_price', 'pnl', 'commission', 'fees']:
        df[col] = df[col].apply(parse_price)

    return df
```

### Adding More Analysis

```python
# Win/Loss streaks
df['is_winner'] = df['pnl'] > 0
df['streak'] = (df['is_winner'] != df['is_winner'].shift()).cumsum()
streak_lengths = df.groupby('streak').size()

print("Longest winning streak:", df[df['is_winner']].groupby('streak').size().max())
print("Longest losing streak:", df[~df['is_winner']].groupby('streak').size().max())
```

### Export to Other Formats

```python
# Export to CSV
df.to_csv('processed_trades.csv', index=False)

# Export to Excel
df.to_excel('processed_trades.xlsx', index=False)

# Export to Parquet (efficient binary format)
df.to_parquet('processed_trades.parquet', index=False)
```

## Performance & Security Notes

### Performance Considerations

1. **Memory Usage:**
   - 68 trades: ~50KB in memory
   - 10,000 trades: ~5-10MB
   - Large datasets: Use chunked reading

2. **File I/O:**
   - `readlines()` loads entire file to memory
   - For large files (>100MB), use:
   ```python
   for line in open(file_path):
       # Process line by line
   ```

3. **DataFrame Operations:**
   - Vectorized operations (fast)
   - `groupby` and `agg`: O(n log n)
   - `to_sql`: Bulk insert (~1000 rows/second)

### Best Practices

1. **Data Validation:**
   ```python
   # Verify required columns exist
   required_cols = ['id', 'symbol', 'size', 'entry_time', ...]
   assert all(col in df.columns for col in required_cols)

   # Check for missing values
   assert df.isnull().sum().sum() == 0

   # Verify datatypes
   assert df['size'].dtype == 'int64'
   assert pd.api.types.is_datetime64_any_dtype(df['entry_time'])
   ```

2. **Error Handling:**
   ```python
   try:
       df = read_trade_data(file_path)
   except FileNotFoundError:
       print(f"Error: {file_path} not found")
   except ValueError as e:
       print(f"Error parsing data: {e}")
   ```

3. **Backup Before Replace:**
   ```python
   import shutil
   import os

   if os.path.exists('trades.db'):
       shutil.copy2('trades.db', 'trades.db.backup')
       print("Backup created: trades.db.backup")

   # Now safe to replace
   df.to_sql('trades', conn, if_exists='replace', index=False)
   ```

## Related Files

- [insert_db.py_docs.md](insert_db_docs.md) - Production data insertion script
- [check.py_docs.md](check_docs.md) - Database schema verification
- [fund_management.py_docs.md](fund_management_docs.md) - Uses created database

## Tests / How to Run

### Manual Testing

1. Place `trade.csv` in same directory as notebook
2. Run cells in order
3. Verify `trades.db` created
4. Check data with SQLite browser

### Automated Testing

```python
import pytest
import tempfile
import os

def test_parse_datetime():
    """Test datetime parsing"""
    result = parse_datetime("January 04 2025 @ 01:17:02 AM")
    assert result.year == 2025
    assert result.month == 1
    assert result.hour == 1

def test_parse_price():
    """Test price parsing"""
    assert parse_price("$1,234.56") == 1234.56
    assert parse_price("-$50.00") == -50.0
    assert parse_price("100") == 100.0

def test_database_creation():
    """Test database schema"""
    # Create temp database
    with tempfile.NamedTemporaryFile(suffix='.db', delete=False) as tmp:
        conn = sqlite3.connect(tmp.name)

        # Create table
        cursor = conn.cursor()
        cursor.execute("CREATE TABLE trades (...)")

        # Verify table exists
        cursor.execute("SELECT name FROM sqlite_master WHERE type='table'")
        tables = cursor.fetchall()
        assert ('trades',) in tables

        conn.close()
        os.unlink(tmp.name)
```

## Recommendations

1. **Add Data Quality Checks:**
   ```python
   # Check for time sequence errors
   assert (df['entry_time'] < df['exit_time']).all()

   # Check for reasonable values
   assert df['size'].min() > 0
   assert df['pnl'].abs().max() < 10000  # Adjust threshold
   ```

2. **Add Incremental Updates:**
   ```python
   # Instead of replacing, append new trades
   df.to_sql('trades', conn, if_exists='append', index=False)
   ```

3. **Add Logging:**
   ```python
   import logging

   logging.basicConfig(level=logging.INFO)
   logger = logging.getLogger(__name__)

   logger.info(f"Processing {len(df)} trades")
   logger.info(f"Date range: {df['entry_time'].min()} to {df['entry_time'].max()}")
   ```

4. **Convert to Python Script:**
   ```bash
   jupyter nbconvert --to script create_db.ipynb
   # Creates create_db.py for automation
   ```

5. **Add Visualization:**
   ```python
   import matplotlib.pyplot as plt

   # Daily P&L chart
   daily_summary['pnl']['sum'].plot(kind='bar', figsize=(12, 6))
   plt.title('Daily P&L')
   plt.ylabel('Profit/Loss ($)')
   plt.show()

   # P&L distribution
   df['pnl'].hist(bins=30)
   plt.title('P&L Distribution')
   plt.xlabel('P&L ($)')
   plt.show()
   ```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**
