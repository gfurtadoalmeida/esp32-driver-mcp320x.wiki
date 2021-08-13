# mcp320x.h

## Functions

* ```mcp320x_initialize```: Adds a MCP320X device to a SPI bus.
* ```mcp320x_free```: Removes a MCP320X device from a SPI bus.
* ```mcp320x_acquire```: Occupies the SPI bus for continuous readings.
* ```mcp320x_release```: Releases the SPI bus occupied by the ADC. All other devices on the bus can start sending transactions.
* ```mcp320x_read_raw```: Reads the raw value from a channel; reads a value from 0 to 4095 (MCP320X_RESOLUTION).
* ```mcp320x_read_voltage```: Reads the converted voltage, in millivolts, from a channel.
* ```mcp320x_sample_raw```: Samples a channel; reads a value from 0 to 4095 (MCP320X_RESOLUTION).
* ```mcp320x_sample_voltage```: Samples and converts a raw value to voltage, in millivolts, from a channel.
