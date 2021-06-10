The device tree is a data structure that describes the hardware components of a system in order for the operating system's kernel to get to know, use and manage them. Among this includes the CPUs, memories, buses and peripherals. With this data the same kernel can support many hardware variations. This feature is very useful when the hardware is synthetized in an FPGA.

# Device Tree Generator Tool

The Device Tree Generator tool is part of Altera SoC EDS and is used to create device trees for SoC systems that contain FPGA designs created using Qsys. The generated Device Tree describes the HPS peripherals, selected FPGA Soft IP and also peripherals that are board dependent.


The Device Tree Generator (sopc2dts) is an Open Source Java program initially used by the NIOS community to create Device Trees for Linux running on NIOS II processors.

# Relevant Links
* [[Video] Tutorial: Device Tree (DTS), Linux Board Bring-up and Kernel Version Changing](https://www.youtube.com/watch?v=N6IW7JJQASc&t=1403s)
* [GSRD v15.1 - Device Tree Generator](https://rocketboards.org/foswiki/Documentation/GSRDV151DeviceTreeGenerator)