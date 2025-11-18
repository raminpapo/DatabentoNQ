# Documentation: databento_client.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/databento_client.py`
- **File Type:** Python Module
- **Lines of Code:** 94
- **Language:** Python 3
- **Dependencies:** databento, logging_utils, datetime, pytz

## Original Source

```python
import databento as db
from typing import Optional, Callable
from logging_utils import CustomLogger
from datetime import datetime, timedelta
import pytz

class DatabentoCommunicationError(Exception):
    """Databento通信に関するError"""
    pass

class DatabentoClient:
    def __init__(self, api_key: str):
        self.logger = CustomLogger("DatabentoClient")
        self.api_key = api_key
        self.client: Optional[db.Live] = None
        # "初回のみ"かどうかを判定するフラグ
        self.first_time_subscribed = False

    async def setup_subscription(self, symbols: str = "NQ.c.0", use_preopen_data: bool = False):
        """
        指定したシンボルのサブスクリプションをセットアップする。
        use_preopen_data=True なら「9時の1時間前からのヒストリカルを含める」動作とする。
        """
        try:
            # 既に購読中のclientがあれば一旦stop
            if self.client:
                self.client.stop()

            # サブスクリプション開始時刻を決定
            if use_preopen_data and (not self.first_time_subscribed):
                # 例：当日8:00(ET)をUTCにして指定
                start_time_str = get_utc_string_for_pre_open()
            else:
                # 通常は "now" にする
                start_time_str = "now"

            self.logger.log("INFO", "setup_subscription",
                            f"Using start_time = {start_time_str} for subscription")

            self.client = db.Live(key=self.api_key)
            self.client.subscribe(
                dataset="GLBX.MDP3",
                schema="ohlcv-1m",
                stype_in="continuous",
                symbols=symbols,
                start=start_time_str,  # ここに文字列を入れる
            )
            self.logger.log("INFO", "setup_subscription", f"Subscription done for {symbols}")

            # 初回サブスクが済んだらフラグを立てる
            if not self.first_time_subscribed:
                self.first_time_subscribed = True

        except Exception as e:
            self.logger.log("ERROR", "setup_subscription", f"Failed: {str(e)}")
            raise DatabentoCommunicationError(f"Failed to setup subscription: {str(e)}")

    def start(self, record_callback: Callable):
        """データ受信を開始する"""
        if not self.client:
            raise DatabentoCommunicationError("Client not initialized")
        self.client.add_callback(record_callback=record_callback)
        self.client.start()

    def stop(self):
        """データ受信を停止する"""
        if self.client:
            self.client.stop()

    async def wait_for_close(self, timeout: float):
        """指定した時間だけデータ受信を継続する"""
        if not self.client:
            raise DatabentoCommunicationError("Client not initialized")
        await self.client.wait_for_close(timeout=timeout)


def get_utc_string_for_pre_open():
    """
    例: 今日の 9:00(ET) - 1時間 = 8:00(ET) を UTC に変換した文字列を返す
    """
    ny_tz = pytz.timezone("America/New_York")
    now_ny = datetime.now(ny_tz)

    # 当日9:00
    today_9am_ny = now_ny.replace(hour=9, minute=0, second=0, microsecond=0)
    # 1時間前 => 8:00
    one_hour_before = today_9am_ny - timedelta(hours=1)

    # UTC変換
    one_hour_before_utc = one_hour_before.astimezone(pytz.UTC)
    # Databento 用フォーマット 'YYYY-MM-DDTHH:MM:SSZ'
    start_str = one_hour_before_utc.strftime('%Y-%m-%dT%H:%M:%SZ')
    return start_str
```

## High-Level Overview

The `databento_client.py` module provides a wrapper around the Databento Live API client for streaming real-time market data. It specifically focuses on NQ (Nasdaq 100 futures) continuous contract data with 1-minute OHLCV (Open, High, Low, Close, Volume) bars from the CME Globex platform.

### Key Features

- **Real-Time Market Data Streaming:** Connects to Databento Live API for continuous data flow
- **Historical Pre-Open Data:** Optionally fetches 1 hour of historical data before market open
- **Subscription Management:** Handles setup, start, stop, and reconnection logic
- **Error Handling:** Custom exception for communication failures
- **First-Time Initialization:** Special handling for initial subscription vs subsequent reconnections
- **Timezone-Aware:** Converts ET market times to UTC for API requests

