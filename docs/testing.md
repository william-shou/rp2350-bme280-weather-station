# Testing and Validation

## Test Log

| Test | Expected Result | Observation / Status |
|---|---|---|
| Initial OLED test | Readable text on the display | Initial attempt produced corrupted output (IMG_5487). |
| OLED text test | Clear text displayed in the expected rows | Readable test messages shown in IMG_5488. |
| Sensor and OLED integration | Temperature, humidity, and pressure shown on the OLED | Three environmental readings visible in IMG_5489. |
| BME280 disconnect | Display shows `No BME280` | Implemented in firmware; physical test not documented. |
| Reconnect BME280 | Firmware detects sensor and resumes readings | Implemented in firmware; physical test not documented. |
| Measurement accuracy | Compare each value against a calibrated reference | Not documented; recommended for future validation. |

## OLED Troubleshooting

The first OLED test produced a band of corrupted pixels instead of readable text. A later test successfully displayed text, confirming the display was working before the environmental sensor was integrated. The exact cause of the original display error was not recorded.

| Initial error (IMG_5487) | Successful text test (IMG_5488) |
|:---:|:---:|
| ![Corrupted OLED output](images/assembly/02-oled-error.jpg) | ![Readable OLED test text](images/assembly/03-oled-test.jpg) |

If the problem reappears:

- Check SDA and SCL wiring, power, and ground.
- Use `i2c.scan()` to confirm the OLED's address.
- Confirm that the display controller matches the installed driver and that dimensions are 128 × 64.
- Run a minimal text test before running the full weather station program.

## Final Integration

The integrated prototype displays temperature in °F, relative humidity in %, and atmospheric pressure in hPa. The photo demonstrates that readings appear; it does not establish their accuracy.

<img src="images/final-build/display-close-up.jpg" width="700" alt="Integrated prototype OLED showing temperature, humidity, and pressure">

## Additional Checks

Record the measured update interval, sensor reconnection behavior, and comparison against a calibrated reference instrument in a future test session.
