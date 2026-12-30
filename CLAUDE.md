# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

Pico FIDO is a CTAP2/FIDO2/WebAuthn authenticator firmware for three MCU platforms:

- RP2040 (Raspberry Pi Pico): no secure storage, flash can be dumped
- RP2350 (Pico 2): secure boot plus OTP master key encryption
- ESP32-S3: secure boot plus OTP master key encryption. The ThingPulse Pendrive S3 has a capacitive touch button on GPIO1

Upstream (polhenarejos/pico-fido) builds the ESP32 targets with ESP-IDF v5.5.4. This tree also builds with ESP-IDF v6.x, described under "ESP-IDF v6 notes" below.

## Build commands

### ESP32-S3 (current active target)

The local ESP-IDF checkout lives in `esp-idf-6.1.1/` (v6.1.1). Use its `export.sh` so the Python venv, the toolchain and `ESP_IDF_VERSION` are all set up:

```bash
export IDF_PATH=$PWD/esp-idf-6.1.1   # run from the repository root
. $IDF_PATH/export.sh
export IDF_TARGET=esp32s3        # v6.0 no longer auto-detects the target

# ThingPulse Pendrive S3: enable the touch pad as user-presence button
idf.py -B build -DENABLE_TOUCH_BUTTON=ON build

# Flash
python -m esptool --chip esp32s3 -b 460800 --before default-reset --after hard-reset \
  write-flash --flash-mode dio --flash-size 4MB --flash-freq 80m \
  0x0 build/bootloader/bootloader.bin \
  0x8000 build/partition_table/partition-table.bin \
  0x20000 build/pico_fido.bin
```

If `export.sh` complains about the Python venv, for example after a system Python upgrade, recreate it with `esp-idf-6.1.1/install.sh esp32s3`.

`sdkconfig` is generated from `pico-keys-sdk/config/esp32/sdkconfig.defaults` on the first configure and is not tracked in git. `sdkconfig.defaults` is only read when `sdkconfig` does not exist yet. To change an option later, edit `sdkconfig` directly or delete it.

Useful CMake options, passed as `-D<opt>=ON` to `idf.py`:

| Option | Default | Purpose |
|--------|---------|---------|
| `ENABLE_TOUCH_BUTTON` | OFF | Touch sensor channel as second user-presence button (ESP32-S2/S3) |
| `TOUCH_BUTTON_CHANNEL` | 1 | Touch channel used by `ENABLE_TOUCH_BUTTON` (1 = GPIO1 on ESP32-S3) |
| `ENABLE_TOUCH_DEBUG` | OFF | Log touch readings, button transitions and presence waits (needs the CDC console) |

### Pico / Pico 2 (RP2040/RP2350)

The release script builds both Pico boards at once. A manual cmake build covers a single board:

```bash
# Release build for both Pico boards (outputs to release/)
PICO_SDK_PATH=../../pico-sdk bash build_pico_fido.sh

# Manual cmake build for a single board
mkdir -p build_pico && cd build_pico
cmake .. -DPICO_BOARD=pico   # or pico2
make -j$(nproc)
# Flash by copying pico_fido.uf2 to the mounted BOOTSEL drive
```

### CMake feature flags (all platforms)

These flags apply to every target:

| Flag | Default | Purpose |
|------|---------|---------|
| `ENABLE_OATH_APP` | ON | OATH/TOTP support |
| `ENABLE_OTP_APP` | ON | OTP keyboard emulation |
| `ENABLE_POWER_ON_RESET` | ON | Power cycle on reset |
| `ENABLE_PQC` | ON | Post-quantum ML-KEM/ML-DSA support |

### Tests

The test suite drives a connected device over USB:

```bash
cd tests
pip install pytest python-fido2
pytest                        # all tests (device must be connected)
pytest test_010_pin.py        # single test file
pytest -k test_set_pin        # single test by name
```

## Architecture

### Layer structure

The SDK submodule holds the platform abstraction, and this repository holds the FIDO2 application on top of it:

