# Arduino_tester — Hardware Bring-Up & Component Test Benches

Collection of standalone C++ / Arduino validation sketches built to test sensors, displays, LED strips, multiplexers, and serial buses in isolation before integrating them into the [G-Love](https://github.com/AlexEsqu/G-Love) bare-metal AVR firmware.

---

## Test Benches

| Category | Sketch | Purpose |
| :--- | :--- | :--- |
| **IMU & Motion** | `adafruit_icm20948_test`, `icm20948_accel_xyz_test`, `led_imu_test` | ICM-20948 initialization, raw XYZ accelerometer reads, and motion-to-LED feedback |
| **Display & Touch** | `GC9A01_tester`, `CST816D_test`, `CST816D_tactile_test`, `test_ili9341`, `xpt2046_draw` | SPI round TFT (`GC9A01`), I2C capacitive touch (`CST816D`), and resistive touch (`ILI9341` / `XPT2046`) tests |
| **Buses & Mux** | `i2c_scan_test`, `multiplexer_tester`, `atm2560_read_serial1` | I2C bus address scanning, analog multiplexer channel sweeps (`CD4067`), and `ATmega2560` UART (`Serial1`) validation |
| **LEDs & Prototypes** | `Apa102_led_test`, `Arduino_uno_led_test`, `Arduino_uno_prototype`, `Arduino_mega_prototype` | Addressable `APA102` LED control and full Uno/Mega breadboard integration tests |

---

## Usage

1. Open any `.ino` sketch in **Arduino IDE** (or PlatformIO).
2. Select the matching board (`Arduino Uno` / `Arduino Mega 2560`) and serial port.
3. Upload and inspect output via the Serial Monitor.