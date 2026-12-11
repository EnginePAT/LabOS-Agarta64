# LabOS Agarta

## Overview
LabOS Agarta is a 64-bit operating system built for the x86_64 architecture. It runs using UEFI, with the [Limine](https://github.com/limine-bootloader/limine).
Currently, there isn't much to it, because it is a new project. It's written in C, and uses GNU Make as the build system.  

### Tools
A few tools you will need installed for a successful build:
- GNU Make
- x86_64-elf-gcc & x86_64-elf-binutils (There is an optional install script for these if you don't have them)
- NASM
- QEMU (Make sure the system-x86_64 emulator is included, but this is not a build dependency, just for running it)
- OVMF (This is the firmware QEMU needs to run, VERY important if you want to test in an emulator)
- xorriso

That's it!

### How to Build
To build LabOS, make sure ALL the dependencies are installed, then run the following commands in your terminal (Ensure you're in the correct directory).
``` bash
    $ make
```
This builds the source files and generates the .iso file.
``` bash
    $ make run
```
This runs the OS in QEMU. You will see a window appear and the OS will start booting.
