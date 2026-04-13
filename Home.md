Welcome to the Mazduino wiki!

## Overview

Mazduino is an open-source Engine Control Unit (ECU) platform designed for automotive enthusiasts and developers. It's compatible with firmware from rusEFI and Speeduino, and can be tuned using Tuner Studio software.

## Board Variants

### Mazduino Compact

The Mazduino Compact is designed for **4-cylinder engines with full sequential injection and ignition**. This compact ECU provides complete engine management for 4-channel applications.

#### Available Versions:
- **v1.0** - Initial testing version
- **v1.1** - Fixed USB-C connection, corrected silkscreen typo
- **v1.2** - Added main relay output, spare analog input, jumper footprint
- **v2.0** - 33-pin Yamaha automotive connector, larger 12V capacitor
- **v2.1** - High-current MOSFET, knock sensor support, CAN bus, VBAT backup
- **v2.2** - High-side MOSFET for 12V switching control
- **v2.3** - MCU mapping fix and layout optimization
- **v2.4** - Hall input optimization, knock and TPS pin mapping changes
- **v2.5** - Hall/analog input optimization, high-side output pin mapping update

#### Downloads:
- **v2.5 (Latest)**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v2.5/Schematics.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/compact-2-5-ibom.html)
- **v2.4**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v2.4/Schematics.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/compact-2-4-ibom.html)
- **v2.3**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v2.3/Schematics.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/compact-2-3-ibom.html)
- **v2.2**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v2.2/schematic.pdf) | [PCB](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v2.2/pcb.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/compact-2-2-ibom.html)
- **v2.1**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v2.1/Schematics.pdf)
- **v2.0**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v2.0/Schematics.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/compact-2-0-ibom.html)
- **v1.3**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v1.3/schematic.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/compact-1-3-ibom.html)
- **v1.2**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v1.2/schematic.pdf) | [BOM](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v1.2/BOM_v1.2.pdf)
- **v1.1**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v1.1/schematic.pdf) | [PCB](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v1.1/pcb.pdf) | [BOM](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v1.1/BOM_COMPACT.pdf)
- **v1.0**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v1.0/schematic.pdf) | [PCB](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v1.0/pcb_draw.pdf) | [BOM](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Compact/v1.0/BOM_COMPACT.pdf)
*Other versions Interactive BOM will be available soon*

### Mazduino Mini 6Ch

The Mazduino Mini 6Ch is specifically designed for **6-cylinder engines with full sequential injection and ignition**. This board provides complete engine management for 6-channel applications.

#### Features:
- STM32F407 processor
- 6 Channel Coil outputs (Smart Coil compatible)
- 6 Channel Injector outputs
- ETB1 and ETB2 support
- Knock sensor support
- TPS1/TPS2, PPS1/PPS2 inputs
- 48-pin Yamaha ECU connector

#### Available Versions:
- **v1.0** - Initial release
- **v1.1** - Fixed USB D+/D-, added spare analog inputs, AC switch improvement
- **v1.2** - Improved capacitor footprint, main relay output, DRV8825 schema fix
- **v1.3** - Added ETB and Knock sensor support
- **v1.3B** - MCU upgrade to STM32F427VGT6, additional analog input for TPS2/ETB, optimized hardware design
- **v1.4** - TPS/PPS support, dual TLE9201SG motor drivers, removed DRV8825 support

#### Downloads:
- **v1.4 (Latest)**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Mini-6CH/v1.4/Schematics.pdf) | [PCB](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Mini-6CH/v1.4/pcb.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/mini6ch-1-4-ibom.html)
- **v1.3B**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Mini-6CH/v1.3B/Schematics.pdf) | [PCB](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Mini-6CH/v1.3B/pcb.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/mini6ch-1-3B-ibom.html)
- **v1.3**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Mini-6CH/v1.3/Schematics.pdf) | [PCB](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Mini-6CH/v1.3/pcb.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/mini6ch-1-3-ibom.html)
- **v1.2**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Mini-6CH/v1.2/Schematics.pdf) | [PCB](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Mini-6CH/v1.2/pcb.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/mini6ch-1-2-ibom.html)

