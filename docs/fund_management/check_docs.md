# Documentation: fund_management/check.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/fund_management/check.py`
- **File Type:** Python Module
- **Lines of Code:** 79
- **Language:** Python 3
- **Dependencies:** sqlite3, pandas, datetime, os

## Original Source

```python
import sqlite3
import pandas as pd
from datetime import datetime
import os

class TradeDatabase:
    def __init__(self, db_path: str = "trades.db"):
        self.db_path = db_path
        self.backup_path = db_path + '.backup'
        self.initialize_database()

    def initialize_database(self):
        """データベースとテーブルの初期化"""
        try:
            with sqlite3.connect(self.db_path) as conn:
                # トレードテーブルの作成
                conn.execute("""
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
                conn.commit()
                print("データベースの初期化が完了しました")

        except Exception as e:
            print(f"データベース初期化中にエラーが発生しました: {str(e)}")
            raise

    def show_table_schema(self, table_name: str):
        """指定したテーブルのスキーマ情報を表示する"""
        try:
            with sqlite3.connect(self.db_path) as conn:
                cursor = conn.cursor()
                cursor.execute(f"PRAGMA table_info({table_name});")
                columns_info = cursor.fetchall()
                if columns_info:
                    print(f"テーブル '{table_name}' のスキーマ情報:")
                    print("cid | name | type | notnull | dflt_value | pk")
                    for col in columns_info:
                        print(col)
                else:
                    print(f"テーブル '{table_name}' は存在しません。")
        except Exception as e:
            print(f"スキーマ情報取得中にエラーが発生しました: {str(e)}")

    # ...（以下、既存のメソッドは省略）...

def main():
    try:
        # データベースの初期化
        db = TradeDatabase("trades.db")

        # テーブル構造の確認
        db.show_table_schema("trades")

        # ここで後続の処理を行う場合は続けて記述
        # 例: CSVファイルからデータを読み込み、挿入処理を行うなど
        # df = read_trade_data("trade.csv")
        # success = db.insert_trades_safely(df)
        # if not success:
        #     print("トレードデータの挿入に失敗しました")

    except Exception as e:
        print(f"エラーが発生しました: {str(e)}")

if __name__ == "__main__":
    main()
```

## High-Level Overview

The `check.py` module provides a **simple database initialization and schema inspection tool** for the trading system's SQLite database. It creates the `trades` table if it doesn't exist and displays the table schema for verification purposes.

### Key Features

- **Database Initialization:** Creates trades table with proper schema
- **Schema Inspection:** Displays table structure using PRAGMA table_info
- **Idempotent Operations:** Safe to run multiple times (CREATE IF NOT EXISTS)
- **Error Handling:** Comprehensive try-except blocks for database operations
- **Backup Path Configuration:** Sets up backup file path for future use

### Purpose

This is a **utility/maintenance script** used to:
1. Set up the initial database structure
2. Verify table schema after modifications
3. Debug database issues
4. Serve as documentation for table structure

## Detailed Walkthrough

### Class: TradeDatabase

**Purpose:** Manages trades database initialization and inspection.

#### Constructor: `__init__(self, db_path: str = "trades.db")`

**Parameters:**
- `db_path` (str): Path to SQLite database file, default "trades.db"

**Attributes:**
- `db_path`: Database file path
- `backup_path`: Backup file path (db_path + '.backup')

**Behavior:**
```python
self.backup_path = db_path + '.backup'
self.initialize_database()
```
Sets backup path and immediately initializes database.

#### Method: `initialize_database(self)`

**Signature:** `def initialize_database(self) -> None`

**Table Schema:**

