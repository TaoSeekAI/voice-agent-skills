# STT/LLM/TTS Audio Pipeline Patterns

Architecture patterns for building a voice assistant with separate STT, LLM, and TTS stages.

## Sample Rate Resampling Chain

Real-world audio passes through multiple sample rates:

```
Microphone (16kHz) → Resample → LiveKit (48kHz) → Resample → STT (16kHz)
                                                                    ↓
                                                               LLM (text)
                                                                    ↓
TTS (24kHz) → Resample → LiveKit (48kHz) → Resample → Speaker (48kHz)
```

Key rates:
- **Microphone input**: Typically 16kHz (ESP32, USB mic arrays)
- **LiveKit internal**: Always 48kHz (WebRTC standard)
- **STT (Whisper)**: Expects 16kHz
- **TTS output**: Varies (DashScope Qwen3-TTS: 24kHz)
- **Speaker output**: Device-dependent (USB amps typically 48kHz)

## Streaming vs Batch Mode

### Batch (Client-Side VAD)
```
Mic → VAD → Buffer utterance → STT → LLM → TTS → Speaker
```
- Client detects speech boundaries
- Sends complete utterance to STT
- Higher latency but simpler

### Streaming (Server-Side VAD)
```
Mic → Continuous stream → Server VAD → STT → LLM → TTS → Speaker
```
- Raw audio streamed to server
- Server handles turn detection
- Lower latency, more complex

**Recommendation**: Start with batch mode. Streaming adds complexity without proportional latency reduction (STT cold start dominates).

## Latency Breakdown (Real Measurements)

| Stage | Cold | Warm |
|-------|------|------|
| STT (Whisper) | 2800ms | 350-614ms |
| LLM+TTS TTFB | - | 750ms |
| Pipeline transport | - | 334ms |
| **Total (warm)** | - | **~1700ms** |

### STT Cold Start Mitigation
First STT request takes ~2.8s due to model loading. Send a dummy request at startup:
```
POST /v1/audio/transcriptions
Body: 0.1s of silence WAV
```

## reqwest + LiveKit Runtime Conflicts

**Problem**: Async `reqwest` multipart POST occasionally hangs when sharing tokio runtime with LiveKit.

**Solution**: Isolate HTTP calls in blocking threads:
```rust
tokio::task::spawn_blocking(|| {
    let client = reqwest::blocking::Client::new();
    client.post(url).multipart(form).send()
}).await?
```

Requires `reqwest` feature `"blocking"`.

## localhost IPv6 Trap

**Problem**: STT uploads to `localhost` timeout for ~5s before succeeding.

**Root Cause**: `localhost` resolves to IPv6 `::1` first. If server only listens on IPv4, reqwest waits for IPv6 timeout before falling back.

**Fix**: Always use `127.0.0.1` instead of `localhost`. Or configure reqwest:
```rust
reqwest::Client::builder()
    .local_address(Ipv4Addr::UNSPECIFIED.into())
    .build()
```

## NativeAudioSource Silent Frame Issue

LiveKit's `NativeAudioSource` continuously publishes frames even when idle (silence). Downstream subscribers receive a constant stream of zero-amplitude audio.

**Impact**: ESP32 devices think they're receiving TTS when it's just silence.

**Fix**: Check for non-zero samples before processing:
```rust
let has_audio = samples.iter().any(|s| s.abs() > 100);
if !has_audio { continue; } // Skip silent frames
```
