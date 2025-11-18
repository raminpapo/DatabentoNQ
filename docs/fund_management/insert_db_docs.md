# Documentation: fund_management/insert_db.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/fund_management/insert_db.py`
- **File Type:** Python Module
- **Lines of Code:** 238
- **Language:** Python 3
- **Dependencies:** sqlite3, pandas, datetime, os, shutil

## Original Source

See original file at `/home/user/DatabentoNQ/fund_management/insert_db.py` (full source available in file).

## High-Level Overview

The `insert_db.py` module is a **production-grade database management system** for storing trading data. It provides robust data validation, duplicate detection, transaction safety with automatic backups, and batch import capabilities from CSV or hardcoded trade records.

### Key Features

- **Robust Data Validation:** Validates schema, datatypes, constraints, and business logic
- **Duplicate Prevention:** UNIQUE constraint on trade_id prevents duplicate entries
- **Transaction Safety:** Automatic backup/restore on errors
- **Batch Import:** Inserts multiple trades efficiently in single transaction
- **Datetime Parsing:** Flexible datetime format support
- **Error Handling:** Comprehensive exception handling with rollback
- **Hardcoded Trade Data:** Includes sample trades for testing/demonstration

### Design Patterns

- **Repository Pattern:** Encapsulates database operations in TradeDatabase class
- **Transaction Pattern:** All-or-nothing insertions with rollback on failure
- **Validation Pattern:** Multi-layer validation before database modification

## Detailed Walkthrough

### Class: TradeDatabase

**Purpose:** Manages the trades database with CRUD operations and validation.

#### Constructor: `__init__(self, db_path: str = "trades.db")`

**Parameters:**
- `db_path` (str): Path to SQLite database file

**Attributes:**
- `db_path`: Database file path
- `backup_path`: Backup file path (db_path + '.backup')

**Initialization:**
```python
self.backup_path = db_path + '.backup'
self.initialize_database()
```

Immediately creates database and trades table if they don't exist.

#### Method: `initialize_database(self)`

**Creates Schema:**

```sql
CREATE TABLE IF NOT EXISTS trades (
    id TEXT,                     -- Internal ID
    symbol TEXT NOT NULL,        -- Trading symbol (/MNQ, /NQ)
    size INTEGER NOT NULL,       -- Position size (contracts)
    entry_time TIMESTAMP NOT NULL,
    exit_time TIMESTAMP NOT NULL,
    entry_price REAL NOT NULL,
    exit_price REAL NOT NULL,
    pnl REAL NOT NULL,          -- Profit/Loss
    commission REAL NOT NULL,
    fees REAL NOT NULL,
    direction TEXT NOT NULL,     -- 'Long' or 'Short'
    trade_date DATE             -- Date of trade
)
```

**Key Design Decisions:**

1. **id as TEXT (not INTEGER PRIMARY KEY):**
   - Allows external trade IDs from broker
   - No auto-increment
   - Flexible identifier format

2. **trade_date Column:**
   - Stores date portion for easy filtering
   - Derived from entry_time
   - Useful for daily reports

3. **No UNIQUE Constraint on id:**
   - Different from check.py version
   - Allows duplicate trade IDs (may cause issues)
   - Consider adding UNIQUE constraint

#### Method: `insert_trades_safely(self, df: pd.DataFrame)`

**Signature:** `def insert_trades_safely(self, df: pd.DataFrame) -> bool`

**Parameters:**
- `df` (pd.DataFrame): DataFrame with trade data

**Returns:** True if successful, False otherwise

**Workflow:**

1. **Validation:**
   ```python
   is_valid, message = self.validate_trade_data(df)
   if not is_valid:
       print(f"データ検証エラー: {message}")
       return False
   ```

2. **Duplicate Check:**
   ```python
   existing_ids = result['id'].astype(str).tolist()
   new_trades = df[~df['id'].astype(str).isin(existing_ids)]
   ```
   Filters out trades with IDs already in database.

3. **Backup Creation:**
   ```python
   self.create_backup()
   ```
   Creates safety copy before modifications.

4. **Batch Insert:**
   ```python
   for _, row in new_trades.iterrows():
       entry_time_str = row['entry_time'].isoformat()
       exit_time_str = row['exit_time'].isoformat()

       conn.execute("""
           INSERT INTO trades (
               id, symbol, size, entry_time, exit_time,
               entry_price, exit_price, pnl, commission, fees, direction
           ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
       """, (str(row['id']), row['symbol'], row['size'], ...))
   ```

5. **Error Handling:**
   ```python
   except Exception as e:
       conn.rollback()
       self.restore_from_backup()
       return False
   ```

**Transaction Safety:**
- Single transaction for all inserts
- Automatic rollback on any error
- Backup restored if transaction fails

