**Digital features**
* No on-board MCU (this is not mandatory, i.e. we can add MCU if that can reduce overall cost)
* Equal or similar to DCP405: 2-ch 16-bit DAC ([DAC8552](https://www.ti.com/product/DAC8552)), 4-ch 15-bit ADC ([ADS1120](https://www.ti.com/product/ADS1120)), 16-bit I/O expander ([MCP23S17](https://www.microchip.com/wwwproducts/en/MCP23S17)) (could be upgraded to 32-bit if necessary), temperature sensor
* ADC max. sampling rate: 2 KSPS
* DAC settling time: 10 uS
* [DIB v1.0](https://www.envox.hr/eez/eez-dib/dib-v1-0-specification.html) interface: isolated SPI, non-isolated I2C for on-board EEPROM 
* Optional: 2 x digital input + 2 x digital output

**Analog features**
* Optional: Remote sense input with reverse polarity protection (and detection), similar to DCP405
* Optional: Remote programming (voltage, optionally current), similar to DCP405
* OE sync capability

**Power input**
* 2 x +48 Vdc (Mean Well or similar, dimensions limited to **160 x 97 x 40 mm**)

**Power output**
* 0-20 V or better (it could be up to 40 V)
* 0 to ±2 A or more with cont. power limited to 20 W
* Pulsed power could be as high as possible (even over 155 W dictated by Mean Well AC/DC converter). Pulse period could be anything from e.g. 10 us to 100 ms (we have to monitor temperature!)
* Voltage set resolution: 2 mV
* Voltage readout resolution: 2 mV
* Current ranges: 0 to ±50 mA, 0 to ±1 A (or more)
* Current set resolution: 2 uA, 100 uA
* Current readout resolution: 2 uA, 100 uA
* Transient response: up to 50 uA