# Audio Echo Loop Prevention

How to prevent TTS playback from being picked up by the microphone and triggering an infinite self-conversation loop.

## The Problem

In a voice assistant with speaker + microphone in close proximity:
1. AI generates TTS audio → plays through speaker
2. Microphone picks up the speaker output
3. VAD detects "speech" → sends to STT
4. STT transcribes the AI's own speech
5. Transcript sent to LLM → generates new response
6. Goto 1 (infinite loop)

**Log pattern**: gen=1 "response" → gen=2 "echo of response" → gen=3 "echo of echo" → ...

## Root Cause: Premature State Clear

The `ai_speaking` flag (AtomicBool) was cleared when TTS data finished being sent to the ring buffer. But the cpal audio callback thread was still playing audio FROM the ring buffer. During this gap, VAD resumed and picked up the speaker output.

```
Timeline:
  TTS data → ring buffer → [ai_speaking = false] → cpal still playing → mic picks up → VAD triggers
                                                     ^^^^^^^^^^^^^^^^
                                                     This gap is the problem
```

## Solution: Three-Part Fix

### 1. Wait for Ring Buffer Drain

Don't clear `ai_speaking` until the ring buffer is actually empty (cpal has played everything):

```rust
if chunk.is_final {
    let ring_clone = ring.clone();
    let ai_speaking_clone = ai_speaking.clone();
    tokio::spawn(async move {
        // Wait for ring buffer to drain
        loop {
            let len = ring_clone.lock().unwrap().len();
            if len < 1024 { break; }
            tokio::time::sleep(Duration::from_millis(100)).await;
        }
        // Guard period: let sound dissipate from speakers + room
        tokio::time::sleep(Duration::from_millis(800)).await;
        ai_speaking_clone.store(false, Ordering::Relaxed);
    });
}
```

### 2. Proper is_final Signaling

The TTS processing function must send an `is_final` marker to the playback loop:

```rust
// After all TTS chunks are sent to playback
let _ = tx.send(PlaybackChunk {
    generation,
    samples: vec![],
    sample_rate: 48_000,
    is_final: true,
}).await;
```

### 3. Return Value Coordination

The inference loop must know whether playback will handle the state clear:

```rust
// process_utterance returns Ok(true) if playback loop will clear ai_speaking
// Returns Ok(false) if caller should clear it (no playback, empty transcript, etc.)
match process_utterance(...).await {
    Ok(true) => { /* playback loop handles ai_speaking */ }
    Ok(false) => { ai_speaking.store(false, ...); }
    Err(_) => { ai_speaking.store(false, ...); }
}
```

## State Machine

```
ai_speaking = true   → Set by inference loop BEFORE processing
ai_speaking = false  → Set by playback loop AFTER ring drain + guard
VAD behavior         → Skip all frames while ai_speaking = true
```

## Guard Period Tuning

| Environment | Recommended Guard |
|-------------|------------------|
| Headphones / isolated | 200ms |
| Small speaker, 30cm from mic | 500ms |
| Loud speaker, shared space | 800ms+ |
| Very loud / reverberant room | 1500ms+ |

The guard period accounts for:
- Sound travel time (speaker → mic)
- Room reverberation decay
- Speaker amplifier tail

## Additional Measures

- **Adaptive VAD calibration**: Measure noise floor at startup using median (not mean) to be robust against transient spikes
- **Configurable VAD margin**: `--vad-margin-db 20` means speech must be 20dB above noise floor (higher = less sensitive to echo)
- **USB digital amp**: JieLi BR21 has higher noise floor (~-27 dB) than Pi 3.5mm jack (~-46 dB). Account for this in threshold setting.
