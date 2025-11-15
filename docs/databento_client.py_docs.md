# Documentation: databento_client.py

## File Metadata
- **File Path:** `databento_client.py`
- **Language:** Python
- **Purpose:** Databento Client - Market Data API Wrapper
- **Classes:** DatabentoClient, DatabentoCommunicationError
- **Dependencies:** databento, logging_utils, datetime, pytz

## High-Level Overview

Wrapper class for Databento Live API providing market data streaming functionality

### Key Features

- Live market data subscription
- Historical data retrieval (pre-open)
- Symbol mapping handling
- Connection lifecycle management
- Timezone-aware data handling

## Architecture

This file is part of the DatabentoNQ trading application's infrastructure layer.

### Dependencies

- **databento**
- **logging_utils**
- **datetime**
- **pytz**

## Usage Context

This module is imported and used by:
- [main.py](main_docs.md) - Main application
- Other infrastructure modules

## Related Files

- [main.py](main_docs.md) - Main application entry point
- [README.md](README_docs.md) - Project documentation

## See Also

- Keywords: [databento_client.py_kw.md](databento_client.py_kw.md)
- Source: [../databento_client.py](../databento_client.py)