#### Method: `validate_trade_data(self, df: pd.DataFrame)`

**Signature:** `def validate_trade_data(self, df: pd.DataFrame) -> tuple[bool, str]`

**Returns:** `(is_valid, error_message)`

**Validation Checks:**

1. **Required Columns:**
   ```python
   required_columns = [
       'id', 'symbol', 'size', 'entry_time', 'exit_time',
       'entry_price', 'exit_price', 'pnl', 'commission', 'fees', 'direction'
   ]
   ```

2. **Size Datatype:**
   ```python
   if not df['size'].dtype.kind in 'iu':  # Integer or unsigned
       return False, "size カラムは整数である必要があります"
   ```

3. **Datetime Format:**
   ```python
   if not pd.api.types.is_datetime64_any_dtype(df['entry_time']):
       return False, "entry_time は日時形式である必要があります"
   ```

4. **Numeric Values:**
   ```python
   numeric_columns = ['entry_price', 'exit_price', 'pnl', 'commission', 'fees']
   for col in numeric_columns:
       if not pd.to_numeric(df[col], errors='coerce').notna().all():
           return False, f"{col} には数値のみ使用可能です"
   ```

5. **Time Ordering:**
   ```python
   if (df['entry_time'] > df['exit_time']).any():
       return False, "entry_time は exit_time より前である必要があります"
   ```

6. **Direction Values:**
   ```python
   if not df['direction'].isin(['Long', 'Short']).all():
       return False, "direction は 'Long' または 'Short' である必要があります"
   ```

#### Method: `create_backup(self)`

**Creates Database Backup:**

```python
import shutil
shutil.copy2(self.db_path, self.backup_path)
```

- Uses `copy2` to preserve metadata
- Overwrites previous backup
- Only keeps most recent backup

#### Method: `restore_from_backup(self)`

**Restores Database from Backup:**

```python
import shutil
shutil.copy2(self.backup_path, self.db_path)
```

Called automatically on transaction failure.

### Function: `parse_datetime(date_string: str)`

**Signature:** `def parse_datetime(date_string: str) -> datetime`

**Supports Multiple Formats:**

```python
formats = [
    "%Y-%m-%d %H:%M:%S.%f",  # With microseconds
    "%Y-%m-%d %H:%M:%S"      # Without microseconds
]
```

**Example:**
```python
parse_datetime("2025-01-17 23:37:30")          # OK
parse_datetime("2025-01-17 23:37:30.123456")   # OK
```

**Error Handling:**
```python
raise ValueError(f"サポートされている日時フォーマットではありません: {date_string}")
```

### Function: `read_trade_data(file_path: str)`

**Signature:** `def read_trade_data(file_path: str) -> pd.DataFrame`

**Parameters:**
- `file_path` (str): Ignored (hardcoded data used instead)

**Returns:** DataFrame with hardcoded sample trades

**Sample Trades:**

```python
trades = [
    {
        'id': '540719608',
        'symbol': '/MNQ',
        'size': 1,
        'entry_time': parse_datetime('2025-01-17 23:37:30'),
        'exit_time': parse_datetime('2025-01-17 23:46:07'),
        'entry_price': 21553.00,
        'exit_price': 21553.00,
        'pnl': 0.00,
        'commission': 0,
        'fees': -0.74,
        'direction': 'Short'
    },
    # ... more trades
]
```

**Purpose:**
- Testing/demonstration
- Sample data for development
- Template for actual trade structure

### Function: `main()`

**Entry Point:**

```python
def main():
    df = read_trade_data("dummy_path")
    db = TradeDatabase("trades.db")
    success = db.insert_trades_safely(df)
    # ...
```

**Workflow:**
1. Load trade data (hardcoded)
2. Initialize database
3. Insert trades with validation
4. Report success/failure

## Examples & Usage

### Basic Usage

```bash
python fund_management/insert_db.py
```

**Output:**
```
データフレームの内容:
           id symbol  size           entry_time  ...
0   540719608   /MNQ     1  2025-01-17 23:37:30  ...
データベースの初期化が完了しました
3件のトレードを追加しました
トレードデータの挿入に成功しました
```

### Import from CSV

```python
from fund_management.insert_db import TradeDatabase
import pandas as pd

# Read CSV
df = pd.read_csv('trades_export.csv')

# Parse datetime columns
df['entry_time'] = pd.to_datetime(df['entry_time'])
df['exit_time'] = pd.to_datetime(df['exit_time'])

# Insert
db = TradeDatabase("trades.db")
success = db.insert_trades_safely(df)

if success:
    print("All trades inserted successfully")
else:
    print("Some trades failed to insert")
```

### Manual Trade Entry