| Column      | Type      | Constraints           | Description                    |
|-------------|-----------|----------------------|--------------------------------|
| id          | INTEGER   | PRIMARY KEY          | Auto-incrementing ID           |
| trade_id    | TEXT      | UNIQUE               | External trade identifier      |
| symbol      | TEXT      | NOT NULL             | Trading symbol (/MNQ, /NQ)     |
| size        | INTEGER   | NOT NULL             | Position size (contracts)      |
| entry_time  | TIMESTAMP | NOT NULL             | Entry datetime                 |
| exit_time   | TIMESTAMP | NOT NULL             | Exit datetime                  |
| entry_price | REAL      | NOT NULL             | Entry price                    |
| exit_price  | REAL      | NOT NULL             | Exit price                     |
| pnl         | REAL      | NOT NULL             | Profit/loss (after comm+fees)  |
| commission  | REAL      | NOT NULL             | Commission fees                |
| fees        | REAL      | NOT NULL             | Exchange fees                  |
| direction   | TEXT      | NOT NULL             | 'Long' or 'Short'              |

**SQL Command:**
```sql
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
```

**Key Design Decisions:**

1. **id as PRIMARY KEY:**
   - Auto-incrementing integer for internal use
   - Ensures every row has unique identifier

2. **trade_id UNIQUE:**
   - External trade ID from broker
   - Prevents duplicate trade insertion
   - Allows safe re-runs of insert scripts

3. **NOT NULL Constraints:**
   - All critical fields are required
   - Prevents incomplete trade records
   - Ensures data integrity

4. **REAL for Prices/PnL:**
   - SQLite REAL = 8-byte IEEE floating point
   - Sufficient precision for prices (0.25 tick increments)
   - Note: Consider DECIMAL for production (no floating-point errors)

#### Method: `show_table_schema(self, table_name: str)`

**Signature:** `def show_table_schema(self, table_name: str) -> None`

**Parameters:**
- `table_name` (str): Name of table to inspect

**Behavior:**

Uses SQLite PRAGMA command to retrieve table metadata:
```python
cursor.execute(f"PRAGMA table_info({table_name});")
columns_info = cursor.fetchall()
```

**Output Format:**
```
テーブル 'trades' のスキーマ情報:
cid | name | type | notnull | dflt_value | pk
(0, 'id', 'INTEGER', 0, None, 1)
(1, 'trade_id', 'TEXT', 0, None, 0)
(2, 'symbol', 'TEXT', 1, None, 0)
...
```

**PRAGMA table_info Columns:**
- **cid:** Column index (0-based)
- **name:** Column name
- **type:** Data type (INTEGER, TEXT, REAL, TIMESTAMP)
- **notnull:** 1 if NOT NULL constraint, 0 otherwise
- **dflt_value:** Default value (None if no default)
- **pk:** 1 if PRIMARY KEY, 0 otherwise

### Function: `main()`

**Purpose:** Entry point for database setup and verification.

**Workflow:**
1. Create TradeDatabase instance (initializes DB)
2. Display trades table schema
3. Placeholder for additional operations (commented out)

## Examples & Usage

### Basic Database Setup

```bash
# Initialize database and check schema
python fund_management/check.py
```

**Output:**
```
データベースの初期化が完了しました
テーブル 'trades' のスキーマ情報:
cid | name | type | notnull | dflt_value | pk
(0, 'id', 'INTEGER', 0, None, 1)
(1, 'trade_id', 'TEXT', 0, None, 0)
(2, 'symbol', 'TEXT', 1, None, 0)
(3, 'size', 'INTEGER', 1, None, 0)
(4, 'entry_time', 'TIMESTAMP', 1, None, 0)
(5, 'exit_time', 'TIMESTAMP', 1, None, 0)
(6, 'entry_price', 'REAL', 1, None, 0)
(7, 'exit_price', 'REAL', 1, None, 0)
(8, 'pnl', 'REAL', 1, None, 0)
(9, 'commission', 'REAL', 1, None, 0)
(10, 'fees', 'REAL', 1, None, 0)
(11, 'direction', 'TEXT', 1, None, 0)
```

### Programmatic Usage

```python
from fund_management.check import TradeDatabase

# Initialize database
db = TradeDatabase("trades.db")

# Check schema
db.show_table_schema("trades")

# Verify database exists
import os
assert os.path.exists("trades.db")
```

### Custom Database Path

```python
from fund_management.check import TradeDatabase

# Use custom path
db = TradeDatabase("/data/trading/prod_trades.db")
db.show_table_schema("trades")
```

### Schema Verification in Tests

