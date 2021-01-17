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
