# KN2Q Firmware v1.0.0 for the Quansheng UV-K1 and UV-K5 V3

Custom firmware for supported Quansheng radios using the **PY32F071 MCU**. KN2Q v1.0.0 is based on **F4HWN v4.3.2**, retains its **Egzumer v0.22** lineage, and focuses on practical radio and scanning functions rather than later F4HWN feature development.

The defining change is support for **eleven independent scan banks**. A memory channel can belong to any combination of Banks 1–11, allowing flexible organization without duplicate channel memories.

> [!IMPORTANT]
> This firmware is intended for UV-K1 and UV-K5 V3 hardware using the PY32F071 MCU. It is not intended for the original UV-K5 V1 based on the DP32G030 MCU. Confirm the model and hardware revision before flashing.

## KN2Q v1.0.0

This is the first complete KN2Q release and establishes an independent version line. The F4HWN and Egzumer versions identify its source lineage, not the KN2Q release number.

### KN2Q changes

- Eleven independently selectable scan banks
- Multiple scan-bank memberships per memory channel
- Active modes for no-bank channels (`0`), Banks `1`–`11`, combined `1-11`, and `ALL`
- On-radio `ScAd4` through `ScAd11` menu controls for assigning the current memory channel to extended banks
- Existing `ScAdd1` through `ScAdd3` controls retained for the legacy banks
- Matching KN2Q CHIRP driver with per-channel Bank 1–11 fields
- Compact numeric scan-bank indicator in the top-left status area
- Small-font display for multi-digit and combined bank modes
- One-pixel left inset for the scan-bank indicator
- Firmware identification changed to `KN2Q v1.0.0`

## Supported Radios

- Quansheng UV-K1 using the PY32F071 MCU
- Quansheng UV-K5 V3 using the PY32F071 MCU

