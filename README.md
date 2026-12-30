# STM32 CAN Node

This project is a small STM32 board for sending and receiving messages on a CAN bus. I was inspired to create this PCB after learning about and wiring CAN for our harness in motorsports (Duke FSAE).

<p align="center">
  <img src="images/3d-render.png" width="48%">
  <img src="images/2d-board.png" width="48%">
</p>

## What's on the board

- **STM32F103C8T6** microcontroller with a 12 MHz crystal
- **CAN interface** using an SN65HVD232 transceiver, with built-in 120 Ω termination and ESD protection on the bus lines
- **12V input** through a barrel jack, protected by a resettable fuse, a TVS diode, and a MOSFET that blocks reversed power
- **Power supplies:** a buck converter steps 12V down to 5V, and an LDO takes 5V down to 3.3V for the logic
- **SWD header** for programming and debugging, and a **UART header** for talking to a computer
- **Buttons** for reset, boot mode, and one free button for your own code
- **LEDs** for power and status
- **Expansion headers** that break out spare pins (PA0–PA7, PB0, PB1, PB10, PB11) along with 3.3V, 5V, and ground


## Repo layout

```
stm32-can-node.PrjPcb    Altium project
stm32-can-node.SchDoc    Schematic
stm32-can-node.PcbDoc    PCB layout
libraries/               Part symbols and footprints
images/                  Renders of the board
```


## Status

The schematic and PCB layout are done. Next up is ordering boards, assembling them, and writing firmware to get two nodes talking to each other.
