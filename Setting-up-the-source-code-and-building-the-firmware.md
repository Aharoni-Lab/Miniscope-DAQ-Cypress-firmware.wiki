## Setting up the source code and building the firmware

If you are interested in just using the firmware with your Minsicope system, there is no need to download the source code and get it compiling on our own. All you need is the correct pre-build .img file located in the "Built_Firmware" folder in this repository. 

If however you want to built it yourself or make modifications, follow the following steps:

1. Get the [Cypress SDK](https://www.cypress.com/documentation/software-and-drivers/ez-usb-fx3-software-development-kit)
2. Load the project in EZ USB Suite
3. Make sure the "built settings" in the project include the -i2cconf in the elf2img.exe commands. 
4. The elf2img.exe command in "build settings" must end in "0x1E" for 128K EEPROM and "0x1C" for 256K EEPROM. Picture below for reference.

![](https://github.com/Aharoni-Lab/Miniscope-DAQ-Cypress-firmware/blob/master/img/Project_Prop_Build_Setting.PNG)