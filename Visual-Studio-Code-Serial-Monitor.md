# Serial Monitor Extension
The Serial Monitor extension provides a serial monitor to view output from as well as send messages to serial ports. This is often useful when testing or debugging programs on embedded devices.

## Get Started
### Via the VS Code UI
To get started with this extension, you should open the Serial Monitor by completing the following steps:

Open the Panel by clicking Terminal -> New Terminal.
You should see the Serial Monitor terminal.

### Short Cut Keys
To start the serial monitor in Visual Studio Code go to the command palate Ctrl + Shift + P and enter “serial” then select Focus on Serial Monitor View. The serial monitor enumerates the available ports in the Port dop down box. You can set the baud rate and line ending mode in their own drop down boxes.


## Documentation
The Serial Monitor extension and the general embedded support for Visual Studio Code are documented [here](https://docs.microsoft.com/en-us/cpp/embedded/?view=msvc-170).

## Issues
You may get a USB device not recognized prompt or can not view the COM ports in device manager or Serial Monitor is not showing any ports when your Pi Pico is connected to windows.  The Raspberry Pi Pico W is no longer blinking you need to remedy it by following the instructions in these links.  I would suggest you first check device manager and select from the view menu to show hidden devices.

I would also suggest to not start tinkering around with your machine's registries etc, until you have tried different USB cables.  Not all USB cables are created equal.

* [Check your CMakeLists.txt file has enabled USB for serial output.](https://github.com/innobate/HelloWorldBlink/wiki/Getting-Serial-output-working)
* [Get an official Raspberry Pi USB A/Male to Micro USB/Male cable.](https://github.com/innobate/HelloWorldBlink/wiki/My-computer-won't-detect-my-Raspberry-Pi-Pico)
* [Windows 10 COM ports not showing in device manager](https://www.virtual-serial-port.org/articles/com-port-on-windows-10/)
* [Fixing the Device Manager Error Code 45](https://www.makeuseof.com/windows-device-manager-error-45-fix/)

## Links

*  [Serial Monitor Extension on GitHub](https://github.com/microsoft/vscode-serial-monitor) 