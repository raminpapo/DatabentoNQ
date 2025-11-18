# Documentation: log_handler.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/log_handler.py`
- **File Type:** Python Module
- **Lines of Code:** 21
- **Language:** Python 3
- **Dependencies:** logging_utils.CustomLogger, multiprocessing.Queue, queue

## Original Source

```python
from logging_utils import CustomLogger
from multiprocessing import Queue
import queue

def log_handler(log_queue: Queue):
    """メインプロセスでのログ処理"""
    main_logger = CustomLogger("Main")
    while True:
        try:
            log_data = log_queue.get()
            if log_data is None:
                break
            main_logger.log(
                log_data['level'],
                log_data['tag'],
                log_data['message']
            )
        except queue.Empty:
            continue
        except Exception as e:
            print(f"Error in log handler: {str(e)}")
```

## High-Level Overview

The `log_handler.py` module provides a centralized logging mechanism for multiprocessing applications. It implements a message queue-based logging system where child processes send log messages to a queue, and a dedicated handler process consumes and writes these messages using the CustomLogger.

### Key Features

- **Multiprocessing-Safe Logging:** Handles log messages from multiple processes without conflicts
- **Queue-Based Message Passing:** Uses multiprocessing.Queue for inter-process communication
- **Centralized Log Writing:** All log messages are written from a single process to avoid file corruption
- **Graceful Shutdown:** Supports clean termination via None sentinel value
- **Error Resilience:** Catches and handles exceptions to prevent handler crashes

### Design Pattern

This implements the **Producer-Consumer** pattern where:
- **Producers:** Child processes/threads put log messages in the queue
- **Queue:** multiprocessing.Queue acts as the buffer
- **Consumer:** log_handler() function processes messages from the queue

## Detailed Walkthrough

### Function: `log_handler(log_queue: Queue)`

**Signature:** `def log_handler(log_queue: Queue) -> None`

**Parameters:**
- `log_queue` (Queue): multiprocessing.Queue instance containing log message dictionaries

**Expected Message Format:**
```python
{
    'level': str,    # 'INFO', 'ERROR', 'WARNING', 'DEBUG', 'CRITICAL'
    'tag': str,      # Function/component identifier
    'message': str   # Log message content
}
```

**Behavior:**

1. **Logger Initialization:**
   ```python
   main_logger = CustomLogger("Main")
   ```
   Creates a CustomLogger instance named "Main" for writing all log messages.

2. **Infinite Loop:**
   ```python
   while True:
   ```
   Continuously processes messages until receiving shutdown signal.

3. **Message Retrieval:**
   ```python
   log_data = log_queue.get()
   ```
   Blocks until a message is available in the queue. This is a blocking call that waits for producers to add messages.

4. **Shutdown Signal:**
   ```python
   if log_data is None:
       break
   ```
   None value acts as a poison pill/sentinel to signal handler shutdown. When received, the loop terminates cleanly.

5. **Log Writing:**
   ```python
   main_logger.log(
       log_data['level'],
       log_data['tag'],
       log_data['message']
   )
   ```
   Delegates actual log writing to CustomLogger, which handles file I/O and formatting.

6. **Error Handling:**
   ```python
   except queue.Empty:
       continue
   ```
   If queue.Empty is raised (though unlikely with blocking get()), continue to next iteration.

   ```python
   except Exception as e:
       print(f"Error in log handler: {str(e)}")
   ```
   Catches all other exceptions to prevent handler crash. Prints to stdout as fallback since logger may be unavailable.

## Examples & Usage

### Basic Multiprocessing Setup

```python
from multiprocessing import Process, Queue
from log_handler import log_handler
from logging_utils import ProcessLogger

def worker_function(log_queue: Queue):
    """Worker process that generates log messages"""
    logger = ProcessLogger("Worker", log_queue)

    logger.log('INFO', 'worker_function', 'Worker started')
    # ... do work ...
    logger.log('INFO', 'worker_function', 'Worker finished')

def main():
    # Create log queue
    log_queue = Queue()

    # Start log handler process
    log_process = Process(target=log_handler, args=(log_queue,))
    log_process.start()

    # Start worker processes
    workers = []
    for i in range(4):
        p = Process(target=worker_function, args=(log_queue,))
        p.start()
        workers.append(p)

    # Wait for workers to complete
    for p in workers:
        p.join()

    # Signal log handler to shutdown
    log_queue.put(None)
    log_process.join()

if __name__ == "__main__":
    main()
```

### Integration with Trading System

