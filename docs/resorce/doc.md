# Resource Directory - Documentation

## Purpose

The `resorce` directory serves as a repository for multimedia assets used by the DatabentoNQ trading system, specifically audio notifications for market events.

## Audio Notification System

### Design Philosophy

The system uses audio cues to maintain trader awareness without requiring constant screen monitoring. This follows principles of:

- **Ambient Information:** Non-intrusive background notifications
- **Temporal Awareness:** Time-based alerts for key market events
- **Multi-Sensory Feedback:** Audio complements visual trading interface

### Market Timing

The NY市場前朝礼.wav file plays at 9:15 AM Eastern Time to:

1. **Pre-Market Preparation:** Give traders 15 minutes to:
   - Review overnight news
   - Check pre-market indicators
   - Adjust pending orders
   - Prepare trading plans

2. **Consistency:** Establish daily routine and discipline

3. **Risk Management:** Ensure traders are actively monitoring before volatile market open

### Technical Implementation

#### Audio File Characteristics

- **Format:** WAV (Waveform Audio File Format)
- **Encoding:** Likely PCM (Pulse Code Modulation)
- **Bit Depth:** Probably 16-bit
- **Sample Rate:** Likely 44.1 kHz or 48 kHz
- **Channels:** Mono or Stereo
- **Compression:** None (uncompressed)

#### Playback Mechanism

```python
# Synchronous playback (blocks until complete)
winsound.PlaySound(path, winsound.SND_FILENAME)

# The audio plays in its entirety before returning control
# Typical duration: Likely 10-30 seconds based on file size
```

### Japanese Language Content

The filename "NY市場前朝礼" translates to:
- **NY市場** = NY Market
- **前** = Before/Pre-
- **朝礼** = Morning Assembly/Meeting

This suggests the audio contains:
- Spoken Japanese announcement
- Likely a voice greeting or alert
- Possible market opening checklist
- Professional trading room atmosphere

## File Management

### Version Control Considerations

**Current State:**
- Binary file committed directly to git repository
- ~2 MB size is manageable but not ideal

**Recommendations:**

1. **Git LFS (Large File Storage):**
   ```bash
   git lfs track "*.wav"
   git add .gitattributes
   git add resorce/*.wav
   git commit -m "Move WAV files to Git LFS"
   ```

2. **External Storage:**
   - Store in cloud storage (S3, Google Cloud Storage)
   - Download on first run or during setup
   - Reduces repository size

3. **Compression:**
   - Convert to MP3 or OGG for ~90% size reduction
   - Trade-off: Lossy compression vs file size

### Cross-Platform Compatibility

**Current Limitation:**
- Windows-only via `winsound` module
- macOS and Linux cannot play audio

**Solution:**
```python
# Cross-platform audio playback
try:
    from playsound import playsound
    playsound(audio_path)
except ImportError:
    # Fallback to platform-specific
    import platform
    if platform.system() == "Windows":
        import winsound
        winsound.PlaySound(audio_path, winsound.SND_FILENAME)
    elif platform.system() == "Darwin":  # macOS
        os.system(f"afplay {audio_path}")
    elif platform.system() == "Linux":
        os.system(f"aplay {audio_path}")
```

## Security & Integrity

### File Validation

Before using audio files in production:

1. **Malware Scanning:**
   ```bash
   clamscan resorce/*.wav
   ```

2. **File Integrity:**
   ```python
   import hashlib

   def verify_audio_file(path, expected_hash):
       with open(path, 'rb') as f:
           file_hash = hashlib.sha256(f.read()).hexdigest()
       return file_hash == expected_hash
   ```

3. **Format Validation:**
   ```python
   import wave

   def validate_wav(path):
       try:
           with wave.open(path, 'rb') as wav:
               channels = wav.getnchannels()
               sample_width = wav.getsampwidth()
               framerate = wav.getframerate()
               print(f"Valid WAV: {channels}ch, {sample_width*8}bit, {framerate}Hz")
               return True
       except Exception as e:
           print(f"Invalid WAV: {e}")
           return False
   ```

## Future Enhancements

### Multiple Notification Sounds

Expand the system to support various market events:

```
resorce/
├── market_open.wav      # 9:30 AM ET
├── market_close.wav     # 4:00 PM ET
├── power_hour.wav       # 3:00 PM ET
├── lunch_break.wav      # 12:00 PM ET
├── position_alert.wav   # Risk threshold exceeded
└── profit_target.wav    # Target achieved
```

### Configurable Notifications

Allow users to customize:
- Notification times
- Audio file selections
- Volume levels
- Enable/disable individual alerts

### Voice Synthesis

Generate dynamic announcements:
```python
from gtts import gTTS

def create_market_alert(message):
    tts = gTTS(text=message, lang='ja')  # Japanese
    tts.save("alert.mp3")
    playsound("alert.mp3")

# Example usage
create_market_alert("市場が15分後に開きます")  # "Market opens in 15 minutes"
```

## Related Documentation

- [Directory Index](index.md)
- [AudioManager Documentation](../audio_manager_docs.md)
- [Main Application](../main_docs.md)

---

**Last Updated:** 2025-11-18
**Directory:** /home/user/DatabentoNQ/resorce/
