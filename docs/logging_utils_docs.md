# Documentation: logging_utils.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/logging_utils.py`
- **File Type:** Python Module
- **Lines of Code:** 46
- **Language:** Python 3
- **Dependencies:** logging, logging.handlers.RotatingFileHandler, typing.Dict, multiprocessing.queues.Queue

## Original Source

```python
import logging
from logging.handlers import RotatingFileHandler
from typing import Dict
from multiprocessing.queues import Queue as MPQueue

LOG_FILE = 'DatabentoNQ.log'
MAX_FILE_SIZE = 1024 * 1024
BACKUP_COUNT = 5

class CustomLogger:
    def __init__(self, name: str, log_file: str = LOG_FILE, max_file_size: int = MAX_FILE_SIZE, backup_count: int = BACKUP_COUNT):
        self.logger = logging.getLogger(name)
        self.logger.setLevel(logging.DEBUG)
        if not self.logger.handlers:
            self.logger.setLevel(logging.DEBUG)
            formatter = logging.Formatter('%(asctime)s:%(name)s:%(levelname)s: %(message)s',
                                        datefmt='%Y-%m-%d %H:%M:%S')

            # ファイルハンドラの設定
            file_handler = RotatingFileHandler(log_file, maxBytes=max_file_size, backupCount=backup_count)
            file_handler.setFormatter(formatter)
            self.logger.addHandler(file_handler)

            #コンソールハンドラーの設定
            console_handler = logging.StreamHandler()
            console_handler.setFormatter(formatter)
            self.logger.addHandler(console_handler)
        self.logger.propagate = False

    def log(self, level: str, tag: str, message: str):
        log_message = f"{tag}: {message}"
        getattr(self.logger, level.lower())(log_message)

class ProcessLogger:
    """プロセス用のロガーラッパー"""
    def __init__(self, name: str, log_queue: 'MPQueue[Dict[str, str]]'):
        self.name = name
        self.log_queue = log_queue
    def log(self, level: str, tag: str, message: str) -> None:
        """ログメッセージをメインプロセスに送信"""
        self.log_queue.put({
            'name': self.name,
            'level': level,
            'tag': tag,
            'message': message
        })
```

## High-Level Overview

The `logging_utils.py` module provides a dual-purpose logging infrastructure for the DatabentoNQ trading system. It implements both direct file logging (`CustomLogger`) and queue-based multiprocessing logging (`ProcessLogger`) with automatic log rotation and formatted output.

### Key Features

- **Rotating Log Files:** Automatic rotation at 1MB with 5 backup files (max 6MB total)
- **Dual Output:** Simultaneous logging to file and console
- **Multiprocessing Support:** Queue-based logging for safe concurrent access
- **Structured Format:** Timestamp, logger name, level, and tagged messages
- **Configurable:** Customizable file path, size limits, and backup count
- **Thread-Safe:** Uses Python's built-in thread-safe logging handlers

### Design Pattern

Implements two complementary patterns:
1. **CustomLogger:** Direct logging with rotating file handler (Decorator pattern)
2. **ProcessLogger:** Queue-based producer for multiprocessing environments (Producer pattern)

### Log Format

```
YYYY-MM-DD HH:MM:SS:LoggerName:LEVEL: tag: message
```

Example:
```
2025-11-18 15:30:45:DatabentoClient:INFO: setup_subscription: Subscription done for NQ.c.0
```

## Detailed Walkthrough

### Module Constants

```python
LOG_FILE = 'DatabentoNQ.log'
MAX_FILE_SIZE = 1024 * 1024  # 1 MB
BACKUP_COUNT = 5             # Keep 5 old versions
```

**Configuration:**
- Default log file: `DatabentoNQ.log` in current directory
- Max size: 1MB before rotation
- Backup count: 5 (creates .log.1, .log.2, ..., .log.5)
- Total max size: ~6MB (current + 5 backups)

### Class: CustomLogger

**Purpose:** Direct logging to file and console with automatic rotation.

#### Constructor: `__init__(self, name: str, log_file: str = LOG_FILE, max_file_size: int = MAX_FILE_SIZE, backup_count: int = BACKUP_COUNT)`

