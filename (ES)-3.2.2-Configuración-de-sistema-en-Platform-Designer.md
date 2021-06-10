For the system to work with the FPGA through the HPS many configurations must be done. Fortunately, most of them are already set if you are basing your project on the **GHRD** project, which gives a basic connection system between FPGA and HPS. This system is ready to connect new IP (custom or not) components. You can refer to [1.6 Componentes de  Propiedad Intelectual (IP en inglés)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-1.6-Componentes-de-Propiedad-Intelectual-(IP-en-inglés)) for more information. If you already created your custom IP components (found on [3.2.1 Creación de componentes IP personalizados](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2.1-Creación-de-componentes-IP-personalizados)) you can add them and connect them to your system. This section will explain how this process is done.

## Key concepts used in this section

* [2.1.1 Platform Designer (anteriormente Qsys)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1.1-Platform-Designer-(anteriormente-Qsys))

***

# GHRD Platform Designer basic components

* hps_0
* hps_only_master
* fpga_only_master
* sysid_qsys
* clk_0
* onchip_memory2_0
* intr_capturer_0
* jtag_uart

***

# Adding new Platform Designer IP Component

In Platform Designer main window:
1. In the IP Catalog tab search the desired IP Component and selected it.
2. Click in the "Add..." button.

A new emergent window appear with the **Block Diagram** and **Parameters**:
3. Choose the desired parameters (if the are parameters to be selected).
4. Click on "Finish".

***

# Connecting Platform Designer IP Component



Return to [3.2 Configuración de hardware y sintetización](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2-Configuración-de-hardware-y-sintetización)