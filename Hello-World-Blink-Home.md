# Welcome to the HelloWorldBlink wiki!

This program was created to help with testing if the Raspberry Pi Pico W is connected correctly and we are able to upload compiled code to the micro controller and recieve a message as output and the LED connected to Wifi blinks.

Please note if this program is uploaded to a Raspberry Pi Pico controller without the onboard WiFi module, the LED will stay on.

# Raspberry Pi Pico Wi-Fi LED Blink

This is a simple C code for the Raspberry Pi Pico that initializes Wi-Fi using the CYW4343 Wi-Fi/BT chipset and blinks an LED on the board.

```c
#include <stdio.h>
#include "pico/stdlib.h"
#include "pico/cyw43_arch.h"

int main() {
    stdio_init_all();
    if (cyw43_arch_init()) {
        printf("Wi-Fi init failed");
        return -1;
    }

    const uint LED_PIN = CYW43_WL_GPIO_LED_PIN;
    gpio_init(LED_PIN);
    gpio_set_dir(LED_PIN, GPIO_OUT);

    while (true) {
        cyw43_arch_gpio_put(LED_PIN, 1);
        sleep_ms(250);
        cyw43_arch_gpio_put(LED_PIN, 0);
        sleep_ms(250);
        printf("Hello, world!\nI am blinking!\n");
        sleep_ms(500);
    }
}
```

## How to Use

To use this code, follow these steps:

1. Set up your Raspberry Pi Pico development environment.
2. Create a new C project and copy the provided code into your project file.
3. Make sure you have the necessary header files (`stdio.h`, `pico/stdlib.h`, and `pico/cyw43_arch.h`) included in your project.
4. Build and flash the code onto your Raspberry Pi Pico board.
5. When the code runs, it will initialize Wi-Fi and start blinking the LED on the board while printing a message.

Make sure you have the necessary Wi-Fi and LED connections configured properly.

That's it! You now have a basic program that initializes Wi-Fi and blinks an LED on the Raspberry Pi Pico board.