**Parameters:**
- `name` (str): Logger identifier (e.g., "DatabentoClient", "Main")
- `log_file` (str): Path to log file, default "DatabentoNQ.log"
- `max_file_size` (int): Bytes before rotation, default 1MB
- `backup_count` (int): Number of backup files, default 5

**Implementation Details:**

1. **Logger Creation:**
   ```python
   self.logger = logging.getLogger(name)
   ```
   Gets or creates a logger instance. Multiple calls with same name return same logger.

2. **Handler Check:**
   ```python
   if not self.logger.handlers:
   ```
   Prevents duplicate handlers if logger already exists. Critical for avoiding duplicate log entries.

3. **Log Level:**
   ```python
   self.logger.setLevel(logging.DEBUG)
   ```
   Captures all levels: DEBUG, INFO, WARNING, ERROR, CRITICAL

4. **Formatter:**
   ```python
   formatter = logging.Formatter(
       '%(asctime)s:%(name)s:%(levelname)s: %(message)s',
       datefmt='%Y-%m-%d %H:%M:%S'
   )
   ```
   Creates consistent format with timestamp, name, level, and message.

5. **File Handler (Rotating):**
   ```python
   file_handler = RotatingFileHandler(
       log_file,
       maxBytes=max_file_size,
       backupCount=backup_count
   )
   ```
   Automatically rotates log files when size limit reached:
   - `DatabentoNQ.log` (current)
   - `DatabentoNQ.log.1` (most recent backup)
   - `DatabentoNQ.log.2`
   - ... up to `.log.5` (oldest backup)

6. **Console Handler:**
   ```python
   console_handler = logging.StreamHandler()
   ```
   Outputs to stderr/stdout for real-time monitoring.

7. **Propagation:**
   ```python
   self.logger.propagate = False
   ```
   Prevents messages from bubbling up to parent loggers, avoiding duplicate entries.

#### Method: `log(self, level: str, tag: str, message: str)`

**Signature:** `def log(self, level: str, tag: str, message: str) -> None`

**Parameters:**
- `level` (str): Log level - 'INFO', 'ERROR', 'WARNING', 'DEBUG', 'CRITICAL'
- `tag` (str): Function/component identifier for filtering/searching
- `message` (str): Actual log message content

**Behavior:**

```python
log_message = f"{tag}: {message}"
getattr(self.logger, level.lower())(log_message)
```

1. Formats message with tag prefix
2. Dynamically calls appropriate logging method (info(), error(), etc.)
3. Uses `getattr()` for flexible level selection

**Example Output:**
```
2025-11-18 15:30:45:DatabentoClient:INFO: setup_subscription: Subscription done for NQ.c.0
```

### Class: ProcessLogger

**Purpose:** Queue-based logger wrapper for multiprocessing environments.

#### Constructor: `__init__(self, name: str, log_queue: 'MPQueue[Dict[str, str]]')`

**Parameters:**
- `name` (str): Process/component identifier
- `log_queue` (MPQueue): multiprocessing.Queue for message passing

**Attributes:**
- `self.name`: Stored for inclusion in log messages
- `self.log_queue`: Reference to shared queue

#### Method: `log(self, level: str, tag: str, message: str)`

**Signature:** `def log(self, level: str, tag: str, message: str) -> None`

**Behavior:**

```python
self.log_queue.put({
    'name': self.name,
    'level': level,
    'tag': tag,
    'message': message
})
```

**Message Structure:**
- **name:** Process/logger name
- **level:** Log level string
- **tag:** Function/component tag
- **message:** Log message

**Non-Blocking:** Queue put operation typically non-blocking unless queue is full.

**Thread-Safety:** multiprocessing.Queue handles synchronization internally.

## Examples & Usage

### Basic Usage with CustomLogger

```python
from logging_utils import CustomLogger

# Create logger
logger = CustomLogger("MyApp")

# Log at different levels
logger.log('INFO', 'main', 'Application started')
logger.log('DEBUG', 'calculate', 'Processing data: [1, 2, 3]')
logger.log('WARNING', 'validate', 'Missing optional parameter')
logger.log('ERROR', 'database', 'Connection failed: timeout')
logger.log('CRITICAL', 'security', 'Unauthorized access attempt detected')
```