** Other versions Interactive BOM will be available soon*

### Mazduino Lite Edition

The Mazduino Lite Edition is a compact ECU designed for **4-cylinder engines with full sequential injection and wasted spark ignition** or **1-2 cylinder motorcycles with individual ignition control**. This lightweight version provides essential engine control features in a smaller form factor.

#### Features:
- STM32F407 processor
- 2 Channel Ignition - Wasted Spark (Smart Coil/Coil On Plug/IGBT for Dumb Coil)
- 4 Channel Injector outputs - Full Sequential Injection
- Compact board size: 72mm x 74.7mm
- 33-pin Yamaha automotive connector
- VR Conditioner support, CAN bus, SD card
- Internal Baro Pressure Sensor (v0.2+)

#### Available Versions:
- **v0.1** - Initial release ⚠️ **Contains IGBT design issue for dumb coils**
- **v0.2** - **Critical IGBT Fix** - Resolved footprint error, added baro sensor

#### Downloads:
- **v0.2 (Latest)**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Lite/v0.2/Schematics.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/lite-0-1-ibom.html)
- **v0.1**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Lite/v0.1/Schematics.pdf) | [Interactive BOM](https://www.mazduino.com/ibom/lite-0-1-ibom.html)

#### Important Notes:
- **v0.1**: Contains IGBT footprint design error that prevents use with dumb coils. ✅ **Still works perfectly** with Coil on Plug (CoP) or Smart Coil configurations.
- **v0.2**: **Critical fix** - Updated IGBT footprint from Dpak 252 to d2pak 262 for proper IGBT functionality with dumb coils.

### Mazduino Display

The Mazduino Display is a **dedicated dashboard ECU display module** that shows real-time vehicle data retrieved from the main ECU. It provides comprehensive monitoring and data visualization for your engine management system.

#### Available Versions:
- **v1.0** - Initial display module release
- **v1.1** - Improved design and compatibility
- **v1.2** - Latest revision with enhanced features

#### Downloads:
- **v1.2 (Latest)**: [Interactive BOM](https://www.mazduino.com/ibom/mazduino-display-1-2.html)
- **v1.1**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Display/v1.1/Schematics.pdf) | [BOM](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Display/v1.1/BOM.pdf)
- **v1.0**: [Schematic](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Display/v1.0/Schematics.pdf) | [BOM](https://github.com/amrikarisma/Mazduino/blob/main/Mazduino-Display/v1.0/BOM.pdf)

## Getting Started

1. Choose the appropriate Mazduino board for your application
2. Download the schematic and BOM for your chosen version
3. Order PCB and components
4. Assemble the board
5. Flash firmware (rusEFI or Speeduino)
6. Configure using Tuner Studio

## Firmware Downloads

### rusEFI Firmware Options:

**Official rusEFI Firmware:**
- Use **mega100-F4** or **F407 Discovery** official builds from [rusEFI Build Server](https://rusefi.com/build_server/)

**Custom Mazduino Firmware:**
- Download custom firmware optimized for Mazduino boards: [Mazduino Custom Firmware](https://github.com/amrikarisma/fw-custom-mazduino/actions/workflows/build-firmware.yaml)

### Speeduino Firmware:
**Custom Speeduino Firmware:**
- Download custom Speeduino firmware for Mazduino: [Speeduino Custom Releases](https://github.com/amrikarisma/speeduino-custom/releases)
- *Note: Mazduino ECU does not support official Speeduino firmware, only custom version*

## Resources

- **Official Website**: [mazduino.com](https://www.mazduino.com)
- **Documentation**: [wiki.mazduino.com](https://wiki.mazduino.com)
- **rusEFI**: [rusefi.com](https://rusefi.com/)
- **Speeduino**: [speeduino.com](https://speeduino.com/home/)
- **Tuner Studio**: [tunerstudio.com](https://www.tunerstudio.com/)