This repository continues the PY32F071 port developed by [muzkr](https://github.com/muzkr) and [F4HWN](https://github.com/armel).

## Using the Eleven Scan Banks

### Assign banks on the radio

Select a saved memory channel, open the menu, and use:

- `ScAdd1`, `ScAdd2`, and `ScAdd3` for Banks 1–3
- `ScAd4` through `ScAd11` for Banks 4–11

Set each entry to `ON` or `OFF`. Changing one bank preserves the channel's membership in every other bank. These controls apply to saved memory channels, not frequency/VFO channels.

### Select a scan mode

- `0`: channels assigned to no scan bank
- `1`–`11`: the selected individual bank
- `1-11`: the union of all eleven banks
- `ALL`: every programmed channel

### Assign banks with CHIRP

The matching KN2Q driver exposes Bank 1–11 membership fields for each memory channel. A channel may belong to any combination of banks.

## Major Inherited Features

The KN2Q firmware retains the practical feature set of its F4HWN v4.3.2 base, including:

- Spectrum analyzer
- Broadcast FM radio
- Fast memory and frequency scanning
- Configurable power levels and per-channel TX lock
- Improved S-meter, squelch, AM reception, and audio controls
- Classic, Tiny, Dual, and Main-only display options
- Configurable short- and long-press key actions
- Fox Hunt and Morse Beacon modes
- RF activity logging
- BEAM wireless channel transfer and AirCopy
- VOX and OnePush PTT modes
- K5Viewer screen mirroring, screenshots, and remote control through UV Studio
- Calibration backup and restoration through UV Studio

For descriptions of inherited menus and operating features, see the [F4HWN firmware wiki](https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki). Later F4HWN releases may differ from this v4.3.2-based fork.

## Matching CHIRP Driver

This firmware uses an expanded scan-bank format and must be programmed with the matching KN2Q driver:

**[KN2Q UV-K5 CHIRP Driver](https://github.com/Trinity-Dan/uv-k5-chirp-driver)**

Load the external module named `uvk5_kn2q.py` in CHIRP.

> [!WARNING]
> Do not upload channel or settings data with an incompatible stock or F4HWN CHIRP driver. It may omit or misinterpret the extended scan-bank data. Download with the matching KN2Q driver and save an untouched backup before making changes.

## Downloading a Release

Prebuilt firmware images are available on the repository's [Releases page](https://github.com/Trinity-Dan/uv-k1-k5v3-firmware-kn2q/releases).

Download the image intended for your supported radio and keep the matching driver version with it. Development builds may contain unfinished changes; use a tagged release unless you specifically intend to test current development code.

## Flashing With UV Studio

[UV Studio](https://armel.github.io/uvstudio/) can flash a local firmware image through Web Serial. Use a Chromium-based browser such as Chrome, Edge, Brave, or Opera.

1. Download the correct `.bin` file.
2. Open [UV Studio — Flash Firmware](https://armel.github.io/uvstudio/#flash).
3. Connect a compatible USB programming cable.
4. Put the radio into DFU/flash mode.
5. Choose the option to load a local firmware file.
6. Select the downloaded `.bin` file.
7. Click **Flash Firmware** and select the radio's serial port.
8. Do not disconnect the cable or remove power until flashing is complete.

The radio should restart when the operation finishes.

## Back Up Calibration Data

Calibration data is unique to each radio. Back it up after installing the firmware and before experimenting with other builds.

1. Start the radio normally.
2. Open [UV Studio — Dump Calibration](https://armel.github.io/uvstudio/#dump-calib).
3. Connect to the radio and select **Dump Calibration Data**.
4. Download `calibration.dat`.
5. Rename it to include the model or serial number, especially if you own multiple radios.

Calibration data can be restored through [UV Studio — Restore Calibration](https://armel.github.io/uvstudio/#restore-calib). Never restore calibration data from another radio.

## Recommended First Setup

1. Flash a stable KN2Q firmware release.
2. Perform **Reset All** on the radio.
3. Back up the radio's calibration data.
4. Load `uvk5_kn2q.py` in CHIRP.
5. Download the reset radio and save an untouched CHIRP image.
6. Add or edit a small number of channels and upload them.
7. Confirm normal button, receive, transmit, scanning, and scan-bank operation before completing the configuration.

If a button press unexpectedly causes transmit behavior after changing firmware or programming data, perform **Reset All**, download a fresh image with the matching KN2Q driver, add the desired channels to that fresh image, and upload it.

## Building From Source With Docker

### Requirements

- Docker
- Bash on Linux, macOS, WSL, or Git Bash for Windows

Build the Fusion target with:

```bash
./compile-with-docker.sh Fusion
```

Compiled files are written under:

```text
build/Fusion/
```

Additional CMake options can be appended to the command. For example:

```bash
./compile-with-docker.sh Fusion -DENABLE_SPECTRUM=ON
```

To create a development build:

```bash
./compile-with-docker.sh Fusion -DDEV=ON
```

Development builds are identified as `DEV` in the firmware-information screen.

## Radio Performance

These inexpensive wideband radios do not have the front-end filtering or dynamic range of professional equipment. Strong nearby signals can cause desensitization, distortion, false reception, or poor AM audio. Firmware can improve behavior but cannot eliminate hardware limitations.

Verify output, frequency accuracy, and spectral performance with suitable test equipment before relying on a modified radio for critical communications.

## Credits

This repository is a fork of the [F4HWN custom firmware for the UV-K1 and UV-K5 V3](https://github.com/armel/uv-k1-k5v3-firmware-custom), derived from [Egzumer's UV-K5 firmware](https://github.com/egzumer/uv-k5-firmware-custom) and ultimately from the pioneering open-source work of [DualTachyon](https://github.com/DualTachyon/uv-k5-firmware).

Special thanks to F4HWN, muzkr, Egzumer, DualTachyon, OneOfEleven, fagci, the upstream contributors, and the wider Quansheng experimentation community. KN2Q focuses on practical scanning and operating improvements while keeping the inherited work and authorship clearly recognized.

## Open-Source Development

This project benefits from years of shared amateur-radio and embedded-development work. If you create a derivative version, please keep it open so others can study, test, audit, and improve it.

## Disclaimer

Flashing custom firmware always carries risk. This software is provided without warranty and may malfunction or render a radio temporarily or permanently unusable. You are responsible for confirming hardware compatibility, maintaining backups, and operating the radio in accordance with applicable laws, license conditions, band plans, and equipment requirements.

## License

Copyright 2023 Dual Tachyon and subsequent contributors.

Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). See `LICENSE` for the complete license text.
