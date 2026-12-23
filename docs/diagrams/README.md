# Project Diagrams

## Wiring Diagram

![Connection map for the Pico 2, BME280 and OLED](wiring-diagram.svg)

The wiring diagram is a connection-level reference, not a reproduction of the occupied breadboard rows. GP0 and GP1 match the firmware. 3V3(OUT) and the example GND pin are recommended connections.

## Circuit Schematic

![Module-level electrical schematic](schematic.svg)

The two modules share the I2C0 bus, power, and ground. The BME280 is expected at address 0x76; verify the OLED address using an I2C scan. I2C requires pull-ups to 3.3 V. Whether additional external pull-ups are needed depends on the actual breakout modules. The schematic intentionally does not assign an unverified resistor value or reproduce a module's internal circuitry.

## Software Flowchart

```mermaid
flowchart TD
    Start([Start]) --> Init["Initialize I2C0 and OLED; set sensor = None"]
    Init --> Scan["Scan I2C bus and print addresses"]
    Scan --> Present{"0x76 detected?"}
    Present -- No --> Missing["Display No BME280; reset sensor"]
    Present -- Yes --> Initialized{"Sensor initialized?"}
    Initialized -- No --> Sensor["Initialize BME280"]
    Initialized -- Yes --> Read["Read temperature, pressure, humidity"]
    Sensor --> Read
    Read --> Convert["Convert temperature to Fahrenheit"]
    Convert --> Display["Clear and update OLED"]
    Missing --> Delay["Wait 0.1 s"]
    Display --> Delay
    Scan -. OSError within loop .-> Error["Print communication error; reset sensor"]
    Error --> Delay
    Delay --> Scan
```

The OLED is initialized before the loop; the loop's exception handler does not cover a failed OLED startup.
