# UtilityFace — Instinct 2 Sensor Dashboard Watch Face

[![Latest Release](https://img.shields.io/github/v/release/kv244/UtilityFace)](https://github.com/kv244/UtilityFace/releases/latest)

> Curious how a compiled `.PRG` is put together? See
> [REVERSE_ENGINEERING_A_PRG.md](REVERSE_ENGINEERING_A_PRG.md) for a
> walkthrough of the Connect IQ binary format and a decompile of this
> project's own build. (That walkthrough predates the icon status rows and
> the Sensor/Background permissions, so its listings differ from the current
> source.)

Quadrant-layout watch face for Garmin Instinct 2 (Surf Edition included,
same hardware). Displays time, HR, SpO2, altitude, ambient temp,
battery, daily step count, dynamic compass ring with a prominent North orientation tick, and date in
fixed screen positions — no menu diving. The geometric background rotates
15° every hour, completing a full turn once a day, and every UI element
keeps a solid black backing so it stays legible on 1-bit monochrome MIP
screens no matter what the background is doing underneath it.

![Watch face running in simulator](output-emulator.png)

This repository also contains two standalone companion apps, each its own
Connect IQ project (own manifest/jungle/source), not part of the watch
face itself:

- **[WaveDetector](WaveDetector)** — prototypes accelerometer-based
  motion/wave detection (see [WaveDetector (companion app)](#wavedetector-companion-app) below).
- **[StepSync](StepSync)** — syncs the daily step count over BLE to an
  external receiver, e.g. an Arduino UNO R4 WiFi (see
  [StepSync/README.md](StepSync/README.md) and the receiver sketch in
  [arduino/StepSyncReceiver](arduino/StepSyncReceiver), described in
  [Arduino receiver](#arduino-receiver-stepsyncreceiver) below).

## Repository layout

| Path | What it is | Build output |
|---|---|---|
| `UtilityFace/` | The watch face (`watchface`); working notes in `UtilityFace/MEMORY.md` | `A1B2C3D4.PRG` |
| `WaveDetector/` | Accelerometer wave-counting prototype (`watch-app`) | `B2C3D4E5.PRG` |
| `StepSync/` | BLE step-count sender (`watch-app`) | `C2D3E4F5.PRG` |
| `arduino/StepSyncReceiver/` | UNO R4 WiFi BLE receiver sketch for StepSync | `StepSyncReceiver-arduino.zip` (built by CI) |
| `prg_inspect.py`, `REVERSE_ENGINEERING_A_PRG.md` | `.PRG` structure parser and its write-up | — |
| `.github/workflows/release.yml` | CI build and release | — |

Each Connect IQ project has its own manifest and `monkey.jungle`, so every
build command below names its project folder. There is no `monkey.jungle` at
the repository root.

## Layout (176×176, top-right subscreen)

```
        |  (N tick)  |
O2 95%       12:52       [ HR 67 ]
             :ss
        |           |
    ALT 1372m     T 21C
    BAT 50%    STEP 8214
         Wed 1 Jul
        |  (S tick)  |
```

In the current build the status rows use small icons (mountain, thermometer,
lightning bolt, sneaker) instead of the ALT / T / BAT / STEP text shown in
the sketch. On the subscreen layout, a small "+" icon and HH:MM beside the
SpO2 reading show when the compass heading was last refreshed in the
background (`--:--` until the first refresh).

## Hardware — Instinct 2 (Surf Edition)

| | |
|---|---|
| **CPU** | ARM Cortex-M4F @ ~200 MHz (exact clock not published by Garmin) |
| **Flash** | 32 MB (firmware + apps + data share this) |
| **RAM** | ~256 KB available to Connect IQ apps (heap-managed by the Monkey C runtime) |
| **Display** | 176×176 px, monochrome MIP (Memory-in-Pixel), always-on, sunlight-readable |
| **Sensors** | Barometric altimeter, 3-axis compass, wrist HR (Elevate v4), pulse-ox (SpO2), thermometer, accelerometer |
| **GPS** | Multi-band (L1/L5) with SatIQ; typical first fix ~30 s cold, <5 s warm |
| **Battery** | ~30 h GPS mode, ~28 days smartwatch mode (per Garmin spec) |

**Runtime memory budget for this face (estimated, not measured on a watch):**

The Connect IQ VM reserves a fixed heap per app. For watch faces on the
Instinct 2 family the limit is ~256 KB. Rough breakdown for UtilityFace:

- VM + runtime overhead: ~80 KB
- Compiled bytecode (`.prg`): ~12 KB
- String/font data loaded at runtime: ~20 KB
- Stack + local variables per `onUpdate` call: <1 KB
- **Total estimated peak: ~115 KB** — comfortably inside the 256 KB limit,
  leaving headroom for adding steps, stress, or body battery fields.

The rotating background is the main memory constraint in practice: it is
24 pre-rotated 1-bit bitmaps, and only the current hour's bitmap is kept
loaded. Loading all 24 at once ran out of memory in the simulator.

`System.getSystemStats().usedMemory` / `.totalMemory` report live figures at
runtime; call these in `onUpdate` and `dc.drawText` them temporarily to
profile your own builds.

## Toolchain

Garmin Connect IQ apps compile from **Monkey C** only. The SDK ships:

- `monkeyc` — compiler (CLI, scriptable — fits a PowerShell/CI pipeline)
- `simulator.exe` — runs the compiled `.prg` without a physical watch
- `monkeydo` — sideloads a build into the running simulator from CLI

Requires **Java 11+** on PATH. If not installed system-wide, prepend the JDK
bin dir before calling the SDK bat files (e.g. the JDK bundled with Processing
at `C:\Program Files\Processing\app\resources\jdk\bin` works fine).

The SDK, JDK and key paths in the commands below are the author's own
(Windows, SDK 9.2.0); substitute your own locations.

## Setup

1. Install the Connect IQ SDK Manager from Garmin's developer site; pull the
   SDK and at least the `instinct2` device image through it.
2. Generate a developer signing key (required for every build, including
   local simulator runs):
   ```powershell
   openssl genrsa -out developer_key.pem 4096
   openssl pkcs8 -topk8 -inform PEM -outform DER `
       -in developer_key.pem -out developer_key.der -nocrypt
   ```
   Store `developer_key.der` somewhere permanent — losing it means you cannot
   update a previously published app.
3. VS Code + the **Monkey C** extension adds syntax highlighting and export
   tasks. `Run Current Application` requires the extension to manage the
   simulator launch itself; use the CLI workflow below if that option is absent.

## Build (CLI)

Run from the repository root:

```powershell
$env:PATH = "C:\Program Files\Processing\app\resources\jdk\bin;$env:PATH"
$sdk = "C:\Users\julia\AppData\Roaming\Garmin\ConnectIQ\Sdks\connectiq-sdk-win-9.2.0-2026-06-09-92a1605b2\bin"

& "$sdk\monkeyc.bat" -l 3 -w -r -f UtilityFace\monkey.jungle -d instinct2 `
    -o UtilityFace\A1B2C3D4.PRG `
    -y "C:\Users\julia\AppData\Roaming\Garmin\ConnectIQ\developer_key.der"
```

Flags: `-l 3` = strict type check, `-w` = show warnings, `-r` = release
build (strips the Symbols section and embedded source paths — see
[REVERSE_ENGINEERING_A_PRG.md](REVERSE_ENGINEERING_A_PRG.md) for what that
means concretely). The `A1B2C3D4.PRG` that ends up in `UtilityFace\` is
always this release build, same as CI's and WaveDetector's — drop `-r`
locally if you need a debug build with a full symbol table for
troubleshooting.

**Output filename**: Garmin names installed `.PRG` files on-device by an
8-hex-digit app ID (e.g. `E6672407.PRG`). UtilityFace has no CIQ Store ID yet
(unpublished), so the build uses `A1B2C3D4` — the first 8 hex characters of
the manifest's `application id` UUID (`UtilityFace/manifest.xml`) — as a stable stand-in
that matches the same naming shape. See
[REVERSE_ENGINEERING_A_PRG.md](REVERSE_ENGINEERING_A_PRG.md) for how that
convention was identified.

## Run in simulator (CLI)

```powershell
Start-Process "$sdk\simulator.exe"
Start-Sleep -Seconds 5
& "$sdk\monkeydo.bat" UtilityFace\A1B2C3D4.PRG instinct2
```

## Deploy to hardware

Copy `UtilityFace\A1B2C3D4.PRG` to `GARMIN\Apps\` on the watch when connected via USB
(mass storage mode), or push via Garmin Express / Connect Mobile if signed for
distribution.

## Releases (CI)

[`.github/workflows/release.yml`](.github/workflows/release.yml) builds all
three Connect IQ projects with the real Connect IQ SDK, and compiles the
StepSync Arduino receiver sketch with `arduino-cli`
(`arduino:renesas_uno:unor4wifi`), on every push to `main` that touches any
of their source, resources, manifest, jungle or sketch files (or the workflow
itself), and on manual dispatch. Only if every build succeeds does it publish
a GitHub Release (tag `vYYYY.MM.DD-<sha>`) with four assets:

- `A1B2C3D4.PRG` (UtilityFace)
- `B2C3D4E5.PRG` (WaveDetector)
- `C2D3E4F5.PRG` (StepSync)
- `StepSyncReceiver-arduino.zip` (compiled receiver sketch)

All three `.PRG` files are release (`-r`) builds for `instinct2`. Changes to
this README alone do not trigger a release. The workflow uses
[connect-iq-sdk-manager-cli](https://github.com/lindell/connect-iq-sdk-manager-cli)
to fetch the SDK headlessly, which requires three repo secrets to be set under
*Settings → Secrets and variables → Actions* before it will run successfully
(the workflow stops with a clear error if any is missing):

| Secret | Value |
|---|---|
| `GARMIN_USERNAME` / `GARMIN_PASSWORD` | Credentials for a Garmin account with SDK access — used only to download the SDK, same login the SDK Manager GUI asks for |
| `CIQ_DEVELOPER_KEY_B64` | Your `developer_key.der` (see Setup above), base64-encoded: `[System.Convert]::ToBase64String([IO.File]::ReadAllBytes("developer_key.der"))` in PowerShell, or `base64 -w0 developer_key.der` on Linux/macOS |

The workflow accepts Garmin's CONNECT IQ SDK License Agreement /
Application Developer Agreement non-interactively on your behalf (the same
one accepted once via the SDK Manager GUI locally) so the SDK can be
downloaded in CI without a prompt.

## Permissions

UtilityFace (`UtilityFace/manifest.xml`):

- `SensorHistory` — HR, SpO2, elevation, temperature (last logged sample)
- `Sensor` + `Background` — compass heading, refreshed every few
  minutes via `HeadingServiceDelegate`/`Background.registerForTemporalEvent`
  (a 5-minute interval is requested; Garmin throttles the interval, so this is
  not a continuous stream). Falls back to
  `Activity.getActivityInfo().currentHeading` when no background sample has
  landed yet.

Companion apps: WaveDetector requests `Sensor`; StepSync requests
`BluetoothLowEnergy`.

## WaveDetector (companion app)

[`WaveDetector/`](WaveDetector) is a separate Connect IQ *app* (not a
watch face) that prototypes accelerometer-based motion/wave detection via
`Sensor.registerSensorDataListener` — a continuous high-rate listener watch
faces can't hold onto. It's a threshold-crossing heuristic over a smoothed
acceleration-magnitude signal, not a validated surf algorithm; the thresholds
and smoothing factor are unvalidated guesses that need tuning against real
accelerometer logs. See that project's source comments for the details and
caveats.

Its own manifest app UUID is `b2c3d4e5-...`, so following the same
convention as `A1B2C3D4.PRG` above, its build output is named
`B2C3D4E5.PRG`. It is built and released by the same CI workflow as
UtilityFace; its local build is a release (`-r`, stripped) one — no separate
dev build with debug symbols:

```powershell
& "$sdk\monkeyc.bat" -l 3 -w -r -f WaveDetector\monkey.jungle -d instinct2 `
    -o WaveDetector\B2C3D4E5.PRG `
    -y "C:\Users\julia\AppData\Roaming\Garmin\ConnectIQ\developer_key.der"
```

**Run in simulator:**

```powershell
Start-Process "$sdk\simulator.exe"
Start-Sleep -Seconds 5
& "$sdk\monkeydo.bat" WaveDetector\B2C3D4E5.PRG instinct2
```

The simulator has no accelerometer input, so the motion reading stays at
0 and no waves get counted — this only confirms the app launches and the
sensor listener registers ("listening" on screen), not that the counting
heuristic works. Press **SELECT** (the simulator's Enter key, or the
watch's lower-left button) to reset the count to zero.

**Deploy to hardware:** copy `WaveDetector\B2C3D4E5.PRG` to `GARMIN\Apps\` the same
way as `UtilityFace\A1B2C3D4.PRG` above — this is the only way to actually see it
respond to real motion.

## StepSync (companion app)

[`StepSync/`](StepSync) is a foreground Connect IQ `watch-app` that reads the
daily step count and writes it over BLE to a receiver. It scans for a
peripheral advertising exactly the name `StepSyncArduino`, pairs, writes the
count as a 4-byte little-endian unsigned integer to a GATT characteristic,
and syncs again whenever **SELECT** is pressed. Its build output is
`C2D3E4F5.PRG`. The receiver is the Arduino sketch in
[`arduino/StepSyncReceiver`](arduino/StepSyncReceiver), which decodes the
value, prints it to the serial monitor and blinks the onboard LED. Build,
GATT profile and Arduino setup details are in
[StepSync/README.md](StepSync/README.md).

## Arduino receiver (StepSyncReceiver)

[`arduino/StepSyncReceiver/StepSyncReceiver.ino`](arduino/StepSyncReceiver/StepSyncReceiver.ino)
is the other half of StepSync: a single-file sketch that makes an Arduino UNO
R4 WiFi (or another ArduinoBLE-compatible board) act as a BLE peripheral,
 i.e. a GATT server, that receives the watch's daily step count. It does
nothing with the number beyond printing it and blinking an LED; it is a
reference receiver, not a data logger.

**What it does**

1. **Startup (`setup`)**: opens the serial port at 115200 baud and waits up
   to 3 seconds for a serial monitor to attach. The wait is bounded because
   on native-USB boards an unbounded `while (!Serial)` blocks forever when no
   PC is connected, which would stop BLE from ever starting when the board is
   powered standalone. It then sets the built-in LED as an output (off) and
   starts the BLE stack. If BLE fails to start it prints an error and halts.
2. **Advertising**: the board advertises the local name `StepSyncArduino` and
   one GATT service (`329c2dc4-7fcc-47e0-b6df-20353df6efb3`) containing one
   4-byte, readable and writable characteristic
   (`b0a70198-d10c-4fa6-8ef3-d64e9a8f4c1d`). These UUIDs and the name must
   match the watch app, which finds the board by its exact name.
3. **Receiving (`loop`)**: it waits for a central (the watch) to connect and
   prints its address. While connected it checks whether the characteristic
   has been written. A write of exactly 4 bytes is decoded as a little-endian
   32-bit unsigned integer, printed to the serial monitor, and signalled by
   lighting the onboard LED for 500 ms. A write of any other length prints a
   warning and is ignored. When the watch disconnects, the sketch prints the
   address and goes back to waiting for the next connection.

Serial monitor output (115200 baud) looks like this; the address and step
count are examples:

```
StepSync BLE Receiver Active!
Advertising Name: StepSyncArduino
Service UUID: 329c2dc4-7fcc-47e0-b6df-20353df6efb3
Waiting for Garmin central connection...
Connected to central: aa:bb:cc:dd:ee:ff
SUCCESS: Steps synced! Daily Step Count: 8214
Disconnected from central: aa:bb:cc:dd:ee:ff
```

**Build and upload**

- **Arduino IDE**: install the **ArduinoBLE** library, select *Arduino UNO R4
  WiFi*, upload the sketch and open the serial monitor at 115200 baud.
- **arduino-cli** (what CI runs, compile only):
  ```bash
  arduino-cli core install arduino:renesas_uno
  arduino-cli lib install ArduinoBLE
  arduino-cli compile --fqbn arduino:renesas_uno:unor4wifi arduino/StepSyncReceiver
  ```

CI compiles for the UNO R4 WiFi only. The sketch header says other
ArduinoBLE-compatible boards should work, but that is not tested here.

**Limitations**

- The value is only printed and signalled with the LED. Nothing is stored or
  forwarded (no WiFi, MQTT, or database).
- The sketch does no authentication or encryption, and it does not check the
  value's range. Any central that knows the service and characteristic UUIDs
  can write a 4-byte value. The watch app's name match is a convenience for
  finding the board, not a security control.
- The 500 ms LED blink uses `delay()`, so the sketch does not check for new
  writes during the blink.
- It handles one connected central at a time.

## Known gaps / next steps

- **GPS quality**: Removed (`Position.enableLocationEvents` is unavailable to
  watch face app types). Re-adding requires the `Positioning` permission and
  routing through a background service.
- **Compass freshness**: the ring is only as current as the last background
  refresh (about every 5 minutes at best); the sync-time indicator beside
  SpO2 shows how stale it is.
- **Unpublished**: not on the Connect IQ Store; the launcher icon is still the
  original placeholder.
- **WaveDetector** counting is untested against real motion, and the simulator
  cannot test it.
- **StepSync receiver**: demo-grade (see its limitations above); it would need
  authentication and a way to store or forward readings before real use.
- **No automated tests**: verification is by building with strict type checks
  and running in the simulator and on a watch.
- **Local paths**: the build commands use the author's Windows paths.
- **Reverse-engineering walkthrough**: `REVERSE_ENGINEERING_A_PRG.md`
  decompiles an older dev build, so its label strings and permission list do
  not match the current source.
