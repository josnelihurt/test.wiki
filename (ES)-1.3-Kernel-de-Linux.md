The Linux kernel is a free and open-source, monolithic, modular, multitasking and Unix-like operating system kernel.

***

# Some history

Linux Kernel was created in the year 1991 by a finish student named Linux Torvald. Initially has intended to be a hobby, and an idea of free operating system, in contrast to MINIX licensing model, which Linus used in his university. Although the project started as free time project, the idea was appreciated by many developers and companies, that started to contribute to the project.


***

# Features

* Portable: Runs in many arquitectures.
* Scalable: Runs from small devices to super computers.
* Connectivity: Extense network support.
* Secure: Code is reviewed by several experts.
* Modular: Is possible to load only required modules, and even insert or remove at runtime.
* Easy: Many resources available and existing code to study.


***

# Root File System (rootfs)
The rootfs is...

# Kernel space and User space
A module runs in the kernel space and applications run in the user space.

## Kernel space
In kernel space...
### Drivers and Kernel modules
A kernel module is...

#### Char drivers
* [lkm/ebbchar.c](https://github.com/Shubham617/lkm/blob/master/ebbchar.c)

#### Device drivers

#### Platform drivers
* [Platform Devices and Drivers](https://www.kernel.org/doc/Documentation/driver-model/platform.txt)
* [platform_driver_register](https://egeeks.github.io/kernal/device-drivers/API-platform-driver-register.html)


# Additional links
### General
* [Compiling Linux Kernel and Root Filesystem](https://rocketboards.org/foswiki/Documentation/A10GSRDV1501CompilingLinuxKernel)
* [Explaining kernel space with a real world example](http://www.diva-portal.org/smash/get/diva2:546725/FULLTEXT01.pdf)
### Linux Kernel
[Is Linux an Operating System or a Kernel?](https://www.fosslinux.com/42926/is-linux-an-operating-system-or-a-kernel.htm)
### Root File System (rootfs)
* [Chapter 3. The Root Filesystem](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03.html#purpose2)
* [3.2. The root filesystem](https://tldp.org/LDP/sag/html/root-fs.html)

***

# Relevant Links
* [Linux Device Drivers](https://bootlin.com/doc/books/ldd3.pdf)