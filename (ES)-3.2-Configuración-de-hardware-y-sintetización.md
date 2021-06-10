# Key concepts used in this section

For this section it is important to know the following key concepts:

* [2.1.1 Platform Designer (anteriormente Qsys)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1.1-Platform-Designer-(anteriormente-Qsys))
* [1.6 Componentes de  Propiedad Intelectual (IP en inglés)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-1.6-Componentes-de-Propiedad-Intelectual-(IP-en-inglés))


# [3.2.1 Creación de componentes IP personalizados](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2.1-Creación-de-componentes-IP-personalizados)

Platform Designer comes with an IP catalog which is also able of generating new IP components through a tool named the _Component Editor_.

Intelectual components (IP) are custom user-defined blocks that allow for fast and easy interconnection of a .qsys design.  

***

# [3.2.2 Configuración de sistema en Platform Designer](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2.2-Configuración-de-sistema-en-Platform-Designer)

For the system to work with the FPGA through the HPS many configurations must be done. Fortunately, most of them are already set if you are basing your project on the **GHRD** project, which gives a basic connection system between FPGA and HPS. This system is ready to connect new IP (custom or not) components. If you already created your custom IP components (found on [3.2.1 Creación de componentes IP personalizados](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2.1-Creación-de-componentes-IP-personalizados)) you can add them and connect them to your system. This section will explain how this process is done.

***

# [3.2.3 Descripción de hardware de componentes IP personalizados](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2.3-Descripción-de-hardware-de-componentes-IP-personalizados)

Managing the custom IP Component functionality is done by describing it using a hardware description language (HDL) such as Verilog, VHDL oy SystemVerilog.
