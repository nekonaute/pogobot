# Pogobot API v2.8 installer

This package is for Pogobot v3 heads with 2 MiB of flash. It includes the
combined bootloader and separate gateware and Pogobios images for the robot
and remote. The embedded bootloader BIOS and the normal BIOS both report
`v2.8`.

## What changed since v2.7

- IR firmware uploads verify the entire image before marking it bootable.
  The robot can retain verified chunks across retries while powered and use
  Reed–Solomon parity to recover missing chunks.
- The raw flash API exposes 5,888 pages of 256 bytes and takes `uint16_t`
  page IDs. Rebuild applications with the matching SDK. Erasing the user
  region erases any PFFS files stored there.
- The Pogobios and SDK program linker window is 96 KiB. The runtime still
  shares 128 KiB of SRAM between code, data, and stack.
- Pogobios can manage PFFS files, install a saved controller, and broadcast
  files over IR. Pogolib and the SDK include the shared PFFS file and log APIs.

See the [software guide](../../readme.md#pffs-file-commands) and
[IR upload guide](../../../readme-irRemote.md) for commands and usage.

## Install

Connect the programmer to the intended v3 device and run these commands from
this directory. Choose the script for your device.

```sh
sha256sum -c SHA256SUMS
./program_robot.sh
# For a remote instead:
# ./program_remote.sh
```

The scripts require `iceprog`. With an Apptainer image that includes it, run
`apptainer exec --cleanenv /path/to/pogobot.sif ./program_robot.sh` or use the
remote script. Installation replaces the bootloader, gateware, and firmware
and writes the validity marker. The scripts use physical flash offsets
`0x00000`, `0x40000`, `0x60000`, and `0x88000` respectively.

On the serial console, look for `Pogolib Version : v2.8`. For
`rc_flash_robot`, use the matching robot firmware, remote firmware, and SDK
tools. The matching SDK keeps the existing `make connect TTY=...` workflow.

## Build provenance

The software images were built with SiFive RISC-V GCC 10.1.0 from commit
`118dead2e44dd1c07b677b0590bb02ab0214e9f6`. They reuse the v3 Lite gateware
(21 MHz, 128 KiB SRAM) from the PFFS review builds. The robot and the BIOS
embedded in the bootloader are 93,036 bytes each. The remote BIOS is
77,172 bytes. The combined bootloader embeds its BIOS at `0x20000`.

To rebuild from source, check out the commit above in a fresh worktree and
run the following from its `Software` directory with the build tools installed.
The SDK is generated in `sdk/build_sdk`.

```sh
./pogosoc.py --target=pogobotv3 --cpu-variant=lite --bootloader --build
./pogosoc.py --target=pogobotv3 --cpu-variant=lite --build
./pogosoc.py --target=pogobotv3 --cpu-variant=lite --remocon --build
make -C sdk all TARGET=pogobotv3
./binary_installation/tools/create_new_version.sh -v 2.8
```

These images passed cross-build, checksum, and bootloader embedding checks.
Both installer scripts were tested with a simulated programmer. Hardware
validation of these exact images is pending.