### Data Specifications

- **Dataset:** GLBX.MDP3 (CME Globex Market Depth Protocol 3)
- **Schema:** ohlcv-1m (1-minute OHLCV bars)
- **Symbol Type:** continuous (continuous contract, not specific expiry)
- **Default Symbol:** NQ.c.0 (Nasdaq 100 E-mini futures, front month)

## Detailed Walkthrough

### Exception Class: DatabentoCommunicationError

```python
class DatabentoCommunicationError(Exception):
    """Databento通信に関するError"""
    pass
```

Custom exception for Databento-related communication failures. Inherits from base `Exception` class. Japanese comment translates to "Error related to Databento communication."

**Use Cases:**
- Subscription setup failures
- Network connectivity issues
- Authentication errors
- Invalid symbol or parameter errors

### Class: DatabentoClient

Main client wrapper for Databento Live API interactions.

#### Constructor: `__init__(self, api_key: str)`

**Parameters:**
- `api_key` (str): Databento API key for authentication

**Attributes:**
- `logger`: CustomLogger instance for structured logging
- `api_key`: Stored API key
- `client`: databento.Live client instance (None until subscription)
- `first_time_subscribed`: Boolean flag tracking initial subscription state

**Purpose of `first_time_subscribed`:**
- On first subscription, fetch 1 hour of historical data (8:00-9:00 AM ET)
- On subsequent subscriptions (reconnections), start from "now" to avoid duplicate data

#### Method: `setup_subscription(self, symbols: str = "NQ.c.0", use_preopen_data: bool = False)`

**Signature:** `async def setup_subscription(...) -> None`

**Parameters:**
- `symbols` (str): Databento symbol specification, default "NQ.c.0"
- `use_preopen_data` (bool): If True and first subscription, fetch pre-open historical data

**Behavior:**

1. **Stop Existing Client:**
   ```python
   if self.client:
       self.client.stop()
   ```
   Cleanly terminates any existing subscription before creating new one.

2. **Determine Start Time:**
   - If `use_preopen_data=True` AND `first_time_subscribed=False`:
     - Calls `get_utc_string_for_pre_open()` to get 8:00 AM ET in UTC
     - Fetches historical data from 8:00 AM to current time
   - Otherwise:
     - Uses `"now"` to start from current timestamp
     - Avoids fetching duplicate historical data on reconnections

3. **Create Live Client:**
   ```python
   self.client = db.Live(key=self.api_key)
   ```
   Instantiates Databento Live client with API key.

4. **Subscribe to Data:**
   ```python
   self.client.subscribe(
       dataset="GLBX.MDP3",
       schema="ohlcv-1m",
       stype_in="continuous",
       symbols=symbols,
       start=start_time_str,
   )
   ```

   **Subscription Parameters:**
   - `dataset`: GLBX.MDP3 = CME Globex MDP3 feed
   - `schema`: ohlcv-1m = 1-minute OHLCV bars
   - `stype_in`: continuous = continuous contract (rolls over expiries automatically)
   - `symbols`: NQ.c.0 = front month NQ continuous contract
   - `start`: Either "now" or ISO8601 UTC timestamp

5. **Update First-Time Flag:**
   ```python
   if not self.first_time_subscribed:
       self.first_time_subscribed = True
   ```
   Ensures historical data fetch only happens once.

**Error Handling:**
- Catches all exceptions during subscription
- Logs error with full details
- Raises `DatabentoCommunicationError` with descriptive message

#### Method: `start(self, record_callback: Callable)`

**Signature:** `def start(self, record_callback: Callable) -> None`

**Parameters:**
- `record_callback` (Callable): Function to process each received record

**Behavior:**
- Validates client is initialized
- Registers callback function for data processing
- Starts the Live client streaming

**Callback Function Signature:**
```python
def record_callback(record) -> None:
    # record can be: SymbolMappingMsg, OHLCVMsg, SystemMsg, etc.
    pass
```

**Raises:** `DatabentoCommunicationError` if client not initialized

#### Method: `stop(self)`

**Signature:** `def stop(self) -> None`

Stops the Live client data stream if active. Safe to call even if client is None.