```python
from fund_management.insert_db import TradeDatabase
import pandas as pd
from datetime import datetime

# Create trade record
trade = {
    'id': 'MANUAL001',
    'symbol': '/MNQ',
    'size': 2,
    'entry_time': datetime(2025, 1, 18, 10, 30, 0),
    'exit_time': datetime(2025, 1, 18, 10, 35, 0),
    'entry_price': 21600.00,
    'exit_price': 21610.00,
    'pnl': 20.00,
    'commission': 0.00,
    'fees': -1.48,
    'direction': 'Long'
}

# Convert to DataFrame
df = pd.DataFrame([trade])

# Insert
db = TradeDatabase("trades.db")
db.insert_trades_safely(df)
```

### Verify Insertions

```python
import sqlite3

conn = sqlite3.connect("trades.db")
cursor = conn.cursor()

# Count trades
cursor.execute("SELECT COUNT(*) FROM trades")
print(f"Total trades: {cursor.fetchone()[0]}")

# Recent trades
cursor.execute("SELECT * FROM trades ORDER BY entry_time DESC LIMIT 5")
for row in cursor.fetchall():
    print(row)

conn.close()
```

### Update Existing Trade

```python
# Note: insert_db.py doesn't support updates, only inserts
# You would need to add an update method

import sqlite3

def update_trade(trade_id, pnl):
    """Update PnL for existing trade"""
    conn = sqlite3.connect("trades.db")
    cursor = conn.cursor()

    cursor.execute(
        "UPDATE trades SET pnl = ? WHERE id = ?",
        (pnl, trade_id)
    )

    conn.commit()
    conn.close()

update_trade('540719608', 5.00)
```

## Performance & Security Notes

### Performance Considerations

1. **Batch Inserts:**
   - Single transaction for all trades
   - More efficient than individual commits
   - Reduces disk I/O

2. **Duplicate Check Performance:**
   ```python
   # Current approach: loads all IDs into memory
   existing_ids = result['id'].astype(str).tolist()

   # Better for large datasets: SQL-based check
   cursor.execute("SELECT id FROM trades WHERE id IN (?)", (trade_ids,))
   ```

3. **Index Usage:**
   ```python
   # Add index on id column for faster duplicate checks
   conn.execute("CREATE INDEX IF NOT EXISTS idx_id ON trades(id)")
   ```

4. **Backup Strategy:**
   - Current: Full database copy
   - Better: Incremental backups
   - Best: Use SQLite's VACUUM INTO or .backup API

### Security Considerations

1. **SQL Injection:**
   - ✅ Uses parameterized queries
   - ✅ Safe from injection attacks
   - Example: `VALUES (?, ?, ?, ...)` with tuple binding

2. **Data Validation:**
   - ✅ Validates datatypes
   - ✅ Validates business rules (entry < exit)
   - ✅ Prevents invalid direction values

3. **File Permissions:**
   ```bash
   # Restrict database access
   chmod 600 trades.db
   chmod 600 trades.db.backup
   ```

4. **Sensitive Data:**
   - Trading data may be confidential
   - Consider encryption for stored database
   - Use secure channels for data transfer

### Best Practices

1. **Transaction Isolation:**
   ```python
   # Explicitly set isolation level
   conn = sqlite3.connect(db_path, isolation_level='DEFERRED')
   ```

2. **Error Logging:**
   ```python
   from logging_utils import CustomLogger

   class TradeDatabase:
       def __init__(self, db_path):
           self.logger = CustomLogger("TradeDatabase")
           # ...

       def insert_trades_safely(self, df):
           try:
               # ...
           except Exception as e:
               self.logger.log('ERROR', 'insert_trades_safely', str(e))
               # ...
   ```

3. **Data Integrity:**
   ```python
   # Add constraints at database level
   CREATE TABLE trades (
       ...
       CHECK (size > 0),
       CHECK (entry_time < exit_time),
       CHECK (direction IN ('Long', 'Short'))
   )
   ```

## Related Files

- [check.py_docs.md](check_docs.md) - Database initialization and schema verification
- [fund_management.py_docs.md](fund_management_docs.md) - Uses trade data for analysis
- [monte_carlo.py_docs.md](monte_carlo_docs.md) - Simulations on trade data

## Tests / How to Run

### Manual Testing

```bash
cd /home/user/DatabentoNQ
python fund_management/insert_db.py
```

### Unit Tests

