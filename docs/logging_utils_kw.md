# Keyword Index: logging_utils.py

## B

### BACKUP_COUNT
**Type:** Module Constant
**Description:** Number of backup log files to retain (5), creating .log.1 through .log.5 rotation sequence.
**Documentation:** [Module Constants](logging_utils_docs.md#module-constants)
**Related:** RotatingFileHandler, log_rotation, MAX_FILE_SIZE

## C

### console handler
**Type:** Log Handler
**Description:** logging.StreamHandler for outputting log messages to console (stderr/stdout) for real-time monitoring.
**Documentation:** [Console Handler](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** StreamHandler, console_output, dual_output

### CustomLogger
**Type:** Class
**Description:** Direct logging class with rotating file handler and console output. Handles file and console logging with configurable rotation.
**Documentation:** [Class CustomLogger](logging_utils_docs.md#class-customlogger)
**Related:** RotatingFileHandler, log, logging

## D

### DatabentoNQ.log
**Type:** Log File
**Description:** Default log file name storing all application logs with automatic rotation at 1MB size limit.
**Documentation:** [Module Constants](logging_utils_docs.md#module-constants)
**Related:** LOG_FILE, log_rotation, file_path

### Dict
**Type:** Type Hint
**Description:** Type hint from typing module indicating log message dictionary structure with string keys and values.
**Documentation:** [File Metadata](logging_utils_docs.md#file-metadata)
**Related:** typing, type_hints, message_format

### dual output
**Type:** Logging Feature
**Description:** Simultaneous logging to both file and console for persistent storage and real-time monitoring.
**Documentation:** [Key Features](logging_utils_docs.md#high-level-overview)
**Related:** file_handler, console_handler, logging

## F

### file handler
**Type:** Log Handler
**Description:** RotatingFileHandler for writing log messages to file with automatic rotation at size limit.
**Documentation:** [File Handler (Rotating)](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** RotatingFileHandler, log_file, rotation

### Formatter
**Type:** logging Class
**Description:** logging.Formatter class defining log message format with timestamp, logger name, level, and message.
**Documentation:** [Formatter](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** log_format, timestamp, message_format

## L

### level
**Type:** Method Parameter
**Description:** Log level string ('INFO', 'ERROR', 'WARNING', 'DEBUG', 'CRITICAL') determining message severity in log() method.
**Documentation:** [Method log](logging_utils_docs.md#method-logself-level-str-tag-str-message-str)
**Related:** log, severity, logging_levels

### log
**Type:** Method
**Description:** Main logging method accepting level, tag, and message. Formats message with tag prefix and calls appropriate logger method.
**Documentation:** [Method log](logging_utils_docs.md#method-logself-level-str-tag-str-message-str)
**Related:** CustomLogger, ProcessLogger, logging

### log_file
**Type:** Constructor Parameter
**Description:** Path to log file for RotatingFileHandler, defaults to 'DatabentoNQ.log' in current directory.
**Documentation:** [Constructor](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** LOG_FILE, file_path, RotatingFileHandler

### LOG_FILE
**Type:** Module Constant
**Description:** Default log file path constant 'DatabentoNQ.log' used across the application.
**Documentation:** [Module Constants](logging_utils_docs.md#module-constants)
**Related:** log_file, default_config, file_path

### log_queue
**Type:** Constructor Parameter
**Description:** multiprocessing.Queue reference in ProcessLogger for sending log messages to main process handler.
**Documentation:** [Constructor](logging_utils_docs.md#constructor-__init__self-name-str-log_queue-mpqueuedictstr-str)
**Related:** ProcessLogger, Queue, multiprocessing

### logging
**Type:** Module Import
**Description:** Python standard logging module providing Logger, Handler, and Formatter classes for log management.
**Documentation:** [File Metadata](logging_utils_docs.md#file-metadata)
**Related:** Logger, Handler, Formatter

### logging.handlers
**Type:** Module
**Description:** logging.handlers module containing RotatingFileHandler for automatic log file rotation.
**Documentation:** [File Metadata](logging_utils_docs.md#file-metadata)
**Related:** RotatingFileHandler, log_rotation, handlers

### logger
**Type:** Instance Variable
**Description:** logging.Logger instance created by logging.getLogger() for managing log handlers and messages.
**Documentation:** [Logger Creation](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** logging, CustomLogger, getLogger

## M

### MAX_FILE_SIZE
**Type:** Module Constant
**Description:** Maximum log file size in bytes (1024 * 1024 = 1MB) before triggering rotation to backup file.
**Documentation:** [Module Constants](logging_utils_docs.md#module-constants)
**Related:** RotatingFileHandler, log_rotation, BACKUP_COUNT

### message
**Type:** Method Parameter
**Description:** Actual log message content string passed to log() method for both CustomLogger and ProcessLogger.
**Documentation:** [Method log](logging_utils_docs.md#method-logself-level-str-tag-str-message-str)
**Related:** log, tag, content

### MPQueue
**Type:** Type Alias
**Description:** Type alias for multiprocessing.queues.Queue parameterized with Dict[str, str] for type hinting.
**Documentation:** [File Metadata](logging_utils_docs.md#file-metadata)
**Related:** multiprocessing, Queue, type_hints

### multiprocessing
**Type:** Module Import
**Description:** multiprocessing.queues.Queue imported for type hinting ProcessLogger's log_queue parameter.
**Documentation:** [File Metadata](logging_utils_docs.md#file-metadata)
**Related:** MPQueue, Queue, ProcessLogger

## N

### name
**Type:** Constructor Parameter
**Description:** Logger identifier string used to create/retrieve logger instance and identify log source (e.g., "DatabentoClient", "Main").
**Documentation:** [Constructor](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** logger, getLogger, identifier

## P

### ProcessLogger
**Type:** Class
**Description:** Queue-based logger wrapper for multiprocessing environments, sending log messages to main process via queue.
**Documentation:** [Class ProcessLogger](logging_utils_docs.md#class-processlogger)
**Related:** Queue, multiprocessing, log_queue, CustomLogger

### propagate
**Type:** Logger Attribute
**Description:** Logger.propagate flag set to False preventing messages from bubbling up to parent loggers, avoiding duplicates.
**Documentation:** [Propagation](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** logger, hierarchy, duplicate_prevention

## Q

### Queue
**Type:** Class
**Description:** multiprocessing.Queue for thread-safe and process-safe message passing between worker processes and log handler.
**Documentation:** [Class ProcessLogger](logging_utils_docs.md#class-processlogger)
**Related:** multiprocessing, MPQueue, log_queue

## R

### RotatingFileHandler
**Type:** Handler Class
**Description:** Logging handler that automatically rotates log files when size limit reached, creating numbered backup files.
**Documentation:** [File Handler (Rotating)](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** logging.handlers, log_rotation, file_handler

## S

### StreamHandler
**Type:** Handler Class
**Description:** logging.StreamHandler for outputting logs to console (stderr/stdout) for real-time visibility.
**Documentation:** [Console Handler](logging_utils_docs.md#constructor-__init__self-name-str-log_file-str--log_file-max_file_size-int--max_file_size-backup_count-int--backup_count)
**Related:** console_handler, console_output, logging

## T

### tag
**Type:** Method Parameter
**Description:** Function/component identifier string prefixed to log message for filtering and categorization (e.g., 'setup_subscription', 'process_bar').
**Documentation:** [Method log](logging_utils_docs.md#method-logself-level-str-tag-str-message-str)
**Related:** log, message, identifier

### typing
**Type:** Module Import
**Description:** Python typing module for type hints including Dict for message structure typing.
**Documentation:** [File Metadata](logging_utils_docs.md#file-metadata)
**Related:** Dict, type_hints, MPQueue

---

**Generated:** 2025-11-18
**Source File:** /home/user/DatabentoNQ/logging_utils.py
**Documentation:** /home/user/DatabentoNQ/docs/logging_utils_docs.md
