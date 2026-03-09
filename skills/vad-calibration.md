# Voice Activity Detection (VAD) Calibration

Adaptive VAD tuning for noisy environments with USB microphones and speakers.

## The Problem

Fixed VAD thresholds fail in real deployments:
- Lab: quiet room, -50dB noise floor → threshold -30dB works great
- Field: USB amp + fan + ambient noise → -27dB noise floor → threshold -30dB triggers on everything

## Adaptive Calibration

### Median-Based Noise Floor (Not Mean)

**Why median**: Mean is skewed by transient spikes (door slam during calibration, USB enumeration noise). Median ignores outliers.

```rust
const CALIBRATION_FRAMES: u64 = 80; // ~2 seconds at 25ms/frame
let mut calibration_samples: Vec<f32> = Vec::with_capacity(80);

// Collect energy measurements
for frame in calibration_frames {
    let db = vad_energy_db(&resampled);
    calibration_samples.push(db);
}

// Median instead of mean
calibration_samples.sort_by(|a, b| a.partial_cmp(b).unwrap());
let noise_floor = calibration_samples[calibration_samples.len() / 2];

// Apply margin
let threshold = noise_floor + margin_db; // e.g., 20dB above noise
```

### Configurable Margin

```
--vad-margin-db 20  # Default: 20dB above noise floor
```

| Margin | Behavior |
|--------|----------|
| 10dB | Sensitive — catches whispers, may false-trigger on ambient |
| 15dB | Balanced for quiet rooms |
| 20dB | Conservative — good for speaker+mic setups |
| 30dB | Very conservative — requires loud/close speech |

### Log Output

```
Pipeline adaptive VAD calibrated: noise_floor=-27.3 dB (median, mean=-25.1), threshold=-7.3 dB (margin=+20 dB)
```

The mean vs median gap indicates spike presence. Large gap (>3dB) = noisy calibration period.

## Calibration Period

- Skip VAD during calibration (first ~2 seconds)
- 80 frames at 25ms/frame = 2 seconds
- User should remain silent during this period
- If impossible, increase frame count and use higher percentile (e.g., 25th percentile instead of median)

## Guard Period After TTS

Even with good VAD, speaker output near the mic causes false triggers. Add a guard period after TTS playback finishes:

```rust
// After ring buffer drain
tokio::time::sleep(Duration::from_millis(800)).await;
ai_speaking.store(false, Ordering::Relaxed);
```

This 800ms silence absorbs room reverberation before VAD resumes.