```python
import sqlite3
from fund_management.check import TradeDatabase

def test_database_schema():
    """Verify database schema matches expected structure"""
    db = TradeDatabase("test_trades.db")

    conn = sqlite3.connect("test_trades.db")
    cursor = conn.cursor()

    # Get schema
    cursor.execute("PRAGMA table_info(trades);")
    columns = cursor.fetchall()

    # Verify expected columns
    column_names = [col[1] for col in columns]
    expected_columns = [
        'id', 'trade_id', 'symbol', 'size',
        'entry_time', 'exit_time', 'entry_price', 'exit_price',
        'pnl', 'commission', 'fees', 'direction'
    ]

    assert column_names == expected_columns

    conn.close()

    # Cleanup
    import os
    os.remove("test_trades.db")
```

## Performance & Security Notes

### Performance Considerations

1. **Database Creation:**
   - CREATE TABLE IF NOT EXISTS is fast (< 1ms)
   - Safe to call repeatedly
   - No performance penalty if table exists

2. **PRAGMA Performance:**
   - PRAGMA table_info is metadata query (< 1ms)
   - Cached by SQLite engine
   - No impact on production performance

3. **Connection Management:**
   - Uses context manager (`with sqlite3.connect()`)
   - Automatic connection close
   - No connection leaks

### Best Practices

1. **Idempotent Design:**
   - Can be run multiple times safely
   - No destructive operations
   - Safe for automated deployment scripts

2. **Error Handling:**
   - All database operations wrapped in try-except
   - Descriptive error messages
   - Raises exceptions for fatal errors

3. **Schema Validation:**
   - Manual verification via show_table_schema()
   - Consider adding automated validation tests
   - Document expected schema in comments

### Security Notes