```python
from multiprocessing import Process, Queue
from log_handler import log_handler
from logging_utils import ProcessLogger
import time

def data_fetcher(log_queue: Queue):
    """Simulates market data fetching process"""
    logger = ProcessLogger("DataFetcher", log_queue)

    logger.log('INFO', 'data_fetcher', 'Starting data feed')

    for i in range(10):
        logger.log('DEBUG', 'data_fetcher', f'Received tick {i}')
        time.sleep(0.1)

    logger.log('INFO', 'data_fetcher', 'Data feed stopped')

def strategy_processor(log_queue: Queue):
    """Simulates strategy processing"""
    logger = ProcessLogger("Strategy", log_queue)

    logger.log('INFO', 'strategy_processor', 'Strategy initialized')

    try:
        # Simulate strategy logic
        logger.log('INFO', 'strategy_processor', 'Signal generated: BUY')
        time.sleep(0.5)
        logger.log('INFO', 'strategy_processor', 'Order executed')
    except Exception as e:
        logger.log('ERROR', 'strategy_processor', f'Strategy error: {str(e)}')

def main():
    log_queue = Queue()

    # Start centralized log handler
    log_handler_process = Process(target=log_handler, args=(log_queue,))
    log_handler_process.start()

    # Start multiple trading components
    processes = [
        Process(target=data_fetcher, args=(log_queue,)),
        Process(target=strategy_processor, args=(log_queue,)),
    ]

    for p in processes:
        p.start()

    for p in processes:
        p.join()

    # Clean shutdown
    log_queue.put(None)
    log_handler_process.join()

if __name__ == "__main__":
    main()
```

### Daemon Mode Setup

```python
from multiprocessing import Process, Queue
from log_handler import log_handler
import time

def main():
    log_queue = Queue()

    # Run log handler as daemon
    log_process = Process(target=log_handler, args=(log_queue,), daemon=True)
    log_process.start()

    # Main application logic
    log_queue.put({'level': 'INFO', 'tag': 'main', 'message': 'Application started'})

    time.sleep(5)

    # Shutdown signal
    log_queue.put(None)
    log_process.join(timeout=2)
```

## Performance & Security Notes

### Performance Considerations

1. **Queue Blocking:**
   - `queue.get()` is a blocking operation
   - Handler waits indefinitely for messages, consuming minimal CPU when idle
   - No busy-waiting or polling overhead

2. **Message Throughput:**
   - Queue can handle thousands of messages per second
   - File I/O is the bottleneck, not the queue
   - Consider batching log writes for high-throughput scenarios

3. **Memory Usage:**
   - Queue size is unbounded by default
   - High message rate + slow I/O = memory accumulation
   - Consider using `Queue(maxsize=1000)` to apply backpressure

4. **Process Overhead:**
   - Dedicated process for logging adds ~10-20MB memory overhead
   - CPU usage negligible except during log writing
   - Thread-based alternative would save memory but lose multiprocessing safety

### Best Practices

1. **Graceful Shutdown:**
   ```python
   # Always send None to trigger clean shutdown
   log_queue.put(None)
   log_process.join(timeout=5)

   if log_process.is_alive():
       log_process.terminate()
   ```

2. **Error Handling:**
   - Log handler catches all exceptions to prevent crashes
   - Uses `print()` as fallback when logger fails
   - Consider adding dead letter queue for failed messages

3. **Message Validation:**
   ```python
   # Add validation in producer
   def safe_log(log_queue, level, tag, message):
       if not isinstance(log_data, dict):
           print(f"Invalid log format: {log_data}")
           return

       required_keys = ['level', 'tag', 'message']
       if not all(k in log_data for k in required_keys):
           print(f"Missing required keys: {log_data}")
           return

       log_queue.put(log_data)
   ```

4. **Queue Size Monitoring:**
   ```python
   # Periodically check queue size
   if log_queue.qsize() > 1000:
       print("Warning: Log queue backlog detected")
   ```

### Security Notes

1. **Log Injection:**
   - User input in log messages could inject malicious content
   - CustomLogger should sanitize messages
   - Avoid logging untrusted data directly

2. **Information Disclosure:**
   - Error messages may expose system internals
   - Sensitive data (API keys, passwords) should never be logged
   - Review log files for accidental credential leakage

3. **File Permissions:**
   - Log files should have restricted permissions (600 or 640)
   - Prevent unauthorized access to trading logs
   - Consider encrypting logs containing sensitive information

## Related Files

- [logging_utils.py_docs.md](logging_utils_docs.md) - CustomLogger and ProcessLogger implementation
- [main.py_docs.md](main_docs.md) - Main application using log handler
- [databento_client.py_docs.md](databento_client_docs.md) - Client using logging infrastructure

## Tests / How to Run

### Unit Tests

