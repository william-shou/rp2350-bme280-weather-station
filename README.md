# RP2350 BME280 Weather Station

## Project Overview

This project involves building an environmental monitoring station using the Raspberry Pi Pico 2, a BME280 environmental sensor, and an SSD1306 OLED display. Using MicroPython and the MicroPico extension in Visual Studio Code, we programmed the microcontroller to collect temperature, humidity, and atmospheric pressure measurements and display them in real time. The project provided hands-on experience with sensor integration, I2C communication, and the interaction between software and hardware.

## Completed Project Preview

The finished prototype displays the current environmental readings on a 128 × 64 OLED screen.

<img src="docs/images/final-build/weather-station.jpg" width="700" alt="Completed Pico 2 weather station with OLED display and wired BME280 sensor">

<img src="docs/images/final-build/weather-station-demo.gif" width="700" alt="Video demonstration of the completed weather station displaying live environmental readings">

<details>
<summary>Display close-up</summary>

<img src="docs/images/final-build/display-close-up.jpg" width="700" alt="Close-up of the OLED displaying temperature, humidity and atmospheric pressure">

</details>

## Features

- Measurement of temperature, relative humidity, and atmospheric pressure
- Real-time OLED display of environmental readings
- Conversion of temperature from Celsius to Fahrenheit
- Shared I2C communication between the sensor and display
- Automatic BME280 detection and reinitialization after disconnection
- Communication error reporting through the serial console

## Materials

### Hardware

| Component | Quantity | Purpose |
|---|---:|---|
| Raspberry Pi Pico 2 (RP2350) | 1 | Processes sensor data and controls the OLED |
| Full-size solderless breadboard | 1 | Supports circuit assembly and testing |
| BME280 environmental sensor module | 1 | Measures temperature, humidity, and atmospheric pressure |
| SSD1306-compatible 128 × 64 I2C OLED display | 1 | Displays environmental measurements |
| Jumper wires | Various | Connects the sensor and display to the Pico 2 |
| Micro-USB data cable | 1 | Provides power and transfers code |

<img src="docs/images/assembly/01-materials.jpg" width="600" alt="Pico 2, breadboard, OLED modules, jumper wires, USB cable and packaged components">

### Software

| Software | Purpose |
|---|---|
| Visual Studio Code | Code development |
| MicroPico | Communication with the Raspberry Pi Pico 2 |
| MicroPython v1.24.0 or later | Microcontroller programming |
| BME280 driver (`bme280.py`) | Reads and compensates sensor measurements |
| SSD1306 driver (`ssd1306.py`) | Controls the OLED framebuffer and display |
| GitHub | Version control and project documentation |

### Skills Used/Learned

- Embedded programming using MicroPython
- Breadboard circuit design and assembly
- GPIO configuration and I2C communication
- Sensor initialization and data acquisition
- OLED display programming and text formatting
- Unit conversion and interpretation of environmental measurements
- Hardware and software troubleshooting
- Error handling and device detection
- Version control using Git and GitHub
- Technical documentation and schematic design

## Circuit Diagram

[Wiring diagram and circuit schematic](docs/diagrams/README.md)

## Pin Mapping

Both modules share I2C bus 0.

| Connection | Pico 2 GPIO / Signal | Physical Pin | BME280 | OLED |
|---|---|---:|---|---|
| Serial data | GP0 (I2C0 SDA) | 1 | SDA / SDI | SDA |
| Serial clock | GP1 (I2C0 SCL) | 2 | SCL / SCK | SCL |
| Power | 3V3(OUT) | 36 | 3.3 V-compatible power input | VCC |
| Ground | GND | 38 (example) | GND | GND |

GP0 and GP1 are taken directly from `main.py`. The power and ground entries show the recommended connections; confirm the exact power and ground pins and module labels against the physical prototype. Other Pico ground pins are electrically equivalent.

## Circuit Design and Engineering Decisions

### I2C Communication

The BME280 sensor and OLED display share SDA and SCL lines on the same I2C bus. Each device has its own address, allowing both modules to communicate with the Pico 2 without needing separate data pins. The bus is configured for 400 kHz in the program.

### Sensor Address

The program checks for the BME280 at address `0x76` using `i2c.scan()`. If the sensor is absent, the program displays `No BME280` and attempts to detect it again on the next loop.

### Power Supply and Pull-Up Resistors

The Pico 2 is USB powered and uses 3.3 V GPIO logic. Connect the modules to a compatible regulated supply and common ground. I2C requires pull-up resistors on SDA and SCL; many breakout modules provide these onboard. Check the specific modules and their effective pull-up resistance rather than adding arbitrary resistors. Do not pull the Pico GPIO lines up to 5 V.

