# Resource Directory - Index

## Overview

The `resorce/` directory (note: likely meant to be "resource") contains audio files used for market notifications and alerts in the DatabentoNQ trading system.

## Directory Contents

### Audio Files

| File | Size | Format | Purpose | Documentation |
|------|------|--------|---------|---------------|
| **NY市場前朝礼.wav** | 1.9 MB | WAV | New York market pre-opening announcement (9:15 AM ET) | [NY市場前朝礼_wav_docs.md](NY市場前朝礼_wav_docs.md) |

## File Details

### NY市場前朝礼.wav
- **Translation:** "NY Market Pre-Morning Assembly"
- **Language:** Japanese audio
- **Playback Time:** 9:15 AM Eastern Time
- **Purpose:** Alert traders 15 minutes before market open (9:30 AM ET)
- **Used By:** `audio_manager.py`
- **Platform:** Windows (via winsound module)

## Usage

This audio file is integrated into the trading system via the AudioManager class:

```python
# From audio_manager.py
self.morning_announcement_path = r'resorce\NY市場前朝礼.wav'
winsound.PlaySound(self.morning_announcement_path, winsound.SND_FILENAME)
```

## Technical Notes

- **Audio Format:** WAVE audio (PCM encoding)
- **File Size:** ~2 MB (uncompressed)
- **Playback Method:** Windows winsound.PlaySound (synchronous)
- **Scheduling:** Daily at 9:15 AM ET, resets at midnight

## Recommendations

1. **Naming:** Consider renaming directory to "resources" (correct spelling)
2. **Format:** Convert to MP3 for smaller file size
3. **Cross-Platform:** Use playsound library for macOS/Linux support
4. **Localization:** Provide English version for non-Japanese speakers
5. **Git LFS:** Use Git Large File Storage for binary audio files

## Related Files

- [audio_manager.py_docs.md](../audio_manager_docs.md) - Audio playback manager
- [main.py_docs.md](../main_docs.md) - Main application integration

---

**Directory Path:** `/home/user/DatabentoNQ/resorce/`
**File Count:** 1 (WAV file)
**Last Updated:** 2025-11-18