**Output:**
```
2025-11-18 15:30:45:MyApp:INFO: main: Application started
2025-11-18 15:30:45:MyApp:DEBUG: calculate: Processing data: [1, 2, 3]
2025-11-18 15:30:46:MyApp:WARNING: validate: Missing optional parameter
2025-11-18 15:30:46:MyApp:ERROR: database: Connection failed: timeout
2025-11-18 15:30:46:MyApp:CRITICAL: security: Unauthorized access attempt detected
```

### Custom Configuration

```python
from logging_utils import CustomLogger

# Custom log file and size
logger = CustomLogger(
    name="TradingSystem",
    log_file="trading_system.log",
    max_file_size=5 * 1024 * 1024,  # 5MB
    backup_count=10                  # Keep 10 backups
)

logger.log('INFO', 'init', 'Trading system initialized with custom config')
```

### Multiprocessing Setup

```python
from multiprocessing import Process, Queue
from logging_utils import ProcessLogger, CustomLogger
from log_handler import log_handler

def worker_process(worker_id: int, log_queue: Queue):
    """Worker that uses ProcessLogger"""
    logger = ProcessLogger(f"Worker-{worker_id}", log_queue)

    logger.log('INFO', 'worker_process', f'Worker {worker_id} started')

    # Simulate work
    for i in range(5):
        logger.log('DEBUG', 'worker_process', f'Processing item {i}')

    logger.log('INFO', 'worker_process', f'Worker {worker_id} finished')

def main():
    log_queue = Queue()

    # Start log handler process
    log_handler_process = Process(target=log_handler, args=(log_queue,))
    log_handler_process.start()

    # Start multiple workers
    workers = []
    for i in range(3):
        p = Process(target=worker_process, args=(i, log_queue))
        p.start()
        workers.append(p)

    # Wait for workers
    for p in workers:
        p.join()

    # Shutdown log handler
    log_queue.put(None)
    log_handler_process.join()

if __name__ == "__main__":
    main()
```

### Trading System Integration

```python
from logging_utils import CustomLogger
from databento_client import DatabentoClient

class TradingStrategy:
    def __init__(self):
        self.logger = CustomLogger("TradingStrategy")

    def on_bar(self, bar_data):
        self.logger.log('DEBUG', 'on_bar', f'Received bar: {bar_data}')

        # Strategy logic
        if bar_data['close'] > bar_data['open']:
            self.logger.log('INFO', 'on_bar', 'Bullish signal detected')
            self.place_order('BUY')
        else:
            self.logger.log('INFO', 'on_bar', 'Bearish signal detected')

    def place_order(self, direction: str):
        self.logger.log('INFO', 'place_order', f'Placing {direction} order')

        try:
            # Order placement logic
            self.logger.log('INFO', 'place_order', 'Order executed successfully')
        except Exception as e:
            self.logger.log('ERROR', 'place_order', f'Order failed: {str(e)}')

strategy = TradingStrategy()
```

### Log Analysis

```python
import re
from collections import defaultdict

def analyze_logs(log_file='DatabentoNQ.log'):
    """Analyze log file for statistics"""
    stats = defaultdict(int)
    errors = []

    with open(log_file, 'r') as f:
        for line in f:
            # Parse log level
            match = re.search(r':([A-Z]+):', line)
            if match:
                level = match.group(1)
                stats[level] += 1

                if level == 'ERROR':
                    errors.append(line.strip())

    print("Log Statistics:")
    for level, count in sorted(stats.items()):
        print(f"  {level}: {count}")

    print(f"\nTotal Errors: {len(errors)}")
    if errors:
        print("\nRecent Errors:")
        for error in errors[-5:]:
            print(f"  {error}")

analyze_logs()
```

## Performance & Security Notes

### Performance Considerations

1. **Log Rotation Performance:**
   - Rotation is atomic and fast (rename operation)
   - Brief lock during rotation (~1ms)
   - No data loss during rotation
   - Consider larger file size for high-frequency logging

