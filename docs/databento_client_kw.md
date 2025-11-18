# Keyword Index: databento_client.py

## A

### api_key
**Type:** Constructor Parameter / Instance Variable
**Description:** Databento API key for authentication with Live API. Should be stored in environment variables, not hardcoded.
**Documentation:** [Constructor](databento_client_docs.md#constructor-__init__self-api_key-str)
**Related:** DATABENTO_API_KEY, authentication, security

## C

### Callable
**Type:** Type Hint
**Description:** Type hint from typing module indicating a callable function for record_callback parameter in start() method.
**Documentation:** [Method start](databento_client_docs.md#method-startself-record_callback-callable)
**Related:** record_callback, callback_function, typing

### client
**Type:** Instance Variable
**Description:** databento.Live client instance initialized in setup_subscription. None until subscription is established.
**Documentation:** [Constructor](databento_client_docs.md#constructor-__init__self-api_key-str)
**Related:** db.Live, setup_subscription, Databento

### CME Globex
**Type:** Exchange
**Description:** CME Globex Market Depth Protocol 3 (GLBX.MDP3) dataset source for NQ futures data.
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** GLBX.MDP3, dataset, market_data

### continuous contract
**Type:** Symbol Type
**Description:** Continuous futures contract (stype_in="continuous") that automatically rolls over expiries for NQ.c.0 symbol.
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** NQ.c.0, symbol, stype_in

### CustomLogger
**Type:** Class Import
**Description:** Custom logging class from logging_utils module for structured logging of client operations.
**Documentation:** [Constructor](databento_client_docs.md#constructor-__init__self-api_key-str)
**Related:** logger, logging_utils, log

## D

### databento
**Type:** Module Import
**Description:** Databento Python SDK imported as 'db' for Live API client access and market data streaming.
**Documentation:** [Dependencies](databento_client_docs.md#file-metadata)
**Related:** db.Live, Live API, SDK

### DatabentoCommunicationError
**Type:** Custom Exception Class
**Description:** Exception raised for Databento-related communication failures including subscription errors and network issues.
**Documentation:** [Exception Class DatabentoCommunicationError](databento_client_docs.md#exception-class-databentocommunicationerror)
**Related:** Exception, error_handling, communication

### DatabentoClient
**Type:** Class
**Description:** Wrapper class for Databento Live API client managing subscription setup, data streaming, and reconnection logic for NQ futures.
**Documentation:** [Class DatabentoClient](databento_client_docs.md#class-databentoclient)
**Related:** db.Live, setup_subscription, subscription

### dataset
**Type:** Subscription Parameter
**Description:** GLBX.MDP3 dataset specification for CME Globex MDP3 feed in subscription configuration.
**Documentation:** [Subscribe to Data](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** GLBX.MDP3, CME Globex, market_data

### datetime
**Type:** Module Import
**Description:** Python datetime module for timestamp handling and timezone conversion in pre-open data calculation.
**Documentation:** [Dependencies](databento_client_docs.md#file-metadata)
**Related:** timedelta, timezone, timestamp

### db.Live
**Type:** Class
**Description:** Databento Live API client class for real-time market data streaming with WebSocket connection.
**Documentation:** [Create Live Client](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** databento, client, Live API

## F

### first_time_subscribed
**Type:** Instance Variable
**Description:** Boolean flag tracking whether initial subscription has occurred. Used to determine if historical pre-open data should be fetched.
**Documentation:** [Constructor](databento_client_docs.md#constructor-__init__self-api_key-str)
**Related:** use_preopen_data, historical_data, initialization

## G

### get_utc_string_for_pre_open
**Type:** Function
**Description:** Converts today's 8:00 AM ET (one hour before market open) to UTC ISO8601 string for historical data start parameter.
**Documentation:** [Function get_utc_string_for_pre_open](databento_client_docs.md#function-get_utc_string_for_pre_open)
**Related:** UTC, timezone_conversion, pre_open_data

### GLBX.MDP3
**Type:** Dataset Name
**Description:** CME Globex Market Depth Protocol 3 dataset containing NQ futures OHLCV and order book data.
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** CME Globex, dataset, market_data

## H

### historical data
**Type:** Data Feature
**Description:** One hour of pre-open historical data (8:00-9:00 AM ET) fetched on first subscription for algorithm initialization.
**Documentation:** [Key Features](databento_client_docs.md#high-level-overview)
**Related:** use_preopen_data, pre_open, get_utc_string_for_pre_open

## I

### instrument_id
**Type:** Data Field
**Description:** Numeric identifier for trading instruments in Databento messages, mapped to symbols via SymbolMappingMsg.
**Documentation:** [Record Types](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** SymbolMappingMsg, symbol_mapping, mapping

### ISO8601
**Type:** Timestamp Format
**Description:** International timestamp standard format 'YYYY-MM-DDTHH:MM:SSZ' used for Databento start parameter.
**Documentation:** [Function get_utc_string_for_pre_open](databento_client_docs.md#function-get_utc_string_for_pre_open)
**Related:** UTC, timestamp, datetime_format

## L

### Live API
**Type:** API Service
**Description:** Databento real-time streaming API for live market data subscription via WebSocket connection.
**Documentation:** [High-Level Overview](databento_client_docs.md#high-level-overview)
**Related:** db.Live, streaming, real_time

### logger
**Type:** Instance Variable
**Description:** CustomLogger instance named "DatabentoClient" for logging subscription events, errors, and data reception.
**Documentation:** [Constructor](databento_client_docs.md#constructor-__init__self-api_key-str)
**Related:** CustomLogger, logging_utils, log

### logging_utils
**Type:** Module Import
**Description:** Custom logging utilities module providing CustomLogger class for structured logging.
**Documentation:** [Dependencies](databento_client_docs.md#file-metadata)
**Related:** CustomLogger, logger

## N

### NQ
**Type:** Trading Symbol
**Description:** Nasdaq 100 E-mini futures contract, primary trading instrument for this system.
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** NQ.c.0, continuous contract, futures

### NQ.c.0
**Type:** Symbol Specification
**Description:** Databento symbol for NQ continuous contract front month (c.0), automatically rolls to nearest expiry.
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** continuous contract, NQ, front_month

### now
**Type:** Start Time Value
**Description:** String value "now" passed to start parameter for real-time subscription beginning at current timestamp.
**Documentation:** [Determine Start Time](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** start_time, subscription, real_time

## O

### ohlcv-1m
**Type:** Schema
**Description:** 1-minute OHLCV (Open, High, Low, Close, Volume) bar schema for aggregated price data.
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** schema, OHLCV, 1_minute

### OHLCV
**Type:** Data Schema
**Description:** Open, High, Low, Close, Volume price bar data structure for candlestick charting and analysis.
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** ohlcv-1m, schema, market_data

### Optional
**Type:** Type Hint
**Description:** Type hint from typing module indicating client variable can be None or db.Live instance.
**Documentation:** [Dependencies](databento_client_docs.md#file-metadata)
**Related:** typing, type_hints, client

## P

### pre-open data
**Type:** Data Feature
**Description:** Historical market data from 8:00-9:00 AM ET (one hour before market open) for algorithm warm-up.
**Documentation:** [Key Features](databento_client_docs.md#high-level-overview)
**Related:** use_preopen_data, historical_data, get_utc_string_for_pre_open

### pytz
**Type:** Module Import
**Description:** Python timezone library for accurate timezone conversion between ET and UTC with DST handling.
**Documentation:** [Dependencies](databento_client_docs.md#file-metadata)
**Related:** timezone, UTC, ET

## R

### record_callback
**Type:** Parameter / Callback Function
**Description:** Callable function passed to start() method for processing each received market data record (OHLCV, symbol mapping, etc).
**Documentation:** [Method start](databento_client_docs.md#method-startself-record_callback-callable)
**Related:** Callable, callback, data_processing

## S

### schema
**Type:** Subscription Parameter
**Description:** Data schema specification "ohlcv-1m" defining the structure and aggregation of received market data.
**Documentation:** [Subscribe to Data](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** ohlcv-1m, OHLCV, data_structure

### setup_subscription
**Type:** Async Method
**Description:** Configures and starts Databento Live subscription with symbol, schema, and start time parameters. Handles first-time vs reconnection logic.
**Documentation:** [Method setup_subscription](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** DatabentoClient, subscription, db.Live

### start
**Type:** Method
**Description:** Initiates data streaming after subscription setup by registering callback and starting client.
**Documentation:** [Method start](databento_client_docs.md#method-startself-record_callback-callable)
**Related:** record_callback, streaming, client

### start_time
**Type:** Subscription Parameter
**Description:** Timestamp string ("now" or ISO8601 UTC) indicating when to begin data subscription, set by use_preopen_data flag.
**Documentation:** [Determine Start Time](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** now, ISO8601, UTC, pre_open_data

### stop
**Type:** Method
**Description:** Terminates active Live client data stream. Safe to call even if client is None.
**Documentation:** [Method stop](databento_client_docs.md#method-stopself)
**Related:** client, streaming, cleanup

### stype_in
**Type:** Subscription Parameter
**Description:** Symbol type input specification "continuous" for automatic contract rollover without manual expiry tracking.
**Documentation:** [Subscribe to Data](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** continuous contract, symbol_type, rollover

### subscription
**Type:** Core Concept
**Description:** Live data subscription configuration specifying dataset, schema, symbol type, symbols, and start time for streaming.
**Documentation:** [Method setup_subscription](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** db.Live, setup_subscription, streaming

### symbols
**Type:** Subscription Parameter
**Description:** Trading symbols to subscribe to, default "NQ.c.0" for Nasdaq 100 E-mini continuous contract.
**Documentation:** [Method setup_subscription](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** NQ.c.0, symbol_specification, contract

## T

### timeout
**Type:** Method Parameter
**Description:** Float specifying seconds to wait in wait_for_close() method for client connection closure or session duration.
**Documentation:** [Method wait_for_close](databento_client_docs.md#method-wait_for_closeself-timeout-float)
**Related:** wait_for_close, session_duration, blocking

### timedelta
**Type:** Class
**Description:** datetime.timedelta class for time arithmetic, subtracting 1 hour from 9:00 AM to get 8:00 AM pre-open time.
**Documentation:** [Function get_utc_string_for_pre_open](databento_client_docs.md#function-get_utc_string_for_pre_open)
**Related:** datetime, time_calculation, pre_open

### timezone
**Type:** Core Concept
**Description:** Time zone handling for converting ET market times to UTC for API requests using pytz library.
**Documentation:** [Key Features](databento_client_docs.md#high-level-overview)
**Related:** pytz, UTC, ET, timezone_conversion

### typing
**Type:** Module Import
**Description:** Python typing module for type hints including Optional and Callable annotations.
**Documentation:** [Dependencies](databento_client_docs.md#file-metadata)
**Related:** Optional, Callable, type_hints

## U

### use_preopen_data
**Type:** Method Parameter
**Description:** Boolean flag controlling whether to fetch 1 hour of historical pre-open data (8:00-9:00 AM ET) on first subscription.
**Documentation:** [Method setup_subscription](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** first_time_subscribed, historical_data, pre_open

### UTC
**Type:** Timezone
**Description:** Coordinated Universal Time timezone for Databento API timestamp specifications and data normalization.
**Documentation:** [Function get_utc_string_for_pre_open](databento_client_docs.md#function-get_utc_string_for_pre_open)
**Related:** pytz, timezone, ISO8601, timezone_conversion

## W

### wait_for_close
**Type:** Async Method
**Description:** Asynchronously blocks until client connection closes or timeout expires. Used for running trading sessions for specific durations.
**Documentation:** [Method wait_for_close](databento_client_docs.md#method-wait_for_closeself-timeout-float)
**Related:** timeout, client, async, blocking

### WebSocket
**Type:** Protocol
**Description:** WebSocket protocol used by Databento Live API for persistent bidirectional streaming connection.
**Documentation:** [Security Notes](databento_client_docs.md#security-notes)
**Related:** Live API, streaming, connection

---

**Generated:** 2025-11-18
**Source File:** /home/user/DatabentoNQ/databento_client.py
**Documentation:** /home/user/DatabentoNQ/docs/databento_client_docs.md