```python
import pytest
from multiprocessing import Queue, Process
from log_handler import log_handler
import time

def test_log_handler_processes_messages():
    """Test that log handler processes messages correctly"""
    log_queue = Queue()

    # Start handler
    p = Process(target=log_handler, args=(log_queue,))
    p.start()

    # Send test message
    log_queue.put({
        'level': 'INFO',
        'tag': 'test',
        'message': 'Test message'
    })

    # Allow time to process
    time.sleep(0.5)

    # Shutdown
    log_queue.put(None)
    p.join(timeout=2)

    assert not p.is_alive()

def test_log_handler_graceful_shutdown():
    """Test graceful shutdown on None message"""
    log_queue = Queue()

    p = Process(target=log_handler, args=(log_queue,))
    p.start()

    # Send shutdown signal
    log_queue.put(None)
    p.join(timeout=2)

    assert not p.is_alive()

def test_log_handler_handles_multiple_messages():
    """Test handling multiple messages in sequence"""
    log_queue = Queue()

    p = Process(target=log_handler, args=(log_queue,))
    p.start()

    # Send multiple messages
    for i in range(10):
        log_queue.put({
            'level': 'INFO',
            'tag': f'test_{i}',
            'message': f'Message {i}'
        })

    time.sleep(1)

    log_queue.put(None)
    p.join(timeout=2)

    assert not p.is_alive()
```

### Integration Test

```python
import os
from multiprocessing import Process, Queue
from log_handler import log_handler
from logging_utils import ProcessLogger
import time

def test_integration():
    """Integration test with actual file writing"""
    log_file = 'test_DatabentoNQ.log'

    # Clean up old log
    if os.path.exists(log_file):
        os.remove(log_file)

    log_queue = Queue()

    # Start handler
    p = Process(target=log_handler, args=(log_queue,))
    p.start()

    # Create logger and send messages
    logger = ProcessLogger("TestProcess", log_queue)
    logger.log('INFO', 'test', 'Integration test message')
    logger.log('ERROR', 'test', 'Error test message')

    time.sleep(1)

    # Shutdown
    log_queue.put(None)
    p.join(timeout=2)

    # Verify log file
    assert os.path.exists(log_file)

    with open(log_file, 'r') as f:
        content = f.read()
        assert 'Integration test message' in content
        assert 'Error test message' in content

    # Cleanup
    os.remove(log_file)

if __name__ == "__main__":
    test_integration()
```

## Recommendations

1. **Add Message Validation:**
   ```python
   def log_handler(log_queue: Queue):
       main_logger = CustomLogger("Main")
       while True:
           try:
               log_data = log_queue.get()
               if log_data is None:
                   break

               # Validate message format
               if not isinstance(log_data, dict):
                   print(f"Invalid log format: {log_data}")
                   continue

               required_keys = ['level', 'tag', 'message']
               if not all(k in log_data for k in required_keys):
                   print(f"Missing keys in log message: {log_data}")
                   continue

               main_logger.log(
                   log_data['level'],
                   log_data['tag'],
                   log_data['message']
               )
           except queue.Empty:
               continue
           except Exception as e:
               print(f"Error in log handler: {str(e)}")
   ```

2. **Add Queue Size Monitoring:**
   ```python
   def log_handler(log_queue: Queue):
       main_logger = CustomLogger("Main")
       warning_threshold = 1000

       while True:
           try:
               # Check queue size
               qsize = log_queue.qsize()
               if qsize > warning_threshold:
                   print(f"WARNING: Log queue backlog: {qsize} messages")

               log_data = log_queue.get()
               # ... rest of handler
   ```

3. **Add Timeout to get():**
   ```python
   def log_handler(log_queue: Queue):
       main_logger = CustomLogger("Main")

       while True:
           try:
               log_data = log_queue.get(timeout=1.0)
               if log_data is None:
                   break

               main_logger.log(
                   log_data['level'],
                   log_data['tag'],
                   log_data['message']
               )
           except queue.Empty:
               # Periodic heartbeat or cleanup
               continue
           except Exception as e:
               print(f"Error in log handler: {str(e)}")
   ```

4. **Add Statistics Tracking:**
   ```python
   def log_handler(log_queue: Queue):
       main_logger = CustomLogger("Main")
       stats = {'info': 0, 'error': 0, 'warning': 0, 'debug': 0}

       while True:
           try:
               log_data = log_queue.get()
               if log_data is None:
                   print(f"Log statistics: {stats}")
                   break

               level = log_data['level'].lower()
               stats[level] = stats.get(level, 0) + 1

               main_logger.log(
                   log_data['level'],
                   log_data['tag'],
                   log_data['message']
               )
           except Exception as e:
               print(f"Error in log handler: {str(e)}")
   ```

5. **Add Flush Mechanism:**
   ```python
   def log_handler(log_queue: Queue):
       main_logger = CustomLogger("Main")
       batch = []
       batch_size = 10

       while True:
           try:
               log_data = log_queue.get(timeout=0.1)

               if log_data is None:
                   # Flush remaining batch
                   for msg in batch:
                       main_logger.log(msg['level'], msg['tag'], msg['message'])
                   break

               batch.append(log_data)

               # Flush batch when full
               if len(batch) >= batch_size:
                   for msg in batch:
                       main_logger.log(msg['level'], msg['tag'], msg['message'])
                   batch.clear()

           except queue.Empty:
               # Flush batch on timeout
               if batch:
                   for msg in batch:
                       main_logger.log(msg['level'], msg['tag'], msg['message'])
                   batch.clear()
           except Exception as e:
               print(f"Error in log handler: {str(e)}")
   ```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**
