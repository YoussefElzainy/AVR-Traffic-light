# AVR Traffic Light

A traffic light with a two-digit countdown, written in C for the ATmega32A and simulated in Proteus.

## Overview Diagram

![AVR Traffic Light overview diagram](docs/overview.png)

## Sequence

Green (30 s), yellow (10 s), red (30 s), then repeat.

## Connections

| Pins | Function |
|---|---|
| PORTA | Tens digit, seven-segment display |
| PORTC | Units digit, seven-segment display |
| PB0, PB1, PB2 | Green, yellow and red LEDs |

## Files

| File | Contents |
|---|---|
| `main.c` | Source code |
| `traffic light.hex` | Compiled image |
| `task five.pdsprj` | Proteus project |

![Schematic](image.png)
