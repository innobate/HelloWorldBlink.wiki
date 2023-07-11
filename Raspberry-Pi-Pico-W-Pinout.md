## The Raspberry Pi Pico W board layout

![image](https://github.com/innobate/HelloWorldBlink/assets/63082479/a8d6d47d-01f6-48d6-a26d-fe9f6e4fb186)


## Raspberry Pi Pico W Specifications
The key features of Raspberry Pi Pico W are the following:

* **RP2040** microcontroller chip designed by Raspberry Pi in
* **Dual-core ARM Cortex M0+** processor, flexible clock running up to 133 MHz
* 264kB of **SRAM**, and 2MB of onboard Flash memory
* On-board single-band 2.4GHz wireless interfaces (802.11n)
* Castellated module allows soldering directly to carrier boards
* USB 1.1 Host and Device support
* Low-power sleep and dormant modes
* Drag & drop programming using mass storage over USB
* 26 multi-function GPIO pins
* 2×SPI, 2×I2C, 2×UART, 3×12-bit ADC, 16×controllable PWM channels
* Accurate clock and timer on-chip
* Temperature sensor
* Accelerated floating point libraries on-chip
* 8×Programmable IO (PIO) state machines for custom peripheral support

## Raspberry Pi Pico Vs Raspberry Pi Pico W

The main difference between the **Pico** and **Pico W ** is the inclusion of Infineon’s CYW43439 2.4-GHz Wi-Fi chip, which is responsible for WiFi and Bluetooth. Another major change is with the power section. The new Pico W uses the **RT6154A** from **Richtek** as the power regulator instead of the **RT6150B** in the original Pico design. The debug port also moved near the SoC to make space for the Wi-Fi antenna.
