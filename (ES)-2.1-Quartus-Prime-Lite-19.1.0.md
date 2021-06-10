## Requirements
* Windows or Linux workstation.
* Minimum disk space: At least 36 GB.
* Recommended physical RAM (Cyclone V): 6-8 GB.

## Files to download
1. Go to [Quartus Prime Lite Edition](https://fpgasoftware.intel.com/19.1/?edition=lite&platform=linux&product=modelsim_ae#tabs-2)
2. Choose "Lite" in "Select edition".
3. Choose "19.1" in "Select release".
4. Choose the operating system (in this case "Linux") in "Operating System".
5. Go to "Individual Files" tab.
6. Download the following files:
    * Quartus Prime (includes Nios II EDS) (1.8 GB)
    * ModelSim-Intel FPGA Edition (includes Starter Edition) (998.7 MB)
    * Cyclone V device support (1.3 GB)

## Installation
### Prerrequisites
```bash
sudo apt install libc6:i386 libncurses5:i386 libxtst6:i386 libxft2:i386 libc6:i386 libncurses5:i386 libstdc++6:i386 libc6-dev-i386 libxft2 lib32ncurses5  libpng16-16 libqt5xml5 liblzma-dev
```

Taken from [here](https://www.intel.com/content/altera-www/global/en_us/index/support/support-resources/knowledge-base/tools/2019/why-does-my-quartus-prime-18-1-fail-to-run-on-ubuntu-18-04-lts-.html).

```bash
sudo apt update
```

### Quartus install

In the Linux terminal:

1. Use the following command to run the installation setup.
```bash
./QuartusLiteSetup-19.1.0.670-linux.run
```

In the "Installing Quartus Primer Lite Edition (Free) 19.1.0.670" window:

2. In the **Setup** window that appears click "Next >".

![Setup](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.1_Quartus_Prime_Lite/01%20-%20Setup.png)

3. In the **License Agreement** window choose "I accept the agreement" and then click "Next >".

![Agreement](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.1_Quartus_Prime_Lite/02%20-%20Agreement.png)

4. In the **Installation Directory** window choose your installation path (custom installation folder is recommend) and then click "Next >".

![Path](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.1_Quartus_Prime_Lite/03%20-%20Path.png)

5. In the **Select Components** window choose "Quartus Prime Lite Edition (Free)", "Quartus Prime (includes Nios II EDS)", "ModelSim - Intel FPGA Starter Edition (Free)" and the desired devices (in this case "Cyclone IV" and "Cyclone V") and then click "Next >".

![Components](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.1_Quartus_Prime_Lite/04%20-%20Components.png)

6. In the **Ready to Install** window check the information is rigth and then click "Next >".

![Ready](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.1_Quartus_Prime_Lite/05%20-%20Ready.png)


7. Wait till the installation finishes.

![Installation process](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.1_Quartus_Prime_Lite/07%20-%20Installation%20process.png)
![Installation ending](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.1_Quartus_Prime_Lite/08%20-%20Installation%20ending.png)

8. In the **Installation Complete** window you can decide to create shortcuts on the desktop by selecting "Create shortcuts on Desktop", choose "Launch Quartus Prime Lite Edition" and then click "Finish".

![Installation complete](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/2_Software_Tools/2.1_Quartus_Prime_Lite/09%20-%20Installation%20complete.png)

## Licensing
1. Open Quartus and then go to:
  Tools > Options > License Setup
2. Click the "Download License" button.
> IMG
3. Choose the "Connect to the Altera Self-Service Licensing Center" radio button and then "OK".
> IMG
4. Sign In

## Open Quartus with terminal

```bash
~/intelFPGA_lite/19.1/quartus/bin
```

```bash
./quartus
```

## USB Blaster/Blaster II
[Using USB Blaster / USB Blaster II under Linux](https://rocketboards.org/foswiki/Documentation/UsingUSBBlasterUnderLinux)
### USB Blaster II
1. Create file `/etc/udev/rules.d/51-usbblaster.rules` and add the following lines:

```bash
# Intel FPGA Download Cable II
SUBSYSTEMS=="usb", ATTRS{idVendor}=="09fb", ATTRS{idProduct}=="6010", MODE="0666"
SUBSYSTEMS=="usb", ATTRS{idVendor}=="09fb", ATTRS{idProduct}=="6810", MODE="0666"
```

Taken from: [Intel FPGA Download Cable II User Guide](https://www.intel.com/content/www/us/en/programmable/documentation/iga1446847781805.html#iga1447182620464)