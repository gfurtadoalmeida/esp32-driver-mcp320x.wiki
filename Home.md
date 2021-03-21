## No locking :warning:

The MCP320X ADC series does not allow reading multiple channels at the same time.  
Is up to the user to implement any mechanism necessary to prevent concurrent reads.  
Implementing a lock on this library would hurt performance when doing oversampling.

## Development Guidelines

* Follow the [ESP-IDF code conventions](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/contribute/style-guide.html).
* The code must run on any ESP32+ hardware.
* Create tests for every new functionality.

## Project Structure

```text
/
|-- components
    |-- mcp320x             : The driver
        | external          : External libraries
        |-- include         : Includes that can be used by dependent projects
        |-- private_include : Includes that only the driver can use
        |-- src             : Where ".c" files resides
        |-- test            : Tests
|-- examples                : Usage examples
|-- main                    : Where debugging happens
|-- test                    : Test runner
```
