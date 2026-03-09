# Raspberry Pi 3B + USB Audio Devices

Troubleshooting USB audio on Raspberry Pi 3B with XVF3800 mic array and JieLi BR21 USB amp.

## XVF3800 USB Disconnect Loop (error -71)

**Symptom**: dmesg shows XVF3800 repeatedly enumerating → recognized as HID → disconnect → repeat. `error -71`, eventually `unable to enumerate USB device`.

**Root Cause**: Pi 3B's `dwc_otg` USB controller can't handle XVF3800's multi-phase initialization (DFU → Audio mode) at High Speed (480Mbps).

**Failed Attempts**:
- `max_usb_current=1` (boost to 1.2A)
- Unplug other USB devices
- Try different USB ports
- `usbcore.autosuspend=-1`
- `dwc_otg.fiq_fsm_enable=0`

**Solution**: Force USB Full Speed (12Mbps):
```
# /boot/firmware/cmdline.txt — append:
usbcore.autosuspend=-1 dwc_otg.fiq_fsm_enable=0 dwc_otg.speed=1
```

**Trade-off**: All USB devices limited to 12Mbps. Ethernet (also on USB hub) capped at ~10Mbps. Acceptable for voice pipeline (16kHz stereo = 64KB/s).

## XVF3800 Only Shows as HID, Not Audio

Same root cause as above — device disconnects before Audio interface binds. Same fix (`dwc_otg.speed=1`).

## XVF3800 Format Constraints

XVF3800 ONLY supports Stereo (2 channels). Mono recording fails:
```bash
arecord -c 1 ...  # ERROR: Channels count non available
arecord -c 2 -f S16_LE -r 16000 ...  # Works
```

Voice client must do stereo→mono conversion after capture.

## ALSA Config: cpal Ignores `defaults.pcm.card`

**Problem**: Setting `defaults.pcm.card 1` in `/etc/asound.conf` makes `arecord` use card 1, but cpal (Rust audio library) still picks card 0.

**Solution**: Use full device override:
```
pcm.!default {
    type asym
    playback.pcm "plughw:3,0"
    capture.pcm "hw:2,0"
}
ctl.!default {
    type hw
    card 2
}
```

This forces cpal's `default_host().default_input_device()` to use the correct card.

**Warning**: Card numbers change between boots! Check `arecord -l` / `aplay -l` after reboot.

## Writing asound.conf via Multi-Layer SSH

Shell escaping destroys ALSA config syntax (especially `!default`). Use base64:

```bash
CONF=$(cat << 'EOF' | base64
pcm.!default {
    type asym
    playback.pcm "plughw:3,0"
    capture.pcm "hw:2,0"
}
ctl.!default {
    type hw
    card 2
}
EOF
)
ssh host "echo $CONF | base64 -d | sudo tee /etc/asound.conf"
```

## USB Amp Noise Floor

JieLi BR21 USB amp has higher noise floor (~-27 dB) compared to Pi 3.5mm jack (~-46 dB). When using adaptive VAD, increase the margin accordingly (e.g., 20dB instead of 15dB).

## Bookworm WiFi: NetworkManager, Not wpa_supplicant

Raspberry Pi OS Bookworm replaced wpa_supplicant with NetworkManager.

- `wpa_supplicant.conf` on boot partition **no longer works**
- Must boot with Ethernet, SSH in, then configure:
```bash
sudo nmcli radio wifi on
sudo nmcli dev wifi connect "YOUR_SSID" password "YOUR_PASSWORD"
```

## Bookworm: No Default User

Bookworm removed the default `pi` user. Create one at image time:

```bash
# Create userconf.txt on boot partition
echo "username:$(openssl passwd -6 'yourpassword')" > /boot/firmware/userconf.txt
```
