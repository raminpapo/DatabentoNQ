# Documentation: audio_manager.py

## File Metadata
- **File Path:** `audio_manager.py`
- **Language:** Python
- **Purpose:** Audio Manager - Market Event Audio Notifications
- **Classes:** AudioManager
- **Dependencies:** winsound, logging_utils, pytz, datetime, asyncio

## High-Level Overview

Manages scheduled audio playback for market events, specifically morning announcements before market open

### Key Features

- Scheduled audio playback at specific times
- NY timezone-aware scheduling
- Debug mode for testing
- Asynchronous operation
- Daily reset functionality

## Architecture

This file is part of the DatabentoNQ trading application's infrastructure layer.

### Dependencies

- **winsound**
- **logging_utils**
- **pytz**
- **datetime**
- **asyncio**

## Usage Context

This module is imported and used by:
- [main.py](main_docs.md) - Main application
- Other infrastructure modules

## Related Files

- [main.py](main_docs.md) - Main application entry point
- [README.md](README_docs.md) - Project documentation

## See Also

- Keywords: [audio_manager.py_kw.md](audio_manager.py_kw.md)
- Source: [../audio_manager.py](../audio_manager.py)
