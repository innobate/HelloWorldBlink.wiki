# Raspberry Pi Pico Wi-Fi LED Hello World Blink

This C code is a simple program for the Raspberry Pi Pico that initializes Wi-Fi using the CYW4343 Wi-Fi/BT chipset and blinks an LED on the board.

Let's break down the code step by step:

```c
#include <stdio.h>
#include "pico/stdlib.h"
#include "pico/cyw43_arch.h"
```

This section includes necessary header files for the program. The `stdio.h` header is for input/output operations, `pico/stdlib.h` provides standard functions and definitions for the Raspberry Pi Pico, and `pico/cyw43_arch.h` contains the necessary functions for controlling the CYW4343 Wi-Fi/BT chipset.

```c
int main() {
    stdio_init_all();
    if (cyw43_arch_init()) {
        printf("Wi-Fi init failed");
        return -1;
    }
```

The `main()` function is the entry point of the program. It initializes the standard input/output for the program using `stdio_init_all()`. Then, it calls `cyw43_arch_init()` to initialize the CYW4343 chipset. If the initialization fails, it prints an error message and returns -1.

```c
    const uint LED_PIN =  CYW43_WL_GPIO_LED_PIN;
    gpio_init(LED_PIN);
    gpio_set_dir(LED_PIN, GPIO_OUT);
```

This section defines a constant `LED_PIN` which is set to `CYW43_WL_GPIO_LED_PIN`. This pin represents the LED pin on the Raspberry Pi Pico board. It then initializes the GPIO pin specified by `LED_PIN` and sets it as an output pin.

```c
    while (true) {
        cyw43_arch_gpio_put(LED_PIN, 1);
        sleep_ms(250);
        cyw43_arch_gpio_put(LED_PIN, 0);
        sleep_ms(250);
        printf("Hello, world!\n I am blinking!\n");
        sleep_ms(500);
    }
```

This part contains an infinite loop that blinks the LED and prints a message. Inside the loop, `cyw43_arch_gpio_put(LED_PIN, 1)` sets the LED pin to high (turns on the LED), `sleep_ms(250)` pauses the program execution for 250 milliseconds, `cyw43_arch_gpio_put(LED_PIN, 0)` sets the LED pin to low (turns off the LED), `sleep_ms(250)` pauses again for 250 milliseconds, and finally, `printf()` prints the specified message. After that, it sleeps for 500 milliseconds before repeating the process.

That's the overall explanation of the provided C code. It initializes Wi-Fi using the CYW4343 chipset and blinks an LED on the Raspberry Pi Pico board while printing a message repeatedly.

## The board itself

![image](https://github.com/innobate/HelloWorldBlink/assets/63082479/b6223c33-16d9-4e50-81f8-1508b4568354)