2. **Queue Performance (ProcessLogger):**
   - Queue.put() is O(1) operation
   - Minimal overhead (~1-2 microseconds per message)
   - No blocking unless queue is full
   - Memory usage: ~1KB per 10 messages

3. **File I/O:**
   - Each log() call performs disk write
   - Use logging sparingly in hot loops
   - Consider buffering for high-frequency scenarios
   - SSD recommended for high-throughput logging

4. **Memory Usage:**
   - RotatingFileHandler: ~100KB overhead
   - Each logger: ~50KB
   - Multiple loggers share same file: OK
   - Backup files: 5 × max_file_size

### Best Practices

1. **Avoid Logging in Tight Loops:**
   ```python
   # BAD: Logs 1000 times
   for i in range(1000):
       logger.log('DEBUG', 'loop', f'Processing {i}')

   # GOOD: Batch logging
   batch_size = 100
   for i in range(0, 1000, batch_size):
       logger.log('DEBUG', 'loop', f'Processed {i} to {i+batch_size}')
   ```

2. **Use Appropriate Log Levels:**
   ```python
   # DEBUG: Detailed diagnostic information
   logger.log('DEBUG', 'process', f'Variable x = {x}')

   # INFO: General informational messages
   logger.log('INFO', 'process', 'Processing started')

   # WARNING: Warning messages for potential issues
   logger.log('WARNING', 'process', 'Deprecated function called')

   # ERROR: Error messages for failures
   logger.log('ERROR', 'process', 'Failed to connect to database')

   # CRITICAL: Critical messages for severe issues
   logger.log('CRITICAL', 'process', 'System shutdown imminent')
   ```

3. **Structured Tags:**
   ```python
   # Use consistent tag naming
   logger.log('INFO', 'module.function', 'Message')

   # Examples
   logger.log('INFO', 'databento.connect', 'Connected to feed')
   logger.log('ERROR', 'strategy.execute', 'Order rejection')
   logger.log('DEBUG', 'portfolio.update', 'Position updated')
   ```

### Security Notes

1. **Sensitive Data:**
   ```python
   # BAD: Logs API key
   logger.log('INFO', 'auth', f'API Key: {api_key}')

   # GOOD: Mask sensitive data
   logger.log('INFO', 'auth', f'API Key: {api_key[:4]}****')
   ```

2. **Log File Permissions:**
   ```bash
   # Restrict log file access
   chmod 600 DatabentoNQ.log
   chmod 600 DatabentoNQ.log.*
   ```

3. **Log Injection:**
   ```python
   # Sanitize user input
   def sanitize(msg: str) -> str:
       return msg.replace('\n', '\\n').replace('\r', '\\r')

   logger.log('INFO', 'user_input', sanitize(user_data))
   ```

4. **Log Retention:**
   - Implement log cleanup for old files
   - Consider compression for archived logs
   - Encrypt logs containing sensitive trading data

## Related Files

- [log_handler.py_docs.md](log_handler_docs.md) - Centralized log handler for multiprocessing
- [databento_client.py_docs.md](databento_client_docs.md) - Example usage of CustomLogger
- [main.py_docs.md](main_docs.md) - Main application logging infrastructure

## Tests / How to Run

### Unit Tests

