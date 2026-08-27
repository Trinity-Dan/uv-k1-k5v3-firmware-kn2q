# KN2Q Firmware for the Quansheng UV-K1 and UV-K5 V3

Custom firmware for Quansheng radios based on the **PY32F071 MCU**, derived from the F4HWN Fusion firmware.

The primary change in this fork is support for **eleven independent scan banks**. A memory channel can belong to any combination of Scan Banks 1–11, allowing flexible channel organization without creating duplicate memories.

> [!IMPORTANT]
> This firmware is intended for supported **UV-K1 and UV-K5 V3 hardware using the PY32F071 MCU**. It is not intended for the original UV-K5 V1 hardware based on the DP32G030 MCU. Confirm your radio model and hardware revision before flashing.

## What This Fork Adds

- Eleven independently selectable scan banks
- Multiple scan-bank memberships for each memory channel
- On-radio selection and control of the expanded scan banks
- Compatibility with the matching KN2Q CHIRP driver
- The features and improvements inherited from F4HWN Fusion

Eleven scan banks make it possible to organize channels by location, service, activity, or operating role while allowing a frequently used channel to appear in several banks. For example, one channel could be included in local, travel, event, or emergency-monitoring banks without being programmed more than once.

## Supported Radios

- Quansheng UV-K1 using the PY32F071 MCU
- Quansheng UV-K5 V3 using the PY32F071 MCU

This repository continues the PY32F071 port developed by [muzkr](https://github.com/muzkr) and [F4HWN](https://github.com/armel).

## Major Inherited Features

This fork retains the broad feature set of F4HWN Fusion, including:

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

For detailed descriptions of the inherited menus and operating features, see the [F4HWN firmware wiki](https://github.com/armel/uv-k1-k5v3-firmware-custom/wiki).

## Matching CHIRP Driver

This firmware uses an expanded scan-bank format and must be programmed with the matching KN2Q CHIRP driver:

**[KN2Q UV-K5 CHIRP Driver](https://github.com/Trinity-Dan/uv-k5-chirp-driver)**

> [!WARNING]
> Do not use an incompatible F4HWN or stock CHIRP driver to upload channel or settings data to this firmware. It may interpret the scan-bank data incorrectly. Download from the radio with the matching KN2Q driver and save an untouched backup before making changes.

## Downloading a Release

Prebuilt firmware images are available on the repository's [Releases page](https://github.com/Trinity-Dan/uv-k1-k5v3-firmware-kn2q/releases).

Download the firmware image intended for your supported radio and keep the matching driver version with it. Development builds may contain unfinished changes; use a normal tagged release unless you specifically intend to test current development code.

## Flashing With UV Studio

[UV Studio](https://armel.github.io/uvstudio/) can flash a local firmware image from a desktop web browser using Web Serial. A Chromium-based browser such as Chrome, Edge, Brave, or Opera is recommended.

1. Download the correct `.bin` file from this repository.
2. Open [UV Studio — Flash Firmware](https://armel.github.io/uvstudio/#flash).
3. Connect a compatible USB programming cable.
4. Put the radio into **DFU/flash mode**.
5. In UV Studio, choose the option to load a local firmware file.
6. Select the downloaded `.bin` file.
7. Click **Flash Firmware** and select the radio's serial port.
8. Do not disconnect the cable or remove power until flashing is complete.

The radio should restart when the operation finishes.

## Back Up Calibration Data

Calibration data is unique to the individual radio. Back it up after installing the firmware and before experimenting with other firmware builds.

1. Start the radio in normal operating mode.
2. Open [UV Studio — Dump Calibration](https://armel.github.io/uvstudio/#dump-calib).
3. Connect to the radio and select **Dump Calibration Data**.
4. Download the resulting `calibration.dat` file.
5. Rename it to include the radio model or serial number, especially if you own more than one radio.

Calibration data can be restored through [UV Studio — Restore Calibration](https://armel.github.io/uvstudio/#restore-calib). Never restore calibration data taken from a different radio.

## Recommended First Setup

1. Flash a stable KN2Q firmware release.
2. Back up the radio's calibration data.
3. Load the matching KN2Q driver in CHIRP.
4. Download the radio and save an untouched CHIRP image.
5. Make a small test change and upload it.
6. Confirm normal receive, transmit, scanning, and scan-bank operation before completing the rest of the programming.

## Building From Source With Docker

### Requirements

- Docker
- Bash on Linux, macOS, WSL, or Git Bash for Windows

Build the Fusion target with:

```bash
./compile-with-docker.sh Fusion
```

The build script creates the Docker image when necessary, performs a clean CMake configuration, and writes the compiled files under:

```text
build/Fusion/
```

Additional CMake options can be appended to the command. For example:

```bash
./compile-with-docker.sh Fusion -DENABLE_SPECTRUM=ON
```

To create the rolling development build:

```bash
./compile-with-docker.sh Fusion -DDEV=ON
```

Development builds are identified as `DEV` in the firmware information screen.

## Radio Performance

These radios are inexpensive wideband transceivers and do not have the front-end filtering or dynamic range of professional equipment. Strong nearby signals can cause desensitization, distortion, false reception, or poor AM audio. Firmware can improve behavior but cannot eliminate the radio's hardware limitations.

Verify output, frequency accuracy, and spectral performance with appropriate test equipment before relying on a modified radio for critical communications.

## Credits

This repository is a fork of the [F4HWN custom firmware for the UV-K1 and UV-K5 V3](https://github.com/armel/uv-k1-k5v3-firmware-custom), which was derived from [Egzumer's UV-K5 firmware](https://github.com/egzumer/uv-k5-firmware-custom) and ultimately from the pioneering open-source work of [DualTachyon](https://github.com/DualTachyon/uv-k5-firmware).

Special thanks to F4HWN, muzkr, Egzumer, DualTachyon, OneOfEleven, fagci, the many upstream contributors, and the wider Quansheng experimentation community. This fork focuses on extending the multi-bank scan system to eleven banks while keeping the upstream work and authorship clearly recognized.

## Open-Source Development

This project benefits from years of shared amateur-radio and embedded-development work. If you create a derivative version, please keep it open so others can study, test, audit, and improve it.

## Disclaimer

Flashing custom firmware always carries risk. This software is provided without warranty and may malfunction or render a radio temporarily or permanently unusable. You are responsible for confirming hardware compatibility, maintaining backups, and operating the radio in accordance with applicable laws, license conditions, band plans, and equipment requirements.

## License

Copyright 2023 Dual Tachyon and subsequent contributors.

Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). See the repository's `LICENSE` file for the complete license text.