```text
pico-keys-sdk/         ← Platform abstraction layer (submodule)
  src/main.c           ← Entry point, USB init, main loop
  src/button.c         ← User-presence button (BOOT pin, optional touch pad)
  src/rescue.c         ← Rescue APDU handler (hardware recovery)
  src/fs/              ← Flash file system (phy.c, low_flash.c, object store)
  src/usb/             ← USB stack (HID frames, CCID frames, TinyUSB glue, descriptors)
  src/rng/             ← Hardware RNG drivers
  src/led/             ← LED status indication
  config/esp32/        ← ESP-IDF components (mbedtls, tinycbor, pico-keys-sdk), partitions, sdkconfig.defaults
  cmake/deps.cmake     ← Fetches third-party deps (MbedTLS 3.6, tinycbor, ...) into third-party/

src/fido/              ← FIDO2 application (this repo)
  fido.c               ← App registration, CTAPHID dispatch
  cbor.c               ← CBOR envelope parsing, command routing, cbor_thread
  cbor_make_credential.c, cbor_get_assertion.c, ...  ← One file per CTAP2 command
  management.c         ← Management CCID app (capability flags)
  credential.c         ← Resident key storage/retrieval
  files.c              ← File ID constants and flash file abstraction
  oath.c               ← OATH/TOTP app
  otp.c                ← OTP keyboard emulation app
```

### Command processing pipeline

A CTAP command travels from the USB stack to the crypto layer and back along this path:

```text
USB HID → CTAPHID frame → fido_process_apdu() → cbor.c dispatcher →
cbor_*.c handler → MbedTLS crypto → response frame → USB HID
```

### Three configuration interfaces

1. Rescue, over CCID, AID `A0583FC19B7E4F21`, CLA `0x80`
   - INS `0x1C` write, `0x1E` read. P1=0x01 selects PHY settings
   - Handles VID/PID, LED GPIO, USB product string, enabled USB interfaces
   - Implemented in `pico-keys-sdk/src/rescue.c` and `pico-keys-sdk/src/fs/phy.c`

2. Management, over CCID, AID `a000000527471117`, CLA `0x00`
   - Capability flags (FIDO2, OATH, OTP, WINK, and others)
   - Implemented in `src/fido/management.c`

3. AuthenticatorConfig, CTAPHID command `0x0D`, PIN-protected
   - Implemented in `src/fido/cbor_config.c`

### Platform-specific code pattern

All platform splits use `#if defined(ESP_PLATFORM)` / `#elif defined(PICO_PLATFORM)`. ESP32 button handling lives in `pico-keys-sdk/src/button.c`:

- GPIO0 is the physical BOOT button (active-low, internal pull-up enabled)
- With `ENABLE_TOUCH_BUTTON`, touch channel `TOUCH_BUTTON_CHANNEL` is read through the `touch_sens` driver in continuous scanning mode. One-shot scans time out on the Pendrive's large pad. The smoothed idle value is sampled at boot, and a touch is reported above 2.5x that baseline, with a floor of 500. Measured on the Pendrive S3 with ESP-IDF v6.1: idle around 470, finger 4000 to 12000. Absolute margins and few-percent margins both fail across driver versions.
- `ENABLE_TOUCH_DEBUG`, which needs the CDC console, prints readings, input transitions and the outcome of each presence wait. Use it before touching the threshold logic.

### USB interfaces

Interface order on ESP32-S3: HID(0), HID_KB(1), CCID(2), WebCCID(3). Enabling the CDC console drops both the keyboard and WebCCID, leaving HID(0), CCID(1), CDC control(2), CDC data(3).

- HID, always enabled: the primary CTAPHID transport
- CCID, present when OATH or OTP is enabled and `USB_ITF_CCID=1`: the smart card transport used for rescue and management
- Keyboard HID, part of the OTP app: an emulated keyboard for OTP auto-type
- CDC ACM, optional and ESP32 only: a USB serial port for `printf` debug output

Default VID:PID is `0x2E8A:0x10FE`. Override it with `-DUSB_VID=0x1234 -DUSB_PID=0x5678` at cmake time.

### ESP32 CDC debug channel

To get `printf` output over USB as `/dev/ttyACM*`, enable CDC in `sdkconfig`:

