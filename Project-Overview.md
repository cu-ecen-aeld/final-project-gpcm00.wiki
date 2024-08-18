# Overview
Include at least one block diagram showing all hardware components and interactions.

The purpose of this project is to develop system that modulates the power from the AC outlet and is controlled over wifi/bluetooth.
The goal of the project is for the power modulating module to have as little impact as possible on the performance of the raspberry pi.
Additional hardware, such as current sensing and event counting are intented to be added in the future.

![Alt text](https://github.com/cu-ecen-aeld/final-project-gpcm00/blob/main/images/bdiag.jpg "Block Diagram")


# Target Build System
This project will use Buildroot.

# Hardware Platform
For the single board computer, this project will use the Raspberry Pi 3 Model B.

Additional custom made hardware will be use to modulate power, and sense current and velocity.

# Open Source Projects Used
Yhis project will not use any open source project beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
This project will use the contents discussed in Linux Kernel Programming and Introduction to Yocto Project and Linux System Programming and Introduction to Buildroot.
Parts of the code used in aesdsocket may be recycled, but the whole code as it is will not be used.
The books Linux System Programming, Mastering Embedded Linux Programming, Linux Device Drivers and The Linux Programming Interface will be used as reference.
Additionally, the tutorials at https://linux-kernel-labs.github.io/refs/heads/master/index.html# will also be used as reference.

# New Content
For this project, we will develop the code to trigger an interrupt every time we detect the zero-cross signal at one of the GPIOs. Once the interrupt has been triggerred, we will initialize one the timers in the raspberry pi to setup the duty-cycle.
Since we will be modulating the power coming from the all wall outlet, the frequency of our system is locked at 120Hz (half-wave of the full 60Hz signal). 

# Shared Material
N/A

# Source Code Organization
Buildroot will be hosted at Buildroot

Kernel module code will be hosted in in a repository at Kernel_Modules

Main Application code will be hosted in in a repository at App


## Team project members:

TBD: list members.  List high level role in the project for each member
Gian Moreira - Programmer

# Schedule Page
TBD: Include link to shared schedule wiki page below.
