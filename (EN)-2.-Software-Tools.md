# Tools
The different tools can be obtained at [Download Center for FPGAs](https://www.intel.com/content/www/us/en/programmable/downloads/download-center.html).

The basic tools to work in this guide are the following:

* [2.1 Quartus Prime Lite 19.1.0](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-2.1-Quartus-Prime-Lite-19.1.0)
* [2.2 Intel SoC FPGA Embedded Development Suite](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-2.2-Intel-SoC-FPGA-Embedded-Development-Suite)
* [2.3 Arm* Development Studio for Intel® SoC FPGA](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-2.3-Arm*-Development-Studio-for-Intel%C2%AE-SoC-FPGA) (Optional)

***

# Troubleshooting
## Problems with HDL generation in Quartus 19.1
* Can't locate Getopt/Long.pm
  * **Error**
    Can't locate Getopt/Long.pm in @INC (you may need to install the Getopt::Long module)
  * Solution

    In the Linux terminal write the following commands:

    * Install Perl library.

      ```bash
      sudo apt install libgetopt-simple-perl
      ```

    * Go to _perl/bin/_ directory (Assuming you used the default directory).

      ```bash
      cd ~/intelFPGA_lite/19.1/quartus/linux64/perl/bin/
      ```

    * Make a copy of _perl_ file.

      ```bash
      mv perl perl_old`
      ```

    * Make a link to new _perl_ file.

      ```bash
      ln -s /usr/bin/perl`
      ```

    * Relaunch Quartus.

# External troubleshooting links
* [Can't locate Getopt/Long.pm when generating a Qsys Project](https://community.intel.com/t5/Intel-Quartus-Prime-Software/Can-t-locate-Getopt-Long-pm-when-generating-a-Qsys-Project/m-p/734471)
* [Does Platform Designer work on Ubuntu 18.04?](https://community.intel.com/t5/FPGA-SoC-And-CPLD-Boards-And/Does-Platform-Designer-work-on-Ubuntu-18-04/td-p/724025)

***

# References
Solution taken from [here](http://www.armadeus.org/wiki/index.php?title=Quartus_installation_on_Linux#Perl_Getopt::Long). ("Version 19.1 prime lite" section)

***

# Links
## Quartus
* [Using USB Blaster / USB Blaster II under Linux](https://rocketboards.org/foswiki/Documentation/UsingUSBBlasterUnderLinux)
## Verilog
* [Verilog assing statement](https://www.chipverify.com/verilog/verilog-assign-statement)
## Embedded Linux
* [Building embedded Linux for the Terasic DE10-Nano (and other Cyclone V SoC FPGAs)](https://bitlog.it/20170820_building_embedded_linux_for_the_terasic_de10-nano.html)
## Troubleshooting
* [Can't locate Getopt/Long.pm when generating a Qsys Project](https://community.intel.com/t5/Intel-Quartus-Prime-Software/Can-t-locate-Getopt-Long-pm-when-generating-a-Qsys-Project/m-p/734471)
* [Does Platform Designer work on Ubuntu 18.04?](https://community.intel.com/t5/FPGA-SoC-And-CPLD-Boards-And/Does-Platform-Designer-work-on-Ubuntu-18-04/td-p/724025)
## ARM DS
* [Linux Application Debugging Using DS-5](https://developer.arm.com/tools-and-software/embedded/legacy-tools/ds-5-development-studio/resources/tutorials/linux-application-debugging-using-ds-5)
* [SoCEDS and ARM Development Studio](https://rocketboards.org/foswiki/Documentation/SoCEDS)
* [Intel® SoC FPGA Embedded Development Suite (SoC EDS) User Guide](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/ug/ug_soc_eds.pdf)
* [Intel FPGA Software Installation and Licensing](https://www.intel.com/content/www/us/en/programmable/documentation/esc1425946071433.html#mwh1410890915788)
* [Adding New Compiler Toolchains to DS-5](https://developer.arm.com/tools-and-software/embedded/legacy-tools/ds-5-development-studio/resources/tutorials/adding-new-compiler-toolchains-to-ds-5)
* [Using an RSE connection to work with an ARM Linux target](https://developer.arm.com/documentation/dui0478/k/arm-ds-5-tutorials/using-an-rse-connection-to-work-with-an-arm-linux-target)
* [DS-5 Debugger menu and toolbar icons](https://developer.arm.com/documentation/dui0446/z/ds-5-debug-perspectives-and-views/ds-5-debugger-menu-and-toolbar-icons)