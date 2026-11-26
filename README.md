# STM32F405 Custom Drone Flight Controller

A custom-designed, multi-interface drone flight controller built around the **STM32F405RGT6** microcontroller. Designed in KiCad, this project integrates essential flight-control hardware, onboard motion and environmental sensors, external navigation interfaces, CAN communication, SPI flash storage, USB connectivity and eight ESC signal outputs.

The project focuses on developing a compact, modular flight-controller PCB with dedicated interfaces for external peripherals, debugging and hardware expansion.

---

## Project Overview

This project involves the hardware design and PCB development of a custom drone flight controller intended to provide the core electronics and communication interfaces required for a multirotor flight-control system.

The board uses an STM32F405RGT6 microcontroller as its main processing unit, with an onboard IMU, magnetometer and barometric pressure sensor. It also provides dedicated connectors for GPS, dual telemetry, CAN communication, I²C peripherals, receiver input, buzzer and eight ESC signal outputs.

The PCB is designed using a four-layer architecture to support signal routing, power distribution and ground-plane continuity.

**Project Type:** Custom Embedded Hardware / Drone Flight Controller
**Microcontroller:** STM32F405RGT6
**PCB Design Software:** KiCad
**PCB Architecture:** 4-Layer PCB
**Board Dimensions:** Approximately 55 × 55 mm
**Design Status:** Hardware design and PCB development

---

## Key Features

- STM32F405RGT6 32-bit ARM Cortex-M4 microcontroller.
- Onboard MPU-6050 6-axis motion sensor.
- MMC5883MA 3-axis magnetometer.
- BMP280 barometric pressure sensor.
- W25Q128JV 128-Mbit SPI NOR flash memory.
- Eight dedicated ESC signal output connectors.
- Dedicated GPS interface with UART and I²C connectivity.
- Two independent UART telemetry interfaces.
- CAN bus interface using SN65HVD230 transceiver.
- External I²C peripheral connector.
- Dedicated receiver signal interface.
- USB Type-C connectivity.
- SWD programming and debugging interface.
- BOOT and RESET support.
- Onboard 3.3V regulation using AP2112K.
- USB ESD protection.
- External 5V power input provision.
- Four-layer PCB design.

---

## Hardware Architecture

### 1. Main Microcontroller

**STM32F405RGT6**

The STM32F405RGT6 serves as the primary processing unit of the flight controller.

Key hardware features:

- ARM Cortex-M4 processor with FPU.
- External 8 MHz crystal oscillator.
- Native USB Full-Speed interface.
- SPI interface for external flash memory.
- I²C interface for onboard and external sensors.
- UART interfaces for GPS and telemetry.
- CAN interface through an external transceiver.
- Dedicated GPIO connections for ESC outputs, receiver inputs and control signals.
- SWD interface for programming and debugging.

### 2. Inertial Measurement Unit

**MPU-6050**

The MPU-6050 provides:

- 3-axis accelerometer measurements.
- 3-axis gyroscope measurements.
- I²C communication.
- Interrupt output connection to the microcontroller.

It provides the motion-sensing hardware required for estimating the drone's movement and orientation.

### 3. Magnetometer

**MMC5883MA**

The MMC5883MA provides 3-axis magnetic-field measurements.

Features:

- I²C communication.
- 3.3V operation.
- Dedicated interrupt connection.
- External compass support through the GPS/I²C interface.

### 4. Barometric Pressure Sensor

**BMP280**

The BMP280 provides:

- Barometric pressure measurement.
- Temperature measurement.
- I²C communication.

These measurements can be used for altitude estimation when supported by the flight-control software.

### 5. External Flash Memory

**W25Q128JV**

The board incorporates a 128-Mbit (16-MB) SPI NOR flash memory device.

Features:

- SPI communication.
- Non-volatile storage.
- 3.3V operation.
- Dedicated chip-select connection.

The memory provides additional storage capacity for applications such as logging and configuration data, subject to firmware implementation.

---

## Communication Interfaces

### GPS Interface

Dedicated 6-pin JST-PH connector.

| Pin | Signal |
| --- | ------ |
| 1   | +5V    |
| 2   | GND    |
| 3   | GPS TX |
| 4   | GPS RX |
| 5   | SDA    |
| 6   | SCL    |

The interface supports GPS UART communication and an I²C connection for an external compass.

### Telemetry Interfaces

Two independent telemetry connectors are provided.

**TELEM1 – J3**

| Pin | Signal |
| --- | ------ |
| 1   | +5V    |
| 2   | TX1    |
| 3   | RX1    |
| 4   | GND    |

**TELEM2 – J4**

| Pin | Signal |
| --- | ------ |
| 1   | +5V    |
| 2   | TX2    |
| 3   | RX2    |
| 4   | GND    |

Both interfaces provide UART connectivity for external telemetry modules.

### CAN Interface

The CAN communication interface uses the SN65HVD230 CAN transceiver.

**CAN Connector – J6**

| Pin | Signal |
| --- | ------ |
| 1   | +5V    |
| 2   | CANH   |
| 3   | CANL   |
| 4   | GND    |

The transceiver provides the physical-layer interface between the STM32 CAN controller and an external CAN bus.

### External I²C Interface

**I²C Connector – J7**