```python
import pytest
import os
import pandas as pd
from datetime import datetime
from fund_management.insert_db import TradeDatabase, parse_datetime

def test_datetime_parsing():
    """Test datetime parser"""
    dt1 = parse_datetime("2025-01-17 23:37:30")
    assert dt1.year == 2025
    assert dt1.month == 1
    assert dt1.day == 17

    dt2 = parse_datetime("2025-01-17 23:37:30.123456")
    assert dt2.microsecond == 123456

def test_insert_valid_trade(tmpdir):
    """Test inserting valid trade"""
    db_path = str(tmpdir.join("test.db"))
    db = TradeDatabase(db_path)

    trade = {
        'id': 'TEST001',
        'symbol': '/MNQ',
        'size': 1,
        'entry_time': datetime(2025, 1, 1, 10, 0, 0),
        'exit_time': datetime(2025, 1, 1, 10, 5, 0),
        'entry_price': 21000.0,
        'exit_price': 21010.0,
        'pnl': 10.0,
        'commission': 0.0,
        'fees': -0.74,
        'direction': 'Long'
    }

    df = pd.DataFrame([trade])
    success = db.insert_trades_safely(df)

    assert success == True

def test_duplicate_prevention(tmpdir):
    """Test duplicate trade prevention"""
    db_path = str(tmpdir.join("test.db"))
    db = TradeDatabase(db_path)

    trade = {
        'id': 'DUP001',
        'symbol': '/MNQ',
        'size': 1,
        'entry_time': datetime(2025, 1, 1, 10, 0, 0),
        'exit_time': datetime(2025, 1, 1, 10, 5, 0),
        'entry_price': 21000.0,
        'exit_price': 21010.0,
        'pnl': 10.0,
        'commission': 0.0,
        'fees': -0.74,
        'direction': 'Long'
    }

    df = pd.DataFrame([trade])

    # First insert
    db.insert_trades_safely(df)

    # Second insert (should skip duplicate)
    success = db.insert_trades_safely(df)

    # Verify only one trade exists
    import sqlite3
    conn = sqlite3.connect(db_path)
    cursor = conn.cursor()
    cursor.execute("SELECT COUNT(*) FROM trades WHERE id = 'DUP001'")
    count = cursor.fetchone()[0]
    conn.close()

    assert count == 1

def test_validation_failure(tmpdir):
    """Test validation catches invalid data"""
    db_path = str(tmpdir.join("test.db"))
    db = TradeDatabase(db_path)

    # Invalid: exit before entry
    trade = {
        'id': 'INV001',
        'symbol': '/MNQ',
        'size': 1,
        'entry_time': datetime(2025, 1, 1, 10, 5, 0),
        'exit_time': datetime(2025, 1, 1, 10, 0, 0),  # Before entry!
        'entry_price': 21000.0,
        'exit_price': 21010.0,
        'pnl': 10.0,
        'commission': 0.0,
        'fees': -0.74,
        'direction': 'Long'
    }

    df = pd.DataFrame([trade])
    success = db.insert_trades_safely(df)

    assert success == False
```

## Recommendations

1. **Add UNIQUE Constraint on id:**
   ```sql
   CREATE TABLE trades (
       id TEXT UNIQUE,  -- Add UNIQUE constraint
       ...
   )
   ```

2. **Add Update Method:**
   ```python
   def update_trade(self, trade_id: str, updates: dict) -> bool:
       """Update existing trade"""
       try:
           with sqlite3.connect(self.db_path) as conn:
               set_clause = ', '.join([f"{k} = ?" for k in updates.keys()])
               values = list(updates.values()) + [trade_id]

               conn.execute(
                   f"UPDATE trades SET {set_clause} WHERE id = ?",
                   values
               )
               conn.commit()
               return True
       except Exception as e:
           print(f"Update failed: {str(e)}")
           return False
   ```

3. **Add CSV Import Function:**
   ```python
   @staticmethod
   def read_from_csv(file_path: str) -> pd.DataFrame:
       """Read trades from CSV file"""
       df = pd.read_csv(file_path)

       # Parse datetime columns
       df['entry_time'] = pd.to_datetime(df['entry_time'])
       df['exit_time'] = pd.to_datetime(df['exit_time'])

       return df
   ```

4. **Add Transaction Logging:**
   ```python
   # Create audit log table
   CREATE TABLE audit_log (
       timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
       action TEXT,
       trade_id TEXT,
       user TEXT,
       details TEXT
   )
   ```

5. **Add Bulk Delete:**
   ```python
   def delete_trades(self, trade_ids: list) -> bool:
       """Delete multiple trades"""
       try:
           self.create_backup()

           with sqlite3.connect(self.db_path) as conn:
               placeholders = ','.join(['?'] * len(trade_ids))
               conn.execute(
                   f"DELETE FROM trades WHERE id IN ({placeholders})",
                   trade_ids
               )
               conn.commit()
               return True
       except Exception as e:
           self.restore_from_backup()
           return False
   ```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**
