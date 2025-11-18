# Global Keyword Index - DatabentoNQ

## Overview

This comprehensive keyword index merges all individual `_kw.md` files from across the DatabentoNQ repository, providing a unified alphabetical reference to all classes, functions, methods, constants, and important concepts.

**Total Keywords:** 150+
**Source Files:** 15 keyword index files
**Last Updated:** 2025-11-18

---

## How to Use This Index

- **Type Indicators:** Each entry includes its type (Class, Function, Method, Module, Constant, etc.)
- **Documentation Links:** Click links to view detailed documentation
- **Related Terms:** See "Related" section for associated concepts
- **Source Files:** Each entry notes which file(s) it originates from

---

## A

### agg
**Type:** Method
**Source:** create_db.ipynb
**Description:** DataFrame aggregation method for daily trade statistics
**Documentation:** [DataFrame aggregation](fund_management/create_db_ipynb_docs.md#daily-aggregation)
**Related:** groupby, pandas, DataFrame

### adjust_plot_ranges
**Type:** Method
**Source:** main.py
**Description:** Adjusts plot axis ranges dynamically based on data bounds
**Documentation:** [adjust_plot_ranges](main_docs.md#method-adjust_plot_ranges)
**Related:** MainWindow, plotting, visualization

### api_key
**Type:** Constructor Parameter
**Source:** databento_client.py
**Description:** Databento API key for authentication with Live API. Should be stored in environment variables
**Documentation:** [Constructor](databento_client_docs.md#constructor-__init__self-api_key-str)
**Related:** DATABENTO_API_KEY, authentication, security

### argparse
**Type:** Module Import
**Source:** plot_test.py
**Description:** Command-line argument parsing for simulation parameters
**Documentation:** [Dependencies](plot_test_docs.md#file-metadata)
**Related:** CLI, command_line, parameters

### async
**Type:** Python Keyword
**Source:** audio_manager.py
**Description:** Asynchronous function declaration keyword for non-blocking coroutine execution
**Documentation:** [check_and_play_audio method](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** asyncio, await, coroutine

### asyncio
**Type:** Module Import
**Source:** audio_manager.py, main.py
**Description:** Python asynchronous I/O library for concurrent operations and event loops
**Documentation:** [Dependencies](audio_manager_docs.md#file-metadata)
**Related:** async, await, event_loop

### asyncio.sleep
**Type:** Function
**Source:** audio_manager.py
**Description:** Non-blocking sleep function pausing execution without blocking the event loop
**Documentation:** [Sleep Interval](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** asyncio, polling, delay

### AudioManager
**Type:** Class
**Source:** audio_manager.py
**Description:** Manages scheduled audio playback for market notifications at 9:15 AM ET
**Documentation:** [Class AudioManager](audio_manager_docs.md#class-audiomanager)
**Related:** check_and_play_audio, morning_announcement_path, winsound

### audio_played_today
**Type:** Instance Variable
**Source:** audio_manager.py
**Description:** Boolean flag preventing duplicate audio playback within same day
**Documentation:** [Constructor](audio_manager_docs.md#constructor-__init__self-debug_mode-bool)
**Related:** daily_reset, midnight, state_management

### await
**Type:** Python Keyword
**Source:** audio_manager.py
**Description:** Suspends coroutine execution until awaitable completes
**Documentation:** [Sleep Interval](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** async, asyncio, coroutine

---

## B

### BACKUP_COUNT
**Type:** Module Constant
**Source:** logging_utils.py
**Description:** Number of backup log files to retain (5), creating .log.1 through .log.5 rotation
**Documentation:** [Module Constants](logging_utils_docs.md#module-constants)
**Related:** RotatingFileHandler, log_rotation, MAX_FILE_SIZE

---

## C

### calculate_gamma
**Type:** Function
**Source:** ganma.py
**Description:** Calculates option gamma using Black-Scholes model
**Documentation:** [calculate_gamma](ganma_docs.md#method-calculate_gamma)
**Related:** Black-Scholes, options, gamma

### calculate_initial_capital
**Type:** Function
**Source:** fund_management.py
**Description:** Determines required initial capital based on Monte Carlo simulation results
**Documentation:** [calculate_initial_capital](fund_management_docs.md#method-calculate_initial_capital)
**Related:** InitialCapitalCalculator, Monte_Carlo, position_sizing

### calculate_initial_volatility
**Type:** Method
**Source:** main.py
**Description:** Calculates volatility from first 5 minutes of trading data
**Documentation:** [calculate_initial_volatility](main_docs.md#method-calculate_initial_volatility)
**Related:** volatility, sigma, standard_deviation

### calculate_price_stagnation
**Type:** Method
**Source:** main.py
**Description:** Detects price stagnation by analyzing most frequent tick prices
**Documentation:** [calculate_price_stagnation](main_docs.md#method-calculate_price_stagnation)
**Related:** tick_analysis, range, frequency

### calculate_put_gamma
**Type:** Function
**Source:** gamma_T.py
**Description:** Calculates put option gamma with time decay analysis
**Documentation:** [calculate_put_gamma](gamma_T_docs.md#method-calculate_put_gamma)
**Related:** put_options, gamma, Black-Scholes

### calculate_put_price
**Type:** Function
**Source:** gamma_T.py
**Description:** Calculates put option price using Black-Scholes formula
**Documentation:** [calculate_put_price](gamma_T_docs.md#method-calculate_put_price)
**Related:** Black-Scholes, put_options, pricing

### Callable
**Type:** Type Hint
**Source:** databento_client.py
**Description:** Type hint indicating callable function for record_callback parameter
**Documentation:** [Method start](databento_client_docs.md#method-startself-record_callback-callable)
**Related:** record_callback, callback, typing

### check_and_play_audio
**Type:** Async Method
**Source:** audio_manager.py
**Description:** Infinite loop checking time every 30 seconds and playing morning announcement
**Documentation:** [Method check_and_play_audio](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** AudioManager, polling, debug_mode

### client
**Type:** Instance Variable
**Source:** databento_client.py
**Description:** databento.Live client instance for real-time data streaming
**Documentation:** [Constructor](databento_client_docs.md#constructor-__init__self-api_key-str)
**Related:** db.Live, subscription, Databento

### CME Globex
**Type:** Exchange
**Source:** databento_client.py
**Description:** CME Globex Market Depth Protocol 3 (GLBX.MDP3) dataset source
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** GLBX.MDP3, market_data, exchange

### CMELiveDataFetcher
**Type:** Class
**Source:** main.py
**Description:** Asynchronous data fetcher managing real-time market data and sessions
**Documentation:** [CMELiveDataFetcher](main_docs.md#class-cmelivedatafetcher)
**Related:** DatabentoClient, asyncio, market_data

### connect
**Type:** Function
**Source:** create_db.ipynb
**Description:** SQLite database connection function
**Documentation:** [SQLite connection](create_db_ipynb_docs.md#database-connection)
**Related:** sqlite3, database, connection

### console handler
**Type:** Log Handler
**Source:** logging_utils.py
**Description:** StreamHandler for outputting log messages to console
**Documentation:** [Console Handler](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** StreamHandler, logging, dual_output

### continuous contract
**Type:** Symbol Type
**Source:** databento_client.py
**Description:** Continuous futures contract automatically rolling over expiries
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** NQ.c.0, futures, rollover

### CREATE TABLE
**Type:** SQL Statement
**Source:** create_db.ipynb
**Description:** SQL statement for creating trades table schema
**Documentation:** [Table creation](create_db_ipynb_docs.md#table-schema)
**Related:** SQL, database, schema

### create_backup
**Type:** Method
**Source:** insert_db.py
**Description:** Creates timestamped backup of database before modifications
**Documentation:** [create_backup](insert_db_docs.md#method-create_backup)
**Related:** TradeDatabase, backup, safety

### cursor
**Type:** Object
**Source:** create_db.ipynb
**Description:** Database cursor for executing SQL statements
**Documentation:** [Database cursor](create_db_ipynb_docs.md#cursor-usage)
**Related:** sqlite3, SQL, execute

### CustomLogger
**Type:** Class
**Source:** logging_utils.py
**Description:** Direct logging class with rotating file handler and console output
**Documentation:** [Class CustomLogger](logging_utils_docs.md#class-customlogger)
**Related:** RotatingFileHandler, ProcessLogger, logging

---

## D

### databento
**Type:** Module Import
**Source:** databento_client.py
**Description:** Databento Python SDK for Live API client and market data streaming
**Documentation:** [Dependencies](databento_client_docs.md#file-metadata)
**Related:** db.Live, Live_API, SDK

### DatabentoCommunicationError
**Type:** Custom Exception
**Source:** databento_client.py
**Description:** Exception for Databento-related communication failures
**Documentation:** [Exception Class](databento_client_docs.md#exception-class-databentocommunicationerror)
**Related:** Exception, error_handling, network

### DatabentoClient
**Type:** Class
**Source:** databento_client.py
**Description:** Wrapper for Databento Live API managing subscriptions and streaming
**Documentation:** [Class DatabentoClient](databento_client_docs.md#class-databentoclient)
**Related:** db.Live, setup_subscription, Live_API

### DatabentoNQ
**Type:** Project Name
**Source:** README.md
**Description:** Root project name for NQ futures trading system with Databento integration
**Documentation:** [README Documentation](README_docs.md#high-level-overview)
**Related:** NQ, Databento, trading_system

### DatabentoNQ.log
**Type:** Log File
**Source:** logging_utils.py
**Description:** Default log file with automatic rotation at 1MB size limit
**Documentation:** [Module Constants](logging_utils_docs.md#module-constants)
**Related:** LOG_FILE, log_rotation, RotatingFileHandler

### DataFrame
**Type:** Class
**Source:** create_db.ipynb
**Description:** Pandas DataFrame for tabular data manipulation
**Documentation:** [Pandas DataFrame](create_db_ipynb_docs.md#data-structure)
**Related:** pandas, data_structure, analysis

### dataset
**Type:** Subscription Parameter
**Source:** databento_client.py
**Description:** GLBX.MDP3 dataset specification for subscription
**Documentation:** [Subscribe to Data](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** GLBX.MDP3, CME_Globex, market_data

### datetime
**Type:** Module Import
**Source:** Multiple files
**Description:** Python datetime module for timestamp handling and timezone conversion
**Documentation:** Various
**Related:** pytz, timezone, timestamp

### db.Live
**Type:** Class
**Source:** databento_client.py
**Description:** Databento Live API client for real-time WebSocket streaming
**Documentation:** [Create Live Client](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** databento, Live_API, WebSocket

### debug_mode
**Type:** Constructor Parameter
**Source:** audio_manager.py
**Description:** Boolean flag for immediate audio playback during testing
**Documentation:** [Constructor](audio_manager_docs.md#constructor-__init__self-debug_mode-bool)
**Related:** AudioManager, testing, development

### describe
**Type:** Method
**Source:** create_db.ipynb
**Description:** Statistical summary method for DataFrame analysis
**Documentation:** [Statistical summary](create_db_ipynb_docs.md#data-analysis)
**Related:** pandas, statistics, analysis

### determine_quartile
**Type:** Method
**Source:** main.py
**Description:** Determines volatility quartile classification (Q1-Q4)
**Documentation:** [determine_quartile](main_docs.md#method-determine_quartile)
**Related:** volatility, quartile, classification

### Dict
**Type:** Type Hint
**Source:** logging_utils.py
**Description:** Type hint for log message dictionary structure
**Documentation:** [File Metadata](logging_utils_docs.md#file-metadata)
**Related:** typing, type_hints, message_format

### display
**Type:** Function
**Source:** create_db.ipynb
**Description:** Jupyter display function for rich output
**Documentation:** [Jupyter display](create_db_ipynb_docs.md#output-display)
**Related:** Jupyter, notebook, output

---

## E

### Eastern Time
**Type:** Timezone
**Source:** audio_manager.py, databento_client.py
**Description:** America/New_York timezone for market-specific timing
**Documentation:** [Key Features](audio_manager_docs.md#high-level-overview)
**Related:** ny_tz, pytz, ET

### event loop
**Type:** Async Concept
**Source:** audio_manager.py
**Description:** Asyncio event loop managing concurrent coroutine execution
**Documentation:** [Asynchronous Operation](audio_manager_docs.md#high-level-overview)
**Related:** asyncio, async, concurrent

### extract_root_symbol
**Type:** Method
**Source:** main.py
**Description:** Extracts root trading symbol from full contract identifier
**Documentation:** [extract_root_symbol](main_docs.md#method-extract_root_symbol)
**Related:** symbol_mapping, parsing, contracts

---

## F

### fetch_trade_data
**Type:** Method
**Source:** fund_management.py
**Description:** Fetches trade data from SQLite database for analysis
**Documentation:** [fetch_trade_data](fund_management_docs.md#method-fetch_trade_data)
**Related:** sqlite3, trades, database

### fetch_trades
**Type:** Method
**Source:** monte_carlo.py
**Description:** Retrieves historical trades for Monte Carlo simulation
**Documentation:** [fetch_trades](monte_carlo_docs.md#method-fetch_trades)
**Related:** MonteCarloProFirm, database, simulation

### file handler
**Type:** Log Handler
**Source:** logging_utils.py
**Description:** RotatingFileHandler for writing logs with automatic rotation
**Documentation:** [File Handler](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** RotatingFileHandler, logging, rotation

### find_best_lot_in_range
**Type:** Method
**Source:** monte_carlo.py
**Description:** Finds optimal lot size by testing range of values
**Documentation:** [find_best_lot_in_range](monte_carlo_docs.md#method-find_best_lot_in_range)
**Related:** optimization, position_sizing, Monte_Carlo

### first_time_subscribed
**Type:** Instance Variable
**Source:** databento_client.py
**Description:** Boolean flag tracking initial subscription for historical data fetch
**Documentation:** [Constructor](databento_client_docs.md#constructor-__init__self-api_key-str)
**Related:** use_preopen_data, initialization, historical_data

### Formatter
**Type:** logging Class
**Source:** logging_utils.py
**Description:** Defines log message format with timestamp, level, and message
**Documentation:** [Formatter](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** logging, format, message_structure

---

## G

### get_data_copy
**Type:** Method
**Source:** main.py, plot_test.py
**Description:** Thread-safe method returning copy of current market data
**Documentation:** [get_data_copy](main_docs.md#method-get_data_copy)
**Related:** thread_safety, data_access, locking

### get_market_close
**Type:** Method
**Source:** main.py
**Description:** Calculates market closing time (4:00 PM ET)
**Documentation:** [get_market_close](main_docs.md#method-get_market_close)
**Related:** market_hours, session, timezone

### get_next_market_open
**Type:** Method
**Source:** main.py
**Description:** Calculates next market opening time (9:30 AM ET)
**Documentation:** [get_next_market_open](main_docs.md#method-get_next_market_open)
**Related:** market_hours, session, timezone

### get_price_queue_copy
**Type:** Method
**Source:** main.py, plot_test.py
**Description:** Thread-safe method returning copy of 60-period price queue
**Documentation:** [get_price_queue_copy](main_docs.md#method-get_price_queue_copy)
**Related:** thread_safety, rolling_window, price_data

### get_utc_string_for_pre_open
**Type:** Function
**Source:** databento_client.py
**Description:** Converts 8:00 AM ET to UTC ISO8601 string for historical data
**Documentation:** [Function](databento_client_docs.md#function-get_utc_string_for_pre_open)
**Related:** UTC, timezone_conversion, pre_open

### GLBX.MDP3
**Type:** Dataset Name
**Source:** databento_client.py
**Description:** CME Globex Market Depth Protocol 3 dataset
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** CME_Globex, dataset, market_data

### groupby
**Type:** Method
**Source:** create_db.ipynb
**Description:** Pandas method for data grouping and aggregation
**Documentation:** [Data grouping](create_db_ipynb_docs.md#grouping)
**Related:** pandas, aggregation, analysis

---

## H

### historical data
**Type:** Data Feature
**Source:** databento_client.py
**Description:** One hour of pre-open historical data (8:00-9:00 AM ET)
**Documentation:** [Key Features](databento_client_docs.md#high-level-overview)
**Related:** use_preopen_data, pre_open, initialization

### HistoricalDataFetcher
**Type:** Class
**Source:** plot_test.py
**Description:** Fetches historical data from SQLite for simulation
**Documentation:** [HistoricalDataFetcher](plot_test_docs.md#class-historicaldatafetcher)
**Related:** simulation, database, backtesting

---

## I

### initialize_database
**Type:** Method
**Source:** check.py, insert_db.py
**Description:** Creates trades table schema if not exists
**Documentation:** [initialize_database](check_docs.md#method-initialize_database)
**Related:** TradeDatabase, schema, SQL

### initialize_sigma_lines
**Type:** Method
**Source:** main.py
**Description:** Initializes sigma band lines (±1σ, ±2σ) on chart
**Documentation:** [initialize_sigma_lines](main_docs.md#method-initialize_sigma_lines)
**Related:** visualization, sigma_bands, plotting

### InitialCapitalCalculator
**Type:** Class
**Source:** fund_management.py
**Description:** Calculates required initial capital from Monte Carlo results
**Documentation:** [InitialCapitalCalculator](fund_management_docs.md#class-initialcapitalcalculator)
**Related:** position_sizing, capital, Monte_Carlo

### insert_trades_safely
**Type:** Method
**Source:** insert_db.py
**Description:** Safely inserts trades with validation and backup
**Documentation:** [insert_trades_safely](insert_db_docs.md#method-insert_trades_safely)
**Related:** TradeDatabase, validation, safety

### instrument_id
**Type:** Data Field
**Source:** databento_client.py
**Description:** Numeric identifier for trading instruments in Databento messages
**Documentation:** [Record Types](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** SymbolMappingMsg, mapping, identification

### ISO8601
**Type:** Timestamp Format
**Source:** databento_client.py
**Description:** International timestamp standard format for API requests
**Documentation:** [Function](databento_client_docs.md#function-get_utc_string_for_pre_open)
**Related:** UTC, timestamp, datetime_format

---

## L

### level
**Type:** Method Parameter
**Source:** logging_utils.py
**Description:** Log level string determining message severity
**Documentation:** [Method log](logging_utils_docs.md#method-logself-level-str-tag-str-message-str)
**Related:** logging, severity, INFO_ERROR_WARNING

### Live API
**Type:** API Service
**Source:** databento_client.py
**Description:** Databento real-time streaming API via WebSocket
**Documentation:** [High-Level Overview](databento_client_docs.md#high-level-overview)
**Related:** db.Live, streaming, real_time

### load_historical_data
**Type:** Method
**Source:** plot_test.py
**Description:** Loads historical OHLCV data from database
**Documentation:** [load_historical_data](plot_test_docs.md#method-load_historical_data)
**Related:** HistoricalDataFetcher, database, simulation

### log
**Type:** Method
**Source:** logging_utils.py
**Description:** Main logging method accepting level, tag, and message
**Documentation:** [Method log](logging_utils_docs.md#method-logself-level-str-tag-str-message-str)
**Related:** CustomLogger, ProcessLogger, logging

### log_data
**Type:** Dictionary Message
**Source:** log_handler.py
**Description:** Dictionary containing 'level', 'tag', and 'message' keys from queue
**Documentation:** [Expected Message Format](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** log_queue, Queue, message_format

### log_file
**Type:** Constructor Parameter
**Source:** logging_utils.py
**Description:** Path to log file for RotatingFileHandler
**Documentation:** [Constructor](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** LOG_FILE, file_path, RotatingFileHandler

### LOG_FILE
**Type:** Module Constant
**Source:** logging_utils.py
**Description:** Default log file path constant 'DatabentoNQ.log'
**Documentation:** [Module Constants](logging_utils_docs.md#module-constants)
**Related:** log_file, default_config, logging

### log_handler
**Type:** Function
**Source:** log_handler.py
**Description:** Centralized logging function for multiprocessing consuming queue messages
**Documentation:** [Function](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** multiprocessing, Queue, Producer-Consumer

### log_queue
**Type:** Constructor Parameter / Variable
**Source:** logging_utils.py, log_handler.py
**Description:** multiprocessing.Queue for inter-process log message passing
**Documentation:** [Function](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** Queue, multiprocessing, message_passing

### logger
**Type:** Instance Variable
**Source:** Multiple files
**Description:** Logger instance for managing log handlers and messages
**Documentation:** Various
**Related:** CustomLogger, logging, getLogger

### logging
**Type:** Module Import
**Source:** logging_utils.py
**Description:** Python standard logging module
**Documentation:** [File Metadata](logging_utils_docs.md#file-metadata)
**Related:** Logger, Handler, Formatter

---

## M

### main
**Type:** Function
**Source:** Multiple files
**Description:** Main entry point function for script execution
**Documentation:** Various
**Related:** __main__, entry_point, execution

### MainWindow
**Type:** Class
**Source:** main.py
**Description:** PyQt5 main window class for trading dashboard visualization
**Documentation:** [MainWindow](main_docs.md#class-mainwindow)
**Related:** PyQt5, visualization, GUI

### Markdown
**Type:** File Format
**Source:** README.md
**Description:** Documentation format for README and docs
**Documentation:** [File Metadata](README_docs.md#file-metadata)
**Related:** documentation, README, format

### MAX_FILE_SIZE
**Type:** Module Constant
**Source:** logging_utils.py
**Description:** Maximum log file size (1MB) before rotation
**Documentation:** [Module Constants](logging_utils_docs.md#module-constants)
**Related:** RotatingFileHandler, BACKUP_COUNT, rotation

### message
**Type:** Method Parameter
**Source:** logging_utils.py
**Description:** Actual log message content string
**Documentation:** [Method log](logging_utils_docs.md#method-logself-level-str-tag-str-message-str)
**Related:** log, tag, content

### midnight
**Type:** Time Point
**Source:** audio_manager.py
**Description:** 00:00 ET when audio_played_today flag resets
**Documentation:** [Midnight Reset](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** daily_reset, audio_played_today, state_management

### MonteCarloProFirm
**Type:** Class
**Source:** monte_carlo.py
**Description:** Monte Carlo simulation for prop firm challenge evaluation
**Documentation:** [MonteCarloProFirm](monte_carlo_docs.md#class-montecarloprofirm)
**Related:** simulation, risk_assessment, position_sizing

### morning_announcement
**Type:** Audio File
**Source:** audio_manager.py
**Description:** WAV file played at 9:15 AM ET for market notification
**Documentation:** [Audio Playback](audio_manager_docs.md#audio-playback-mechanism)
**Related:** morning_announcement_path, winsound, WAV

### morning_announcement_path
**Type:** Instance Variable
**Source:** audio_manager.py
**Description:** Hardcoded path to NY市場前朝礼.wav file
**Documentation:** [Constructor](audio_manager_docs.md#constructor-__init__self-debug_mode-bool)
**Related:** WAV, audio_file, resource

### MPQueue
**Type:** Type Alias
**Source:** logging_utils.py
**Description:** Type alias for multiprocessing.queues.Queue with Dict type
**Documentation:** [File Metadata](logging_utils_docs.md#file-metadata)
**Related:** multiprocessing, Queue, type_hints

### multiprocessing
**Type:** Module Import
**Source:** log_handler.py, logging_utils.py
**Description:** Python multiprocessing module for parallel processing
**Documentation:** [File Metadata](log_handler_docs.md#file-metadata)
**Related:** Queue, Process, parallel

---

## N

### name
**Type:** Constructor Parameter
**Source:** logging_utils.py
**Description:** Logger identifier string for creating/retrieving logger instance
**Documentation:** [Constructor](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** logger, getLogger, identifier

### norm
**Type:** Module Import
**Source:** gamma_T.py, ganma.py
**Description:** Normal distribution from scipy.stats for Black-Scholes calculations
**Documentation:** [Dependencies](gamma_T_docs.md#file-metadata)
**Related:** scipy.stats, normal_distribution, statistics

### None sentinel
**Type:** Control Value
**Source:** log_handler.py
**Description:** None value signaling log handler shutdown
**Documentation:** [Shutdown Signal](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** poison_pill, shutdown, Queue

### now
**Type:** Start Time Value
**Source:** databento_client.py
**Description:** String value "now" for real-time subscription start
**Documentation:** [Determine Start Time](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** start_time, subscription, real_time

### NQ
**Type:** Trading Symbol
**Source:** databento_client.py, README.md
**Description:** Nasdaq 100 E-mini futures contract
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** NQ.c.0, futures, Nasdaq

### NQ.c.0
**Type:** Symbol Specification
**Source:** databento_client.py
**Description:** Databento symbol for NQ continuous contract front month
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** continuous_contract, NQ, front_month

### numpy
**Type:** Module Import
**Source:** Multiple files
**Description:** NumPy library for numerical computing
**Documentation:** Various
**Related:** arrays, numerical_computing, scientific

### ny_tz
**Type:** Instance Variable
**Source:** audio_manager.py
**Description:** pytz timezone object for 'America/New_York'
**Documentation:** [Constructor](audio_manager_docs.md#constructor-__init__self-debug_mode-bool)
**Related:** pytz, Eastern_Time, timezone

---

## O

### ohlcv-1m
**Type:** Schema
**Source:** databento_client.py
**Description:** 1-minute OHLCV bar schema for aggregated price data
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** OHLCV, schema, market_data

### OHLCV
**Type:** Data Schema
**Source:** databento_client.py
**Description:** Open, High, Low, Close, Volume price bar data
**Documentation:** [Data Specifications](databento_client_docs.md#high-level-overview)
**Related:** ohlcv-1m, candlestick, market_data

### Optional
**Type:** Type Hint
**Source:** databento_client.py, main.py
**Description:** Type hint indicating variable can be None or specified type
**Documentation:** [Dependencies](databento_client_docs.md#file-metadata)
**Related:** typing, type_hints, None

---

## P

### pandas
**Type:** Module Import
**Source:** Multiple files
**Description:** Pandas library for data analysis and manipulation
**Documentation:** Various
**Related:** DataFrame, data_analysis, CSV

### parse_datetime
**Type:** Function
**Source:** create_db.ipynb, insert_db.py
**Description:** Parses datetime strings to datetime objects
**Documentation:** [DateTime parsing](create_db_ipynb_docs.md#function-parse_datetime)
**Related:** datetime, parsing, timestamp

### parse_price
**Type:** Function
**Source:** create_db.ipynb
**Description:** Parses price strings to float values
**Documentation:** [Price parsing](create_db_ipynb_docs.md#function-parse_price)
**Related:** price, parsing, float

### play_4min_sound
**Type:** Function
**Source:** position_timemanegment.py
**Description:** Plays 4-minute timer notification sound
**Documentation:** [play_4min_sound](position_timemanegment_docs.md#method-play_4min_sound)
**Related:** winsound, timer, notification

### play_5min_sound
**Type:** Function
**Source:** position_timemanegment.py
**Description:** Plays 5-minute interval timer sound
**Documentation:** [play_5min_sound](position_timemanegment_docs.md#method-play_5min_sound)
**Related:** winsound, timer, notification

### play_sound_file
**Type:** Function
**Source:** position_timemanegment.py
**Description:** Generic function for playing WAV files
**Documentation:** [play_sound_file](position_timemanegment_docs.md#method-play_sound_file)
**Related:** winsound, WAV, audio

### plot_all_equity_curves
**Type:** Method
**Source:** monte_carlo.py
**Description:** Visualizes Monte Carlo simulation equity curves
**Documentation:** [plot_all_equity_curves](monte_carlo_docs.md#method-plot_all_equity_curves)
**Related:** visualization, matplotlib, simulation

### plot_gamma_comparison
**Type:** Function
**Source:** ganma.py
**Description:** Plots gamma comparison across scenarios
**Documentation:** [plot_gamma_comparison](ganma_docs.md#method-plot_gamma_comparison)
**Related:** visualization, gamma, matplotlib

### pnl
**Type:** Column
**Source:** create_db.ipynb
**Description:** Profit and Loss column in trades table
**Documentation:** [Trade columns](create_db_ipynb_docs.md#trade-columns)
**Related:** profit, loss, trading

### poison pill
**Type:** Design Pattern
**Source:** log_handler.py
**Description:** None sentinel for graceful handler termination
**Documentation:** [Shutdown Signal](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** None_sentinel, shutdown, pattern

### polling
**Type:** Design Pattern
**Source:** audio_manager.py
**Description:** Time-checking strategy polling every 30 seconds
**Documentation:** [Design Pattern](audio_manager_docs.md#high-level-overview)
**Related:** check_and_play_audio, asyncio.sleep, time_checking

### PositionSizeOptimizer
**Type:** Class
**Source:** fund_management.py
**Description:** Calculates optimal position sizes using Optimal f methodology
**Documentation:** [PositionSizeOptimizer](fund_management_docs.md#class-positionsizeoptimizer)
**Related:** Optimal_f, position_sizing, Kelly_Criterion

### pre-open data
**Type:** Data Feature
**Source:** databento_client.py
**Description:** Historical data from 8:00-9:00 AM ET for algorithm warm-up
**Documentation:** [Key Features](databento_client_docs.md#high-level-overview)
**Related:** use_preopen_data, historical_data, initialization

### process_bar
**Type:** Method
**Source:** main.py
**Description:** Processes OHLCV bar data for analysis and storage
**Documentation:** [process_bar](main_docs.md#method-process_bar)
**Related:** CMELiveDataFetcher, OHLCV, data_processing

### ProcessLogger
**Type:** Class
**Source:** logging_utils.py
**Description:** Queue-based logger for multiprocessing environments
**Documentation:** [Class ProcessLogger](logging_utils_docs.md#class-processlogger)
**Related:** Queue, multiprocessing, CustomLogger

### Producer-Consumer
**Type:** Design Pattern
**Source:** log_handler.py
**Description:** Pattern where workers produce and handler consumes log messages
**Documentation:** [Design Pattern](log_handler_docs.md#high-level-overview)
**Related:** Queue, multiprocessing, message_passing

### propagate
**Type:** Logger Attribute
**Source:** logging_utils.py
**Description:** Flag preventing message bubbling to parent loggers
**Documentation:** [Propagation](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** logger, hierarchy, duplicate_prevention

### PyQt5
**Type:** Module Import
**Source:** plot_test.py, main.py
**Description:** Python bindings for Qt GUI framework
**Documentation:** [Dependencies](plot_test_docs.md#file-metadata)
**Related:** GUI, QtWidgets, visualization

### pytz
**Type:** Module Import
**Source:** Multiple files
**Description:** Python timezone library for DST-aware timezone handling
**Documentation:** [Dependencies](databento_client_docs.md#file-metadata)
**Related:** timezone, UTC, ET

---

## Q

### queue
**Type:** Module Import
**Source:** log_handler.py
**Description:** Python queue module providing queue.Empty exception
**Documentation:** [File Metadata](log_handler_docs.md#file-metadata)
**Related:** queue.Empty, Queue, exception

### queue.Empty
**Type:** Exception Class
**Source:** log_handler.py
**Description:** Exception raised when queue is empty
**Documentation:** [Error Handling](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** queue, exception, Queue

### Queue
**Type:** Class
**Source:** log_handler.py, logging_utils.py
**Description:** multiprocessing.Queue for process-safe message passing
**Documentation:** [Design Pattern](log_handler_docs.md#high-level-overview)
**Related:** multiprocessing, FIFO, message_passing

---

## R

### read_trade_data
**Type:** Function
**Source:** create_db.ipynb, insert_db.py
**Description:** Reads trade data from CSV files
**Documentation:** [CSV reader](create_db_ipynb_docs.md#function-read_trade_data)
**Related:** CSV, pandas, DataFrame

### README
**Type:** Documentation File
**Source:** README.md
**Description:** Root documentation file containing project title
**Documentation:** [Detailed Walkthrough](README_docs.md#detailed-walkthrough)
**Related:** documentation, project, overview

### record_callback
**Type:** Parameter / Callback
**Source:** databento_client.py
**Description:** Callable function for processing received market data records
**Documentation:** [Method start](databento_client_docs.md#method-startself-record_callback-callable)
**Related:** Callable, callback, data_processing

### reset_price_data
**Type:** Method
**Source:** main.py
**Description:** Resets price data and volatility state for new session
**Documentation:** [reset_price_data](main_docs.md#method-reset_price_data)
**Related:** CMELiveDataFetcher, session_management, reset

### restore_from_backup
**Type:** Method
**Source:** insert_db.py
**Description:** Restores database from backup after failed operation
**Documentation:** [restore_from_backup](insert_db_docs.md#method-restore_from_backup)
**Related:** TradeDatabase, backup, recovery

### RotatingFileHandler
**Type:** Handler Class
**Source:** logging_utils.py
**Description:** Logging handler with automatic file rotation
**Documentation:** [File Handler](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** logging.handlers, rotation, file_handler

### run_simulation_for_lot
**Type:** Method
**Source:** monte_carlo.py
**Description:** Runs Monte Carlo simulation for specific lot size
**Documentation:** [run_simulation_for_lot](monte_carlo_docs.md#method-run_simulation_for_lot)
**Related:** MonteCarloProFirm, simulation, analysis

---

## S

### schema
**Type:** Subscription Parameter
**Source:** databento_client.py
**Description:** Data schema specification defining structure of market data
**Documentation:** [Subscribe to Data](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** ohlcv-1m, OHLCV, data_structure

### setup_subscription
**Type:** Async Method
**Source:** databento_client.py
**Description:** Configures and starts Databento Live subscription
**Documentation:** [Method](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** DatabentoClient, subscription, db.Live

### show_table_schema
**Type:** Method
**Source:** check.py
**Description:** Displays database table schema information
**Documentation:** [show_table_schema](check_docs.md#method-show_table_schema)
**Related:** TradeDatabase, schema, SQL

### simulate_next_minute
**Type:** Method
**Source:** plot_test.py
**Description:** Simulates next minute of data for backtesting
**Documentation:** [simulate_next_minute](plot_test_docs.md#method-simulate_next_minute)
**Related:** SimulationWindow, backtesting, simulation

### SimulationWindow
**Type:** Class
**Source:** plot_test.py
**Description:** PyQt5 window for historical data simulation and visualization
**Documentation:** [SimulationWindow](plot_test_docs.md#class-simulationwindow)
**Related:** PyQt5, simulation, backtesting

### SND_FILENAME
**Type:** winsound Constant
**Source:** audio_manager.py
**Description:** Flag indicating PlaySound parameter is filename
**Documentation:** [Audio Playback](audio_manager_docs.md#audio-playback-mechanism)
**Related:** winsound, PlaySound, WAV

### sqlite3
**Type:** Module Import
**Source:** Multiple files
**Description:** Python SQLite database module
**Documentation:** Various
**Related:** database, SQL, persistence

### start
**Type:** Method
**Source:** databento_client.py
**Description:** Initiates data streaming after subscription setup
**Documentation:** [Method start](databento_client_docs.md#method-startself-record_callback-callable)
**Related:** record_callback, streaming, client

### start_time
**Type:** Subscription Parameter
**Source:** databento_client.py
**Description:** Timestamp string indicating when to begin data subscription
**Documentation:** [Determine Start Time](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** now, ISO8601, UTC

### StatisticalMetrics
**Type:** Class
**Source:** fund_management.py
**Description:** NamedTuple containing statistical analysis results
**Documentation:** [StatisticalMetrics](fund_management_docs.md#class-statisticalmetrics)
**Related:** statistics, analysis, metrics

### stop
**Type:** Method
**Source:** databento_client.py
**Description:** Terminates active Live client data stream
**Documentation:** [Method stop](databento_client_docs.md#method-stopself)
**Related:** client, streaming, cleanup

### StreamHandler
**Type:** Handler Class
**Source:** logging_utils.py
**Description:** Logging handler for console output
**Documentation:** [Console Handler](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** console_handler, logging, output

### stype_in
**Type:** Subscription Parameter
**Source:** databento_client.py
**Description:** Symbol type input specification for contract rollover
**Documentation:** [Subscribe to Data](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** continuous_contract, symbol_type, rollover

### subscription
**Type:** Core Concept
**Source:** databento_client.py
**Description:** Live data subscription configuration for streaming
**Documentation:** [Method](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** db.Live, setup_subscription, streaming

### symbols
**Type:** Subscription Parameter
**Source:** databento_client.py
**Description:** Trading symbols to subscribe to (default "NQ.c.0")
**Documentation:** [Method](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** NQ.c.0, symbol_specification, contract

### SymbolMappingMsg
**Type:** Module Import
**Source:** main.py
**Description:** Databento message type for symbol-to-instrument mapping
**Documentation:** [Dependencies](main_docs.md#file-metadata)
**Related:** databento_dbn, instrument_id, mapping

---

## T

### tag
**Type:** Method Parameter
**Source:** logging_utils.py
**Description:** Function/component identifier prefixed to log message
**Documentation:** [Method log](logging_utils_docs.md#method-logself-level-str-tag-str-message-str)
**Related:** log, message, identifier

### threading
**Type:** Module Import
**Source:** position_timemanegment.py, plot_test.py
**Description:** Python threading module for concurrent execution
**Documentation:** [Dependencies](position_timemanegment_docs.md#file-metadata)
**Related:** Thread, concurrent, parallel

### time
**Type:** Module Import
**Source:** position_timemanegment.py
**Description:** Python time module for time-related functions
**Documentation:** [Dependencies](position_timemanegment_docs.md#file-metadata)
**Related:** sleep, timestamp, timing

### timedelta
**Type:** Class
**Source:** databento_client.py
**Description:** Datetime timedelta for time arithmetic
**Documentation:** [Function](databento_client_docs.md#function-get_utc_string_for_pre_open)
**Related:** datetime, time_calculation, duration

### timeout
**Type:** Method Parameter
**Source:** databento_client.py
**Description:** Float specifying seconds to wait in wait_for_close()
**Documentation:** [Method wait_for_close](databento_client_docs.md#method-wait_for_closeself-timeout-float)
**Related:** wait_for_close, duration, blocking

### timezone
**Type:** Core Concept
**Source:** databento_client.py, audio_manager.py
**Description:** Time zone handling for ET to UTC conversion
**Documentation:** [Key Features](databento_client_docs.md#high-level-overview)
**Related:** pytz, UTC, ET

### to_sql
**Type:** Method
**Source:** create_db.ipynb
**Description:** Pandas method for writing DataFrame to SQL database
**Documentation:** [DataFrame to SQL](create_db_ipynb_docs.md#data-insertion)
**Related:** pandas, SQL, database

### trade_date
**Type:** Column
**Source:** create_db.ipynb
**Description:** Trade date field in database
**Documentation:** [Trade date field](create_db_ipynb_docs.md#derived-columns)
**Related:** datetime, date, column

### TradeDatabase
**Type:** Class
**Source:** check.py, insert_db.py
**Description:** Database management class for trades table
**Documentation:** [TradeDatabase](check_docs.md#class-tradedatabase)
**Related:** sqlite3, database, trades

### trades
**Type:** Table
**Source:** create_db.ipynb
**Description:** Main trade table in SQLite database
**Documentation:** [Main trade table](create_db_ipynb_docs.md#trades-table)
**Related:** SQL, database, schema

### typing
**Type:** Module Import
**Source:** Multiple files
**Description:** Python typing module for type hints
**Documentation:** Various
**Related:** type_hints, Optional, Callable

---

## U

### update_plot
**Type:** Method
**Source:** main.py
**Description:** Updates visualization with latest market data
**Documentation:** [update_plot](main_docs.md#method-update_plot)
**Related:** MainWindow, visualization, real_time

### update_sigma_lines
**Type:** Method
**Source:** main.py
**Description:** Updates sigma band lines on new high/low extremes
**Documentation:** [update_sigma_lines](main_docs.md#method-update_sigma_lines)
**Related:** sigma_bands, volatility, dynamic_adjustment

### use_preopen_data
**Type:** Method Parameter
**Source:** databento_client.py
**Description:** Boolean flag for fetching 1 hour of pre-open historical data
**Documentation:** [Method](databento_client_docs.md#method-setup_subscriptionself-symbols-str--nqc0-use_preopen_data-bool--false)
**Related:** first_time_subscribed, historical_data, pre_open

### UTC
**Type:** Timezone
**Source:** databento_client.py
**Description:** Coordinated Universal Time for API timestamp specifications
**Documentation:** [Function](databento_client_docs.md#function-get_utc_string_for_pre_open)
**Related:** pytz, timezone, ISO8601

---

## V

### validate_trade_data
**Type:** Method
**Source:** insert_db.py
**Description:** Validates trade data before database insertion
**Documentation:** [validate_trade_data](insert_db_docs.md#method-validate_trade_data)
**Related:** TradeDatabase, validation, data_quality

---

## W

### wait_for_close
**Type:** Async Method
**Source:** databento_client.py
**Description:** Asynchronously blocks until client connection closes or timeout
**Documentation:** [Method](databento_client_docs.md#method-wait_for_closeself-timeout-float)
**Related:** timeout, async, blocking

### WAV
**Type:** Audio Format
**Source:** audio_manager.py
**Description:** Waveform Audio File Format for audio playback
**Documentation:** [Audio Playback](audio_manager_docs.md#audio-playback-mechanism)
**Related:** winsound, audio_file, format

### WebSocket
**Type:** Protocol
**Source:** databento_client.py
**Description:** WebSocket protocol for Databento Live API streaming
**Documentation:** [Security Notes](databento_client_docs.md#security-notes)
**Related:** Live_API, streaming, connection

### while True
**Type:** Infinite Loop
**Source:** log_handler.py
**Description:** Infinite loop pattern continuously processing until None sentinel
**Documentation:** [Infinite Loop](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** loop, None_sentinel, shutdown

### Windows
**Type:** Platform
**Source:** audio_manager.py
**Description:** Operating system platform required for winsound module
**Documentation:** [Platform Compatibility](audio_manager_docs.md#platform-compatibility)
**Related:** winsound, platform_specific, limitation

### winsound
**Type:** Module Import
**Source:** audio_manager.py, position_timemanegment.py
**Description:** Windows-specific audio module for playing WAV files
**Documentation:** [Dependencies](audio_manager_docs.md#file-metadata)
**Related:** PlaySound, SND_FILENAME, Windows

### winsound.PlaySound
**Type:** Function
**Source:** audio_manager.py
**Description:** Blocking function that plays WAV file synchronously
**Documentation:** [Audio Playback](audio_manager_docs.md#audio-playback-mechanism)
**Related:** winsound, SND_FILENAME, WAV

---

## Cross-Reference Index

### By Category

**Data Management:**
- DatabentoClient, CMELiveDataFetcher, OHLCV, schema, subscription

**Database:**
- sqlite3, TradeDatabase, create_db.ipynb, insert_db.py, check.py

**Logging:**
- CustomLogger, ProcessLogger, log_handler, RotatingFileHandler, LOG_FILE

**Audio:**
- AudioManager, winsound, WAV, morning_announcement, play_sound_file

**Position Sizing:**
- PositionSizeOptimizer, MonteCarloProFirm, Optimal_f, InitialCapitalCalculator

**Options:**
- calculate_gamma, calculate_put_gamma, Black-Scholes, gamma_T.py, ganma.py

**Visualization:**
- MainWindow, PyQt5, pyqtgraph, update_plot, sigma_bands

**Time & Timezone:**
- pytz, UTC, Eastern_Time, datetime, timezone

---

## Documentation Files Index

### Root Level
- [README_docs.md](README_docs.md) | [README_kw.md](README_kw.md)
- [audio_manager_docs.md](audio_manager_docs.md) | [audio_manager_kw.md](audio_manager_kw.md)
- [databento_client_docs.md](databento_client_docs.md) | [databento_client_kw.md](databento_client_kw.md)
- [log_handler_docs.md](log_handler_docs.md) | [log_handler_kw.md](log_handler_kw.md)
- [logging_utils_docs.md](logging_utils_docs.md) | [logging_utils_kw.md](logging_utils_kw.md)
- [main_docs.md](main_docs.md) | [main_kw.md](main_kw.md)
- [plot_test_docs.md](plot_test_docs.md) | [plot_test_kw.md](plot_test_kw.md)

### Fund Management
- [fund_management/check_docs.md](fund_management/check_docs.md) | [check_kw.md](fund_management/check_kw.md)
- [fund_management/create_db_ipynb_docs.md](fund_management/create_db_ipynb_docs.md) | [create_db_ipynb_kw.md](fund_management/create_db_ipynb_kw.md)
- [fund_management/fund_management_docs.md](fund_management/fund_management_docs.md) | [fund_management_kw.md](fund_management/fund_management_kw.md)
- [fund_management/gamma_T_docs.md](fund_management/gamma_T_docs.md) | [gamma_T_kw.md](fund_management/gamma_T_kw.md)
- [fund_management/ganma_docs.md](fund_management/ganma_docs.md) | [ganma_kw.md](fund_management/ganma_kw.md)
- [fund_management/insert_db_docs.md](fund_management/insert_db_docs.md) | [insert_db_kw.md](fund_management/insert_db_kw.md)
- [fund_management/monte_carlo_docs.md](fund_management/monte_carlo_docs.md) | [monte_carlo_kw.md](fund_management/monte_carlo_kw.md)
- [fund_management/position_timemanegment_docs.md](fund_management/position_timemanegment_docs.md) | [position_timemanegment_kw.md](fund_management/position_timemanegment_kw.md)

### Resource Directory
- [resorce/NY市場前朝礼_wav_docs.md](resorce/NY市場前朝礼_wav_docs.md)

---

**Generated:** 2025-11-18
**Repository:** DatabentoNQ
**Total Keywords:** 150+
**Total Source Files:** 18
