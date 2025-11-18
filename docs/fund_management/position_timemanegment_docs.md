# Documentation: fund_management/position_timemanegment.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/fund_management/position_timemanegment.py`
- **File Type:** Python Module
- **Lines of Code:** 51
- **Language:** Python 3
- **Dependencies:** threading, time, winsound

## Original Source

```python
import threading
import time
import winsound

def play_sound_file(file_path):
    """指定された音声ファイルを再生する"""
    try:
        winsound.PlaySound(file_path, winsound.SND_FILENAME)
    except Exception as e:
        print(f"音声ファイルの再生中にエラーが発生しました: {e}")

def play_4min_sound():
    """4分経過後に音声を再生し、その後5分おきに再生する"""
    # 最初の4分待機
    time.sleep(240)  # 4分 = 240秒

    while True:
        play_sound_file('4minutes.wav')
        # 5分待機
        time.sleep(300)  # 5分 = 300秒

def play_5min_sound():
    """5分おきに音声を再生する"""
    while True:
        time.sleep(300)  # 5分待機
        play_sound_file('5minutes.wav')

def main():
    try:
        # 4分タイマーのスレッドを作成
        thread_4min = threading.Thread(target=play_4min_sound)
        thread_4min.daemon = True  # メインスレッド終了時に一緒に終了

        # 5分タイマーのスレッドを作成
        thread_5min = threading.Thread(target=play_5min_sound)
        thread_5min.daemon = True  # メインスレッド終了時に一緒に終了

        # スレッドを開始
        thread_4min.start()
        thread_5min.start()

        print("タイマーを開始しました。終了するには Ctrl+C を押してください。")

        # メインスレッドを実行し続ける
        while True:
            time.sleep(1)

    except KeyboardInterrupt:
        print("\nプログラムを終了します。")

if __name__ == "__main__":
    main()
```

## High-Level Overview

The `position_timemanegment.py` module (note: typo in filename - should be "timemanagement") is a **simple time-based audio notification system** for traders. It plays sound alerts at 4-minute and 5-minute intervals to help traders manage position holding times and stay aware of time passage during active trading.

### Key Features

- **Dual Timer System:** Two independent countdown timers
- **4-Minute Alert:** First alert at 4 minutes, then every 5 minutes
- **5-Minute Alert:** Continuous 5-minute interval alerts
- **Threading:** Non-blocking concurrent timer execution
- **Daemon Threads:** Auto-cleanup on program exit
- **Windows Audio:** Uses winsound for WAV playback (Windows only)

### Use Cases

1. **Position Time Management:** Remind traders to review open positions
2. **Scalping Discipline:** Alert for quick entry/exit strategies
3. **Break Reminders:** Prevent overtrading by enforcing periodic reviews
4. **Time Awareness:** Keep traders aware of time flow during market hours
5. **Focus Maintenance:** Prevent tunnel vision on charts

## Detailed Walkthrough

### Function: `play_sound_file(file_path)`

**Signature:** `def play_sound_file(file_path: str) -> None`

**Parameters:**
- `file_path` (str): Path to WAV audio file

**Behavior:**
```python
winsound.PlaySound(file_path, winsound.SND_FILENAME)
```

**winsound Flags:**
- `winsound.SND_FILENAME`: Interpret parameter as filename
- Plays synchronously (blocks until complete)
- Windows-only module

**Error Handling:**
```python
except Exception as e:
    print(f"音声ファイルの再生中にエラーが発生しました: {e}")
```

**Common Errors:**
- File not found
- Invalid WAV format
- Audio device unavailable

### Function: `play_4min_sound()`

**Signature:** `def play_4min_sound() -> None`

**Timing Sequence:**
1. Wait 4 minutes (240 seconds)
2. Play `4minutes.wav`
3. Wait 5 minutes (300 seconds)
4. Play `4minutes.wav` again
5. Repeat steps 3-4 indefinitely

**Timeline:**
```
0:00  → Start
4:00  → Play sound (first alert)
9:00  → Play sound
14:00 → Play sound
19:00 → Play sound
...
```

**Purpose:**
- First alert at 4 minutes (slightly offset from 5-minute timer)
- Helps distinguish between two alert types
- Useful for positions entered slightly before 5-minute intervals

