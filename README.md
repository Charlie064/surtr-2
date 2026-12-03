# Surtr 2: Ground Station Controller

The ground station controller for ÆSIR, KTH's rocketry association. It controls engine tests and launches from the
pad: it reads pressure transducers, load cells and thermocouples, fires the solenoid valves and the igniter, and
streams telemetry to the operators over Ethernet, CAN bus and LoRa radio.

Surtr 2 is a redesign that fixes the failures the first Surtr board had in the field. It adds protected inputs, an
ignition interlock and a 4-layer layout around an STM32H743 (Cortex-M7, 480 MHz).

**Status: in development.** The MCU sheet is done: power and decoupling, a 25 MHz HSE and 32.768 kHz LSE crystal,
reset, boot (USB DFU), the VBAT backup and SWD debug over both STLINK-V3 and Tag-Connect. The CubeMX project
(system core, clock tree, FDCAN1/2) is on the `dev/firmware-setup` branch. The I/O sheets come next.

![MCU sheet of the Surtr 2 schematic](docs/hardware/mcu-sheet.png)

## Repository

```
hardware/surtr-2/   KiCad 10 project: schematic, PCB, ÆSIR and Surtr logo footprints
firmware/           STM32CubeMX project (firmware.ioc)
docs/hardware/      schematic image
```
