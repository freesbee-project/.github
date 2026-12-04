# Freesbee

An open Zigbee stack for every chip that can run it, and a simple way to turn it into firmware.

Zigbee devices are tied to their silicon: each vendor ships its own SDK, its own stack and its own
tooling, and a firmware written for one chip is thrown away when the chip changes. Freesbee aims at
the opposite: one open stack, built on Zephyr, with the chip-specific part reduced to a radio driver
and a board description.

## Goals

- **One stack for all chips.** The same MAC/NWK/APS/ZDO/ZCL code runs on every supported chip. A new
  chip needs an IEEE 802.15.4 driver and a SoC/board port, not a new stack.
- **Easy firmware.** Describe a device in YAML (chip, pins, sensors, relays, buttons) and get a
  signed image, an OTA file and a full flash image. Changing the board means editing the pins;
  changing the chip means changing one line.
- **Open and upstreamable.** The stack is a Zephyr module, the drivers are plain Zephyr drivers, the
  bootloader is MCUboot. Nothing needs a vendor binary to build.
- **Reuse existing hardware.** Cheap mass-market devices (plugs, sensors, thermostats, bulbs) get
  open firmware with OTA updates instead of staying on the stock cloud firmware.

## What it can do

- Zigbee end device, router and coordinator roles; Green Power, OTA, security and the ZCL clusters
  needed for lights, plugs, switches, sensors, thermostats, IAS devices and more.
- Sleepy end devices with deep sleep and retained state.
- NCP back ends (Z-Stack ZNP, EZSP) so a chip can serve as a coordinator behind Zigbee2MQTT and
  similar software.
- OTA updates through MCUboot, with the images packed as standard `.zigbee` files.
- A search window: a device outside a network searches for one only while the window is open (after
  power-on or a service-button hold), instead of draining the battery forever.
- Device libraries independent of the radio: energy meters, climate displays, Tuya MCU bridge, and so
  on, exposed over Zigbee through a thin bridge layer.
- Host builds on `native_sim` with an emulated radio medium, so the stack can be tested without
  hardware.

## Supported chips

| Vendor | Chip | Notes |
| --- | --- | --- |
| Telink | TLSR8258, TLSR8269 | TC32 core; needs the TC32 LLVM toolchain and the TC32 MCUboot port |
| Nordic | nRF52840 | including the nice!nano / Pro Micro board |
| Espressif | ESP32-H2, ESP32-C6 | |
| STMicroelectronics | STM32WB55 | |
| Bouffalo Lab | BL702 | |
| Phyplus | PHY6252 (PHY62x2) | Ai-Thinker PB-03F |
| WCH | CH579 | |
| Silicon Labs | EFR32 | ZB-GW04 coordinator |

The firmware builder (`freesbee-builder`) currently targets TLSR8258, nRF52840, ESP32-H2, ESP32-C6,
STM32WB55, BL702 and PHY6252. The other chips are supported at the driver and stack level and are
built from the samples in `zephyr-zigbee`.

Support level differs from chip to chip; the per-repository READMEs and the documentation say what
has been verified on hardware.

## Repositories

| Repository | What it is |
| --- | --- |
| [`zephyr`](https://github.com/freesbee-project/zephyr) | Zephyr fork, branch `ieee802154`: IEEE 802.15.4 drivers, SoCs and boards for the chips above, including the architectures upstream lacks (TC32). It carries no Zigbee stack. |
| [`zephyr-zigbee`](https://github.com/freesbee-project/zephyr-zigbee) | The Zigbee stack as an out-of-tree Zephyr module, with samples and tests. |
| [`zephyr-iot-drivers`](https://github.com/freesbee-project/zephyr-iot-drivers) | Zephyr module with sensor, display and Tuya MCU drivers and libraries, and bridges that expose them over Zigbee or BLE. |
| [`mcuboot`](https://github.com/freesbee-project/mcuboot) | MCUboot fork (branch `freesbee-mcuboot`) with the TC32 and board support needed for OTA and serial recovery. |
| [`freesbee-builder`](https://github.com/freesbee-project/freesbee-builder) | ESPHome-like builder: a YAML device description becomes a Zephyr project and a signed image. |
| [`device-firmware-samples`](https://github.com/freesbee-project/device-firmware-samples) | Ready firmware for real devices (plugs, temperature and humidity sensors, thermostats), built on GitHub Actions. |
| [`freesbee-project.github.io`](https://github.com/freesbee-project/freesbee-project.github.io) | Project site and documentation. |

## How the pieces fit

    freesbee-builder  --generates-->  application (Zephyr project)
                                           |
              zephyr-zigbee  +  zephyr-iot-drivers   (modules)
                                           |
                    zephyr (ieee802154 branch): radio drivers, SoCs, boards
                                           |
                                        mcuboot

The stack knows nothing about specific devices or boards. Boards, pins and device behaviour live in
the builder, the samples and the driver libraries, so adding a board never touches the stack.

## Getting started

1. Pick a ready device in `device-firmware-samples`, or write a YAML file for
   `freesbee-builder` (`examples/` has plugs, sensors, switches, lights and more).
2. Build it: `freesbee-builder build device.yaml -o build`. Or use a west workspace with the
   manifest from `device-firmware-samples`.
3. Flash the full image once, then update over the air with the `.zigbee` file.

## Contributing

Issues and pull requests are welcome in every repository. The most useful contributions are a new
chip port (radio driver, SoC, board, MCUboot support), a new device description, and hardware
test reports.

## License
