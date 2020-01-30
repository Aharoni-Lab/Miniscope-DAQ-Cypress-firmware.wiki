**[[Miniscope V4 Wiki](https://github.com/Aharoni-Lab/Miniscope-v4/wiki)] [[Miniscope DAQ Software Wiki](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software/wiki)] [[Miniscope DAQ Firmware Wiki](https://github.com/Aharoni-Lab/Miniscope-DAQ-Cypress-firmware/wiki)]**

# Miniscope-DAQ-Cypress-firmware
Firmware for the UCLA Miniscope DAQ Box.

The Minsicope DAQ Firmware has been rewritten to both support the new [Miniscope DAQ Software](https://github.com/Aharoni-Lab/Miniscope-DAQ-QT-Software) and to increase its stability and performance. It is based off the [Cypress AN75779](https://www.cypress.com/documentation/application-notes/an75779-how-implement-image-sensor-interface-using-ez-usb-fx3-usb) UVC example project where the generic camera interface has been replaced with a flexible Minsicope interface. This firmware will only work with the new Miniscope Software so make sure to use the latest software release.

This firmware should work on all previously released Miniscope DAQ Boards and Boxes. Pre-built firmware .img files are located in this repository in the "Built_Firmware" folder. You will need to use the firmware file that matches the Miniscope version you will be using. Miniscope V3 is the previously released Miniscope that has a manual focus slider and Objective GRIN lens. Miniscope V4 is our newer Miniscope design with electronic foucs, larger FOV, longer working distance, smaller size (More information can be found on the [Miniscope-v4 repository](https://github.com/Aharoni-Lab/Miniscope-v4).