### Function: `play_5min_sound()`

**Signature:** `def play_5min_sound() -> None`

**Timing Sequence:**
1. Wait 5 minutes (300 seconds)
2. Play `5minutes.wav`
3. Repeat from step 1

**Timeline:**
```
0:00  → Start
5:00  → Play sound
10:00 → Play sound
15:00 → Play sound
20:00 → Play sound
...
```

**Purpose:**
- Standard 5-minute interval alerts
- Regular time awareness for traders
- Complements 4-minute timer

### Function: `main()`

**Workflow:**

1. **Create 4-Minute Thread:**
   ```python
   thread_4min = threading.Thread(target=play_4min_sound)
   thread_4min.daemon = True
   ```

2. **Create 5-Minute Thread:**
   ```python
   thread_5min = threading.Thread(target=play_5min_sound)
   thread_5min.daemon = True
   ```

3. **Start Both Threads:**
   ```python
   thread_4min.start()
   thread_5min.start()
   ```

4. **Keep Main Thread Alive:**
   ```python
   while True:
       time.sleep(1)
   ```

5. **Handle Keyboard Interrupt:**
   ```python
   except KeyboardInterrupt:
       print("\nプログラムを終了します。")
   ```

**Daemon Threads:**
- Automatically terminate when main program exits
- No explicit cleanup needed
- Prevents hanging background processes

## Examples & Usage

### Basic Execution

```bash
python fund_management/position_timemanegment.py
```

**Output:**
```
タイマーを開始しました。終了するには Ctrl+C を押してください。
```

Then audio plays at specified intervals.

### Custom Intervals

```python
def play_custom_sound(minutes: int, sound_file: str):
    """Play sound at custom interval"""
    while True:
        time.sleep(minutes * 60)
        play_sound_file(sound_file)

# 10-minute timer
thread_10min = threading.Thread(target=play_custom_sound, args=(10, '10minutes.wav'))
thread_10min.daemon = True
thread_10min.start()
```

### Multiple Alert Timers

```python
def setup_timers():
    """Setup multiple trading timers"""
    timers = [
        (1, '1minute.wav'),   # 1-minute scalping alert
        (3, '3minutes.wav'),   # 3-minute position check
        (15, '15minutes.wav'), # 15-minute market review
    ]

    threads = []
    for minutes, sound in timers:
        thread = threading.Thread(
            target=play_custom_sound,
            args=(minutes, sound),
            daemon=True
        )
        thread.start()
        threads.append(thread)

    return threads

timers = setup_timers()
input("Press Enter to stop...\n")
```

### Platform-Independent Version

```python
# Cross-platform audio using playsound library
from playsound import playsound

def play_sound_file_cross_platform(file_path):
    """Play sound on any platform"""
    try:
        playsound(file_path)
    except Exception as e:
        print(f"Error playing sound: {e}")
```

### GUI Integration

```python
from PyQt5 import QtCore

class TimerWidget(QtWidgets.QWidget):
    def __init__(self):
        super().__init__()

        # 4-minute timer
        self.timer_4min = QtCore.QTimer()
        self.timer_4min.timeout.connect(lambda: play_sound_file('4minutes.wav'))
        self.timer_4min.start(4 * 60 * 1000)  # 4 minutes in milliseconds

        # 5-minute timer
        self.timer_5min = QtCore.QTimer()
        self.timer_5min.timeout.connect(lambda: play_sound_file('5minutes.wav'))
        self.timer_5min.start(5 * 60 * 1000)
```

## Performance & Security Notes

### Performance Considerations

1. **Threading Overhead:**
   - Two daemon threads: ~2-4MB memory
   - Minimal CPU usage (sleeping threads)
   - No performance impact on trading system

2. **Audio Playback:**
   - Blocks thread during playback (~1-2 seconds)
   - Doesn't affect other timers (separate threads)
   - Consider async playback for precise timing

3. **Timer Accuracy:**
   - `time.sleep()` not perfectly precise
   - Drift of ~0.1-1 second per hour
   - Acceptable for reminder purposes

### Best Practices

