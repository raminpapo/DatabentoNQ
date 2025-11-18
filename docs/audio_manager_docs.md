# Documentation: audio_manager.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/audio_manager.py`
- **File Type:** Python Module
- **Lines of Code:** 44
- **Language:** Python 3
- **Dependencies:** winsound, logging_utils, pytz, datetime, asyncio

## Original Source

```python
import winsound
from logging_utils import CustomLogger
import pytz
from datetime import datetime
import asyncio

class AudioManager:
    """オーディオ再生を管理するクラス"""

    def __init__(self, debug_mode: bool):
        self.logger = CustomLogger("AudioManager")
        self.audio_played_today = False
        self.debug_mode = debug_mode
        self.ny_tz = pytz.timezone('America/New_York')
        self.morning_announcement_path = r'resorce\NY市場前朝礼.wav'

    async def check_and_play_audio(self):
        """定期的にオーディオ再生のタイミングをチェックする"""
        while True:
            now = datetime.now(self.ny_tz)

            if self.debug_mode:
                debug_now = now.replace(hour=9, minute=15)
                if not self.audio_played_today:
                    self.logger.log('DEBUG', 'audio', f"Debug time: {debug_now}")
                    try:
                        winsound.PlaySound(self.morning_announcement_path, winsound.SND_FILENAME)
                        self.audio_played_today = True
                        self.logger.log('INFO', 'audio', "Played morning announcement (DEBUG)")
                    except Exception as e:
                        self.logger.log('ERROR', 'audio', f"Failed to play audio: {str(e)}")

            elif now.hour == 9 and now.minute == 15 and not self.audio_played_today:
                try:
                    winsound.PlaySound(self.morning_announcement_path, winsound.SND_FILENAME)
                    self.audio_played_today = True
                    self.logger.log('INFO', 'audio', "Played morning announcement")
                except Exception as e:
                    self.logger.log('ERROR', 'audio', f"Failed to play audio: {str(e)}")

            if now.hour == 0 and now.minute == 0:
                self.audio_played_today = False

            await asyncio.sleep(30)
```

## High-Level Overview

The `AudioManager` class provides scheduled audio playback functionality for the DatabentoNQ trading system. It plays a morning announcement audio file at 9:15 AM Eastern Time (ET) to notify traders of the upcoming New York market open (9:30 AM ET).

### Key Features

- **Timezone-Aware Scheduling:** Uses New York timezone for accurate market timing
- **Daily Reset:** Automatically resets at midnight to allow next day's playback
- **Debug Mode:** Immediate playback for testing without waiting for scheduled time
- **Error Handling:** Graceful failure with logging when audio playback fails
- **Asynchronous Operation:** Non-blocking execution using asyncio

### Design Pattern

This class implements a scheduled task pattern with:
- Polling-based time checking (every 30 seconds)
- State management to prevent duplicate playbacks
- Timezone conversion for market-specific timing

## Detailed Walkthrough

### Class: AudioManager

#### Constructor: `__init__(self, debug_mode: bool)`

**Parameters:**
- `debug_mode` (bool): When True, plays audio immediately for testing; when False, waits for scheduled 9:15 AM ET

**Initializes:**
- `logger`: CustomLogger instance for structured logging
- `audio_played_today`: Boolean flag to prevent duplicate playback
- `debug_mode`: Stores the debug mode setting
- `ny_tz`: pytz timezone object for 'America/New_York'
- `morning_announcement_path`: Path to WAV file ('resorce\\NY市場前朝礼.wav')

**Note:** The path uses Windows-style backslashes and Japanese filename (NY市場前朝礼.wav = "NY Market Pre-Morning Assembly")

#### Method: `check_and_play_audio(self)`

**Signature:** `async def check_and_play_audio(self) -> None`

**Behavior:**

1. **Infinite Loop:** Runs continuously while the application is active
2. **Time Checking:** Gets current time in New York timezone
3. **Debug Mode Branch:**
   - If debug_mode is True and audio hasn't played today
   - Plays audio immediately
   - Logs DEBUG message with simulated time (9:15)
   - Sets `audio_played_today = True`

4. **Production Mode Branch:**
   - Checks if current time is exactly 9:15 AM
   - Checks if audio hasn't been played today
   - Plays WAV file using winsound.PlaySound()
   - Sets flag to prevent re-play
   - Logs INFO message

5. **Midnight Reset:**
   - At 00:00 (midnight ET), resets `audio_played_today` to False
   - Allows audio to play again the next day

6. **Sleep Interval:**
   - Waits 30 seconds between checks (`await asyncio.sleep(30)`)
   - Balances responsiveness vs CPU usage

**Error Handling:**
- Catches all exceptions during audio playback
- Logs error with full exception message
- Continues execution despite failures

### Audio Playback Mechanism

Uses Windows-specific `winsound.PlaySound()` API:

```python
winsound.PlaySound(self.morning_announcement_path, winsound.SND_FILENAME)
```

**Characteristics:**
- **Blocking:** Execution waits until audio completes
- **Platform-Specific:** Windows only (winsound module)
- **File Format:** WAV files only
- **Synchronous:** Not async-native despite being in async method

## Examples & Usage

### Basic Integration

```python
import asyncio
from audio_manager import AudioManager

# Production mode: plays at 9:15 AM ET
async def main():
    audio_mgr = AudioManager(debug_mode=False)
    await audio_mgr.check_and_play_audio()

asyncio.run(main())
```

### Debug Mode Testing

```python
# Debug mode: plays immediately for testing
async def test_audio():
    audio_mgr = AudioManager(debug_mode=True)
    # Will play audio on first check
    await audio_mgr.check_and_play_audio()

asyncio.run(test_audio())
```

