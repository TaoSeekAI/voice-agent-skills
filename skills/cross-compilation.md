# Rust Cross-Compilation for ARM and x86

Lessons from cross-compiling a LiveKit voice client for Raspberry Pi (aarch64) and cloud servers (x86_64).

## webrtc-sys + GCC Version Matrix

The `livekit` crate depends on `webrtc-sys`, which has strict compiler requirements:

| GCC Version | Issue | Fix |
|-------------|-------|-----|
| GCC 9 | `aws-lc-sys` memcmp bug detection | Upgrade to GCC 10+ |
| GCC 10 | `-std=c++20` not recognized | Use GCC 12 (or `-std=c++2a`) |
| GCC 12 | `-Wno-changes-meaning` not recognized | g++ wrapper with `-fpermissive` |
| GCC 14+ | Works natively | No wrapper needed |

### The GCC 12 Wrapper Trick

webrtc-sys passes `-Wno-changes-meaning` (GCC 14+ only). Create a wrapper:

```dockerfile
RUN mv /usr/bin/aarch64-linux-gnu-g++-12 /usr/bin/aarch64-linux-gnu-g++-12-real && \
    printf '#!/bin/sh\nexec /usr/bin/aarch64-linux-gnu-g++-12-real -fpermissive "$@"\n' \
    > /usr/bin/aarch64-linux-gnu-g++-12 && chmod +x /usr/bin/aarch64-linux-gnu-g++-12
```

## cross-rs Common Issues

### aws-lc-sys memcmp Bug (GCC 9)

**Symptom**: `### COMPILER BUG DETECTED ### Your compiler (cc) is not supported due to a memcmp related bug`

**Solution** (Cross.toml):
```toml
[target.x86_64-unknown-linux-gnu]
pre-build = [
    "apt-get update && apt-get -y install gcc-10 g++-10 && update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-10 60 && update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-10 60"
]
```

### BuildKit Incompatibility

**Symptom**: `call to docker failed ... is buildx available?`

**Solution**: `CROSS_CONTAINER_ENGINE_NO_BUILDKIT=1 cross build ...`

### Rustc Version Too Old

**Symptom**: `requires rustc 1.91.1` but cross container has older version.

**Solution**: Add `rust-toolchain.toml` to project root:
```toml
[toolchain]
channel = "1.93.1"
```

## ARM64 apt Packages Need ports.ubuntu.com

Ubuntu's `archive.ubuntu.com` only has amd64/i386. ARM64 packages live at `ports.ubuntu.com`.

```dockerfile
RUN printf 'deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports/ jammy main universe\n' \
    > /etc/apt/sources.list.d/arm64.list && \
    sed -i 's/^deb /deb [arch=amd64] /' /etc/apt/sources.list
```

## native-tls to rustls Migration

Cross-compiling `openssl-sys` requires matching cross-compiled `libssl-dev`. Easier to switch to `rustls`:

```toml
# Cargo.toml — replace all native-tls features
tokio-tungstenite = { version = "...", features = ["rustls-tls-native-roots"] }
reqwest = { version = "...", features = ["rustls-tls"] }
livekit = { version = "...", default-features = false, features = ["rustls-tls"] }
```

## macOS coreaudio-sys Bindgen Fix

**Symptom**: `AudioUnit/AudioUnit.h file not found` + bindgen pointer size assertion failure.

**Solution** (`.cargo/config.toml`):
```toml
[env]
BINDGEN_EXTRA_CLANG_ARGS = "--target=aarch64-apple-darwin -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk"
```

Note: If only CommandLineTools installed (no Xcode.app), use `/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk`.

## Working Dockerfile for aarch64 (Pi 3B)

Key ingredients:
- Ubuntu 22.04 base (not 20.04)
- `gcc-12-aarch64-linux-gnu` + `g++-12-aarch64-linux-gnu`
- `libstdc++-12-dev:arm64` (webrtc prebuilt libs need GCC 12+ symbols)
- `libasound2-dev:arm64` (ALSA for cpal)
- g++-12 wrapper injecting `-fpermissive`
- ARM64 packages from `ports.ubuntu.com`