1. **Error Handling:**
   ```python
   def play_sound_file(file_path):
       if not os.path.exists(file_path):
           print(f"Warning: Sound file not found: {file_path}")
           return

       try:
           winsound.PlaySound(file_path, winsound.SND_FILENAME)
       except Exception as e:
           print(f"Error playing sound: {e}")
   ```

2. **Configurable Intervals:**
   ```python
   # Load from config file
   import json

   with open('timer_config.json') as f:
       config = json.load(f)

   INTERVAL_4MIN = config.get('interval_4min', 240)
   INTERVAL_5MIN = config.get('interval_5min', 300)
   ```

3. **Volume Control:**
   ```python
   # Windows volume control
   from ctypes import cast, POINTER
   from comtypes import CLSCTX_ALL
   from pycaw.pycaw import AudioUtilities, IAudioEndpointVolume

   def set_volume(level: float):
       """Set system volume (0.0 to 1.0)"""
       devices = AudioUtilities.GetSpeakers()
       interface = devices.Activate(IAudioEndpointVolume._iid_, CLSCTX_ALL, None)
       volume = cast(interface, POINTER(IAudioEndpointVolume))
       volume.SetMasterVolumeLevelScalar(level, None)
   ```

### Security Notes

1. **File Path Validation:**
   - Validate WAV file paths
   - Prevent directory traversal
   - Use absolute paths or whitelist

2. **Resource Limits:**
   - Limit number of concurrent timers
   - Prevent audio spamming
   - Add cooldown period between alerts

## Related Files

- [main.py_docs.md](../main_docs.md) - Main trading application
- [audio_manager_docs.md](../audio_manager_docs.md) - Similar audio notification system

## Tests / How to Run

### Manual Testing

```bash
cd /home/user/DatabentoNQ
python fund_management/position_timemanegment.py
```

Wait for audio alerts at 4 and 5 minutes.

### Unit Tests

```python
import pytest
from unittest.mock import patch, MagicMock
import time

def test_play_sound_file_called():
    """Test that sound file function is called"""
    with patch('position_timemanegment.winsound.PlaySound') as mock_play:
        play_sound_file('test.wav')
        mock_play.assert_called_once_with('test.wav', winsound.SND_FILENAME)

def test_timer_intervals():
    """Test timer waits correct duration"""
    with patch('position_timemanegment.time.sleep') as mock_sleep:
        with patch('position_timemanegment.play_sound_file'):
            # Can't fully test infinite loop, but can verify initial sleep
            pass
```

### Integration Test

```python
def test_audio_files_exist():
    """Verify required audio files exist"""
    import os

    required_files = ['4minutes.wav', '5minutes.wav']

    for file in required_files:
        assert os.path.exists(file), f"Missing audio file: {file}"
```

## Recommendations

1. **Fix Filename Typo:**
   ```bash
   mv position_timemanegment.py position_timemanagement.py
   ```

2. **Add Configuration File:**
   ```json
   {
     "timers": [
       {"name": "4-minute", "interval_seconds": 240, "sound": "4minutes.wav"},
       {"name": "5-minute", "interval_seconds": 300, "sound": "5minutes.wav"}
     ]
   }
   ```

3. **Add Visual Alerts:**
   ```python
   from plyer import notification

   def show_notification(title, message):
       notification.notify(
           title=title,
           message=message,
           timeout=3
       )

   # Combine with audio
   play_sound_file('4minutes.wav')
   show_notification("Timer Alert", "4 minutes elapsed")
   ```

4. **Add Pause/Resume:**
   ```python
   class TimerManager:
       def __init__(self):
           self.paused = False

       def pause(self):
           self.paused = True

       def resume(self):
           self.paused = False

       def play_with_pause_support(self, interval, sound):
           while True:
               if not self.paused:
                   time.sleep(interval)
                   play_sound_file(sound)
               else:
                   time.sleep(1)  # Check pause status every second
   ```

5. **Add Logging:**
   ```python
   from logging_utils import CustomLogger

   logger = CustomLogger("PositionTimer")

   def play_sound_file(file_path):
       logger.log('INFO', 'play_sound_file', f'Playing: {file_path}')
       try:
           winsound.PlaySound(file_path, winsound.SND_FILENAME)
       except Exception as e:
           logger.log('ERROR', 'play_sound_file', str(e))
   ```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**
