# esp32_driver_mcp320x/esp32_driver_mcp320x.h

## Functions

* ```mcp320x_install```: Add a MCP320X device to an already configured SPI bus.
* ```mcp320x_delete```: Remove a MCP320X device from a SPI bus.
* ```mcp320x_acquire```: Occupy the SPI bus for continuous readings.
* ```mcp320x_release```: Release the SPI bus occupied by the ADC. All other devices on the bus can start sending transactions.
* ```mcp320x_get_actual_freq```: Get the actual working frequency, in Hertz.
* ```mcp320x_read```: Read a digital code from 0 to 4096 (MCP320X_RESOLUTION).
* ```mcp320x_read_voltage```: Read a voltage in millivolts.
