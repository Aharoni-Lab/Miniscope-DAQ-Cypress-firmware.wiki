**[[Miniscope V4 Wiki](https://github.com/Aharoni-Lab/Miniscope-v4/wiki)] [[Miniscope DAQ Software Wiki](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software/wiki)] [[Miniscope DAQ Firmware Wiki](https://github.com/Aharoni-Lab/Miniscope-DAQ-Cypress-firmware/wiki)] [[Miniscope Wire-Free DAQ Wiki](https://github.com/Aharoni-Lab/Miniscope-Wire-Free-DAQ/wiki)] [[Miniscope-LFOV Wiki](https://github.com/Aharoni-Lab/Miniscope-LFOV/wiki)][[2021 Virtual Miniscope Workshop Recording](https://sites.google.com/metacell.us/miniscope-workshop-2021)]**

# Miniscope-DAQ-Cypress-firmware
Firmware for the UCLA Miniscope DAQ Box.

The Minsicope DAQ Firmware has been rewritten to both support the new [Miniscope DAQ Software](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software) and to increase its stability and performance. It is based off the [Cypress AN75779](https://www.cypress.com/documentation/application-notes/an75779-how-implement-image-sensor-interface-using-ez-usb-fx3-usb) UVC example project where the generic camera interface has been replaced with a flexible Minsicope interface. **This firmware will only work with the new Miniscope Software so make sure to use the latest software release.**

This firmware should work on all previously released Miniscope DAQ Boards and Boxes. Pre-built firmware .img files are located in this repository in the "Built_Firmware" folder. (More information can be found on the [Miniscope-v4 repository](https://github.com/Aharoni-Lab/Miniscope-v4).

## Software requirements
You must use at least version v0.171 of the [Miniscope DAQ Software](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software) for this new firmware to function properly.

## List of currently supported devices are:
* V3 Miniscope 
  * Resolution: 752px X 480px
* V4 Miniscope 
  * Resolution: 608px X 608px
* Minicam
  * Resolution: 2592px X 1944px, 1296px X 972px, 1024px X 768px, 800px X 800px
* MiniLFM v2
  * Resolution: 2592px X 1944px, 1296px X 972px, 1024px X 768px, 800px X 800px
* LFOV Miniscope
  * Resolution: 2592px X 1944px, 1296px X 972px, 1024px X 768px, 800px X 800px

