# [3.1 Ambient Configuration](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.1-Ambient-Configuration)
In order to work with the DE0 Nano SoC development board from you host computer is important to configure your ambient. This includes installing the required software, installing the required drivers, configuring the parameters, setting the environmental variables and making the cross compilers files.

---

# [3.2 Hardware Configuration and Synthetization](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.2-Hardware-Configuration-and-Synthetization)

For the software to be able to communicate with hardware in the FPGA, interfaces between the FPGA and the HPS must be created. In the DE0 Nano SoC this is mainly achieved with IP components, that can be loaded from the IP Catalog or create custom ones to fulfill the needs.

***

# [3.3 Software Applications](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.3-Software-Applications)

Once the hardware has been configured in the FPGA and the device tree blob is loaded in the HPS, is possible to communicate with the hardware from the software side. This can be done in the user space or the kernel space. In both cases, drivers are needed, but for the user space app these already exist, while in the kernel space app drivers are created.