### Breadboard Design

A solderless breadboard allows for circuit modifications and makes individual modules easier to test before integration. The sensor can be positioned away from the microcontroller and its heat sources to reduce measurement bias.

### Assembly and OLED Testing

1. Gather the Pico 2, breadboard, jumper wires, BME280, OLED and USB cable.
2. Connect and test the OLED separately. Confirm the correct display size, driver, I2C wiring and device address.
3. Troubleshoot incorrect output: an early OLED test displayed corrupted pixels instead of readable text.
4. Verify the display with a simple text test, then connect the BME280 to the shared bus.
5. Run the weather station program and verify the three measurements on the display.

### Initial OLED Error

<img src="docs/images/assembly/02-oled-error.jpg" width="700" alt="Initial OLED test showing corrupted pixels rather than readable text">

### Successful OLED Test

<img src="docs/images/assembly/03-oled-test.jpg" width="700" alt="OLED successfully displaying test messages before sensor integration">

## How the Software Works

- `main.py` initializes I2C0 on GP0 and GP1 and creates the 128 × 64 OLED object.
- The main loop scans the bus for the BME280 at address `0x76`.
- If detected, the BME280 driver reads the sensor's calibration data and applies compensation to obtain temperature, pressure, and humidity values.
- Temperature is converted to Fahrenheit using °F = °C × 1.8 + 32. Humidity is reported as a percentage and pressure in hPa.
- The OLED framebuffer is cleared, updated with the formatted readings, and sent to the screen.
- If the sensor is missing or an I2C communication error occurs within the loop, the sensor object is reset so the program can attempt recovery.
- A 0.1-second delay is added after each loop; the actual refresh interval also depends on the sensor conversion and display update time.

[Software flowchart](docs/diagrams/README.md#software-flowchart)

## Installation and Setup

1. Assemble the circuit according to the pin mapping table.
2. Install Visual Studio Code and the MicroPico extension.
3. Install [MicroPython firmware for the Pico 2](https://micropython.org/download/RPI_PICO2/).
4. Connect the Pico 2 using a Micro-USB data cable.
5. Open the repository folder in Visual Studio Code and connect through MicroPico.
6. Ensure the [MicroPython SSD1306 driver](https://github.com/micropython/micropython-lib/tree/master/micropython/drivers/display/ssd1306) is installed on the Pico 2 as `ssd1306.py` (or otherwise importable). It is required by the program and is not currently included in this repository.
7. Upload `bme280.py` and `main.py` to the Pico 2.
8. Run `main.py`. Check the console for the sensor address and verify that the OLED displays the temperature, humidity, and pressure.

## Testing and Validation

[Test log and troubleshooting](docs/testing.md)

## Challenges and Solutions

| Challenge | Solution |
|---|---|
| Corrupted output during the initial OLED test | Tested the OLED separately with a simple text program until the display produced readable output. |
| Communicating with multiple I2C devices | Configured both modules to share SDA and SCL and identified devices by their I2C addresses. |
| Detecting a disconnected BME280 | Added an I2C scan and sensor reinitialization logic to the main loop. |
| Converting temperature readings | Converted Celsius to Fahrenheit before displaying the result. |
| Fitting readings on the OLED | Positioned the title and three measurements on separate lines. |

### Limitations

- The station displays current local measurements, not a weather forecast.
- Historical data is not saved or logged.
- The code expects the BME280 at address `0x76`.
- Longer text and readings can be clipped on the 128-pixel-wide display.
- The prototype uses USB power and exposed breadboard connections.
- Sensor accuracy has not been validated against a calibrated reference instrument.

### Future Improvements

- Log timestamped readings to a CSV file and graph temperature, humidity, and pressure over time.
- Add configurable units and update intervals.
- Format the OLED display to ensure all values and units fit.
- Improve startup error handling and support alternate I2C addresses.
- Add wireless data transmission using a Pico 2 W or an external network module.
- Add a ventilated enclosure that separates the sensor from heat-producing components.

## Contributors

- [William Shou](https://github.com/william-shou)
- [Austin Sorrell](https://github.com/im-mp3)

## References

- [Raspberry Pi Pico 2 documentation and pinout](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html)
- [MicroPython firmware for Pico 2](https://micropython.org/download/RPI_PICO2/)
- [MicroPython SSD1306 driver](https://github.com/micropython/micropython-lib/tree/master/micropython/drivers/display/ssd1306)
- [BME280 driver and original attribution](bme280.py)
