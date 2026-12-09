# STM32 Production Releases

Dedicated repository for signed STM32 firmware distribution.

## Target Hardware

- MCU: STM32F103RBT6
- Flash: 128 KiB
- Flash page size: 1 KiB

## Firmware Layout

| Artifact | Load Address |
|---|---|
| bootloader.bin | 0x08000000 |
| application_a.bin | 0x08004400 |
| application_b.bin | 0x08012400 |

## Source References

Bootloader:
f2c45636fcbe81ce14bc533c852499ba964d1bdc

Application A:
a2faf231cf3a6c11452ec220ff4f212b343c848c

Application B:
29d5be67a4bedfa78ce1cde225ab9137034d0d73

## Release Status

Development integration firmware.
Derived from cached integration-test ELF builds.
Build reproducibility and physical production qualification
are pending.

## Release Security

Release payloads are verified using SHA-256.
Release manifests are signed using Ed25519.
Private signing keys must never be committed.

The signed manifest and detached signature are published
as GitHub Release assets after the release commit is finalized.