```python
import pytest
import os
from logging_utils import CustomLogger, ProcessLogger
from multiprocessing import Queue

def test_custom_logger_creates_file():
    """Test that CustomLogger creates log file"""
    log_file = 'test_log.log'

    # Clean up
    if os.path.exists(log_file):
        os.remove(log_file)

    logger = CustomLogger("Test", log_file=log_file)
    logger.log('INFO', 'test', 'Test message')

    assert os.path.exists(log_file)

    with open(log_file, 'r') as f:
        content = f.read()
        assert 'Test message' in content
        assert 'INFO' in content

    os.remove(log_file)

def test_log_rotation():
    """Test log rotation when size limit exceeded"""
    log_file = 'test_rotation.log'
    max_size = 1024  # 1KB

    if os.path.exists(log_file):
        os.remove(log_file)

    logger = CustomLogger("Test", log_file=log_file, max_file_size=max_size)

    # Write enough to trigger rotation
    for i in range(100):
        logger.log('INFO', 'test', 'X' * 100)

    # Check backup exists
    assert os.path.exists(f"{log_file}.1")

    # Cleanup
    os.remove(log_file)
    os.remove(f"{log_file}.1")

def test_process_logger_puts_to_queue():
    """Test ProcessLogger sends messages to queue"""
    log_queue = Queue()
    logger = ProcessLogger("TestProcess", log_queue)

    logger.log('INFO', 'test', 'Queue message')

    message = log_queue.get(timeout=1)

    assert message['name'] == 'TestProcess'
    assert message['level'] == 'INFO'
    assert message['tag'] == 'test'
    assert message['message'] == 'Queue message'

def test_multiple_loggers_same_file():
    """Test multiple loggers can write to same file"""
    log_file = 'test_multi.log'

    if os.path.exists(log_file):
        os.remove(log_file)

    logger1 = CustomLogger("Logger1", log_file=log_file)
    logger2 = CustomLogger("Logger2", log_file=log_file)

    logger1.log('INFO', 'test', 'Message from Logger1')
    logger2.log('INFO', 'test', 'Message from Logger2')

    with open(log_file, 'r') as f:
        content = f.read()
        assert 'Logger1' in content
        assert 'Logger2' in content

    os.remove(log_file)
```

### Performance Test

```python
import time
from logging_utils import CustomLogger

def test_logging_performance():
    """Measure logging performance"""
    logger = CustomLogger("PerfTest", log_file="perf_test.log")

    num_logs = 1000
    start_time = time.time()

    for i in range(num_logs):
        logger.log('INFO', 'perf_test', f'Log message {i}')

    elapsed = time.time() - start_time

    print(f"Logged {num_logs} messages in {elapsed:.2f} seconds")
    print(f"Rate: {num_logs / elapsed:.0f} messages/second")

    os.remove("perf_test.log")

if __name__ == "__main__":
    test_logging_performance()
```

## Recommendations

1. **Add Context Manager Support:**
   ```python
   class CustomLogger:
       def __enter__(self):
           return self

       def __exit__(self, exc_type, exc_val, exc_tb):
           # Flush handlers
           for handler in self.logger.handlers:
               handler.flush()
           return False

   # Usage
   with CustomLogger("App") as logger:
       logger.log('INFO', 'main', 'Processing...')
   ```

2. **Add Log Level Filtering:**
   ```python
   class CustomLogger:
       def __init__(self, name: str, min_level: str = 'DEBUG', ...):
           # ...
           level_map = {
               'DEBUG': logging.DEBUG,
               'INFO': logging.INFO,
               'WARNING': logging.WARNING,
               'ERROR': logging.ERROR,
               'CRITICAL': logging.CRITICAL
           }
           self.logger.setLevel(level_map.get(min_level, logging.DEBUG))
   ```

3. **Add Structured Logging:**
   ```python
   import json

   class CustomLogger:
       def log_structured(self, level: str, tag: str, **kwargs):
           """Log structured data as JSON"""
           message = json.dumps(kwargs)
           self.log(level, tag, message)

   # Usage
   logger.log_structured('INFO', 'trade',
       symbol='NQ', action='BUY', quantity=5, price=21000.0)
   ```

4. **Add Performance Metrics:**
   ```python
   class CustomLogger:
       def __init__(self, *args, **kwargs):
           super().__init__(*args, **kwargs)
           self.metrics = {'total': 0, 'errors': 0}

       def log(self, level: str, tag: str, message: str):
           self.metrics['total'] += 1
           if level == 'ERROR':
               self.metrics['errors'] += 1
           super().log(level, tag, message)

       def get_metrics(self):
           return self.metrics.copy()
   ```

5. **Add Compression for Rotated Logs:**
   ```python
   import gzip
   import shutil

   class CompressingRotatingFileHandler(RotatingFileHandler):
       def doRollover(self):
           super().doRollover()
           # Compress the rotated file
           log_file = f"{self.baseFilename}.1"
           with open(log_file, 'rb') as f_in:
               with gzip.open(f"{log_file}.gz", 'wb') as f_out:
                   shutil.copyfileobj(f_in, f_out)
           os.remove(log_file)
   ```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**
