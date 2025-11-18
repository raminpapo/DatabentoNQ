# Keyword Index: log_handler.py

## C

### CustomLogger
**Type:** Class Import
**Description:** Custom logging class from logging_utils module providing structured logging with file rotation and console output.
**Documentation:** [Function log_handler](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** logging_utils, logger, Main

## L

### log_data
**Type:** Dictionary Message
**Description:** Dictionary containing 'level', 'tag', and 'message' keys retrieved from queue for logging in main process.
**Documentation:** [Expected Message Format](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** log_queue, Queue, message_format

### log_handler
**Type:** Function
**Description:** Centralized logging function for multiprocessing that consumes log messages from queue and writes them using CustomLogger. Runs in dedicated process.
**Documentation:** [Function log_handler](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** multiprocessing, Queue, Producer-Consumer

### log_queue
**Type:** Parameter
**Description:** multiprocessing.Queue instance for inter-process communication, passing log messages from worker processes to main log handler.
**Documentation:** [Function log_handler](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** Queue, multiprocessing, message_passing

### logging_utils
**Type:** Module Import
**Description:** Custom logging utilities module providing CustomLogger class for file and console logging.
**Documentation:** [File Metadata](log_handler_docs.md#file-metadata)
**Related:** CustomLogger, logger

## M

### Main
**Type:** Logger Name
**Description:** Name identifier for CustomLogger instance in log handler, distinguishing main process logs.
**Documentation:** [Logger Initialization](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** CustomLogger, logger, identifier

### message passing
**Type:** Design Pattern
**Description:** Inter-process communication pattern using queue.put() and queue.get() for sending log data between processes.
**Documentation:** [Design Pattern](log_handler_docs.md#high-level-overview)
**Related:** Queue, multiprocessing, Producer-Consumer

### multiprocessing
**Type:** Module Import
**Description:** Python multiprocessing module providing Queue for thread-safe inter-process communication in logging infrastructure.
**Documentation:** [File Metadata](log_handler_docs.md#file-metadata)
**Related:** Queue, Process, log_queue

### multiprocessing.Queue
**Type:** Class
**Description:** Thread-safe and process-safe queue implementation for passing log messages between producer processes and consumer handler.
**Documentation:** [Design Pattern](log_handler_docs.md#high-level-overview)
**Related:** log_queue, Queue, message_passing

## N

### None sentinel
**Type:** Control Value
**Description:** None value placed in queue to signal log handler shutdown, causing infinite loop to break cleanly.
**Documentation:** [Shutdown Signal](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** poison_pill, graceful_shutdown, Queue

## P

### poison pill
**Type:** Design Pattern
**Description:** None sentinel value used to signal handler termination in Producer-Consumer pattern, enabling graceful shutdown.
**Documentation:** [Shutdown Signal](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** None sentinel, shutdown, termination

### Producer-Consumer
**Type:** Design Pattern
**Description:** Pattern where worker processes (producers) put log messages in queue and log_handler (consumer) processes them sequentially.
**Documentation:** [Design Pattern](log_handler_docs.md#high-level-overview)
**Related:** Queue, multiprocessing, message_passing

## Q

### queue
**Type:** Module Import
**Description:** Python queue module providing queue.Empty exception for handling empty queue conditions.
**Documentation:** [File Metadata](log_handler_docs.md#file-metadata)
**Related:** queue.Empty, Queue, exception

### queue.Empty
**Type:** Exception Class
**Description:** Exception raised by queue.get() when queue is empty (unlikely with blocking get but caught for safety).
**Documentation:** [Error Handling](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** queue, exception_handling, Queue

### Queue
**Type:** Class
**Description:** multiprocessing.Queue class providing FIFO queue for thread-safe and process-safe log message passing.
**Documentation:** [Design Pattern](log_handler_docs.md#high-level-overview)
**Related:** multiprocessing.Queue, log_queue, FIFO

### queue.get
**Type:** Method
**Description:** Blocking method that retrieves next message from queue, waiting indefinitely until message available or None received.
**Documentation:** [Message Retrieval](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** blocking, Queue, log_data

## W

### while True
**Type:** Infinite Loop
**Description:** Infinite loop pattern in log_handler continuously processing messages until None sentinel triggers break.
**Documentation:** [Infinite Loop](log_handler_docs.md#function-log_handlerlog_queue-queue)
**Related:** loop, None sentinel, shutdown

---

**Generated:** 2025-11-18
**Source File:** /home/user/DatabentoNQ/log_handler.py
**Documentation:** /home/user/DatabentoNQ/docs/log_handler_docs.md
