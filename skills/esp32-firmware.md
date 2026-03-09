# ESP32 Firmware Development (no_std Rust)

Patterns and gotchas from building multi-board ESP32 firmware with esp-hal 1.0.

## Multi-Board Architecture

Support multiple boards via Cargo features:

```toml
[features]
default = ["board-xmini-c3"]
board-xmini-c3 = ["chip-c3"]    # ESP32-C3, RISC-V, ES8311 codec
board-esp32s3-dev = ["chip-s3"]  # ESP32-S3, Xtensa, INMP441+MAX98357
board-esp32-dev = ["chip-s3"]    # ESP32 WROOM-32E, Xtensa, WiFi only
```

### RISC-V vs Xtensa Gotchas
- `esp_rtos::start()` on RISC-V needs extra `SoftwareInterrupt<0>` argument
- `-nostartfiles` linker flag: only valid for Xtensa (put in target-specific rustflags, not global)
- `esp-println` needs explicit `uart` feature
- `.cargo/config.toml` must NOT set `[build] target` — pass `--target` explicitly per board

## I2S DMA Circular Buffer (Critical)

The most time-consuming debugging in the entire project.

### The Buzzing Problem

**Symptom**: Audio playback has constant buzzing/artifacts.

**Root Cause**: DMA chunk_size MUST match your push/pop size.

`push_with()` marks the current descriptor as `Owner::Dma` and advances to the next descriptor — even for partial fills. If chunk=4092 but you push 960 bytes, DMA replays 4092 bytes: 960 new + 3132 stale data = buzzing.

**Solution**:
```rust
// Use chunk_size macro, NOT the default
dma_circular_buffers_chunk_size!(4800, 4800, 960);
// 5 descriptors x 960 bytes each, perfectly aligned with push size
```

### DMA Restart Pattern

`DmaError::Late` is PERMANENT in sync API — all descriptors become CPU-owned, DMA is starved. No recovery without recreating the transfer.

```rust
// Double-loop structure
loop {  // outer: recreate transfer
    let transfer = i2s_rx.read_dma_circular(&mut rx_buffer);
    loop {  // inner: normal operation
        match transfer.pop(&mut buf) {
            Ok(n) => { /* process */ }
            Err(DmaError::Late) => break,  // break inner → recreate
        }
    }
    // transfer dropped here, then recreated
}
```

### Key Rules
- Pop buffer MUST be >= DMA buffer size (pop internally accumulates all descriptors)
- `fill_for_tx()` sets available=0; first push only possible after DMA consumes first descriptor (~20ms)
- `available()` returns pushable bytes; check BEFORE push to avoid Overflow

## ESP32-C3 GPIO11 (VDD_SPI) Direct Register Access

GPIO11 is not exposed in esp-hal 1.0 Peripherals struct, but needed for PA control on some boards.

```rust
unsafe {
    // IO_MUX: set MCU_SEL=1 (GPIO function)
    let io_mux = 0x6000_9000 as *mut u32;
    let pin_reg = io_mux.add(11);  // pin 11
    let val = pin_reg.read_volatile();
    pin_reg.write_volatile((val & !(0x7 << 12)) | (1 << 12));

    // GPIO_ENABLE: enable output
    let gpio_enable = 0x6000_4020 as *mut u32;
    gpio_enable.write_volatile(1 << 11);

    // GPIO_OUT: set high
    let gpio_out = 0x6000_4008 as *mut u32;
    gpio_out.write_volatile(1 << 11);
}
```

## esp-hal 1.0 API Quick Reference

| Old API | New API (1.0) |
|---------|---------------|
| `esp-wifi` | `esp-radio` 0.17.0 |
| `esp-hal-embassy` | `esp-rtos` 0.2.0 |
| `#[esp_hal::entry]` | `#[esp_hal::main]` |
| `Output::new(pin, Level::Low)` | `Output::new(pin, Level::Low, OutputConfig::default())` |
| `Delay::delay_millis()` | `Instant::now() + Duration` |
| `Configuration::Client(...)` | `ModeConfig::Client(client_config)` |
| `esp_println` feature `log` | `log-04` |
| `esp_alloc::heap_allocator!(N)` | `esp_alloc::heap_allocator!(size: N)` |
| `Flex::is_low()` returns `Result` | Returns `bool` directly |

## Wokwi Simulation

- Virtual network: `10.13.37.0/24` — NO external host access
- I2S audio: NOT supported
- Bluetooth: NOT supported
- Pin naming: use `3V3.1` not `3V3`, `5V` not `VIN`, `4` not `D4`
- Serial monitor: connect `["esp:TX", "$serialMonitor:RX", "", []]`