#### Method: `wait_for_close(self, timeout: float)`

**Signature:** `async def wait_for_close(self, timeout: float) -> None`

**Parameters:**
- `timeout` (float): Seconds to wait for client close

**Behavior:**
- Asynchronously waits for client connection to close
- Used for running trading sessions for specific durations
- Blocks until timeout expires or connection closes

**Raises:** `DatabentoCommunicationError` if client not initialized

### Function: `get_utc_string_for_pre_open()`

**Signature:** `def get_utc_string_for_pre_open() -> str`

**Returns:** ISO8601 UTC timestamp string for 8:00 AM ET today

**Algorithm:**

1. Get current time in New York timezone
2. Replace time to 9:00 AM ET (market open)
3. Subtract 1 hour to get 8:00 AM ET
4. Convert to UTC
5. Format as 'YYYY-MM-DDTHH:MM:SSZ'

**Example Output:**
```
'2025-01-17T13:00:00Z'  # 8:00 AM ET = 13:00 UTC (winter)
'2025-07-17T12:00:00Z'  # 8:00 AM ET = 12:00 UTC (summer, DST)
```

**Purpose:**
- Fetch 1 hour of pre-market data before 9:00 AM market open
- Allows algorithm to initialize with recent price action
- Accounts for daylight saving time automatically via pytz

## Examples & Usage

### Basic Real-Time Subscription

```python
import asyncio
from databento_client import DatabentoClient

async def main():
    client = DatabentoClient(api_key="YOUR_API_KEY")

    # Define callback for incoming data
    def handle_data(record):
        print(f"Received: {record}")

    # Setup subscription starting from now
    await client.setup_subscription(symbols="NQ.c.0", use_preopen_data=False)

    # Start streaming
    client.start(record_callback=handle_data)

    # Run for 1 hour
    await client.wait_for_close(timeout=3600.0)

    # Cleanup
    client.stop()

asyncio.run(main())
```

### With Pre-Open Historical Data

```python
async def fetch_with_history():
    client = DatabentoClient(api_key="YOUR_API_KEY")

    # First subscription: fetch last hour of data
    await client.setup_subscription(
        symbols="NQ.c.0",
        use_preopen_data=True  # Fetches from 8:00 AM ET
    )

    client.start(record_callback=process_bar)

    # Run until market close
    await client.wait_for_close(timeout=23400)  # 6.5 hours

    client.stop()
```

### Processing Different Record Types

```python
from databento_dbn import SymbolMappingMsg, OHLCVMsg, SystemMsg

def process_bar(record):
    if isinstance(record, SymbolMappingMsg):
        print(f"Symbol mapping: {record.stype_out_symbol}")

    elif isinstance(record, OHLCVMsg):
        price_data = {
            'open': record.open / 1e9,
            'high': record.high / 1e9,
            'low': record.low / 1e9,
            'close': record.close / 1e9,
            'volume': record.volume,
            'timestamp': record.ts_event
        }
        print(f"OHLCV: {price_data}")

    elif isinstance(record, SystemMsg):
        print(f"System message: {record.msg}")
```

### Reconnection Logic

```python
async def resilient_stream():
    client = DatabentoClient(api_key="YOUR_API_KEY")

    while True:
        try:
            # First time: get historical data
            # Subsequent: start from now
            await client.setup_subscription(
                symbols="NQ.c.0",
                use_preopen_data=True
            )

            client.start(record_callback=handle_data)
            await client.wait_for_close(timeout=86400)  # 24 hours

        except Exception as e:
            print(f"Connection lost: {e}")
            await asyncio.sleep(60)  # Wait before reconnect
            # first_time_subscribed is True, so won't re-fetch historical
```

## Performance & Security Notes

### Performance Considerations

1. **Data Rate:**
   - 1-minute OHLCV bars = 1 message per minute per symbol
   - Low bandwidth requirements (~390 messages per 6.5 hour session)
   - Callback processing must complete within 1 minute to avoid backlog

2. **Historical Data Fetch:**
   - Pre-open data fetch adds ~60 bars (1 hour)
   - Initial subscription may take 2-5 seconds
   - Consider caching if restarting frequently

