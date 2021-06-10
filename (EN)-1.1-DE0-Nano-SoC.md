The **DE0-Nano-SoC Development Kit** is a powerful, versatile and small board, created by Altera (later bought by Intel) which comes with the neccessary devices and peripherals for most common applications. As it name states, this board uses Altera System-on-Chip (SoC) FPGA allowing for high re-configurability, high performance and low power system. To know more about the kit you can read the [DE0-Nano-SoC User Manual](https://www.terasic.com.tw/attachment/archive/941/DE0-Nano-SoC_User_manual.pdf). It is important to read this manual if you are not familiar with the board. Several things will not be explained in this manual, as it requires to much text that is already correctly written by its manufacturer. Explanations about this board in this guide are just to give a very general idea of its capabilities. A very similar similar board to this is the DE10-Nano, this later one, offers more capabilities (as video output, for example) and for further explanation [DE10 Nano Getting Start Guide](https://www.terasic.com.tw/cgi-bin/page/archive_download.pl?Language=English&No=1046&FID=1c19d1d50e0ee9b21678e881004f6d81) has an overview over it. For this guide **DE0-Nano-SoC** board was used, but most of the explanations should work correctly on the DE10-Nano also.


![De0-Nano-SoC](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/1_1_DE0_Nano_SoC/DE0_Nano_SoC_Front.png)

The DE0-Nano-SoC board is based on the Cyclone V core fabric, which is a low-power consumption, low-cost, high-speed and high-bandwidth IC device integrating a powerful FPGA device and an embedded Dual-Core Cortex-A9 ARM Hard Processor System (HPS) enabling its use in different kinds of projects. These two are internally connected using a high-bandwidth interconnect backbone. For more information on this device,  [Intel Cyclone V Device Handbook](https://www.intel.co.jp/content/dam/altera-www/global/ja_JP/pdfs/literature/hb/cyclone-v/cyclone5_handbook.pdf) is a very extense and precise device manual, which covers all the essential things of this core. Also, [Altera Cyclone V Device Handbook](https://class.ece.uw.edu/371/peckol/doc/DE1_SoC/Datasheet/FPGA/cyclone5_handbook.pdf) explains the device in a different way.


## DE0-Nano-SoC Block Diagram

The **DE0-Nano-SoC Development Kit** has several devices besides the Cyclone V devices, these are presented in the following block diagram. It is clearly shown which devices are connected to the FPGA and which ones to the HPS. Among these, memories, IO ports, ADC and an accelerometer are very important ones.

![Block Diagram](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/1_1_DE0_Nano_SoC/Diagrama%20de%20bloques%20-%20DE0%20Nano%20SoC%20.png)

***

# Field Programmable Gate Array (FPGA)
An FPGA is a semiconductor Integrated Circuit (IC) which allows the electrical functionality to be reconfigured, these changes occur in the hardware, rather than in software. Its main characteristic is that unlike other types of processors, the circuitry in an FPGA is not hard etched, so it can be constantly reprogrammed. FPGA users benefit from high flexibility, high performance, great integration, low costs. All this in exchange for a more complicated development process, compared to another methods, like processors, GPUs or microcontrollers.

## Hardware
DE0-Nano-SoC hardware related to the FPGA portion comes with the following characteristics:
* Altera Cyclone V SE 5CSEMA4U23C6N device
* Serial configuration device EPCS128
* USB Blaster II onboard for programming; JTAG Mode
* 2 push buttons
* 4 slide switches
* 8 green user LEDs
* Three 50MHz clock sources from the clock generator
* Two 40 pin expansion header
* One Arduino Uno R3 expansion header
* One 10 pin Analog input expansion header
* A/D converter, 4 wire SPI interface with FPGA

***

# Hard Processor System (HPS)
The HPS portion of the Cyclone V IC is made up by MicroProcessor Unit (MPU), flash memory controllers, SDRAM L3 Interconnect, on-chip memories, peripherals (support and interface), debug capabilities, and Phase-Locked Loops (PLLs). In the case of the DE0-Nano-SoC, the MPU is an ARM Cortex A9 dual-core processor, featuring two 32-bit CPUs and I/O peripherals accessible from the processor as memory mapped devices. This MPU supports supports symmetric and asymmetrica multiprocessing (SMP and AMP).


## Hardware
DE0-Nano-SoC hardware related to the HPS portion comes with the following characteristics:
* 925 MHz Dual core ARM Cortex A9 processor
* 1GB DDR3 SDRAM (32-bit data bus)
* 1 Gigabit Ethernet PHY with RJ45 connector
* USB OTG port, USB Micro-AB connector
* Micro SD card socket
* Accelerometer (I2C interface + interrupt)
* UART to USB, USB Mini-B connector
* Warm reset button and cold reset button
* One user button and one user LED
* LTC 2x7 expansion header

***

# DE0-Nano-SoC Development Kit Software Resources
This kit comes with a CD-ROM with basic tools for starting. From this tools the Golden Hardware Reference System (GHRD) will be used. As it a basic system that already has the connections between the FPGA and the HPS in hardware description language. These resources can be found in the following pages.

* [Resources - DE0-Nano-SoC Kit/Atlas-SoC Kit](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=941&PartNo=4)
* [DE0-Nano-SoC - CD-ROM Downloads](http://download.terasic.com/downloads/cd-rom/de0-nano-soc/)

***

# Relevant Links
### FPGA
* [What is an FPGA? - Intel](https://www.intel.com/content/www/us/en/products/details/fpga/resources/overview.html)
* [FPGA vs. GPU for Deep Learning](https://www.intel.com/content/www/us/en/artificial-intelligence/programmable/fpga-gpu.html)
* [What Is an FPGA and Why Is It a Big Deal?](https://www.prowesscorp.com/what-is-fpga/)
* [Intel® FPGAs & SoC FPGAs](https://www.intel.la/content/www/xl/es/products/details/fpga.html)
* [Dispositivos FPGA Intel® y programables](https://www.intel.la/content/www/xl/es/products/programmable.html)
* [¿Qué es FPGA?](https://academy.bit2me.com/que-es-fpga/)
* [Qué es un FPGA: características y utilidad de este tipo de componente](https://hardzone.es/reportajes/que-es/fpga-caracteristicas-utilidad/)
### HPS
* [Introduction to Cyclone V Hard Processor System (HPS)](https://people.ece.cornell.edu/land/courses/ece5760/DE1_SOC/HPS_INTRO_54001.pdf)
* [Using an FPGA to Navigate China’s Railroads - Hard Processor System](https://hackaday.com/tag/hard-processor-system/)
* [Cyclone V Hard Processor System Technical Reference Manual](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_54001.pdf)
### Cyclone V
* [Cyclone V Device Handbook: Volume 1: Device Interfaces and Integration](https://www.intel.com/content/www/us/en/programmable/documentation/sam1403481100977.html)
### DE0-Nano-Soc
* [Resources - DE0-Nano-SoC Kit/Atlas-SoC Kit](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=205&No=941&PartNo=4)
* [DE0-Nano-SoC - CD-ROM Downloads](http://download.terasic.com/downloads/cd-rom/de0-nano-soc/)
* [Arduino - DE0-NANO-SOC](https://fpgalover.com/component/content/article/17-de0-nano-soc/19-7-arduino-de0-nano-soc?Itemid=101#:~:text=Arduino%20%2D%20DE0%2DNANO%2DSOC&text=El%20proyecto%20FPGArduino%20consiste%20en,o%20MIPS%20grupo%20de%20instrucciones.)
### DE10-Nano
* [DE10-Nano Development Board - RocketBoards](https://rocketboards.org/foswiki/Documentation/DE10NanoDevelopmentBoard)