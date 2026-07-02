# ss_homeworks

STM32 exercises (STM32CubeIDE, NUCLEO-F401RE board) for an embedded systems and sensors course. Each `homeworkNN/` folder contains one or more standalone STM32CubeIDE projects.

## Index

| Homework | Project | Description |
|---|---|---|
| [homework02](homework02) | `main (a).c` | GPIO interrupt handling (EXTI) via `HAL_GPIO_EXTI_Callback` |
| | `main (b).c` | PWM generation with a timer (`HAL_TIM_PWM_Start`) |
| [homework03](homework03) | `homework2.2` | Melody playback on a buzzer, timer + interrupt-based delay |
| | `project2.3` | Same melody, driven directly through timer PWM |
| [homework04](homework04) | `homework4.2` | Scrolling names on an LCD (PMDB16 driver) via timer interrupt |
| | `project3.2` | UART counter with formatted output (`snprintf`) |
| [homework05](homework05) | `homework5.1` | UART DMA reception, echoed to LCD |
| | `project4.2b` | Timer-triggered ADC acquisition in interrupt mode |
| | `project4.2c` | Voltage reading displayed on LCD |
| [homework06](homework06) | `project4.3a` | ADC full-scale range and resolution calculation, interrupt-based acquisition |
| | `project4.3b` | Timer-triggered ADC acquisition into a circular DMA buffer |
| [homework07](homework07) | `homework_07.1` | I2C thermometer (LM75B): 11-bit interrupt-based reading, binary-to-Celsius conversion, handling the known LM75B sensor bug |
| [homework08](homework08) | `project6.1b` / `project6.1c` | Automatic I2C accelerometer detection (LIS2DE / LIS2DE12) via address probing |
| [homework09](homework09) | `homework_09` | Character transmission to an LED matrix over SPI (DMA), alternating via timer interrupt |
| [homework10](homework10) | `Homework 10 Keyboard` | 4×4 matrix keypad reading via GPIO and timer |
| | `project11.1` | Rotary encoder reading via timer encoder mode |
| [homework11](homework11) | `homework_11` | 4×4 matrix keypad with LCD display and UART transmission |

## Hardware and environment

- Board: **STM32 NUCLEO-F401RE** (STM32F401RETx, Cortex-M4)
- IDE: **STM32CubeIDE** (projects generated with STM32CubeMX)
- Peripherals used across exercises: GPIO/EXTI, TIM (base, PWM, encoder), ADC (interrupt/DMA), UART (polling/interrupt/DMA), I2C, SPI (DMA)
- Some projects use a custom LCD driver (`PMDB16_LCD.c/.h`) for a character display

## Opening a project

1. Install **STM32CubeIDE**.
2. `File` → `Import` → `Existing Projects into Workspace`.
3. Select the target project folder (e.g. `homework07/homework_07/homework_07.1`), which contains the Eclipse/STM32CubeIDE `.project` / `.cproject` files.
4. The project opens with the hardware configuration defined in its `.ioc` file. STM32CubeIDE regenerates the vendor drivers (`Drivers/`, CMSIS + HAL) from the `.ioc` on first open.
5. Build (`Project` → `Build Project`) and flash to the NUCLEO-F401RE via ST-LINK.

## Repository notes

- `Drivers/` (CMSIS, HAL) is not included — vendor code regenerated automatically by STM32CubeIDE from each project's `.ioc` file.
- `Debug/`/`Release/` build output is excluded via `.gitignore`.
- Some original project archives were exported as `.zip` files without the extension (e.g. `homework2.2`, `project4.3a`); they've been extracted into the current folder structure.
