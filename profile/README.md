# Freesbee

An open Zigbee stack for every chip that can run it, and a simple way to turn it into firmware.

Zigbee devices are tied to their silicon: each vendor ships its own SDK and stack, and firmware is
thrown away when the chip changes. Freesbee is one open stack on Zephyr where the chip-specific part
is only a radio driver and a board description.

## Goals

- **One stack for all chips.** A new chip needs an IEEE 802.15.4 driver and a SoC port, not a new stack.
- **Easy firmware.** Describe a device in YAML (chip, pins, sensors, relays, buttons) and get a signed
  image, an OTA file and a full flash image.
- **Open.** A Zephyr module for the stack, plain Zephyr drivers, MCUboot as the bootloader; no vendor
  binaries to build.
- **Reuse existing hardware.** Cheap plugs, sensors and thermostats get open firmware with OTA updates.

## Features

- End device, router and coordinator roles, Green Power, OTA, security, the common ZCL clusters
- Sleepy end devices with deep sleep
- NCP back ends (Z-Stack ZNP, EZSP) for use behind Zigbee2MQTT
- OTA through MCUboot, standard `.zigbee` files
- Host builds on `native_sim` with an emulated radio medium

## Supported chips

| Vendor | Chip |
| --- | --- |
| Telink | TLSR8258, TLSR8269 |
| Nordic | nRF52840 |
| Espressif | ESP32-H2, ESP32-C6 |
| STMicroelectronics | STM32WB55 |
| Bouffalo Lab | BL702 |
| Phyplus | PHY6252 |
| WCH | CH579 |
| Silicon Labs | EFR32 |

Support level differs from chip to chip; see the repository READMEs for what is verified on hardware.
