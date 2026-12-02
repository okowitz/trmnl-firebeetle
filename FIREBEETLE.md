# TRMNL firmware on a FireBeetle 2 ESP32-E + Waveshare 7.5" e-paper

A local adaptation of the [TRMNL firmware](https://github.com/usetrmnl/trmnl-firmware)
(GPL-3.0, upstream commit `c143a16`, branch `main`) for Jason's existing
weather-display hardware: a DFRobot FireBeetle 2 ESP32-E (original ESP32)
driving a Waveshare 7.5" e-paper v2 panel (800x480, black/white) through a
DESPI-C02 adapter. The same hardware currently runs
[lmarzen/esp32-weather-epd](https://github.com/lmarzen/esp32-weather-epd).

Upstream files are unchanged except for the three edits below. This repo has
no remote configured; it is a local fork, not pushed anywhere.

## What changed vs upstream

| File | Change |
|---|---|
| `src/board_config.cpp` | New `"firebeetle_epd"` row in `device_list[]` (after the `"waveshare"` row) with Jason's exact pins. |
| `platformio.ini` | New `[env:firebeetle_epd]` env (after `[env:waveshare-esp32-driver]`), board `dfrobot_firebeetle2_esp32e`, `-D BOARD_FIREBEETLE_EPD`. |
| `include/config.h` | New `#elif defined(BOARD_FIREBEETLE_EPD)` branch: `PIN_INTERRUPT 33`, `DEVICE_MODEL "firebeetle_epd"`. No `FAKE_BATTERY_VOLTAGE` — the real battery ADC is read (see below). |

## Wiring (his existing weather-display wiring — no panel rewiring)

| Signal | GPIO | Notes |
|---|---|---|
| EPD SCK | 18 | VSPI default |
| EPD MOSI | 23 | VSPI default |
| EPD CS | 13 | JTAG TCK; fine when not debugging |
| EPD RST | 21 | |
| EPD DC | 22 | |
| EPD BUSY | 14 | JTAG TMS; fine when not debugging |
| EPD PWR | 26 | driven HIGH at init, LOW after refresh |
| Battery ADC | A2 = GPIO34 | FireBeetle 1M+1M divider; TRMNL's `adc_battery.cpp` already multiplies by 2, so the reading should be correct |
| BME280 (SDA 17 / SCL 16, PWR 4) | — | Unused under TRMNL (weather comes from the server). It can stay physically connected. |
| Wake button | GPIO33 | **Must be added** — see below |

DESPI-C02 RESE switch stays at 0.47 (hardware setting, unaffected by firmware).

## One wiring change required: a button (or pull-up) on GPIO33

TRMNL arms the interrupt pin as a deep-sleep wake source on LOW and reads it
as plain `INPUT` with **no internal pull-up**. GPIO33 is broken out on the
FireBeetle but nothing is connected to it today, so it would float and can
wake the device spuriously and drain the battery. Add a momentary button
GPIO33 -> GND (gives button wake/refresh, TRMNL's normal interaction), or at
minimum a 10k pull-up to 3.3V if no button is wanted. Timer wake works
regardless.

## Build and flash

```sh
pio run -e firebeetle_epd
pio run -e firebeetle_epd -t upload
```

## BYOS vs TRMNL cloud

The device sends its model name (`"firebeetle_epd"`) to the server, which
also selects the hardware row. **BYOS (self-hosted server) works regardless**,
since your server decides what to send. TRMNL's cloud only knows its own
models, so `"firebeetle_epd"` may be rejected or get a wrong-size image on
the cloud path — unverified. Fallback for cloud use: keep model `"waveshare"`
(same 800x480 panel) and edit the stock row locally — a local-only fork, not
upstreamable.

No monthly fee is required either way: TRMNL+ ($5/month/device) is optional
(faster refresh only), and the BYOD cloud license is a one-time $50/device.
BYOS is $0.

## Unverified

- **Not built yet.** Compile is unverified (no PlatformIO toolchain was
  installed when this fork was created).
- **Board definition in TRMNL's pinned platform.** The env uses
  `board = dfrobot_firebeetle2_esp32e` with `espressif32@6.12.0`; the board
  def is known to exist in 6.13.0 (weather project) but not confirmed in
  6.12.0. Fallback: `board = esp32dev`.
- **Panel revision.** Runtime revision detection should pick the right
  variant for his panel; not verified on his exact unit.
- **SPI speed / PWR handling.** TRMNL drives the panel at 8 MHz; assumed
  compatible with the DESPI-C02, not hardware-verified.
