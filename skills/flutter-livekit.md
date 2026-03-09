# Flutter LiveKit Voice Client

Building a mobile voice assistant with Flutter and LiveKit SDK.

## Architecture

Flutter acts as a lightweight audio I/O endpoint. Heavy lifting (STT→LLM→TTS) happens server-side:

```
Flutter Phone ──mic audio──→ LiveKit Room ──→ voice-client (VAD→STT→LLM→TTS)
Flutter Phone ←─assistant_voice─← LiveKit Room ←── voice-client
```

## Token Flow

```dart
// 1. Fetch token from token server
final resp = await http.post(
  Uri.parse('http://<YOUR_SERVER_IP>:8090/api/token'),
  headers: {'Content-Type': 'application/json'},
  body: jsonEncode({'device_id': 'phone-${uuid}', 'room': 'iot-main'}),
);
final token = jsonDecode(resp.body)['token'];
final url = jsonDecode(resp.body)['url'];

// 2. Connect to LiveKit room
final room = Room(
  roomOptions: RoomOptions(
    adaptiveStream: true,
    dynacast: true,
    defaultAudioPublishOptions: AudioPublishOptions(
      dtx: false,  // CRITICAL: disable DTX for continuous audio
      name: 'mic_phone',
    ),
  ),
);
await room.connect(url, token);
```

## Critical: DTX Must Be False

LiveKit's Discontinuous Transmission (DTX) suppresses silence, which breaks server-side VAD. Always disable:

```dart
defaultAudioPublishOptions: AudioPublishOptions(dtx: false)
```

## Unique Identity Per Device

Each participant MUST have a unique identity. Duplicate identities disconnect the previous session:

```dart
final deviceId = 'phone-${Uuid().v4().substring(0, 8)}';
```

## PTT vs VAD Modes

### Push-to-Talk (PTT)
```dart
// Long press: enable mic
GestureDetector(
  onLongPressStart: (_) => room.localParticipant?.setMicrophoneEnabled(true),
  onLongPressEnd: (_) => room.localParticipant?.setMicrophoneEnabled(false),
)
```
Best for noisy environments. User explicitly controls when to speak.

### Voice Activity Detection (VAD)
```dart
// Toggle: mic always on, server detects speech
await room.localParticipant?.setMicrophoneEnabled(true);
// Server-side VAD handles speech boundary detection
```
Best for quiet environments. Hands-free operation.

## State Detection via Room Events

```dart
final listener = room.createListener()
  ..on<TrackSubscribedEvent>((event) {
    if (event.publication.name.contains('assistant')) {
      setState(() => state = VoiceState.speaking);
    }
  })
  ..on<ActiveSpeakersChangedEvent>((event) {
    final remoteActive = event.speakers.any((p) => p.identity != localId);
    if (remoteActive) setState(() => state = VoiceState.speaking);
    else setState(() => state = VoiceState.idle);
  });
```

## 3D Orb Animation

For a polished voice assistant UI, use `CustomPainter` with:

1. **Multi-layer radial gradients** — base sphere + highlight + rim light + specular dot
2. **Gyroscope parallax** (`sensors_plus`) — highlight follows device tilt
3. **State-driven animations**:
   - Idle: slow breathe (scale 0.93↔1.0 over 3s)
   - Listening: expanded pulse (1.08) + ripple rings
   - Thinking: shrunk (0.85) + rotating particle ring
   - Speaking: rhythmic bounce (0.95↔1.05 at 2Hz)
4. **Color transitions**: smooth interpolation between state color palettes

## Audio Publish Options

```dart
await room.localParticipant?.setMicrophoneEnabled(
  true,
  audioCaptureOptions: AudioCaptureOptions(
    echoCancellation: true,
    noiseSuppression: true,
    autoGainControl: true,
  ),
);
```

These WebRTC audio processing features help reduce echo from phone speakers.

## Deprecation Notes (Flutter 3.9+)

- `Color.withOpacity()` → use `Color.withValues(alpha: x)` (non-breaking, just warnings)
- `Room(..., roomOptions:)` in constructor, not in `connect()` call
