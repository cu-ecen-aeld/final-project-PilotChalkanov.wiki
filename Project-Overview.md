# ECEA 5307 Final Project - LCD1602 Linux Device Driver

## Motivation
The problem (lack of I2C LCD driver support)
The solution (clean I2C client driver implementation)
The impact (reduces development time and provides educational value)
## Overview
This project develops a clean, reusable I2C client device driver for LCD displays that follows Linux kernel standards and integrates properly with the character device or framebuffer subsystems.
### Architecture

<img width="1984" height="960" alt="Untitled-1" src="https://github.com/user-attachments/assets/c9d8d773-3cef-41ed-8ef3-64c0fe251076" />

### Build Sys
This project will use Yocto build sys, rel.4.0.0(kirkstone)

### Hardware Platform
The project will use Raspberry Pi 4. In practice it might be more feasible to use an equivalent simpler board, like Raspberry Pi Zero, due to the minimal hardware requirements for such implementation.

### Open Source Project Used
Yocto, Linux Kernel

### Previous Content Course Content
This project will demonstrate/practice the following course content:
- use of yocto build sys
- developing linux kernel device driver
- userspace app development

### New Content Usage
- specific hardware platform build
- i2c device drivers implementation

### Project Structure
[under dev]

### Group work
N/A

### Schedule Page
[Project Scrum Board] (https://github.com/users/PilotChalkanov/projects/4/views/1)