| Pin | Signal |
| --- | ------ |
| 1   | +5V    |
| 2   | SDA    |
| 3   | SCL    |
| 4   | GND    |

This connector provides an interface for additional I²C peripherals.

### Receiver Interface

**Receiver Connector – J8**

A dedicated 5-pin connector is provided for receiver signal connections.

| Pin | Signal |
| --- | ------ |
| 1   | REC.2  |
| 2   | REC.3  |
| 3   | REC.4  |
| 4   | REC.5  |
| 5   | REC.6  |

The receiver interface provides individual signal connections to the microcontroller.

### ESC Signal Outputs

The PCB provides eight individual 3-pin ESC connectors.

| Connector | Signal |
| --------- | ------ |
| J14       | ESC1   |
| J15       | ESC2   |
| J16       | ESC3   |
| J17       | ESC4   |
| J18       | ESC5   |
| J19       | ESC6   |
| J20       | ESC7   |
| J21       | ESC8   |

Each connector provides an ESC signal connection and ground. The ESC1 connector also provides the selected BEC 5V input connection.

The 5V pins of the remaining seven ESC connectors are intentionally left unconnected to avoid directly paralleling independent ESC BEC outputs.

---

## USB and Programming Interfaces

### USB Type-C

The board includes a USB Type-C receptacle connected to the STM32F405 native USB Full-Speed peripheral.

Features:

- USB D+ and D− connections.
- CC1 and CC2 configuration resistors.
- ESD protection.
- USB VBUS power-path diode.
- USB connectivity for supported programming and communication functions.

### SWD Debugging Interface

**SWD Connector – J11**

| Pin | Signal |
| --- | ------ |
| 1   | +3.3V  |
| 2   | SWDIO  |
| 3   | SWCLK  |
| 4   | NRST   |
| 5   | GND    |

The interface supports programming, debugging and firmware recovery using an external SWD debugger.

### Boot and Reset

The board incorporates a BOOT control and reset circuitry to support microcontroller boot-mode selection and recovery.

---

## Power Management

The board incorporates an onboard AP2112K 3.3V LDO regulator for powering the microcontroller and 3.3V circuitry.

Power-related hardware includes:

- 5V input provision through an external 2-pin connector.
- ESC1 BEC 5V input provision.
- USB VBUS power-path diode.
- 3.3V regulation.
- Local decoupling capacitors.
- Power-rail filtering and protection components.

**Power-source isolation is still under development.** The final ESC BEC and external 5V source-selection arrangement must be verified before PCB manufacturing. Independent BEC outputs must not be directly connected in parallel.

The VTX and camera are intended to be connected separately and are not included as onboard peripheral connectors in this PCB revision.

---

## PCB Design

The PCB was developed using KiCad with a four-layer architecture.

**Layer arrangement:**

| Layer  | Purpose                                |
| ------ | -------------------------------------- |
| F.Cu   | Component placement and signal routing |
| In1.Cu | Internal ground plane                  |
| In2.Cu | Power distribution and signal routing  |
| B.Cu   | Bottom-side signal routing             |

The PCB includes:

- Surface-mount components.
- Dedicated sensor placement.
- USB Type-C connector.
- JST-PH peripheral connectors.
- 2.54 mm ESC signal headers.
- SWD programming header.
- External power connector.
- Mounting holes.
- Ground and power distribution zones.

The design uses separate schematic sheets for the MCU, sensors, power and external connectors.

---

## Main Components

| Component        | Part Number   | Function                         |
| ---------------- | ------------- | -------------------------------- |
| Main MCU         | STM32F405RGT6 | Main processing unit             |
| IMU              | MPU-6050      | Accelerometer and gyroscope      |
| Magnetometer     | MMC5883MA     | Magnetic-field sensing           |
| Barometer        | BMP280        | Pressure and temperature sensing |
| SPI Flash        | W25Q128JV     | Non-volatile storage             |
| CAN Transceiver  | SN65HVD230    | CAN physical interface           |
| 3.3V LDO         | AP2112K-3.3   | Voltage regulation               |
| USB Protection   | PESD5V0L1UL   | ESD protection                   |
| USB Power Diode  | 1N5819WS      | USB VBUS power path              |
| External Crystal | 8 MHz         | MCU clock source                 |

---

## Future Improvements

- Finalize reverse-current protection and power-source selection.
- Complete electrical and thermal validation of the 5V power architecture.
- Manufacture and assemble the PCB.
- Perform power-rail and short-circuit checks.
- Verify MCU programming and USB communication.
- Test individual sensor and communication interfaces.
- Integrate compatible flight-control firmware.
- Validate ESC signal generation and receiver input.
- Conduct controlled hardware and flight testing.

---

## Tools and Technologies

- **KiCad** – Schematic capture and PCB design.
- **STM32F405** – Main microcontroller platform.
- **PCB Design** – Four-layer routing, power distribution and grounding.
- **Embedded Hardware** – Sensor integration and peripheral interfaces.
- **Electronics Debugging** – Multimeter-based power and continuity checks.

---

## Disclaimer

This project represents a custom flight-controller hardware design. A completed PCB layout does not establish that the hardware has been manufactured, electrically validated or flight-tested.

The power architecture, component ratings, connector pinouts, electrical clearances and assembly details should be verified before fabrication and operation.

**This project is intended for hardware development, learning and experimentation.**
