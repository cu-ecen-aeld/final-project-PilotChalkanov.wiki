# Nikolay Chalkanov's Final Project Video

## Overview
The idea of the project was to implement a real device driver. Initially I had planned to implement only an I2C LCD screen device driver, but this actually evolved into a whole weather station project, because I got hooked. Then I implemented another device driver, which was for a temperature and humidity sensor, and later on I decided to create a Python userspace app to orchestrate sensor data readings, practicing what we've learned in the OOAD specialization. So I chose an observer pattern for a Meteo station, which is suitable for this kind of implementation. The LCD screen is subscribed to the rest of the devices, also fetching weather data from the Open-Meteo API.

## Video Outline
**See here:** [Final Project Video](https://www.youtube.com/watch?v=IofoOV4Zq-E)

The video demonstrates:
- Hardware setup of my weather station
- Software and src code
- Some debug logs and raw data readings

## Challenges
1. My first real challenge was setting up correctly the Device Tree Overlays of my devices
2. Second one was the python app build as part of my yocto distro
3. Different low level protocols for the devices - bit streams as part of device initialization, calibrations and etc 

## Lessons learned
1. How to create device tree overlays
2. How to implement real device i2c client drivers
3. How to setup python scripts as part of user-space apps
4. Low level device communication implementation and integration
5. How to work with pulse view to read raw data
6. What is I2C bus and how does it work.
7. etc, etc - many more

