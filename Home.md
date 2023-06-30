# Welcome to the HelloWorldBlink wiki!

This program was created to help with testing if the Raspberry Pi Pico W is connected correctly and we are able to upload compiled code to the micro controller and recieve a message as output and the LED connected to Wifi blinks.

Please note if this program is uploaded to a Raspberry Pi Pico controller without the onboard WiFi module, the LED will stay on.

## Rationale
I needed a method to test if my Raspberry Pi Pico W was working correctly and also this approach helped me configure serial monitor within VS Code.
If the LED stays on then the Raspberry Pi Pico microcontroller you have connected to is not a Raspberry Pi Pico W.

If it blinks, then it is most definitely a Raspberry Pi Pico W!

Whichever Pico Board type you have, if the LED is lit or blinking, you will be sent a "Hello, world! I am blinking!" message to configure serial monitor's Port and Baud rate.

## The Difference Between The Default LED for Raspberry Pi Pico and Raspberry Pi Pico W
The Raspberry Pi Pico is a low-cost, high-performance microcontroller board with a dual-core ARM Cortex M0+ processor and a flexible clock running up to 133MHz. [It has a single green LED on board that is connected to GPIO 25](https://www.instructables.com/Raspberry-Pi-Pico-Getting-Started-on-Board-Blink-L/)[1](https://www.instructables.com/Raspberry-Pi-Pico-Getting-Started-on-Board-Blink-L/)[2](https://howchoo.com/pico/control-leds-with-the-raspberry-pi-pico)[3](https://www.tomshardware.com/how-to/raspberry-pi-pico-setup). You can control this LED using MicroPython or C/C++ code.

The Raspberry Pi Pico W is a new variant of the Raspberry Pi Pico that adds WiFi capability to the board, allowing you to connect it to a WiFi network and use it for IoT applications. It has a silver case on top of the WiFi chip, which also covers the LED. [The LED is blue and is connected to GPIO 26](https://thepihut.com/products/raspberry-pi-pico-w)[4](https://thepihut.com/products/raspberry-pi-pico-w)[5](https://core-electronics.com.au/raspberry-pi-pico-w-wireless-wifi.html)[6](https://www.tomshardware.com/reviews/raspberry-pi-pico-w). You can control this LED using MicroPython or C/C++ code as well.

Both boards have similar features and pinouts, except for the WiFi chip and the LED color and pin. You can use the same code and libraries for both boards, but you need to change the GPIO number for the LED accordingly.

## Further Learning Material
* [Raspberry Pi Pico Datasheet](https://datasheets.raspberrypi.org/pico/pico-datasheet.pdf)
* [RP2040 Datasheet](https://datasheets.raspberrypi.org/rp2040/rp2040-datasheet.pdf)
* [Getting Started with Raspberry Pi Pico](https://datasheets.raspberrypi.org/pico/getting-started-with-pico.pdf)
* [Raspberry Pi Pico C/C++ SDK](https://datasheets.raspberrypi.org/pico/raspberry-pi-pico-c-sdk.pdf)
* [Hardware APIs](https://www.raspberrypi.com/documentation/pico-sdk/hardware.html)
* [High Level APIs](https://www.raspberrypi.com/documentation/pico-sdk/high_level.html)
* [Networking Libraries](https://www.raspberrypi.com/documentation/pico-sdk/networking.html)
* [Tiny Usb Device](https://github.com/hathach/tinyusb)


