# Psychrometric Hygrometer with SSD1306 OLED

A digital wet-bulb and dry-bulb hygrometer that reads two **DS18B20** temperature sensors, calculates temperature depression and relative humidity (RH), and displays the readings on a **128×64 SSD1306 OLED** display[cite: 1, 2]. Using Arduino Nano as the microcontroller (MCU) Simulated and verified in Wokwi[cite: 1, 2].

## Simulation Preview

[![Run in Wokwi](https://img.shields.io/badge/Wokwi-Simulate-blue)](https://wokwi.com/projects/438218016346920961)

Or open directly: [Wokwi Simulation](https://wokwi.com/projects/438218016346920961)

## How It Works

The sketch reads dry-bulb and wet-bulb temperatures over separate OneWire buses using the `OneWire` and `DallasTemperature` libraries[cite: 1, 2]:

- Computes wet-bulb temperature depression (`dry - wet`) and rounds it to the nearest `0.5` increment[cite: 1].
- For temperature depressions `<= 8`, looks up relative humidity from a `PROGMEM`-stored psychrometric table (`data`) indexed by dry-bulb temperature and temperature depression[cite: 1].
- For temperature depressions `> 8`, computes relative humidity using a psychrometric / saturation vapor pressure calculation at sea-level pressure (`1013.25 hPa`)[cite: 1].
- Updates a `128×64` SSD1306 OLED display (`0x3C`) every 2 seconds with dry temperature, wet temperature, temperature depression, and relative humidity[cite: 1, 2].

## Hardware & Pinout

| Component | Connection / Pin | Notes |
| :--- | :--- | :--- |
| **Dry-Bulb DS18B20** | Pin `2` (OneWire)[cite: 1, 2] | Requires pull-up resistor on data line[cite: 2] |
| **Wet-Bulb DS18B20** | Pin `4` (OneWire)[cite: 1, 2] | Requires pull-up resistor on data line; wet wick for physical build[cite: 1, 2] |
| **SSD1306 OLED (128×64)** | I2C (`SDA` / `SCL`)[cite: 1, 2] | I2C address `0x3C`[cite: 1] |

## Required Libraries

Install these libraries in the Arduino IDE Library Manager (or include them in Wokwi):

- `Wire`[cite: 1]
- `Adafruit GFX Library` (`Adafruit_GFX.h`)[cite: 1]
- `Adafruit SSD1306` (`Adafruit_SSD1306.h`)[cite: 1]
- `OneWire` (`OneWire.h`)[cite: 1]
- `DallasTemperature` (`DallasTemperature.h`)[cite: 1]

## Getting Started

1. Clone or download this repository.
2. Open the `.ino` sketch in the **Arduino IDE** (or load the code and `diagram.json` into **Wokwi**)[cite: 2].
3. Install the required libraries listed above.
4. Wire the DS18B20 sensors and SSD1306 OLED according to the pinout table, then upload or run the simulation[cite: 1, 2].

## Author

Made by Abdullah (ME-01, BAUST Khulna)[cite: 1].

## License

This project is licensed under the MIT License — see the `LICENSE` file for details.
