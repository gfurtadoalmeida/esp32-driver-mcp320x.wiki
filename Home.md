## No locking :warning:

The MCP320X ADC series does not allow reading multiple channels at the same time.  
Is up to the user to implement any mechanism necessary to prevent concurrent reads.  

## Development Guidelines

* Follow the [ESP-IDF code conventions](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/contribute/style-guide.html).
* The code must support any [ESP32 module](https://www.espressif.com/en/products/modules).
* Use portable types:
  * ```stdbool.h```: [bool](https://en.wikipedia.org/wiki/C_data_types#Boolean_type).
  * ```stdint.h```: [fixed-width integer](https://en.wikipedia.org/wiki/C_data_types#stdint.h).
  * ```stddef.h```: [pointers and sizes](https://en.wikipedia.org/wiki/C_data_types#Size_and_pointer_difference_types).
* Do not hide pointers behind typedefs.
* Create tests for every new functionality.

## Project Structure

```text
/
|-- components
    |-- esp32_driver_mcp320x : The driver
        |-- include          : Includes that can be used by dependent projects
        |-- private_include  : Includes that only the driver can use
        |-- src              : Where ".c" files resides
        |-- test             : Tests
|-- examples                 : Usage examples
|-- main                     : Where debugging happens
|-- test                     : Test runner
```
