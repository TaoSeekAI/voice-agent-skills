# ESP32 WiFi Debugging

Hard-won lessons from debugging ESP32 WiFi with esp-hal 1.0 / esp-radio 0.17.

## Critical: CpuClock::max() is MANDATORY

**Symptom**: `controller.connect()` returns `Ok(())`, but `is_connected()` returns `Err(Disconnected)` forever. WiFi association never completes.

**Root Cause**: `esp_hal::Config::default()` gives 80MHz CPU clock. 80MHz is the absolute minimum threshold (below it, esp-radio panics), but it's NOT enough to run the WiFi protocol stack.

**Failed Attempts**:
- Disconnect/reconnect loops
- stop/start restart cycles
- Deep-diving ESP-IDF source code for `ESP_ERR_WIFI_CONN` error codes
- Spent hours on wrong path

**Solution**: One line fix.
```rust
let config = esp_hal::Config::default().with_cpu_clock(CpuClock::max());
// ESP32/S3: 240MHz, C3: 160MHz
```

**Evidence**: Every official esp-hal WiFi example uses `CpuClock::max()`, no exceptions.

**Lesson**: When a simple feature doesn't work on ESP32, check basic prerequisites first. Search the web before diving into source code.

---

## PowerSaveMode Must Be Disabled

**Symptom**: WiFi association times out, `is_connected()` always returns `Ok(false)`.

**Solution**: Call before `set_config()`:
```rust
controller.set_power_saving(PowerSaveMode::None).unwrap();
```

---

## AuthMethod Selection

**Problem**: Hardcoding `AuthMethod::Wpa2Personal` fails on WPA2/WPA3 mixed networks.

**Solution**: Use `AuthMethod::WpaWpa2Personal` for mixed networks. Note: esp-hal does NOT support WPA3-only networks (confirmed in GitHub issue #3246).

---

## esp-radio 0.17 API: Two Initialization Modes

### Embassy (async)
- `Config::Station(StationConfig)` via `ControllerConfig::default().with_initial_config()`
- Set during `esp_radio::wifi::new()`

### Blocking
- `esp_radio::wifi::new(&radio_init, peripherals.WIFI, Default::default())`
- Then: `set_config()` → `start()` → `connect()` → poll `is_connected()`
- Uses `ModeConfig::Client(ClientConfig)`, NOT `Config::Station(StationConfig)`

**Do not mix these two API styles** — they use different types.

---

## connect() is Non-Blocking

`connect()` returning `Ok(())` only means "connection request initiated." The actual WiFi association happens in a background RTOS task. You MUST poll `is_connected()` in a loop.

Error 12295 (`ESP_ERR_WIFI_CONN`): Calling `connect()` while in `Disconnected` state without first calling `disconnect()`.

---

## Verified Working WiFi Flow (blocking, esp-radio 0.17)

```rust
// 0. CPU clock — MUST be max!
let config = esp_hal::Config::default().with_cpu_clock(CpuClock::max());
let peripherals = esp_hal::init(config);

// 1. Init
let radio_init = esp_radio::init().expect("radio init");
let (mut controller, interfaces) =
    esp_radio::wifi::new(&radio_init, peripherals.WIFI, Default::default()).unwrap();

// 2. Power saving off
controller.set_power_saving(PowerSaveMode::None).unwrap();

// 3. Config
let client_config = ClientConfig::default()
    .with_ssid(SSID.try_into().unwrap())
    .with_password(PASSWORD.try_into().unwrap())
    .with_auth_method(AuthMethod::WpaWpa2Personal);
controller.set_config(&ModeConfig::Client(client_config)).unwrap();

// 4. Start
controller.start().unwrap();

// 5. Connect (non-blocking!)
controller.connect().unwrap();

// 6. Poll until connected
loop {
    if controller.is_connected() == Ok(true) { break; }
}
// 7. Then DHCP via smoltcp
```

---

## Misc Gotchas

| Issue | Fix |
|-------|-----|
| `ScanConfig` has no builder methods in 0.17.0 | Use `ScanConfig::default()` directly |
| `unresolved import esp_radio::wifi::scan::ScanConfig` | It's at `esp_radio::wifi::ScanConfig` (root, not submodule) |
| espflash `--monitor` fails in non-TTY | Use pyserial script with DTR/RTS toggle for reset |
| ESP32-C3 WiFi TX blocks RX at audio rates | Single-core limitation; use speaker-only mode or half-duplex |
