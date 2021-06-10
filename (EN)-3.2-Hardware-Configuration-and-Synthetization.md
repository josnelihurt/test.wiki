# Key concepts used in this section

For this section it is important to know the following key concepts:

* [2.1.1 Platform Designer (formerly Qsys)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-2.1.1-Platform-Designer-(formerly-Qsys))
* [1.6 Intellectual Property (IP) components](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-1.6-Intellectual-Property-(IP)-components)


# [3.2.1 Custom IP Component Creation](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-3.2.1-Custom-IP-Component-Creation)

Platform Designer comes with an IP catalog which is also able of generating new IP components through a tool named the _Component Editor_.

Intelectual components (IP) are custom user-defined blocks that allow for fast and easy interconnection of a .qsys design.  

***

# [3.2.2 Platform Designer System Configuration](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-3.2.2-Platform-Designer-System-Configuration)

For the system to work with the FPGA through the HPS many configurations must be done. Fortunately, most of them are already set if you are basing your project on the **GHRD** project, which gives a basic connection system between FPGA and HPS. This system is ready to connect new IP (custom or not) components. If you already created your custom IP components (found on [3.2.1 Custom IP Component Creation](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.2.1-Custom-IP-Component-Creation)) you can add them and connect them to your system. This section will explain how this process is done.

***

# [3.2.3 Hardware Description of Custom IP Components](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-3.2.3-Hardware-Description-of-Custom-IP-Components)

Managing the custom IP Component functionality is done by describing it using a hardware description language (HDL) such as Verilog, VHDL oy SystemVerilog.