1. **SQL Injection:**
   - ⚠️ **VULNERABILITY:** `f"PRAGMA table_info({table_name})"`
   - Not parameterized (PRAGMA doesn't support parameters)
   - Mitigate by validating table_name:
   ```python
   def show_table_schema(self, table_name: str):
       # Validate table name (alphanumeric + underscore only)
       import re
       if not re.match(r'^[a-zA-Z0-9_]+$', table_name):
           raise ValueError(f"Invalid table name: {table_name}")

       # ... rest of method
   ```

2. **File Permissions:**
   ```bash
   # Restrict database access
   chmod 600 trades.db
   chmod 600 trades.db.backup
   ```

3. **Backup Path:**
   - backup_path set but not used in this module
   - Ensure backup files are also protected
   - Consider encryption for sensitive trade data

## Related Files

- [insert_db.py_docs.md](insert_db_docs.md) - Database insertion operations
- [fund_management.py_docs.md](fund_management_docs.md) - Position sizing using trade data
- [monte_carlo.py_docs.md](monte_carlo_docs.md) - Monte Carlo simulations on trade data

## Tests / How to Run

### Manual Testing

```bash
# Run check script
cd /home/user/DatabentoNQ
python fund_management/check.py
```

### Unit Tests

```python
import pytest
import os
import sqlite3
from fund_management.check import TradeDatabase

def test_database_creation(tmpdir):
    """Test database file is created"""
    db_path = str(tmpdir.join("test.db"))
    db = TradeDatabase(db_path)

    assert os.path.exists(db_path)

def test_trades_table_exists(tmpdir):
    """Test trades table is created"""
    db_path = str(tmpdir.join("test.db"))
    db = TradeDatabase(db_path)

    conn = sqlite3.connect(db_path)
    cursor = conn.cursor()
    cursor.execute("SELECT name FROM sqlite_master WHERE type='table' AND name='trades'")
    result = cursor.fetchone()

    assert result is not None
    assert result[0] == 'trades'

    conn.close()

def test_schema_display(tmpdir, capsys):
    """Test schema display output"""
    db_path = str(tmpdir.join("test.db"))
    db = TradeDatabase(db_path)
    db.show_table_schema("trades")

    captured = capsys.readouterr()
    assert "trades" in captured.out
    assert "trade_id" in captured.out
    assert "symbol" in captured.out

def test_nonexistent_table(tmpdir, capsys):
    """Test display of nonexistent table"""
    db_path = str(tmpdir.join("test.db"))
    db = TradeDatabase(db_path)
    db.show_table_schema("nonexistent")

    captured = capsys.readouterr()
    assert "存在しません" in captured.out
```

### Integration Test

```python
from fund_management.check import TradeDatabase
import sqlite3

def test_full_workflow():
    """Test complete initialization workflow"""
    db_path = "test_workflow.db"

    # Step 1: Initialize
    db = TradeDatabase(db_path)

    # Step 2: Verify table structure
    conn = sqlite3.connect(db_path)
    cursor = conn.cursor()

    cursor.execute("PRAGMA table_info(trades);")
    columns = {col[1]: col[2] for col in cursor.fetchall()}

    assert columns['id'] == 'INTEGER'
    assert columns['trade_id'] == 'TEXT'
    assert columns['symbol'] == 'TEXT'
    assert columns['pnl'] == 'REAL'

    # Step 3: Test insert (basic)
    cursor.execute("""
        INSERT INTO trades (trade_id, symbol, size, entry_time, exit_time,
                          entry_price, exit_price, pnl, commission, fees, direction)
        VALUES ('TEST001', '/MNQ', 1, '2025-01-01 10:00:00', '2025-01-01 10:05:00',
                21000.0, 21010.0, 10.0, 0.0, -0.74, 'Long')
    """)
    conn.commit()

    cursor.execute("SELECT COUNT(*) FROM trades")
    count = cursor.fetchone()[0]
    assert count == 1

    conn.close()

    # Cleanup
    os.remove(db_path)
```

## Recommendations

1. **Add Schema Validation:**
   ```python
   def validate_schema(self):
       """Verify schema matches expected structure"""
       expected_columns = {
           'id': 'INTEGER',
           'trade_id': 'TEXT',
           'symbol': 'TEXT',
           # ... etc
       }

       conn = sqlite3.connect(self.db_path)
       cursor = conn.cursor()
       cursor.execute("PRAGMA table_info(trades);")

       actual_columns = {col[1]: col[2] for col in cursor.fetchall()}

       for col_name, col_type in expected_columns.items():
           if col_name not in actual_columns:
               raise ValueError(f"Missing column: {col_name}")
           if actual_columns[col_name] != col_type:
               raise ValueError(f"Wrong type for {col_name}")

       conn.close()
       return True
   ```

2. **Add Migration Support:**
   ```python
   def get_schema_version(self):
       """Get current schema version"""
       # Add version table for tracking migrations
       with sqlite3.connect(self.db_path) as conn:
           cursor = conn.cursor()
           cursor.execute("""
               CREATE TABLE IF NOT EXISTS schema_version (
                   version INTEGER PRIMARY KEY,
                   applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
               )
           """)
   ```

3. **Add Index Creation:**
   ```python
   def create_indexes(self):
       """Create performance indexes"""
       with sqlite3.connect(self.db_path) as conn:
           conn.execute("CREATE INDEX IF NOT EXISTS idx_trade_id ON trades(trade_id)")
           conn.execute("CREATE INDEX IF NOT EXISTS idx_entry_time ON trades(entry_time)")
           conn.execute("CREATE INDEX IF NOT EXISTS idx_symbol ON trades(symbol)")
   ```

4. **Add Data Validation:**
   ```python
   def add_constraints(self):
       """Add CHECK constraints for data validation"""
       # Note: SQLite doesn't support ALTER TABLE ADD CONSTRAINT
       # Must be done at table creation:
       constraints = """
       CHECK (size > 0),
       CHECK (entry_time < exit_time),
       CHECK (direction IN ('Long', 'Short'))
       """
   ```

5. **Add Logging:**
   ```python
   from logging_utils import CustomLogger

   class TradeDatabase:
       def __init__(self, db_path: str = "trades.db"):
           self.logger = CustomLogger("TradeDatabase")
           # ... rest of init

       def initialize_database(self):
           self.logger.log('INFO', 'initialize_database', 'Starting initialization')
           # ... rest of method
   ```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**
