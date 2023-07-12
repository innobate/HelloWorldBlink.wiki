You will need to add the following to your CMakeLists.txt file

```c 
#Enable serial output via USB and turn UART off

pico_enable_stdio_usb(hello_world_blink 1)
pico_enable_stdio_uart(hello_world_blink 0)
```


Your CMakeList.txt file should now be as follows:-

```c 
cmake_minimum_required(VERSION 3.13)
# initialize the board settings, very important for Wifi
set(PICO_BOARD pico_w)

# initialize the SDK based on PICO_SDK_PATH
# note: this must happen before project()
include(pico_sdk_import.cmake)

project(Hello_World_Blink)

# initialize the Raspberry Pi Pico SDK
pico_sdk_init()

# rest of your project
add_executable(hello_world_blink
hello_world_blink.c
)

# Enable serial output via USB and turn UART off
pico_enable_stdio_usb(hello_world_blink 1)
pico_enable_stdio_uart(hello_world_blink 0)

# Add pico_stdlib library which aggregates commonly used features
target_link_libraries(hello_world_blink pico_stdlib pico_cyw43_arch_none)

# create map/bin/hex/uf2 file in addition to ELF.
pico_add_extra_outputs(hello_world_blink)
```

This should now enable the COM port to be detected by your operating system via the USB cable.  You should now be able to use the Serial Monitor extension of Visual Studio Code to view the output produced by your Pi Pico device.

You should be able to view the assigned COM port via Device Manager:-
![image](https://github.com/innobate/HelloWorldBlink/assets/63082479/c3d5f307-8fbc-4ff6-8428-ca88effd7b80)

The above image shows that the Pi Pico attached as COM3

And now you should be able recieve data from the Pi Pico device on the COM3 port, you can do so with VS Code's [Serial-Monitor Extension](Visual-Studio-Code-Serial-Monitor)

![image](https://github.com/innobate/HelloWorldBlink/assets/63082479/ac11e8e1-1e9e-45f5-acd2-60a552b9b800)

_Note: Your com port label maybe different from COM3 as your operating system may assign a different number._