```ini
CONFIG_TINYUSB_CDC_ENABLED=y
```

The count and buffer sizes get their defaults on the next configure.

`pico-keys-sdk` sets `CFG_TUSB_CONFIG_FILE` to `pico-keys-sdk/src/usb/tusb_config.h`, bypassing the esp_tinyusb `tusb_config.h`. Our file includes `sdkconfig.h` under `ESP_PLATFORM` and maps `CONFIG_TINYUSB_CDC_ENABLED` to `CFG_TUD_CDC`. Do not remove that include.

### ESP-IDF v6 notes

- The SDK builds its own MbedTLS 3.6, fetched by `pico-keys-sdk/cmake/deps.cmake`, and replaces the ESP-IDF mbedtls component (`pico-keys-sdk/config/esp32/components/mbedtls`). On ESP-IDF v6 the hardware SHA/AES/GCM accelerators are PSA drivers for MbedTLS 4, so they cannot be used with that tree. Those primitives run in software instead, while MPI (bignum) acceleration stays on.
- ESP-IDF v6 compiles with `-std=gnu23`. The tinycbor component is built as gnu17 because tinycbor 0.6 defines its own `unreachable()`.
- `zorxx/neopixel` must be 1.1.0 or later, because I2S moved out of the `driver` component.
- `IDF_TARGET=esp32s3` must be set explicitly.
- Toolchain: `xtensa-esp-elf/esp-15.2.0_20251204` (GCC 15), Python venv `idf6.1_py3.14_env`.
- v6.1 also removed the MbedTLS 3 `sha*_alt.h` and `gcm_alt.h` headers and rewrote `esp_timing.c` for MbedTLS 4. On v6 the SDK compiles only `esp_hardware.c` (entropy) from the generic port files.

### User presence (button) configuration

By default, `wait_button()` returns immediately because `phy_data.up_btn_present` is false. Enable it:

```bash
python3 tools/picokey_config.py phy --up-btn 15   # 15 second timeout
```

Without this, FIDO2 WebAuthn does not wait for a button press to confirm user presence.

Erasing the data partition clears this setting and the PIN, so re-run the command afterwards. A PHY write merges the fields it carries into the stored record and leaves the rest alone, which is what the tool's docstring describes. Upstream broke this between commits 80fa13a and b7b6126. A parser rewrite reinstated a memset in `phy_unserialize_data()`, which turned every write into a full replace. This tree restores the merge. Once a timeout is configured, PHY writes themselves require a touch.

PIN-less registrations wait for the button too. Before upstream commit 4331dbc, makeCredential collected presence only when a pinUvAuthParam was present.

### Known concurrency hazards (SDK)

`apdu` is a global shared by every app and transport. `res_APDU` and `res_APDU_size` are macros for its `rdata` and `rlen` fields. USB control requests (HID GET/SET_REPORT) run in the TinyUSB task and can arrive while the card task is mid-command. Hooks that run there must save and restore `apdu`, and must not start work while `is_busy()` is true. The OTP feature-report handlers in `src/fido/otp.c` show the pattern.

The card task serves one interface at a time. A command that arrives on another interface while a transaction is in flight is refused instead of evicting the running command. CCID answers with slot-busy, CTAPHID with channel-busy. `card_busy_for()` in the SDK makes that decision, and hosts retry. The case that matters in practice is a CCID APDU arriving during a FIDO presence wait.

### Flashing the ESP32-S3

> [!CAUTION]
> Changing the partition table forces the data partition to be erased on the next flash. That destroys every resident credential, the device PIN, and the user-presence timeout. Re-register the device with each relying party afterwards, and re-run `python3 tools/picokey_config.py phy --up-btn 15`.

The chip must be in ROM download mode. Hold BOOT while plugging it in, and it enumerates as `303a:1001` with `/dev/ttyACM0`. esptool's post-flash reset over the USB-JTAG unit lands the board back in download mode on the Pendrive S3. To boot the app, power-cycle it by unplugging and replugging without holding BOOT.

A leftover `code.py` in the repo root shadows Python's `code` module and breaks `idf.py monitor`. Read the CDC console with a non-blocking open instead.
