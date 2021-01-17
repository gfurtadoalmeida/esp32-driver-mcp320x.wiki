# mcp320x.h

## Functions

* ```mcp320x_initialize```: Adds a MCP320X device to a SPI bus.
* ```mcp320x_free```: Removes a MCP320X device from a SPI bus.
* ```mcp320x_read_raw```: Reads the raw value from a channel; reads a value from 0 to 4095 (MCP320X_RESOLUTION).
* ```mcp320x_read_voltage```: Reads the converted voltage, in millivolts, from a channel.
