# ECEA 5307 Final Project - LCD1602 Linux Device Driver

## Overview
This project develops a clean, reusable I2C client device driver for LCD displays that follows Linux kernel standards and integrates properly with the character device or framebuffer subsystems.

## Architecture
<img width="1024" height="1024" alt="Gemini_Generated_Image_b6wvsfb6wvsfb6wv" src="https://github.com/user-attachments/assets/e81d980e-5ac4-471c-ba42-91f25b0d46a2" />

### Target Build System
This project will use Yocto build sys, rel.4.0.0(kirkstone)

### Hardware Platform
The project will use [Raspberry Pi 4 Model B](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/). In practice it might be more feasible to use an equivalent simpler board, like Raspberry Pi Zero, due to the minimal hardware requirements for such implementation.

### Open Source Project Used
[The Yocto Project](https://www.yoctoproject.org/)

[Linux Kernel](https://github.com/torvalds/linux)

### Previous Course Content
This project will demonstrate/practice the following course content:
- use of yocto build sys
- developing Linux kernel driver for I2C device
- userspace app development in python, with corresponding python-layers and build scripts

### New Content Usage
- specific hardware platform build - RaspberryPI 4
- i2c device drivers implementation

### Further Dev(Out of scope)
- Temp sensor on i2c bus, which will show the temp on demand
- Voice recognition layer - will use Python

### Source Code and Project Structure
The source code will be split into few github repositories:
1. The main [yocto build repository](https://github.com/cu-ecen-aeld/final-project-PilotChalkanov), which is the final-project clasroom repository. It has 3 submodules - poky, meta-raspberrypi, meta-openembedded.
Its main purpose will be to manage the yocto layers and builds, as well as automate the builds and sd-card flashing.
2. Lcd client drivers repo - [i2c-ldc-drivers](https://github.com/PilotChalkanov/i2c-lcd-drivers).
3. Temp sensor client drivers repo - [i2c-aht21-driver](https://github.com/PilotChalkanov/i2c-aht21-driver)
4. Source code for the userspace app - [aesd-weather-app](https://github.com/PilotChalkanov/aesd-weather-app)
### Project team members
[PilotChalkanov](https://github.com/PilotChalkanov)

### Schedule Page
[Project Scrum Board](https://github.com/users/PilotChalkanov/projects/4/views/1)




