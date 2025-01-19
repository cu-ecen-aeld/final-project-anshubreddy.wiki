# Greenhouse Monitor

## Overview

This project is aimed towards monitoring the temperature and humidity of a standard greenhouse by utilizing two Raspberry Pi 3B boards. To achieve this, the data would be read from #2 BME280 sensors, one which tracks temperature and the other which tracks humidity, from the client Raspberry Pi board and then transmitted to the server Raspberry Pi board via the Zigbee protocol. From there, the server Raspberry Pi board will receive the data and display it via LCD. The Linux kernel image will be built through Buildroot for the Raspberry Pi hardware.

### Project Goals

* Build appropriate Linux images for Raspberry Pi hardware.
* Develop Zigbee client and server applications.
* Integration of Zigbee applications with Linux build.
* Interfacing sensors and exploring device drivers required for different interfaces.

### Block Diagram

![image](https://github.com/user-attachments/assets/fce50049-9589-45fe-97a7-223a0e3c7b59)

## Target Build System

Buildroot will be the preferred build system for setting up the Linux kernel image to be deployed onto the Raspberry Pi boards.

## Hardware Platform

The following hardware to be used for this project involves:

* Raspberry Pi 3B (2x)
* Humidity Sensor (BME280)
* Temperature Sensor (BME280)
* XBee modules (2x)
* XBee breakbout boards/adapters (2x)
* Jumper wires
* USB cables

## Open Source Projects Used

* [Zigbee](https://www.digi.com/products/embedded-systems/digi-xbee/digi-xbee-tools/xctu)
* [BME280](https://learn.adafruit.com/adafruit-bme280-humidity-barometric-pressure-temperature-sensor-breakout/python-circuitpython-test)

## Previously Discussed Content

The [buildroot-base](https://github.com/cu-ecen-aeld/buildroot-assignments-base) which was used in the Assignment #4 and #5 repos will serve as the foundation for the project with the necessary modifications included and utilized.

Other concepts to be used for the project involve using the character driver to interact with the specified device as described from Assignment #7 up to Assignment #9 along with timers and scripting.

## New Content

* Customizing Buildroot Images for Raspberry Pi: Exploring Buildroot's capabilities for creating custom Linux image for Raspberry Pi 3B boards
* Interfacing sensors: Working with sensors in Buildroot
* Developing Zigbee applications: Installing and using Zigbee for server-client communication
* Python Scripts: Writing Python to establish sever-client communication in user space
* I2C/SPI Drivers: Configuring and using I2C and SPI protocols to read sensor data
* LCD: Configuring and using LCD to display sensor data

## Shared Material

Not Applicable

## Source Code Organization

* Buildroot for Raspberry Pi Client Zigbee Application: [HERE](https://github.com/anshubreddy/final-project-anshubreddy-client)
* Buildroot for Raspberry Pi Server Zigbee Application: [HERE](https://github.com/cu-ecen-aeld/final-project-anshubreddy)
* Implementation for interfacing with the hardware: [HERE](https://github.com/anshubreddy/final-project-anshubreddy-hw)

## Group Overview

Anshumaan Reddy

## Schedule Page

Link to project schedule: [Schedule](https://github.com/users/anshubreddy/projects/1/views/1)

## Video Links

Wiki page is [HERE](https://github.com/cu-ecen-aeld/final-project-anshubreddy/wiki/Anshu-Reddy's-Final-Project-Video)