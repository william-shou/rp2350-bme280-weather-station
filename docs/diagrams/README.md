# Project Diagrams

## Wiring Diagram

![Wokwi wiring diagram showing the Raspberry Pi Pico 2, OLED display, and shared I2C sensor connections](wiring-diagram.webp)

[View the project in Wokwi](https://wokwi.com/projects/484157045730789377)

The BMP180 is used as a visual substitute for the BME280 because the BME280 is not available in Wokwi's standard component selection. The sensor representation and OLED share GP0 (SDA), GP1 (SCL), a 3.3 V supply, and ground. The actual project uses the BME280; the BMP180 cannot run the original BME280 firmware directly.

## Circuit Schematic

[View the circuit schematic](schematic.svg)
