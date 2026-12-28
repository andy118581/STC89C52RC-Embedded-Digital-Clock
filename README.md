# STC89C52RC Embedded Digital Clock

A digital clock project developed using the **STC89C52RC 8051 microcontroller** and C language. This project implements timekeeping, calendar management, button-based time adjustment, EEPROM data retention, and UART communication.

## Demo Video

[Watch STC89C52RC Digital Clock Demo](https://youtu.be/uu-dxw24bL8)

## 1. Hardware Platform

| Component | Description |
|---|---|
| Microcontroller | STC89C52RC |
| Oscillator | 11.0592 MHz Crystal |
| Clock Mode | 12T |
| Display | LCD1602 |
| EEPROM | AT24C02 |
| Communication | UART, Software I2C |
| Development Environment | Keil C51 |
| Programming Language | C |

## 2. Features

- **Timekeeping:** Uses Timer0 and timer interrupts to implement software-based timekeeping.
- **Calendar Management:** Supports hour, minute, second, AM/PM, year, month, and day updates, including leap-year calculation.
- **Time Adjustment:** Implements a button-based state machine for adjusting clock and calendar settings.
- **EEPROM Data Retention:** Uses AT24C02 EEPROM to save and restore clock settings after power loss.
- **UART Communication:** Transmits the current time in `HH:MM:SS` format through UART at 4800 baud.
- **LCD1602 Display:** Displays the current time, date, and adjustment status.

## 3. Peripheral Implementation

| Peripheral | Implementation |
|---|---|
| GPIO | Controls LCD1602, buttons, and I2C signal lines |
| Timer0 | 16-bit timer mode with interrupt-based timekeeping |
| Interrupt | Timer0 overflow interrupt |
| UART | Serial communication using Timer1 as baud rate generator |
| Software I2C | Bit-banged I2C communication with AT24C02 |
| EEPROM | Reads and writes clock settings using AT24C02 |
| State Machine | Manages button-based time and date adjustment |

## 4. Project Structure

```text
STC89C52RC-Embedded-Digital-Clock/
│
├── Delay.c / Delay.h
├── I2C.c / I2C.h
├── AT24C02.c / AT24C02.h
├── Key.c / Key.h
├── LCD1602.c / LCD1602.h
├── Timer0.c / Timer0.h
├── UART.c / UART.h
├── Time_Setting.c / Time_Setting.h
├── main.c
│
├── Project.uvproj
└── README.md
```

## 5. Technical Highlights

### Timer0-Based Timekeeping
- Configures Timer0 in 16-bit mode.
- Uses a timer interrupt and software counter to generate a nominal 1-second time base.
- Implements time rollover and calendar updates in software.

### Software I2C and EEPROM
- Implements I2C Start, Stop, byte transmission, byte reception, and ACK/NACK handling.
- Communicates with AT24C02 to store and retrieve clock settings.
- Uses a status marker to identify valid saved data.

### State Machine for Time Adjustment
- Uses multiple states to adjust hours, minutes, seconds, AM/PM, year, month, and day.
- Uses buttons to increment, decrement, and confirm settings.

### UART Communication
- Configures UART in 8-bit mode.
- Uses Timer1 in 8-bit auto-reload mode as the baud rate generator.
- Transmits time information in a readable serial format.

## 6. Development Environment

- Keil µVision
- Keil C51 Compiler
- STC89C52RC Microcontroller

To build the project, open `Project.uvproj` with Keil µVision, compile the source files, and download the generated firmware to the target microcontroller using a compatible programmer.

## 7. Learning Objectives

This project was developed to practice fundamental MCU firmware development concepts, including:

- 8051 microcontroller architecture and GPIO control
- Timer configuration and interrupt handling
- UART serial communication
- Software I2C protocol implementation
- EEPROM read/write operations
- Modular C programming
- State machine design
- Hardware and software integration

## 8. Notes

This project uses Timer0-based software timekeeping rather than a dedicated RTC module. Therefore, its time accuracy depends on the oscillator and interrupt timing, and it is not intended to provide precision real-time clock accuracy.

The project focuses on fundamental 8051 peripheral control and embedded C programming.