3. **Connection Management:**
   - Keep-alive handled by Databento SDK
   - Automatic reconnection on network interruption
   - Consider exponential backoff for retry logic

### Security Notes

1. **API Key Protection:**
   - ⚠️ **CRITICAL:** Never hardcode API keys
   - Use environment variables: `os.environ.get('DATABENTO_API_KEY')`
   - Store in .env file (excluded from version control)

2. **Authentication:**
   - API key transmitted over HTTPS
   - Databento handles secure WebSocket upgrade
   - No additional encryption needed

3. **Error Message Sanitization:**
   - Logs may contain API keys in error messages
   - Consider redacting sensitive info before logging
   - Use log rotation to limit exposure window

### Data Integrity

1. **Timestamp Handling:**
   - All timestamps in UTC nanoseconds
   - Convert using: `pd.Timestamp(record.ts_event)`
   - Account for timezone when displaying to users

2. **Price Precision:**
   - Prices stored as int64 in fixed-point (nanosamples)
   - Divide by 1e9 to get decimal price
   - Avoid floating-point comparison errors

3. **Symbol Mapping:**
   - Instrument IDs may change during session
   - Always use SymbolMappingMsg to track ID↔Symbol mapping
   - See main.py:109-116 for implementation

## Related Files

- [main.py_docs.md](main.py_docs.md) - Main integration and callback implementation
- [logging_utils.py_docs.md](logging_utils.py_docs.md) - CustomLogger implementation
- [Databento Python SDK](https://github.com/databento/databento-python) - Underlying library

## Tests / How to Run

### Unit Tests (Example)

```python
import pytest
from unittest.mock import Mock, patch, AsyncMock
from databento_client import DatabentoClient, DatabentoCommunicationError

@pytest.mark.asyncio
async def test_setup_subscription_success():
    with patch('databento.Live') as mock_live:
        mock_client_instance = Mock()
        mock_live.return_value = mock_client_instance

        client = DatabentoClient(api_key="test_key")
        await client.setup_subscription(symbols="NQ.c.0")

        assert client.first_time_subscribed == True
        mock_client_instance.subscribe.assert_called_once()

@pytest.mark.asyncio
async def test_setup_subscription_failure():
    with patch('databento.Live', side_effect=Exception("Connection failed")):
        client = DatabentoClient(api_key="test_key")

        with pytest.raises(DatabentoCommunicationError):
            await client.setup_subscription()

def test_start_without_client():
    client = DatabentoClient(api_key="test_key")

    with pytest.raises(DatabentoCommunicationError, match="Client not initialized"):
        client.start(record_callback=lambda x: None)
```

### Integration Test (Requires API Key)

```python
import asyncio
from databento_client import DatabentoClient

async def integration_test():
    client = DatabentoClient(api_key=os.environ['DATABENTO_API_KEY'])

    records_received = []

    def collect_records(record):
        records_received.append(record)

    await client.setup_subscription(symbols="NQ.c.0")
    client.start(record_callback=collect_records)

    # Collect 5 minutes of data
    await client.wait_for_close(timeout=300)
    client.stop()

    assert len(records_received) >= 5  # At least 5 OHLCV bars
    print(f"Received {len(records_received)} records")

if __name__ == "__main__":
    asyncio.run(integration_test())
```

## Recommendations

1. **Add Retry Logic:**
   ```python
   async def setup_subscription_with_retry(self, max_retries=3):
       for attempt in range(max_retries):
           try:
               await self.setup_subscription()
               return
           except DatabentoCommunicationError as e:
               if attempt == max_retries - 1:
                   raise
               await asyncio.sleep(2 ** attempt)
   ```

2. **Configuration Management:**
   - Extract dataset, schema, stype_in to config file
   - Support multiple symbols in single subscription
   - Allow schema selection (trades, mbp-1, ohlcv-1s, etc.)

3. **Monitoring & Metrics:**
   - Track message latency (server time vs local time)
   - Count messages received per minute
   - Alert on subscription gaps or delays

4. **Graceful Shutdown:**
   - Add cleanup method for proper resource disposal
   - Ensure all threads/tasks complete before exit
   - Flush any buffered data

5. **Historical Data Caching:**
   - Cache pre-open data to disk
   - Avoid re-fetching on restarts within same day
   - Implement TTL for cache invalidation

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**
