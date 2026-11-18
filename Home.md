Welcome to the uniden-connect wiki!

# Uniden Connect: Technical Reference and Operating Manual

| | |
|---|---|
| **Product** | Uniden Connect: network touchscreen remote and audio receiver for the Uniden SDS200 |
| **Target hardware** | Freenove ESP32-S3 3.5" Display, FNK0104N (ESP32-S3-WROOM-1 N8R8) |
| **Firmware baseline** | `main` branch, commit `c98bf48` (2026-11-18) |
| **Repository** | https://github.com/SorcerTek/uniden-connect |
| **Document status** | Released. Describes the firmware exactly as it is at the baseline commit above. |

---

## Contents

1. [Scope](#1-scope)
2. [System overview](#2-system-overview)
3. [Hardware](#3-hardware)
4. [Firmware architecture](#4-firmware-architecture)
5. [External interfaces](#5-external-interfaces)
6. [Configuration](#6-configuration)
7. [Build and flash procedure](#7-build-and-flash-procedure)
8. [Commissioning (first start)](#8-commissioning-first-start)
9. [Operation](#9-operation)
10. [Data storage](#10-data-storage)
11. [Maintenance](#11-maintenance)
12. [Troubleshooting](#12-troubleshooting)
13. [Known limitations](#13-known-limitations)
14. [References](#14-references)

---

## 1. Scope

This document is the technical reference for the Uniden Connect firmware. It covers:

- the hardware it runs on and the pin assignments it uses
- how the firmware is organised
- its interfaces to the scanner
- the compile-time and run-time configuration
- the procedure for building, flashing and commissioning the device
- operating instructions
- troubleshooting

### 1.1 Functional summary

| ID | Function |
|---|---|
| F1 | Displays the scanner's live status: system, department, channel / talkgroup, frequency, TGID, modulation, service type, site, RSSI, signal level and hold state. |
| F2 | Sends SDS200 front-panel key presses (short and long press) from a touch keypad. |
| F3 | Receives the scanner's RTSP audio stream over Wi-Fi and plays it on the board's speaker, with local volume and mute. |
| F4 | One-touch NOAA weather mode (WX) and a return-to-scan control (SCAN). |
| F5 | Detects the NOAA 1050 Hz warning tone (or the scanner's own weather-alert state) and raises an on-screen and audible weather alert. |
| F6 | Detects calls, logs them to microSD (CSV), records them as WAV files (switchable), and keeps a replayable list of the 20 most recent calls. |
| F7 | Six favourites that hold the scanner on a saved department or system. |
| F8 | On-screen Wi-Fi, scanner-IP and update-password setup, stored in non-volatile memory. |
| F9 | Wireless (OTA) firmware updates. |
| F10 | Software power control from the BOOT button (deep-sleep power off, restart), with a clean audio-session teardown. |
| F11 | Network time clock, idle screen dimming, battery level indication, selectable key-backlight colour, boot logo and boot animation. |

---

## 2. System overview

```mermaid
flowchart LR
    subgraph LAN["Local network (2.4 GHz Wi-Fi to the board)"]
        SDS["Uniden SDS200<br/>192.168.1.2 (default)"]
        NTP["Internet NTP<br/>pool.ntp.org / time.nist.gov"]
        PC["Development computer<br/>PlatformIO"]
    end
    subgraph DEV["Uniden Connect (FNK0104N)"]
        CTRL["Control client<br/>UDP 50536"]
        RTSP["RTSP / RTP client<br/>TCP 554, UDP 5004"]
        AUD["Audio out<br/>ES8311 + amplifier"]
        CALLS["Call detector<br/>log / WAV / 1050 Hz"]
        UI["Touch UI<br/>ST77922 480x320"]
        SD[("microSD<br/>FAT32")]
        NVS[("NVS flash<br/>settings")]
    end
    SDS <-- "GSI / KEY / JPM / HLD / MSM / MDL" --> CTRL
    SDS -- "RTSP control + RTP PCMU 8 kHz" --> RTSP
    RTSP --> AUD
    RTSP --> CALLS
    CALLS --> SD
    CTRL --> UI
    UI --> NVS
    NTP --> UI
    PC -- "USB-C or OTA (espota)" --> DEV
```

The device is a network client only. It never connects to the scanner over USB, and it needs no software on the scanner other than the SDS200's built-in network services.

---

## 3. Hardware

### 3.1 Platform

| Item | Specification |
|---|---|
| Module | ESP32-S3-WROOM-1 N8R8: dual-core Xtensa LX7, 8 MB QIO flash, 8 MB octal (OPI) PSRAM |
| Display | 3.5" IPS, Sitronix ST77922 controller, 320 x 480 native (used 480 x 320 landscape), 4-lane QSPI |
| Touch | Capacitive, built into the ST77922, I2C address 0x55 |
| Audio | Everest ES8311 codec (I2C 0x18) over I2S, onboard speaker amplifier |
| Storage | microSD slot (SDMMC) |
| USB | Native ESP32-S3 USB (USB-CDC serial, VID:PID 303a:1001) on USB-C |
| Power | Single-cell LiPo with onboard charger. Battery voltage is sensed on an ADC pin. |

### 3.2 Pin assignments (as used by the firmware)

| Function | Signal | GPIO |
|---|---|---|
| LCD (QSPI) | CS / SCK / D0 / D1 / D2 / D3 | 10 / 12 / 11 / 13 / 14 / 9 |
| LCD backlight | BL (active high, PWM) | 41 |
| I2C bus (touch + codec) | SDA / SCL | 38 / 39 |
| Touch | RST / INT | 48 / 47 |
| I2S (codec) | MCLK / BCLK / WS / DOUT | 17 / 18 / 21 / 15 |
| Speaker amplifier | Enable (active low) | 1 |
| microSD (SDMMC) | CLK / CMD / D0 / D1 / D2 / D3 | 5 / 4 / 6 / 7 / 2 / 3 |
| BOOT button | Input, power menu and wake | 0 |
| Battery sense | ADC, divider ratio 2.0 | 8 |

The ST77922 has no reset line. It only accepts full-width window writes reliably, so the driver always transfers complete 320-pixel rows. The panel is fully reset only by removing power.

---

## 4. Firmware architecture

### 4.1 Toolchain

| Item | Value |
|---|---|
| Build system | PlatformIO |
| Platform | `espressif32@6.9.0` (Arduino-ESP32 core) |
| Board definition | `esp32-s3-devkitc-1`, overridden for N8R8: `memory_type = qio_opi`, `flash_mode = qio`, `psram_type = opi`, 8 MB, `default_8MB.csv` partitions |
| Graphics library | `lovyan03/LovyanGFX@1.1.16` (off-screen sprite only; panel I/O is done by the project's own driver) |
| Build flags | `-DBOARD_HAS_PSRAM`, `-DCORE_DEBUG_LEVEL=2`, `-DARDUINO_USB_CDC_ON_BOOT=1` |
| Embedded assets | `data/boot_logo.jpg`, `data/boot_anim.bin` (via `board_build.embed_files`) |
| Environments | `fnk0104n` (USB upload, 921600 baud), `fnk0104n_ota` (espota to `uniden-connect.local`) |

### 4.2 Source modules

| Module | Responsibility |
|---|---|
| `src/main.cpp` | Start-up sequence and main loop. |
| `src/display_st77922.*` | ST77922 QSPI panel driver: init, PWM brightness, sleep, full-frame push in horizontal bands. |
| `src/touch_st77922.*` | Touch controller driver (I2C 0x55, 16-bit registers). |
| `src/ui.*` | All screens and widgets, touch handling, on-screen keyboard, boot animation, dimming, weather-alert banner, serial debug hooks. |
| `src/sds200.*` | SDS200 control client: UDP command transport, GSI XML reassembly and parsing, key, weather, hold and reboot commands. |
| `src/rtsp_audio.*` | RTSP/RTP client: session set-up, keep-alive, RTP depacketising, G.711 / L16 decoding, retry back-off, lock-out detection, clean teardown. |
| `src/audio_out.*` | ES8311 codec and amplifier control, I2S output, PSRAM jitter buffer, resampling to 16 kHz, volume, mute, beep. |
| `src/calls.*` | Call detection, SD card mount, CSV log, WAV recorder, recent-call list, replay, 1050 Hz Goertzel detector. |
| `src/settings.*` | Persistent settings in NVS (namespace `uconnect`), with a delayed write. |
| `src/ota.*` | ArduinoOTA service (enabled only when an update password is set). |
| `src/power.*` | BOOT button handling, clean shutdown, deep sleep with EXT0 wake on GPIO 0, GPIO hold release on wake. |
| `src/battery.*` | Smoothed battery voltage and percentage, sampled once per second. |
| `include/config.h` | Compile-time parameters and pin map (see section 6.1). |
| `include/secrets.example.h` | Template for optional first-boot credentials. |
| `tools/make_boot_assets.sh` | Regenerates the embedded boot logo and animation from the GIF / JPEG in the project root. |

### 4.3 Run-time tasks

| Task | Core | Priority | Stack | Function |
|---|---|---|---|---|
| Arduino `loop()` | 1 | default | default | SDS200 polling, battery, settings save, OTA, UI and touch |
| `rtsp` | 0 | 10 | 8 KB | RTSP session and RTP receive |
| `audio` | 0 | 20 | 4 KB | Jitter buffer, resampling, I2S output |
| `calls` | 1 | 1 | 8 KB | 50 ms block analysis, logging, WAV writing, replay |

The UI draws into a full-screen 16-bit sprite held in PSRAM and pushes the whole frame to the panel. It redraws only when its state changes.

### 4.4 Start-up sequence

1. Release the GPIO holds left from deep sleep and report the wake cause.
2. Load the settings from NVS. Initialise the display, apply the saved brightness, and show the boot logo.
3. Start I2C, the touch controller, the audio codec (with the saved volume and mute), the battery monitor, and the call subsystem (SD mount).
4. Set Wi-Fi to station mode with power save off, set the hostname `uniden-connect`, and configure the NTP time zone.
5. Start the RTSP task. It waits for Wi-Fi on its own.
6. If no Wi-Fi network is saved, open the setup screen and stop here.
7. Otherwise, connect to Wi-Fi and loop the boot animation. The status line shows the current step. The animation ends when the scanner answers (minimum 3 s) or after a 25 s time-out, whichever comes first.
8. Enter the main loop.

---

## 5. External interfaces

### 5.1 SDS200 control: UDP 50536

- **Transport:** UDP to the scanner's port 50536. There is no header, there is one ASCII command per datagram, and each command ends with `\r`.
- **Polling:** `GSI` is polled every 400 ms (`STATUS_POLL_MS`). `MDL` is sent until the model is known.
- **Reassembly:** a GSI reply can span several datagrams. Each fragment starts with `GSI,<XML>,`. The reply is complete when the `Footer` carries `EOT="1"` or `</ScannerInfo>` arrives. A partial reply is parsed after 1.5 s.
- **Online state:** the scanner is shown as online on any reply. It is shown as offline after 3 s without a reply.

| Command | Purpose in this firmware |
|---|---|
| `GSI` | Status poll (XML) |
| `MDL` | Model name |
| `KEY,<code>,<P\|L>` | Key press (`P`) or long press (`L`) |
| `JPM,WX_MODE,NORMAL` | Enter weather mode (WX) |
| `JPM,SCN_MODE,0` | Return to scan mode (SCAN). This also releases holds. |
| `HLD,DEPT,<index>,0` / `HLD,SYS,<index>,0` | Hold on a favourite department or system |
| `MSM,5` | Reboot the scanner (5 s in mass-storage mode, then restart) |

Error replies to `JPM` and `HLD` are shown to the user as a short on-screen message.

**Key codes used:**

| Keys | Codes |
|---|---|
| Digits, `.`, E/YES | `0`–`9`, `.`, `E` |
| SYSTEM, DEPT, CHAN | `A`, `B`, `C` |
| Scroll knob (`<`, PUSH, `>`) | `<`, `^`, `>` |
| MENU, FUNC, AVOID | `M`, `F`, `L` |
| ZIP, RANGE, REPLAY | `Z`, `R`, `Y` |

### 5.2 SDS200 audio: RTSP / RTP

| Item | Value |
|---|---|
| Server | SDS200 built-in "Scanner Audio Server", TCP 554 |
| URL | `rtsp://<scanner-ip>/au:scanner.au` |
| Sequence | `OPTIONS` → `DESCRIBE` (SDP) → `SETUP` (RTP/AVP unicast, client ports 5004-5005) → `PLAY` |
| Aggregate URL | `PLAY`, keep-alive `OPTIONS` and `TEARDOWN` use the `Content-Base` URL exactly as the server returns it (`rtsp://<ip>/au:scanner.au/`). Any other form returns 400. |
| Payload | Observed: PCMU (G.711 µ-law), payload type 0, 8 kHz mono. The client also decodes PCMA and L16. |
| Keep-alive | `OPTIONS` at half the session time-out |
| Failure handling | Retries with exponential back-off from 3 s up to 60 s. The session is dropped after 120 s without RTP or when the TCP connection closes. |
| Single listener | The SDS200 serves one listener. A session that is not torn down holds the stream until the scanner restarts. If the scanner keeps refusing the board for more than 30 s, the UI shows **AUDIO STUCK: REBOOT SCANNER**. |
| Clean shutdown | Power off, restart and OTA updates all send `TEARDOWN` first. |

The received SDP is printed on the serial console for diagnostics.

### 5.3 Other network services

| Service | Detail |
|---|---|
| NTP | `pool.ntp.org`, `time.nist.gov`. Time zone `CST6CDT,M3.2.0,M11.1.0`. |
| OTA | ArduinoOTA (espota), host `uniden-connect.local`, password-protected |

---

## 6. Configuration

### 6.1 Compile-time parameters (`include/config.h`)

| Parameter | Default | Description |
|---|---|---|
| `SCANNER_IP` | `"192.168.1.2"` | Default scanner address. It can be overridden on the device. |
| `SCANNER_CTRL_PORT` | 50536 | SDS200 control port |
| `SCANNER_RTSP_PORT` / `SCANNER_RTSP_PATH` | 554 / `"/au:scanner.au"` | Audio stream |
| `SCANNER_REBOOT_MSM_S` | 5 | Seconds argument for `MSM` (reboot) |
| `STATUS_POLL_MS` | 400 | GSI poll interval |
| `RTP_LOCAL_PORT` | 5004 | Local RTP port |
| `AUDIO_OUT_RATE` | 16000 | Speaker sample rate |
| `AUDIO_PREBUFFER_MS` | 250 | Jitter-buffer pre-fill. Raise it if the audio is choppy. |
| `SPEAKER_VOLUME_DEFAULT` | 70 | Initial speaker volume (0–100) |
| `TIMEZONE`, `NTP_SERVER_1/2` | US Central | Clock settings |
| `REC_SILENCE_RMS` | 300 | Audio level (16-bit RMS over 50 ms) that counts as a call |
| `REC_HANG_MS` | 2000 | Silence that ends a call |
| `REC_MIN_MS` | 1000 | Shorter calls are discarded |
| `RECENT_MAX` | 20 | Length of the recent-call list |
| `WX_ALERT_TONE_MS` | 1000 | Minimum 1050 Hz tone duration for an alert |
| `OTA_HOSTNAME` | `"uniden-connect"` | mDNS / OTA host name |
| `DIM_AFTER_S_DEFAULT` / `DIM_LEVEL_DEFAULT` | 60 / 10 | Initial dimming settings |
| `BOOT_ANIM_MIN_MS` / `BOOT_ANIM_TIMEOUT_MS` | 3000 / 25000 | Boot animation limits |
| `SCREEN_ROTATION` | 1 | Set to 1 or 3. Use 3 if the image is upside down. |
| `LCD_SPI_HZ` | 40000000 | QSPI clock |
| `LCD_SWAP_BYTES` | 0 | Set to 1 if the colours are wrong |
| `TOUCH_DEBUG`, `TOUCH_INVERT_X/Y`, `TOUCH_SWAP_XY` | 0 | Touch calibration aids |
| `POWER_HOLD_MS` | 1500 | BOOT hold time that opens the power menu |
| `BATTERY_DIVIDER` | 2.0 | Battery sense divider ratio |
| `BATTERY_DEBUG` | 0 | Set to 1 to print battery mV and % every second |

### 6.2 Run-time settings (stored in NVS, retained through power-off)

| Setting | Range | Where it is set |
|---|---|---|
| Wi-Fi SSID and password | | SETTINGS > WI-FI SETUP |
| Scanner IP | IPv4 | SETTINGS > WI-FI SETUP |
| Update (OTA) password | Blank disables OTA | SETTINGS > WI-FI SETUP |
| Speaker volume, mute | 0–100, on/off | Main screen |
| Brightness | 10–100 % | SETTINGS |
| Dim after | Never, 30 s, 1, 2, 5, 10 min | SETTINGS |
| Dimmed level | Off, 5, 10, 20, 30, 50 % | SETTINGS |
| Key light colour | Amber, Orange, Red, Yellow, Green, Ice, Blue, Purple, Pink, White | SETTINGS |
| Recording | On/off | KEYS > REC ON / REC OFF |
| Favourites | 6 slots | FAVS |

Changes are written to flash a few seconds after the last change, and immediately before a power off or restart.

### 6.3 Secrets (not in version control)

| File | Purpose |
|---|---|
| `include/secrets.h` | Optional. Copy it from `secrets.example.h`. Its `WIFI_SSID`, `WIFI_PASSWORD` and `OTA_PASSWORD` are copied into NVS on the first boot only. A compiled binary contains these values, so leave the file empty before distributing a build. |
| `secrets.ini` | Optional. Copy it from `secrets.example.ini`. It provides `[ota] password` for the `fnk0104n_ota` upload environment. |

Both files are listed in `.gitignore`.

---

## 7. Build and flash procedure

### 7.1 Prerequisites

- Visual Studio Code with the **PlatformIO IDE** extension, or PlatformIO Core (`pio`).
- A USB-C **data** cable. Charge-only cables are not detected.
- An internet connection for the first build. PlatformIO downloads the ESP32 toolchain and LovyanGFX.

No USB driver is needed on macOS or Linux, because the board uses the ESP32-S3's native USB.

### 7.2 Obtain the source

```sh
git clone https://github.com/SorcerTek/uniden-connect.git
```

Or use **Code > Download ZIP** on GitHub. Open the folder that contains `platformio.ini` with **File > Open Folder…** in VS Code. PlatformIO installs the dependencies automatically.

### 7.3 Build

- **VS Code:** click the **✓ Build** button in the PlatformIO status bar.
- **CLI:** run `pio run`.

A successful build ends with `SUCCESS`.

### 7.4 Upload over USB

1. Connect the board.
2. Upload:
   - **VS Code:** click **→ Upload**.
   - **CLI:** run `pio run -t upload`.
3. If the port is not found, put the board into download mode: hold **BOOT**, press and release **RESET**, release **BOOT**, then upload again. Press **RESET** after the upload finishes.
4. Optional: open the serial monitor at 115200 baud (the **plug** icon, or `pio device monitor`) to see the start-up log, the IP address and the SDP.

> A USB upload or a RESET-button reset does not close the scanner's audio session. If the audio does not resume afterwards, see section 12.

### 7.5 Upload over Wi-Fi (OTA)

Prerequisites:
- An update password is set on the device.
- The same password is in `secrets.ini`.
- The device is on and on the same network as the computer.

Procedure:
1. Select the **`env:fnk0104n_ota`** environment in the PlatformIO status bar.
2. Upload. On the command line, use `pio run -e fnk0104n_ota -t upload`.
3. The device shows "Updating… NN %", closes the audio session cleanly, and restarts.
4. Switch back to `env:fnk0104n` for USB uploads.

---

## 8. Commissioning (first start)

### 8.1 Scanner preparation

1. Connect the SDS200 to the network: **Menu > Settings > Network / LAN**.
2. Note its IP address. A DHCP reservation for the scanner on the router is strongly recommended.
3. Close any other application that uses the scanner's audio stream, such as ProScan, VLC, Sentinel audio or Siren. The scanner supports only one audio listener at a time.

### 8.2 Device setup

On first start (or whenever no network is saved), the **setup** screen opens:

1. **Wi-Fi network:** pick a network from the scan list, or choose **OTHER…** for a hidden SSID. Only 2.4 GHz networks are supported.
2. **Password:** use the on-screen keyboard. **SHOW** / **HIDE** toggles visibility. Tap **OK** when done.
3. **Scanner IP:** check it or edit it. The default is 192.168.1.2.
4. **Update password:** optional. It enables OTA updates.
5. **SAVE & CONNECT:** the device tries to connect and saves the details only if the connection succeeds.

The device then shows the main screen. The scanner indicator turns green once GSI replies arrive, and the audio indicator turns green once the RTSP stream is playing.

---

## 9. Operation

### 9.1 Main screen

| Area | Content |
|---|---|
| Status bar | Scanner indicator (green = answering), clock (shown once the scanner is online; "SDS200" before that), audio indicator, red **REC** while recording, SPK level, battery, signal bars |
| Body | System (blue), department (yellow), channel (large), frequency / TGID / modulation, service type, site / RSSI / scanner info line. An orange **HOLD** tag marks held items. |
| Buttons | **SPK −**, **SPK +** (board speaker), **MUTE** (board speaker only), **KEYS**, **SCAN** (above MUTE), **WX** (above KEYS) |

- The scanner's own volume and squelch are not changed by the device.
- **WX** puts the scanner into NOAA weather mode.
- **SCAN** returns the scanner to normal scanning and releases any System / Department / Channel hold.
- Whichever of WX and SCAN is active is outlined.
- **AUDIO STUCK: REBOOT SCANNER** appears when the scanner has refused the audio session for more than 30 s. Tap it twice to confirm.

### 9.2 KEYS screen

- **Left:** number pad, `.`, **E/YES**.
- **Right:** **SYSTEM**, **DEPT**, **CHAN**, the scroll knob (**<**, **PUSH**, **>**), **MENU**, **FUNC**, **AVOID**, **ZIP**, **RANGE**, **REPLAY**.
- Holding a scanner key for about 1 s sends a long press.
- **Bottom row:**
  - **REC ON / REC OFF**
  - **RECENT**
  - **FAVS**
  - **SETTINGS**
  - **BACK**

### 9.3 RECENT screen

- Lists the last 20 calls, newest first, with time, channel, department and duration.
- Calls with a recording show a green arrow. Tapping one plays it on the speaker, and live audio pauses meanwhile.
- **STOP** or a second tap ends playback.
- **UP** / **DOWN** scroll the list.
- After a restart, the list is rebuilt from the current day's log.

### 9.4 FAVS screen

- There are six slots.
- **To save:** hold a slot for 1 s. It stores the current department, or the whole system if no department is active.
- **To use:** tap a saved slot. The scanner holds on that department or system.
- **SCAN** releases the hold.

### 9.5 SETTINGS screen

- Brightness, dim-after time, dimmed level and key-light colour.
- Status of Wi-Fi / IP, scanner IP, SD card free space and the OTA service.
- **WI-FI SETUP** (with **FORGET WI-FI**), **RECONNECT AUDIO**, **REBOOT SCANNER** (tap twice), **BACK**.

### 9.6 Screen dimming

- The screen dims after the configured idle time. Idle means no touch, no signal and no channel change.
- Any activity restores full brightness. The first touch on a dimmed screen only wakes it.
- Dimming is suspended on the setup and keyboard screens.

### 9.7 Weather alert

- **Trigger:** either of these:
  - a 1050 Hz tone lasting at least 1 s in the received audio;
  - the scanner reporting a weather-alert state (`WxMode` containing "Alert" in GSI).
- **Response:**
  - A flashing **WEATHER ALERT** banner shows the channel and frequency.
  - The screen wakes and the speaker is un-muted.
  - A beep repeats every 4 s until the banner is tapped.
- **Condition:** the 1050 Hz tone can be detected only while the scanner is tuned to a weather channel. That means WX mode is active, or the SDS200's own weather-alert priority is enabled.

### 9.8 Power control (BOOT button)

| Action | Result |
|---|---|
| Hold BOOT ~1.5 s | Power menu opens |
| **POWER OFF** | Finishes the recording, sends RTSP `TEARDOWN`, saves settings, turns off the panel, backlight and amplifier, and enters deep sleep |
| **RESTART** | Same clean shutdown, then a software restart |
| **CANCEL** or a short BOOT press | Closes the menu |
| BOOT press while off | Wakes the device (EXT0 wake on GPIO 0) |

Deep sleep is a low-power state, not an isolation of the battery. Disconnect the battery for long-term storage.

### 9.9 Battery indicator

Shows the percentage derived from the sensed cell voltage. `--` means there is no valid reading.

---

## 10. Data storage

### 10.1 microSD card

- **Format:** FAT32.
- **Mount:** the card is mounted at start-up in 4-bit SDMMC mode, falling back to 1-bit mode.

| Path | Content |
|---|---|
| `/logs/YYYY-MM-DD.csv` | One line per call: `date, time, seconds, system, department, channel, TGID, frequency, recording file` |
| `/rec/YYYY-MM-DD/HHMMSS_<channel>.wav` | Recording of the call: 8 kHz, 16-bit, mono PCM WAV |

### 10.2 Call detection rules

- A call starts when the 50 ms RMS level exceeds `REC_SILENCE_RMS` while the scanner is online.
- It ends after `REC_HANG_MS` of silence or on a channel change.
- Calls shorter than `REC_MIN_MS` are discarded.
- Calls are always logged and listed. A WAV file is written only when recording is on.
- Storage is about 1 MB per minute of audio.

### 10.3 NVS

Settings are kept in the NVS namespace `uconnect`. Erasing the flash (for example `pio run -t erase`) restores the defaults.

---

## 11. Maintenance

### 11.1 Firmware updates

Use USB (section 7.4) or OTA (section 7.5). Settings in NVS are kept across firmware updates.

### 11.2 Boot logo and animation

1. Replace `Uniden Connect Bootup.gif` and/or `Uniden Connect boot logo.jpeg` in the project root.
2. Run `sh tools/make_boot_assets.sh`. It needs `ffmpeg` and `python3`, and produces 480 x 320 baseline JPEG frames in `data/boot_anim.bin` (format `UCA1`) and `data/boot_logo.jpg`.
3. Rebuild and upload.

### 11.3 Serial diagnostics

The serial console runs at 115200 baud and reports:
- start-up progress, the IP address and the SDP;
- RTSP errors;
- touch coordinates, when `TOUCH_DEBUG` is 1;
- battery readings, when `BATTERY_DEBUG` is 1.

The console also accepts two debug inputs:
- `S` returns a raw RGB565 frame-buffer dump.
- `P<n>` switches to UI page *n*.

---

## 12. Troubleshooting

| Symptom | Probable cause | Corrective action |
|---|---|---|
| Upload cannot find the port | Charge-only cable, or the board is not in download mode | Use a data cable. Use the BOOT + RESET sequence (section 7.4). |
| Screen stays black | Panel not reset, or memory settings changed | Restore `platformio.ini`. Remove all power for 5 s. |
| Image upside down | Rotation | `SCREEN_ROTATION` 1 ↔ 3 |
| Wrong colours | Byte order | `LCD_SWAP_BYTES = 1` |
| Touch offset | Orientation | Enable `TOUCH_DEBUG`, then adjust `TOUCH_INVERT_X/Y` or `TOUCH_SWAP_XY` |
| "Scanner not responding" | Wrong IP, different network, or scanner LAN disabled | Check the scanner IP on the setup screen and the scanner's network settings |
| "PLAY failed" / "SETUP failed" | Another client holds the audio stream | Close ProScan, VLC, Sentinel or Siren audio |
| "scanner busy" / AUDIO STUCK after a USB upload, RESET or battery pull | The previous session was not torn down, and the scanner keeps it until it restarts | Tap **AUDIO STUCK** twice, or **SETTINGS > REBOOT SCANNER**. Prefer RESTART / POWER OFF from the BOOT menu and OTA updates, which tear the session down cleanly. |
| No sound while "streaming" | Speaker volume, mute, or scanner volume at 0 | Raise SPK and un-mute. Check the scanner's volume. |
| Choppy audio | Wi-Fi jitter | Increase `AUDIO_PREBUFFER_MS` (e.g. 500). Improve the Wi-Fi signal. |
| Hiss is recorded / quiet calls are missed | Threshold | Raise / lower `REC_SILENCE_RMS` (e.g. 500 / 200) |
| "no SD card" | Format or seating | Use FAT32. Re-seat the card and restart. |
| Wrong time | Time zone or no internet | Set `TIMEZONE`. Make sure the network has internet access. |
| OTA upload fails | Password mismatch, or the device is off or on another subnet | Match `secrets.ini` to the device password. Check that `uniden-connect.local` resolves. |
| Battery shows an implausible % | Divider tolerance | Adjust `BATTERY_DIVIDER`. Use `BATTERY_DEBUG` to check. |
| Blank serial monitor | CDC not enabled, or the output was missed | Make sure `-DARDUINO_USB_CDC_ON_BOOT=1` is set. Press RESET after opening the monitor. |

---

## 13. Known limitations

- The device supports one SDS200 and one audio listener. The scanner does not allow simultaneous listeners.
- An RTSP session that was not torn down (after a USB upload, a hardware reset or a power loss) persists on the scanner until the scanner is restarted.
- Only 2.4 GHz Wi-Fi is supported (ESP32-S3 limitation).
- The scanner's own volume and squelch are not controlled from the device.
- The 1050 Hz alert works only while the scanner is receiving a NOAA weather channel.
- Audio quality is limited by the scanner's stream: G.711, 8 kHz.
- The time zone is fixed at compile time.
- Credentials in `include/secrets.h` are compiled into the binary when that file is used.

---

## 14. References

1. Uniden, *SDS200 Virtual Serial on Network Protocol Specification*, V1.00.
2. Uniden, *SDS100 / SDS200 / SDS150 Remote Command Specification*, V2.00.
3. Freenove, *FNK0104 documentation*, https://docs.freenove.com/projects/fnk0104/
4. Community FNK0104N notes (ST77922 init table, touch registers, audio pins), https://github.com/emailman/Freenove_FNK0104N_MicroPython
5. Espressif, *esp-bsp* ES8311 driver (codec clock tables), Apache-2.0.
6. IETF RFC 2326 (RTSP 1.0), RFC 3550 (RTP), RFC 3551 (RTP A/V profile, PCMU/PCMA).