### Integration with Main Application

```python
# From main.py pattern:
async def run_trading_system():
    audio_manager = AudioManager(debug_mode=False)

    # Start audio manager as background task
    asyncio.create_task(audio_manager.check_and_play_audio())

    # Continue with other tasks...
    await trading_loop()
```

## Performance & Security Notes

### Performance Considerations

1. **Polling Overhead:**
   - Checks time every 30 seconds
   - Minimal CPU impact (datetime comparison)
   - Could be optimized using scheduled tasks (APScheduler)

2. **Blocking Audio Playback:**
   - `winsound.PlaySound()` is synchronous and blocks
   - Delays other async operations during playback
   - Consider using `asyncio.to_thread()` for true async:

```python
await asyncio.to_thread(winsound.PlaySound, path, winsound.SND_FILENAME)
```

3. **Memory:**
   - Minimal memory footprint
   - Audio file loaded and played by OS, not held in memory

### Security Notes

1. **Path Injection:**
   - `morning_announcement_path` is hardcoded (safe)
   - If made configurable, validate path to prevent directory traversal

2. **File Access:**
   - Requires read access to 'resorce\\' directory
   - Should validate file exists before playback

3. **Error Exposure:**
   - Exception messages logged may expose file paths
   - Consider sanitizing error messages in production

### Platform Compatibility

**⚠️ CRITICAL LIMITATION:** This module is **Windows-only** due to winsound dependency.

**Cross-Platform Alternative:**

```python
# Use pygame or playsound for cross-platform support
from playsound import playsound  # Works on Windows, macOS, Linux

class AudioManager:
    async def play_sound_async(self, path):
        await asyncio.to_thread(playsound, path)
```

## Related Files

- [main.py](main.py) - Integrates AudioManager into main trading loop
- [logging_utils.py_docs.md](logging_utils.py_docs.md) - CustomLogger implementation
- [resorce/NY市場前朝礼.wav](../resorce/NY市場前朝礼.wav) - Audio file resource

## Tests / How to Run

### Manual Testing

```bash
# Test in debug mode (plays immediately)
python -c "
import asyncio
from audio_manager import AudioManager

async def test():
    mgr = AudioManager(debug_mode=True)
    await mgr.check_and_play_audio()

asyncio.run(test())
"
```

### Unit Test Example

```python
import pytest
import asyncio
from unittest.mock import patch, MagicMock
from audio_manager import AudioManager

@pytest.mark.asyncio
async def test_debug_mode_plays_immediately():
    with patch('winsound.PlaySound') as mock_play:
        mgr = AudioManager(debug_mode=True)

        # Run for a short time
        task = asyncio.create_task(mgr.check_and_play_audio())
        await asyncio.sleep(1)
        task.cancel()

        # Should have attempted playback
        assert mock_play.called
        assert mgr.audio_played_today

@pytest.mark.asyncio
async def test_production_mode_waits_for_915am():
    with patch('winsound.PlaySound') as mock_play:
        mgr = AudioManager(debug_mode=False)

        # Mock current time to 9:14 AM
        with patch('audio_manager.datetime') as mock_dt:
            mock_now = MagicMock()
            mock_now.hour = 9
            mock_now.minute = 14
            mock_dt.now.return_value = mock_now

            task = asyncio.create_task(mgr.check_and_play_audio())
            await asyncio.sleep(1)
            task.cancel()

            # Should NOT play before 9:15
            assert not mock_play.called
```

## Recommendations

1. **Make Cross-Platform:**
   - Replace winsound with cross-platform audio library
   - Add platform detection and appropriate fallbacks

2. **Use Scheduled Tasks:**
   - Replace polling with scheduler (APScheduler, schedule)
   - More efficient than checking every 30 seconds

3. **Async Audio Playback:**
   - Use `asyncio.to_thread()` to avoid blocking
   - Maintains responsiveness during audio playback

4. **Configurable Path:**
   - Move audio file path to configuration
   - Validate file existence on initialization

5. **Timezone Configuration:**
   - Make timezone configurable for international users
   - Support multiple market timings

6. **Add Volume Control:**
   - Allow volume adjustment
   - Respect system volume settings

7. **Multiple Notifications:**
   - Support different sounds for different events
   - Market open, close, alerts, etc.

8. **File Validation:**
   - Check if WAV file exists and is readable during `__init__`
   - Fail fast with clear error message

## Example Improvements

```python
import asyncio
from pathlib import Path
from typing import Optional
import pytz
from datetime import time

class ImprovedAudioManager:
    """Enhanced cross-platform audio manager"""

    def __init__(
        self,
        audio_path: str,
        play_time: time = time(9, 15),
        timezone: str = 'America/New_York',
        debug_mode: bool = False
    ):
        self.audio_path = Path(audio_path)
        if not self.audio_path.exists():
            raise FileNotFoundError(f"Audio file not found: {audio_path}")

        self.play_time = play_time
        self.tz = pytz.timezone(timezone)
        self.debug_mode = debug_mode
        self.played_today = False

    async def play_audio_async(self):
        """Async audio playback using threading"""
        from playsound import playsound
        await asyncio.to_thread(playsound, str(self.audio_path))

    async def schedule_audio(self):
        """Scheduled audio with better time handling"""
        while True:
            now = datetime.now(self.tz)

            if self.debug_mode and not self.played_today:
                await self.play_audio_async()
                self.played_today = True
            elif (
                now.hour == self.play_time.hour
                and now.minute == self.play_time.minute
                and not self.played_today
            ):
                await self.play_audio_async()
                self.played_today = True

            if now.hour == 0 and now.minute == 0:
                self.played_today = False

            await asyncio.sleep(30)
```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**
