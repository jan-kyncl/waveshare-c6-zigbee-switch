# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Flash

```bash
# Compile and flash
pio run -t upload

# Monitor serial output
pio device monitor

# Compile only
pio run

# If PlatformIO Python deps fail, use directly:
esptool.py --chip esp32c6 --port /dev/cu.usbmodem2101 --baud 921600 write_flash -z 0x0000 .pio/build/esp32c6/firmware.bin
```

**Flashing notes:**
- ESP32-C6 native USB CDC changes port on every reset — check `/dev/cu.usbmodem*` after reconnect
- If "chip stopped responding": hold BOOT button while plugging USB, then flash
- Current port: `/dev/cu.usbmodem2101`

## Project

PlatformIO Arduino project for Waveshare ESP32-C6-Touch-AMOLED-1.8. Graphical touchscreen Zigbee switch: touch ZAP/VYP buttons → sends Zigbee On/Off commands + audio beep feedback.

## Critical Build Flags

`-DZIGBEE_MODE_ZCZR` in `build_flags` is **mandatory** — `board_build.zigbee_mode` does NOT work and causes linker errors (`esp_zb_*` undefined). Partition table `zigbee_zczr.csv` is required for Zigbee NVS.

## Hardware Init Order (must not change)

1. `Wire.begin(8, 7)` — I2C
2. XCA9554 init — set pin4+5 HIGH to power on display (**must be first**)
3. Display `gfx->begin()`
4. `i2s_channel_enable()` — start I2S so MCLK is running
5. `es8311_init()` — ES8311 needs MCLK present during init
6. XCA9554 pin7 HIGH — enable audio PA

## ES8311 Register Traps

These registers have non-obvious defaults that cause silent audio:

| Register | Wrong value | Correct | Effect |
|----------|-------------|---------|--------|
| REG00 | skip | `0x80` | power-on command — required after reset |
| REG12 | skip | `0x00` | DAC power-up — required |
| REG31 | `0x60` | `0x00` | `0x60` = MUTE, `0x00` = unmuted |
| REG32 | `0x00` | `0xFF` | `0x00` = silence, `0xFF` = max volume |
| REG08 | skip | `0xFF` | LRCK low divider — wrong sample rate without it |

Reset sequence: `REG00 = 0x1F → 0x00 → 0x80` (the 0x80 step is mandatory).

## Display

`setBrightness()` exists only on `Arduino_SH8601*`, not on `Arduino_GFX*` base class. Keep both pointers: `gfx_sh` (typed) and `gfx` (base for drawing).

## Touch (FT3168)

Always guard with `if (digitalRead(TP_INT) == HIGH) return false` before any I2C read — chip NACKs when idle and causes I2C spam.

## Zigbee Status

Device pairs as "Waveshare C6-Touch-Button" (ZigbeeSwitch endpoint 1). Check `Zigbee.connected()` in loop — UI updates automatically. Not yet paired with coordinator (next step: ZHA or Z2M pairing mode).
