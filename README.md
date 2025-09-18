# blink-0x08

blink-0x08 is bare metal firmware that blinks an LED on the STM32H747. It demonstrates what embedded development looks like when you strip away all the bloat.

No HAL. No RTOS. No IDE. One C file, two shell scripts, and an LED that does what it’s told. The entire firmware fits in a single C file that compiles in 45ms.

Most firmware obscures what the hardware is doing. Clear the layers and the code reads like the reference manual. It builds fast and travels between boards with tiny edits. No magic, no middleware, just code and registers.

## Build + Flash

```bash
# Build firmware.elf
# Downloads toolchain on first run if not present on system
./build.sh

# Flash using openocd
./flash.sh firmware.elf
```

## Clock Configuration

- **HSE**: 24MHz external oscillator
- **PLL1**: 24MHz ÷ 3 × 100 ÷ 2 = 400MHz (SYSCLK)
- **Power**: LDO enabled, SMPS disabled

## Attributions

- **SEGGER RTT**: RTT (Real-Time Transfer) protocol structures and concepts are based on SEGGER RTT, Copyright (c) 1995 - 2021 SEGGER Microcontroller GmbH. Used under BSD-style license.
