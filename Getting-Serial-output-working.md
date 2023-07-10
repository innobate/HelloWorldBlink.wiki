You will need to add the following to your CMakeLists.txt file

`#Enable serial output via USB and turn UART off`

`pico_enable_stdio_usb(hello_world_blink 1)`
`pico_enable_stdio_uart(hello_world_blink 0)`

