# Smart Plant Watering System

[Project presentation (Canva)](https://canva.link/6o74jiuhamoc4rp)

An embedded project on the **ATmega32** that keeps a plant watered automatically. It measures soil humidity and the water level of the reservoir bottle, and runs a pump through a relay when the soil gets too dry. A 4x20 LCD and a keypad let the user manage a personal gallery of plants.

## Overview

The system reads two analog sensors:

- a **soil humidity sensor** in the plant's pot, and
- a **water level sensor** in the bottle that feeds the pump.

When the soil is drier than the target for the selected plant, the pump runs until the soil reaches the target (plus a small margin). If the bottle is nearly empty, the pump is locked out and a buzzer warns the user.

The interface has two main areas:

1. **Home page**: live data for the default plant.
2. **Plant Settings**: add, view, edit, delete and switch plants.

## Objectives

- Monitor soil humidity continuously.
- Monitor the water level of the bottle.
- Water the plant automatically only when needed, avoiding over- and under-watering.
- Protect the pump from running dry (low-water lockout) and from running forever (maximum run time and fault state).
- Show how many waterings are left in the bottle.
- Support several plants, each with its own humidity target and water usage.
- Handle edge cases with clear messages (empty gallery, full gallery, and so on).

## Features

- Home page showing: plant name, soil humidity, water level, waterings left, and status (`OK`, `RUN`, `LOW`, `FAIL`).
- Built-in plant gallery (Mint and Basil) plus custom plants with a name, a humidity target and a water usage.
- Personal gallery of up to **10** plants: add, view, edit, delete, and change the default plant.
- Pump control with hysteresis, maximum run time, soak delay and a fault state after repeated failed waterings.
- Red LED (soil too dry) and green LED (soil OK).
- Buzzer: power-up beep, intro screens, and a beep every ~10 seconds while the water is low.
- Keypad-driven menus with on-screen key hints.

## Hardware

| Part | Notes |
|---|---|
| ATmega32 kit, 16 MHz | `F_CPU = 16000000UL` |
| 4x20 character LCD (HD44780) | 4-bit mode |
| 4x4 matrix keypad | see [Keypad](#keypad) |
| Soil humidity sensor | analog output |
| Water level sensor | analog output |
| Relay 1 + DC water pump | pump switched by the relay |
| Buzzer, red LED, green LED | on-board |

### Pin map

| Function | Pin |
|---|---|
| LCD RS | PA3 |
| LCD E | PA2 |
| LCD D4, D5, D6, D7 | PB0, PB1, PB2, PB4 |
| Soil humidity sensor (ADC0) | PA0 |
| Water level sensor (ADC1) | PA1 |
| Pump relay (Relay 1) | PC7 |
| Buzzer | PC6 |
| Red LED ("dry") | PB7 |
| Green LED ("soil OK") | PA4 |
| Keypad rows | PC5, PC4, PC3, PC2 |
| Keypad columns | PD7, PD6, PD5, PD3 |

## Keypad

The keypad is scanned as a 4x4 matrix:

- **Rows** (PC5 to PC2) are outputs. The code drives one row low at a time.
- **Columns** (PD7, PD6, PD5, PD3) are inputs with internal pull-ups. A pressed key pulls its column low.
- Each press is debounced (20 ms) and the code waits for the key to be released.

On the kit, set the keypad's **MODE switch to MATRIX** and turn on the DIP switches for the keypad pins.

### Layout in normal mode (menus)

| | Col 1 (PD7) | Col 2 (PD6) | Col 3 (PD5) | Col 4 (PD3) |
|---|---|---|---|---|
| **Row 1 (PC5)** | `1` | `2` | `3` | `4` |
| **Row 2 (PC4)** | `5` | `6` | `7` | unused |
| **Row 3 (PC3)** | unused | unused | unused | unused |
| **Row 4 (PC2)** | unused | unused | unused | unused |

Only keys `1` to `5` are used by the menus (`6` and `7` are reserved). Unused keys do nothing.

### Layout in name-entry mode

When typing a plant name, the keypad works like a letter keyboard.

**Unshifted:**

| | Col 1 | Col 2 | Col 3 | Col 4 |
|---|---|---|---|---|
| **Row 1** | `a` | `b` | `c` | **SHIFT** |
| **Row 2** | `d` | `e` | `f` | `g` |
| **Row 3** | `h` | `i` | `j` | `k` |
| **Row 4** | `l` | `m` | `n` | `o` |

**Shifted** (press SHIFT once to toggle, press again to go back):

| | Col 1 | Col 2 | Col 3 | Col 4 |
|---|---|---|---|---|
| **Row 1** | `p` | `q` | `r` | **SHIFT** |
| **Row 2** | `s` | `t` | `u` | `v` |
| **Row 3** | `w` | `x` | `y` | `z` |
| **Row 4** | **Delete** | **Set** | unused | unused |

- **Delete** removes the last character.
- **Set** confirms the name (the name must have at least one character).
- Names are limited to **16 characters** and use lowercase letters only.
- The shift state stays as you left it, even after pressing Delete or Set.

## Using the system

### First start

1. A welcome screen appears with a beep.
2. On the first power-up only, two intro screens explain the system and the buzzer warning.
3. Press any key at "Add your first plant", then choose a plant from the gallery or create a custom one.
4. After adding a plant you are asked whether to set it as the default. Pressing `1` (Yes) takes you to the Home page.

### Home page

```
Soil humidity:  xx%
Water level:    xx%
Waterings left: xx
<plant name>      OK
```

The last field shows the system status:

| Status | Meaning |
|---|---|
| `OK` | Idle, everything fine |
| `RUN` | Pump is running |
| `LOW` | Water level is at or below 10%; pump is locked out and the buzzer beeps |
| `FAIL` | The pump failed to raise the soil humidity 3 times in a row; watering is stopped |

Press `1` on the Home page to open **Plant Settings**. The pump and LEDs are switched off while you are in the menus. If there is no default plant, the screen says so and any key opens the gallery.

### Key guide for every screen

| Screen | Keys |
|---|---|
| **Plant Settings** | `1` Add plant, `2` View plants, `3` Change your plant, `4` Back to home |
| **Add Plant** | `1` Choose from gallery, `2` Add a custom plant, `3` Back |
| **Choose from gallery** | `1` Back, `2` Add, `3` Next |
| **Set as default?** | `1` Yes, `2` No |
| **Custom plant: values** | `1` Set, `2` Increment, `3` Decrement |
| **View plants** | `1` Back, `2` Info, `3` Next, `4` Edit, `5` Delete |
| **Edit plant** | `1` Change name, `2` Edit soil humidity, `3` Edit water needed, `4` Back |
| **Delete confirmation** | `1` Yes, `2` No |
| **Change your plant** | `1` to `3` pick the plant on that line, `4` Next page, `5` Back |

### Plant values

| Value | Meaning | Range |
|---|---|---|
| Soil humidity | Target humidity for the plant. The pump starts below it. | 1 to 99 % |
| Water needed | Water used per watering, used to estimate "waterings left" | 10 to 2500 mL |

Built-in gallery:

| Plant | Soil humidity | Water needed |
|---|---|---|
| Mint | 15 % | 20 mL |
| Basil | 35 % | 10 mL |

## Irrigation logic

The logic runs once per second on the Home page.

1. If the water level is at or below **10 %** (`WATER_MIN_PCT`), the pump is switched off and locked out.
2. If the system is in the **fault** state, the pump stays off.
3. If the pump is off and the soil is **below the plant's target**, the pump starts (after any soak delay).
4. While running, the pump stops when the soil reaches **target + 5 %** (`HYST_PCT`).
5. If the pump runs for **20 s** (`MAX_RUN_S`) without reaching that level, the watering counts as failed. After **3** failures in a row (`MAX_FAILS`) the system enters the `FAIL` state.
6. After every watering there is a **60 s** soak delay (`SOAK_S`) before the soil is checked again.

Returning to the Home page from the menus clears a `FAIL` state.

**Waterings left** = (`TANK_ML` x water level % / 100) / water needed by the plant, with `TANK_ML = 1000`.

All of these values are `#define`s near the top of the source file and can be tuned.

## Wiring

### Sensors

| Sensor pin | Connect to |
|---|---|
| VCC | 5V |
| GND | GND |
| Analog out (AO) | **PA0** for soil humidity, **PA1** for water level |

Leave a digital output pin (DO) unconnected. On the kit, turn **off** the Analog Inputs DIP switches for PA0 and PA1 so the on-board potentiometers don't interfere.

### Pump (through Relay 1)

| Wire | Connect to |
|---|---|
| Pump supply + | **CM** (common) on OUT1 |
| **NO** on OUT1 | Pump VCC |
| Pump GND | Pump supply - |
| **NC** | leave empty |

- Use a separate supply that matches the pump's rated voltage. Don't power the pump from the kit's 5V.
- Put a **1N4007 diode across the pump's wires**, with the stripe on the VCC side.
- Test with the pump in water. Small pumps shouldn't run dry.

### Kit switches

Make sure the DIP switches for the LCD, keypad, Relay 1 (PC7), buzzer (PC6), red LED (PB7) and green LED (PA4) are **on**.

### Proteus simulation

The relay is driven by PC7 through a 4.7k resistor, a BC547 transistor, and a 1N4007 flyback diode across the coil. The pump or motor is on the relay contacts with its own return to ground.

## Calibration

The raw-to-percent conversion uses placeholder values that you must replace for your sensors:

```cpp
#define SOIL_RAW_0     800   // sensor in dry air
#define SOIL_RAW_100   400   // sensor in water
#define WATER_RAW_0     50   // bottle empty
#define WATER_RAW_100  600   // bottle full
```

1. In `main()`, call `calibrationScreen()` after `adcInit()` and `lcd.begin(20, 4)`.
2. Upload, then read the raw values on the LCD with the sensors dry, in water, empty and full.
3. Write those numbers into the `#define`s above.
4. Remove the `calibrationScreen()` call.

Many soil sensors read **lower** when wet. The conversion already handles that, because `SOIL_RAW_0` is the dry value and `SOIL_RAW_100` is the wet value.

## Build and upload

The project uses **PlatformIO** with the Arduino framework (`platformio.ini`):

```ini
[env:ATmega32]
platform = atmelavr
board = ATmega32
framework = arduino

upload_protocol = usbasp
upload_flags = -e

lib_deps =
    arduino-libraries/LiquidCrystal@^1.0.7
```

1. Install **VS Code** with the **PlatformIO IDE** extension.
2. Open the project folder.
3. Click **Build** (checkmark), then **Upload** (arrow) with a USBasp programmer connected.

For simulation, load the built `.hex` file into the ATmega32 in Proteus and set its clock to 16 MHz.

### Real hardware note

PC2 to PC5 are also JTAG pins. If the JTAG fuse (`JTAGEN`) is enabled on the chip, the keypad rows will not work, so disable it when programming.

## Source overview

| Area | Functions |
|---|---|
| Pump and relay | `pumpInit`, `pumpOn`, `pumpOff`, `updateIrrigation`, `stopWatering` |
| Sensors | `adcInit`, `adcRead`, `adcReadAvg`, `toPercent`, `readSoilPercent`, `readWaterPercent`, `calibrationScreen` |
| Home page | `homePage`, `drawHomeStatic`, `updateHomeValues`, `secondTick` |
| Menus | `plantSettings`, `addPlant`, `chooseFromGallery`, `addCustomPlant`, `viewPlants`, `changeCurrentPlant`, `addFirstPlant`, `firstTimeIntro`, `IntroPage` |
| Input | `get_key`, `get_key1` (letters), `enterName`, `editValue` |
| Indicators | `ledsInit`, `ledsUpdate`, `ledsOff`, `introBeep`, `playDelaySound` |

## Known limitations

- The gallery is stored in RAM only, so **plants are lost when the power is turned off**. Saving to EEPROM would fix this.
- The "Change your plant" menu does not yet show a "no other plant to switch to" message when the gallery has only one plant. It only handles an empty gallery.
- Menu functions call each other without returning, so the stack grows with every navigation. Long sessions can eventually run out of RAM on the ATmega32.
- Many text strings are stored in RAM. Wrapping them in `F()` would save memory.
- Names support lowercase letters only.
- Pin and key mappings above were read from the source code. Check them against your own wiring.

## Possible improvements

- Save plants and the default plant in EEPROM.
- Add a "cannot change, only one plant" message.
- Return from menus instead of calling `homePage()` recursively.
- Add Wi-Fi notifications (the kit has an ESP-01 header).
- Show the soil humidity target on the Home page.
