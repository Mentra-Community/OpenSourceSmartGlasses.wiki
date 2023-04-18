# Build Guide for the Open Source Smart Glasses V1

Here, we explain how to built the OSSG v1. There is also more links and info on the [TeamOpenSmartGlasses website](https://teamopensmartglasses.com/links-and-resources/).

* Firmware (runs on ESP32)
* Mechanical (3D printed frames)
* Electronics (Ordering PCB + soldering components)

## Firmware

To understand and flash the firmware, [follow the relevant REAME for the latest release branch](https://github.com/TeamOpenSmartGlasses/OpenSourceSmartGlasses/tree/release-v1.1/electronics_and_firmware/esp32_firmware_v0p3/ossg_firmware_mcu)

## Mechanical

To build the frames, [flow the relevant README for the latest release branch](https://github.com/TeamOpenSmartGlasses/OpenSourceSmartGlasses/tree/release-v1.1/mechanical).

## Electronics

1. Read our [FAQ page](https://github.com/TeamOpenSmartGlasses/OpenSourceSmartGlasses/wiki/FAQ) to make sure you understand what display hardware is required

2. Order boards, the gerbers are here: [OSSG v1.1 Gerbers](https://github.com/TeamOpenSmartGlasses/OpenSourceSmartGlasses/tree/release-v1.1/electronics_and_firmware/OSSG_v0p5/gerbers)

3. Order PCB components parts using the [LCSC BOM](https://github.com/TeamOpenSmartGlasses/OpenSourceSmartGlasses/blob/release-v1.1/electronics_and_firmware/OSSG_v0p5/lcsc_upload_v0p5.csv) or from the [OSSG parts list](https://teamopensmartglasses.com/links-and-resources/)

4. Have the boards assembled, or assemble the boards yourself.

5. Unsolder the JST header from the display driver, and solder wires directly to the display power and display signals on the OSSG boards. Use this display: https://www.sz-sonicom.com/productinfo/689881.html

6. Use VSCode and PlatformIO to flash the firmware onto the boards.