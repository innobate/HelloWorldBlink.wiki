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

The main difference between the **Pico** and **Pico W** is the inclusion of Infineon’s CYW43439 2.4-GHz Wi-Fi chip, which is responsible for WiFi and Bluetooth. Another major change is with the power section. The new Pico W uses the **RT6154A** from **Richtek** as the power regulator instead of the **RT6150B** in the original Pico design. The debug port also moved near the SoC to make space for the Wi-Fi antenna.

## How to program the Pi Pico W?

The new Pico W can be programmed using **C/C++** and **MicroPython**. You can use ****Thonny IDE**** for micro python programming. The Pico W board can also be programmed with the **Arduino IDE**. 

Our preference is to use **[Visual Studio Code](https://code.visualstudio.com/)** with the [**Raspberry Pi Pico C/C++ SDK**](https://datasheets.raspberrypi.org/pico/raspberry-pi-pico-c-sdk.pdf).

## How to power Pi Pico W?

To power the Pico W, you can either use the **USB port** or **VSYS pin**.

* The simplest way is to use the USB port(5V). This 5V can also be accessed from the VBUS pin for external components.

* Another way is to use the VSYS pin (1.8 V-5.5 V) which can be connected to a battery or other similar power source. This input voltage is then converted to a suitable 3.3 V by an onboard voltage regulator.

## The board itself

![image](https://github.com/innobate/HelloWorldBlink/assets/63082479/b6223c33-16d9-4e50-81f8-1508b4568354)


## Pi Pico W Dimensions
The **Pico W** is a single-sided 51mm x 21mm x 1mm PCB with a micro-USB port overhanging the top edge, and dual castellated/through-hole pins around the two long edges. The onboard wireless antenna is located on the bottom edge. To avoid detuning the antenna, no material should intrude into this space. **Pico W** is designed to be usable as a surface-mount module as well as presenting a dual inline package (DIP) format, with the 40 main user pins on a 2.54mm (0.1") pitch grid with 1mm holes, compatible with Veroboard and breadboard. Pico W also has four 2.1mm drilled mounting holes to provide for mechanical fixing. Refer to the image below for more details.

![image](https://github.com/innobate/HelloWorldBlink/assets/63082479/f071f254-905c-4a57-89c4-c3abd1e2a640)

