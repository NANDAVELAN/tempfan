# Temperature Display (STM32F446RE)

Reads an analog temperature sensor and shows the temperature on a 16x2 I2C LCD, updated once a second.

## How it works

1. ADC1 reads the sensor at 12 bits.
2. A linear formula estimates the temperature: `35 - (adc - 1500) / 50`.
3. A small driver, [`lcd_i2c.c`](Core/Src/lcd_i2c.c), writes the value to the LCD.

## Wiring

| Signal | Pin |
|---|---|
| Temperature sensor analog out | PA0 (ADC1_IN0) |
| LCD SCL | PB8 (I2C1_SCL) |
| LCD SDA | PB9 (I2C1_SDA) |

The driver uses LCD address `0x4E`, which is 7-bit address `0x27` shifted left. If the screen stays blank, your module may use a different address.

## Build and run

1. In STM32CubeIDE, choose **File > Import > Existing Projects into Workspace** and select this folder.
2. Build, then flash a NUCLEO-F446RE over USB.

Application code is in [`Core/Src/main.c`](Core/Src/main.c). Pin settings are in [`temperature.ioc`](temperature.ioc).

## Limitations

- Fan control is not implemented yet, despite the repository name.
- The formula is a straight-line estimate. Calibrate its constants against a thermometer for your sensor.
- Temperatures below 0 °C do not print correctly.
