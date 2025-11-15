# log_handler.py - Documentation

## File Metadata
- **Path**: `log_handler.py`
- **Size**: 613 bytes
- **Modified**: 2025-11-15T20:26:43.372879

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

Source code file for the DatabentoNQ trading system.

## Detailed Walkthrough


### Functions

- **log_handler()**: メインプロセスでのログ処理

### Dependencies

- `CustomLogger
from multiprocessing import Queue
import queue

def log_handler`

## Key Components

No specific components identified.

## Usage Examples

Import this module to access its functionality.

## Performance & Security Notes

No specific performance or security considerations identified.

## Related Files

- `queue.py`
- `Queue.py`
- `CustomLogger.py`
- `multiprocessing.py`
- `logging_utils.py`

## Testing

No automated tests found for log_handler.py. Consider adding unit tests to verify functionality.

---
*Documentation generated on 2025-11-15T20:30:31.919159*
