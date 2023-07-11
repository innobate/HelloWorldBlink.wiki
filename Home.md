# Welcome to the HelloWorldBlink wiki!

This program was created to help with testing if the Raspberry Pi Pico W is connected correctly and we are able to upload compiled code to the micro controller and recieve a message as output and the LED connected to Wifi blinks.

Please note if this program is uploaded to a Raspberry Pi Pico controller without the onboard WiFi module, the LED will stay on.

## Rationale
I needed a method to test if my Raspberry Pi Pico W was working correctly and also this approach helped me configure serial monitor within VS Code.
If the LED stays on then the Raspberry Pi Pico microcontroller you have connected to is not a Raspberry Pi Pico W.

If it blinks, then it is most definitely a Raspberry Pi Pico W!

Whichever Pico Board type you have, if the LED is lit or blinking, you will be sent a "Hello, world! I am blinking!" message to configure serial monitor's Port and Baud rate.

## The Difference Between The Default LED for Raspberry Pi Pico and Raspberry Pi Pico W
The main difference between the Raspberry Pi Pico and the Raspberry Pi Pico W regarding the default LED is that on the original Raspberry Pi Pico, the on-board LED is connected to a pin on RP2040, while on the Raspberry Pi Pico W, the on-board LED is not connected to a pin on RP2040, but instead to a GPIO pin on the wireless chip. 

This means that the user-LED is now controlled by the wireless module on pin WL_GPIO0. On the original Pico this was GPIO25, which is now reserved for SPI communication with the wireless module. This difference will probably affect most users because the onboard LED is a convenient debugging tool/status indicator. 

## The Raspberry Pi Pico W board layout

![image](https://github.com/innobate/HelloWorldBlink/assets/63082479/a8d6d47d-01f6-48d6-a26d-fe9f6e4fb186)

## The board itself

![image](https://github.com/innobate/HelloWorldBlink/assets/63082479/b6223c33-16d9-4e50-81f8-1508b4568354)



## Further Learning Material
* [Raspberry Pi Pico Datasheet](https://datasheets.raspberrypi.org/pico/pico-datasheet.pdf)
* [RP2040 Datasheet](https://datasheets.raspberrypi.org/rp2040/rp2040-datasheet.pdf)
* [Getting Started with Raspberry Pi Pico](https://datasheets.raspberrypi.org/pico/getting-started-with-pico.pdf)
* [Raspberry Pi Pico C/C++ SDK](https://datasheets.raspberrypi.org/pico/raspberry-pi-pico-c-sdk.pdf)
* [Hardware APIs](https://www.raspberrypi.com/documentation/pico-sdk/hardware.html)
* [High Level APIs](https://www.raspberrypi.com/documentation/pico-sdk/high_level.html)
* [Networking Libraries](https://www.raspberrypi.com/documentation/pico-sdk/networking.html)
* [Tiny Usb Device](https://github.com/hathach/tinyusb)


