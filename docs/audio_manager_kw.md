# Keyword Index: audio_manager.py

## A

### async
**Type:** Python Keyword
**Description:** Asynchronous function declaration keyword. Used for non-blocking coroutine execution in check_and_play_audio method.
**Documentation:** [check_and_play_audio method](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** asyncio, await, check_and_play_audio

### asyncio
**Type:** Module Import
**Description:** Python asynchronous I/O library for concurrent operations. Provides sleep function and event loop for non-blocking audio scheduling.
**Documentation:** [Dependencies](audio_manager_docs.md#file-metadata)
**Related:** async, await, sleep, event loop

### asyncio.sleep
**Type:** Function
**Description:** Non-blocking sleep function that pauses execution for 30 seconds between time checks without blocking the event loop.
**Documentation:** [Sleep Interval](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** asyncio, polling, time checking

### audio_played_today
**Type:** Instance Variable
**Description:** Boolean flag preventing duplicate audio playback within the same day. Reset to False at midnight.
**Documentation:** [Constructor](audio_manager_docs.md#constructor-__init__self-debug_mode-bool)
**Related:** daily_reset, midnight, state_management

### AudioManager
**Type:** Class
**Description:** Manages scheduled audio playback for market notifications at 9:15 AM ET. Implements polling-based time checking with timezone awareness.
**Documentation:** [Class AudioManager](audio_manager_docs.md#class-audiomanager)
**Related:** check_and_play_audio, morning_announcement_path, debug_mode

### await
**Type:** Python Keyword
**Description:** Suspends coroutine execution until awaitable completes. Used with asyncio.sleep for non-blocking delays.
**Documentation:** [Sleep Interval](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** async, asyncio, coroutine

## C

### check_and_play_audio
**Type:** Async Method
**Description:** Infinite loop that checks time every 30 seconds and plays morning announcement at 9:15 AM ET or immediately in debug mode.
**Documentation:** [Method check_and_play_audio](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** AudioManager, polling, morning_announcement, debug_mode

### CustomLogger
**Type:** Class Import
**Description:** Custom logging utility imported from logging_utils module for structured audio manager logging.
**Documentation:** [Constructor](audio_manager_docs.md#constructor-__init__self-debug_mode-bool)
**Related:** logging_utils, logger, log messages

## D

### datetime
**Type:** Module Import
**Description:** Python datetime module for current time retrieval in New York timezone. Used for time-based audio scheduling.
**Documentation:** [Dependencies](audio_manager_docs.md#file-metadata)
**Related:** pytz, timezone, now

### datetime.now
**Type:** Function
**Description:** Gets current time in specified timezone (America/New_York) for market time checking at 9:15 AM.
**Documentation:** [Time Checking](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** ny_tz, timezone, time_checking

### debug_mode
**Type:** Constructor Parameter
**Description:** Boolean flag that when True plays audio immediately for testing; when False waits for scheduled 9:15 AM ET time.
**Documentation:** [Constructor](audio_manager_docs.md#constructor-__init__self-debug_mode-bool)
**Related:** AudioManager, testing, immediate_playback

### debug_now
**Type:** Local Variable
**Description:** Simulated timestamp at 9:15 AM for debug mode logging, created by replacing hour and minute on current time.
**Documentation:** [Debug Mode Branch](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** debug_mode, testing, timestamp

## E

### Eastern Time
**Type:** Timezone
**Description:** America/New_York timezone (ET) used for market-specific timing of 9:15 AM morning announcement before 9:30 AM market open.
**Documentation:** [Key Features](audio_manager_docs.md#high-level-overview)
**Related:** ny_tz, pytz, timezone_aware

### event loop
**Type:** Async Concept
**Description:** Asyncio event loop that manages concurrent execution of audio checking coroutine without blocking other operations.
**Documentation:** [Asynchronous Operation](audio_manager_docs.md#high-level-overview)
**Related:** asyncio, async, concurrent

## L

### logger
**Type:** Instance Variable
**Description:** CustomLogger instance named "AudioManager" for structured logging of audio playback events and errors.
**Documentation:** [Constructor](audio_manager_docs.md#constructor-__init__self-debug_mode-bool)
**Related:** CustomLogger, logging_utils, log_messages

### logging_utils
**Type:** Module Import
**Description:** Custom logging module providing CustomLogger class for structured logging with tags and levels.
**Documentation:** [Dependencies](audio_manager_docs.md#file-metadata)
**Related:** CustomLogger, logger

## M

### midnight
**Type:** Time Point
**Description:** 00:00 (midnight ET) when audio_played_today flag is reset to False, allowing next day's playback.
**Documentation:** [Midnight Reset](audio_manager_docs.md#method-check_and_play_audioself)
**Related:** daily_reset, audio_played_today, state_management

### morning_announcement
**Type:** Audio File
**Description:** WAV audio file played at 9:15 AM ET to notify traders of upcoming New York market open (9:30 AM).
**Documentation:** [Audio Playback Mechanism](audio_manager_docs.md#audio-playback-mechanism)
**Related:** morning_announcement_path, winsound, WAV

### morning_announcement_path
**Type:** Instance Variable
**Description:** Hardcoded path to WAV file 'resorce\\NY市場前朝礼.wav' (NY Market Pre-Morning Assembly).
**Documentation:** [Constructor](audio_manager_docs.md#constructor-__init__self-debug_mode-bool)
**Related:** WAV, audio_file, resource_path

## N

### ny_tz
**Type:** Instance Variable
**Description:** pytz timezone object for 'America/New_York', used for accurate market timing regardless of daylight saving changes.
**Documentation:** [Constructor](audio_manager_docs.md#constructor-__init__self-debug_mode-bool)
**Related:** pytz, Eastern Time, timezone

## P

### polling
**Type:** Design Pattern
**Description:** Time-checking strategy that polls datetime.now() every 30 seconds to detect 9:15 AM and midnight events.
**Documentation:** [Design Pattern](audio_manager_docs.md#high-level-overview)
**Related:** check_and_play_audio, asyncio.sleep, time_checking

### pytz
**Type:** Module Import
**Description:** Python timezone library for accurate timezone handling including DST transitions for America/New_York.
**Documentation:** [Dependencies](audio_manager_docs.md#file-metadata)
**Related:** ny_tz, timezone, Eastern Time

## S

### scheduled task
**Type:** Design Pattern
**Description:** Pattern implementing time-based task execution at 9:15 AM daily with automatic daily reset at midnight.
**Documentation:** [Design Pattern](audio_manager_docs.md#high-level-overview)
**Related:** polling, state_management, timezone

### SND_FILENAME
**Type:** winsound Constant
**Description:** Flag for winsound.PlaySound indicating the first parameter is a filename rather than a sound alias.
**Documentation:** [Audio Playback Mechanism](audio_manager_docs.md#audio-playback-mechanism)
**Related:** winsound, PlaySound, WAV

### state management
**Type:** Design Pattern
**Description:** Tracking audio_played_today flag to prevent duplicate playbacks and reset at midnight for daily cycle.
**Documentation:** [Design Pattern](audio_manager_docs.md#high-level-overview)
**Related:** audio_played_today, daily_reset, boolean_flag

## T

### timezone awareness
**Type:** Design Feature
**Description:** Using pytz for New York timezone ensures correct 9:15 AM detection regardless of DST or server timezone.
**Documentation:** [Key Features](audio_manager_docs.md#high-level-overview)
**Related:** ny_tz, pytz, Eastern Time

## W

### WAV
**Type:** Audio Format
**Description:** Waveform Audio File Format, only format supported by winsound.PlaySound for audio playback.
**Documentation:** [Audio Playback Mechanism](audio_manager_docs.md#audio-playback-mechanism)
**Related:** winsound, morning_announcement_path, audio_file

### winsound
**Type:** Module Import
**Description:** Windows-specific audio module for playing WAV files synchronously. Blocks execution until playback completes.
**Documentation:** [Dependencies](audio_manager_docs.md#file-metadata)
**Related:** PlaySound, SND_FILENAME, Windows

### winsound.PlaySound
**Type:** Function
**Description:** Blocking function that plays WAV file at morning_announcement_path. Windows-only, synchronous execution.
**Documentation:** [Audio Playback Mechanism](audio_manager_docs.md#audio-playback-mechanism)
**Related:** winsound, SND_FILENAME, blocking, WAV

### Windows
**Type:** Platform
**Description:** Operating system platform required for winsound module. Critical limitation for cross-platform deployment.
**Documentation:** [Platform Compatibility](audio_manager_docs.md#platform-compatibility)
**Related:** winsound, platform_specific, limitation

---

**Generated:** 2025-11-18
**Source File:** /home/user/DatabentoNQ/audio_manager.py
**Documentation:** /home/user/DatabentoNQ/docs/audio_manager_docs.md
