# ESP32 DevKitC V2 — hardware Hello World

Minimal [PlatformIO](https://platformio.org/) project for the **ESP32 DevKitC** board (`esp32dev` profile). It flashes the microcontroller and blinks the on-board LED—the usual sanity check that your toolchain, upload path, and serial monitor work before you add Wi‑Fi, peripherals, or application code.

## What the firmware does

- Configures **GPIO 2** as an output (on many DevKitC boards the built-in LED is wired to this pin).
- Loops forever: LED **on for 1 s**, then **off for 1 s**.
- Prints `ON` and `OFF` on the UART (ESP-IDF default serial speed is typically 115200 baud).

See [`src/main.c`](src/main.c) for the implementation.

## Hardware

| Item | Details |
|------|---------|
| Board | ESP32 DevKitC (including V2), PlatformIO env `esp32dev` |
| LED | On-board, usually **GPIO 2** |
| Connection | USB (power, firmware upload, serial monitor) |

If your board revision uses a different pin for the LED, change `LED_PIN` in `src/main.c`.

## Software

- [PlatformIO](https://platformio.org/) — the [**PlatformIO IDE**](https://platformio.org/install/ide?install=vscode) extension for VS Code or Cursor is recommended (see [`.vscode/extensions.json`](.vscode/extensions.json)).
- Platform **espressif32**, framework **ESP-IDF** (see [`platformio.ini`](platformio.ini)).

The first build downloads the toolchain and SDK automatically.

## Build, flash, and monitor

From the repository root:

```bash
# Build
pio run

# Flash (board connected via USB)
pio run -t upload

# Serial monitor
pio device monitor
```

In PlatformIO IDE: **Build**, **Upload**, and **Monitor**.

After a successful flash, the LED should blink and the monitor should show `ON` / `OFF` about once per second.

## Project layout

```
├── platformio.ini      # Platform, board, ESP-IDF framework
├── CMakeLists.txt      # ESP-IDF root CMake project
├── sdkconfig.esp32dev  # ESP-IDF configuration for esp32dev
├── src/
│   └── main.c          # app_main — blink loop
├── include/            # Headers (empty starter)
├── lib/                # Local libraries (empty starter)
└── test/               # PlatformIO test scaffold
```

## Using this repo

This project is a **starting point**, not a finished product. Clone it, rename the project in `platformio.ini` / CMake if needed, and extend the firmware once blink works on your desk.

## License

No `LICENSE` file is included yet; add one if you publish or fork the repository.