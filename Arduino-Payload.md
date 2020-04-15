The STEM Payload Board uses a STM32F103C8T6 microcontroller, also known as a "blue pill" due to the shape and color.

These instructions are for configuring the STM32 in the STEM Payload Board so that it can be programmed using the Arduino IDE.  Other programming methods and IDEs can be used as well.
Before you can program the STM32, you need to flash a bootloader in it so you can push code using the micro USB interface.

## Bootloader Flashing for USB

This section describes how to flash a USB bootloader into the STM 32.

Follow the instructions https://alselectro.wordpress.com/tag/stm32-usb-upload/  For the Serial adapter, I used https://www.amazon.com/gp/product/B075N82CDL/ Some of the lower cost ones just don't work.


wired up to Moyina set to 3.3V

PA9 Tx   to Rx of USB-TTL

PA10 Rx  to  Tx of USB-TTL

3v3 to 3v3 , GND to GND

Downloaded tool https://www.st.com/en/development-tools/flasher-stm32.html (had to sign up and receive email)


Downloaded firmware generic_boot20_pc13.bin https://github.com/rogerclarkmelbourne/STM32duino-bootloader/raw/master/binaries/generic_boot20_pc13.bin

Plugged in to USB

Set jumper Boot 0 to position 1 (closest to edge)

run flash_loader_demo_v2.8.0.exe to install app in Program Files (x86)/STMicroelectronics/Software STMFlashLoader Demo.exe

Select a Port say Next.  Get Target is readable.  Select Next.  

2nd option is Download to device/Download from file.  Click on the box to get the menu.  Change file type to *.bin and select the .bin file

Select Next and it will start and should be green "Download operation completed successfully"

BEFORE YOU UNPLUG ANYTHING, move the jumper back to position 0.

Port is Maple Mini

I used this firmware https://github.com/rogerclarkmelbourne/STM32duino-bootloader/raw/master/binaries/generic_boot20_pc13.bin as the LED on my STM32 board is labeled PC13.

## Arduino Programming IDE

To use the Arduino IDE to program the STM32; plug the STM32 into a usb port follow the STM32duino installation instructions here:

https://github.com/rogerclarkmelbourne/Arduino_STM32/wiki/Installation

Run the Arduino IDE.  The settings under Tools should be:

Board: "Generic STM32F103C series" under STM32F1 Boards (STM32duino.com)

Variant: "STM32F103C8 (20k RAM, 64k Flash)"

CPU Speed(MHz): "72MHz (Normal)"

Upload method: "STM32duino bootloader"

Optimize: "Smallest (default)"

Port: Some COM port here or Maple Mini should be listed

Open Examples/A_STM32_Examples/Digital/Blink and edit LED pin from PB1 to PC13 and compile!  Note that when I use my Mac, I have to reset the STM32 after each push to get it to run the new software.

## Payload OK Software

Once you have your STM32 blinking, you are ready to program it with the software that will respond to queries from the CubeSatSim Raspberry Pi.

Download the sketch https://raw.githubusercontent.com/alanbjohnston/CubeSatSim/universal/arduino/PayloadOK.ino

Compile it and download to the STM32.

Now, during startup, the CubeSatSim will send a "?" character over the UART and look to get back "OK" from the STM32.  If it receives the "OK" then it marks the payload as ON and sets STEMBoardFailure to 0.  In FoxTelem, the CubeSatSim-FSK telemetry under Experiments will show "STEM Payload Status" as "OK".  If the STEM Payload Board isn't installed or the PayloadOK software not running, it will show as "FAILED".


