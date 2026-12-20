# garage-esp32-flinx

ESPHome firmware for the **Forcedoor F-LinX** Wi-Fi dongle, replacing the stock cloud firmware so the garage motor is controlled entirely locally through [Home Assistant](https://www.home-assistant.io/) — no vendor cloud, no F-LinX app.

Unlike the hardware-replacement approach, this **reflashes the dongle you already have**. The stock dongle is an ESP32-C3 module, so ESPHome drops straight onto it and talks to the motor over the same serial protocol the stock firmware used.

## Credit

This work is derived from [**kratochvil-jan/garage-esp32**](https://github.com/kratochvil-jan/garage-esp32), who reverse-engineered the Forcedoor serial protocol (the `0x23`/`0x40` framing, the checksum, and the command set) by building a standalone ESP32 replacement board. The `uartex` configuration here is adapted directly from that project. Go star it.

The differences in this repo:

- Targets the **stock dongle hardware** (WT32C3-S6 / ESP32-C3) instead of a custom ESP32 board, with pins and UART parameters recovered from the stock firmware.
- Adds a proper Home Assistant **cover** entity, **closed-loop position control**, a **partial-open-to-height** control, and software **auto-close**.
- Adds a **non-destructive status poll** so the dongle learns the door's real position on boot without moving it (see *Reading position without moving the door*).
- Turns each dongle into a **Bluetooth proxy / BLE scanner** for Home Assistant and [Bermuda](https://github.com/agittins/bermuda), since they sit at fixed points around the property.
- Uses a maintained, recent tag of the [`uartex`](https://github.com/eigger/espcomponents) external component (the original pinned tag no longer builds on current ESPHome).

## Hardware

The stock F-LinX dongle (board marked `10405023-V1.0 FORCE DOOR`) carries:

| Part | Role |
|------|------|
| Wireless-Tag **WT32C3-S6** | ESP32-C3 module (RIS-V, Wi-Fi + BLE), the brains |
| **XL1509-3.3** | 24 V → 3.3 V buck regulator (the USB plug carries **24 V**, not 5 V) |
| **STC8G1K08** | small 8051 MCU; handles the onboard button/LEDs, not the motor link |
| **DEBUG** header | `TX  RX  3.3  D  9  EN` — the ESP32-C3 flashing header |
| **PROG** header | the STC's own programming port — leave it alone |

> ⚠️ **The USB plug carries 24 V on its V-pin.** It is not a USB device. Never plug the dongle into a computer's USB port. The data pins are 5 V TTL serial to the motor.

### Motor link (recovered from stock firmware `door_hub` v3.1.8)

- **UART1**, **TX = GPIO6**, **RX = GPIO7**, **115200 8N1**
- Command frame: `0x23 0x07 0x41 <cmd> <arg>` + checksum + `0x0D`
- Status frame header `0x40 0x11`, 17 bytes, footer `0x0D`
- Checksum = `sum(bytes) & 0xFF`

Command set (subcommand byte, family `0x41`), confirmed by disassembling a flash dump and matching against live UART captures:

| cmd | action |
|-----|--------|
| `0x00` | open |
| `0x01` | stop |
| `0x02` | close |
| `0x03` | partial-open (motor's own preset) |
| `0xF0` | unit LED on |
| `0xF1` | unit LED off |

> Note: `0x03` carries **no value** — it is a fixed preset, and no command was found on the dongle side to read or set its height. The preset itself did not do anything useful on the unit tested here, so partial positioning is done in software instead (see *Position control*).

### How the motor talks back — the important part

Three behaviours drive the whole design, and none are obvious:

1. **The motor is silent when idle.** It streams status frames only while the door is physically moving. Sitting still, it says nothing.
2. **It replies only to a command that changes its state.** `stop` when already stopped, `LED on` when the LED is already on — no reply. A command that *does* change something draws exactly one status frame back.
3. **Every status frame carries the live position**, at byte 11 of the payload (after the `0x40 0x11` header is stripped) — *including* the short frame the motor sends to acknowledge an LED command. Verified: an `LED off` ack reported `0x60` = 96 % while the door physically sat at 96 %.

The operation state is byte 1 of the 14-byte payload: `0x00` opening · `0x01` stopped · `0x02` closing.

## What you get in Home Assistant

- **Garage Door** cover — open / stop / close, with a position slider
- **Door status** (%) and **Operation** (Opening / Closing / Stopped) sensors
- **Partial height** (cm) number + **Go to partial height** button
- **Auto-close delay** (seconds) number — software auto-close (0 = disabled)
- **Request status** button — the non-destructive LED poll (see below)
- **Debug logging** switch — raises the *local* log to DEBUG on demand; the per-frame UART log is kept out of HA's recorder by default
- A **Bluetooth proxy** feeding Home Assistant / Bermuda
- Standard diagnostics (IP, RSSI, uptime, restart)

The two top board LEDs indicate link state: **off** when connected, **flashing** when Wi-Fi/API is down, a **single pulse** on motor activity. The motor unit's own LED is used internally for the status poll and is not exposed.

<img width="395" height="1207" alt="image" src="https://github.com/user-attachments/assets/1a06bfec-2f09-48c7-9282-75ad4b20c63e" />


## Position control

Position has no native motor command, so it is **closed-loop**: ESPHome sends open/close, watches the live position feedback, and sends stop at the target (±2 %, with a 60 s safety timeout). Expect a few percent of overshoot — the motor coasts after stop.

## Reading position without moving the door

On boot — and whenever Home Assistant restarts the dongle — the integration needs the door's current position, but the idle motor won't volunteer it (behaviour #1 above), and the obvious trick (send `close`; a normally-closed door doesn't move; read the ack) **nudges the door ~1 %** every time if it happens to be open.

Because the motor answers any *state change* (behaviour #2) and every answer carries position (#3), the fix is to toggle something harmless: the config pulses the **unit LED `on → off → on`** (three writes, ~500 ms apart). Whatever state the LED started in, at least one of those is a real transition, so the motor replies with a full status frame — **zero door motion**.

Supporting pieces:

- Exposed as a **Request status** button, and run automatically ~5 s after boot.
- A **watchdog** retries the poll every few minutes *only while position is still unknown* — the motor isn't always responsive the instant the dongle boots. Once a frame arrives the sensor holds its value, so the watchdog never fires during normal idle.

## Bluetooth proxy (Bermuda)

The dongle's ESP32-C3 has BLE, and these units sit at fixed, known points around the property — good stationary receivers. The config enables `esp32_ble_tracker` + `bluetooth_proxy` so each dongle doubles as a Home Assistant Bluetooth proxy and a scanner for the [Bermuda](https://github.com/agittins/bermuda) trilateration/presence integration, where it registers automatically.

- **Active scanning** (`esp32_ble_tracker` `active: true`) — catches scan-response data, so BTHome **broadcast** devices (e.g. Shelly BLU buttons) relay reliably and discover cleanly.
- **Non-connectable proxy** (`bluetooth_proxy: active: false`) — forwards advertisements only, no outbound GATT connections. The single-core C3 shares one radio between Wi-Fi and BLE and has limited RAM; dropping connectable proxying keeps it stable and keeps Wi-Fi / door-control latency low. Flip to `active: true` only if you need a connectable sensor proxied through a door node.

> Trilateration needs ≥3 scanners that can hear the same beacon. Several dongles clustered around one area give good coverage *there*; whole-property positioning wants more scanners spread out.

## Install

### You need

- A **3.3 V** USB-to-TTL adapter (CP2102 / CH340 / FT232RL — set the jumper to 3.3 V)
- A few dupont leads
- A **separate power supply** for the dongle — see Troubleshooting, this matters
- Python with `esptool` and `esphome`: `pip install esptool esphome`

### 1. Back up the stock firmware first

Do this before anything else — it is your only way back to F-LinX.  Note that I found reading the firmware quite unreliable, even with the device powered from its own 5V supply.  This is possibly something you could deal with using a higher voltage supply given the normal supply to the dongle in the motor is 24 V: feeding 9–12 V into the USB plug's Vin (pin 1) rather than a bench 5 V lets the onboard XL1509 buck regulator source a steadier 3.3 V rail, which is almost certainly what the ESP needs to read flash cleanly. Keep GND, TX and RX to the adapter and share the ground. See [Troubleshooting → Power](#power--the-big-one) for the full story — chasing a clean, well-sourced rail was the single biggest fix for the read corruption.

```
esptool --port COMx --before no-reset -b 115200 read-flash 0 ALL stock-backup.bin
```

### 2. Wire the DEBUG header

| Adapter (3.3 V) | DEBUG pin |
|-----------------|-----------|
| TX | RX |
| RX | TX |
| GND | D |
| (power — see below) | 3.3 |
| jumper wire | **9 → GND** while powering on |

`D` is ground — confirm continuity to the USB plug's GND pin before applying power.

To enter the ROM bootloader: hold **GPIO9 to GND**, then power up (or tap **EN** to GND). Release 9 once connected. The chip only samples pin 9 at reset.

Note - you can't get a dupont pin all the way through since the back of the ESP32 blocks them, so I soldered a temp header to the board. 

<img width="607" height="445" alt="image" src="https://github.com/user-attachments/assets/fb9180fa-74d9-473a-943c-1781833005c1" />

### 3. Create `secrets.yaml`

```yaml
wifi_ssid: "your-ssid"
wifi_password: "your-password"
ota_password: "something-long"
esp_key: "your-32-byte-base64-api-key"
```

### 4. First flash (serial), then OTA

```
esphome run garage-door.yaml
```

Pick the serial port, with the chip in download mode. Every update after the first goes over Wi-Fi (OTA) — no more serial.

### 5. Set the one value that matters

In the YAML, set `door_full_travel_cm` to your door's full closed-to-open travel in cm. That calibrates the cm→% mapping for the partial-height feature. The % slider works regardless.

## Troubleshooting

Most of the pain here is the PC/adapter/power side, not the firmware. In rough order of how often it bit us:

### Power — the big one

**Symptom:** the flash read starts fine, then dies partway through with `Checksum error`, `Invalid head of packet`, `Failed to read flash block`, or the COM port simply vanishes mid-read (`Access is denied` / `could not open port`).

**Cause:** powering the ESP from the adapter's **3.3 V pin**. The FT232's onboard 3.3 V regulator supplies only ~50 mA and shares that rail with the chip's own USB interface. The moment the ESP draws current, the rail sags and the adapter drops off USB.

**Fix:** power the dongle from a **separate supply** and connect only **GND, TX, RX** to the adapter:

- Best: **9–12 V DC** into the USB plug's **Vin** (pin 1) and **GND** (pin 4). The onboard XL1509 makes the 3.3 V. (The board tolerates up to ~40 V in.)
- Alternative: a separate 3.3 V supply into the DEBUG `3.3` pin.

**Ground is not optional.** UART is referenced to ground, so GND between the adapter and the dongle must always be connected, whichever way you power it. A missing ground alone produces the same checksum/corruption errors.

### Reading the flash reliably

If the stub upload fails (`Failed to write to target RAM ... Checksum error`) or high-speed reads corrupt:

- Keep the baud at **115200**. Higher rates (460800) fall over on marginal dupont wiring.
- Read in chunks with retries and concatenate, rather than one big `read-flash 0 ALL`. 64 KB or 256 KB chunks at 115200 were reliable once power was fixed.
- `--no-stub` falls back to the ROM loader (slower, but no RAM upload to corrupt).
- Read twice and compare hashes — a flaky link gives silently corrupt dumps.

### COM port doesn't appear

- Try a **different USB port** (directly on the motherboard, not a hub or monitor port) and a **known-good data cable** — charge-only cables are common.
- In Device Manager, use **View → Devices by type** (not "Drivers by type") and enable **Show hidden devices**.
- An **Unknown device** / `Device Descriptor Request Failed` with the dongle attached is usually the power problem above — disconnect the dongle's 3.3 V and retry.
- FT232RL clones: a Hardware ID ending `PID_0000` means FTDI's driver has bricked a counterfeit chip. Use an older driver (2.08.30) or just buy a CH340/CP2102 adapter. A genuine `VID_0403 PID_6001` is fine.

### `esptool` / `esphome` "not recognized"

The pip scripts folder often isn't on PATH. Either add it, or run via the module:

```
python -m esptool ...
python -m esphome run garage-door.yaml
```

On Windows, watch for a **stale `espefuse.exe`/`esptool.exe`** from an old Visual Studio Python install shadowing the one you just installed — invoke the explicit interpreter if so:

```
& "C:\path\to\python.exe" -m esptool ...
```

### Build fails on Windows: `ninja: error: 'C:/Users/<First'` or CMake source-mismatch

**Symptom:** the ESP-IDF build dies with a truncated path like `ninja: error: 'C:/Users/John', needed by '.../sections.ld', missing`, or later `CMake Error: The source "..." does not match the source "..." used to generate cache`.

**Cause:** a **space in your Windows username**. ESP-IDF's build system (ldgen, ninja dependency files) doesn't quote paths, and it breaks on the space the moment it touches ESPHome's IDF framework/toolchain cache — which lives under your user profile (`C:\Users\First Last\AppData\Local\esphome\...`) **even if your project folder has no spaces**.

**Fix:** relocate ESPHome's IDF cache and ccache to a space-free path, persistently:

```powershell
[Environment]::SetEnvironmentVariable('ESPHOME_ESP_IDF_PREFIX','C:\esp\idf','User')
[Environment]::SetEnvironmentVariable('CCACHE_DIR','C:\esp\ccache','User')
```

Open a **new** shell (so the vars apply), then delete the build tree once:

```powershell
Remove-Item -Recurse -Force .esphome\build
```

The stale `.esphome\build` is what triggers the CMake "does not match the source" error — its cache still pins the old profile path. The next build re-downloads IDF to `C:\esp\idf` (one-time, a few hundred MB) and compiles clean.

### Build fails: `'UARTExSensor' has no member named 'raw_state'`

The `uartex` component API changed. ESPHome 2026.12+ removed `raw_state` (now `get_raw_state()`). Pin a **recent** `uartex` tag (this repo uses `@v261219`) and `esphome clean` before rebuilding. Older tags such as `@v251114` will not compile on current ESPHome.

### Auto-close doesn't fire after a partial open

Fixed in this config: the countdown now starts on any stop and checks the open position *after* the delay, rather than at the instant of stop (the position feedback can lag a mid-travel halt). If your unit still misbehaves, switch auto-close to a 1-second interval poll.

## Reverting to stock

```
esptool --port COMx write-flash 0x0 stock-backup.bin
```

(That's why step 1 exists.)

## Safety

- **24 V on the USB plug.** Bench-power and test the dongle out of the motor. Only reinsert once everything works.
- **Auto-close drives a heavy door shut on a timer.** Only enable it if your motor has working photocells / obstacle detection — ESPHome has no idea what is under the door. It ships disabled (`0`).

## License / disclaimer

Provided as-is, no warranty. You are reflashing hardware and automating a powered door; you own the risk. Protocol credit to [kratochvil-jan/garage-esp32](https://github.com/kratochvil-jan/garage-esp32); `uartex` by [eigger/espcomponents](https://github.com/eigger/espcomponents).
