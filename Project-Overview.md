# Greenhouse Monitor

## Overview

This project is aimed towards monitoring the temperature and humidity of a standard greenhouse by utilizing two Raspberry Pi 3B boards. The main objective of this project is to read data from a BMP180 sensor, which provides both temperature and humidity readings, and transmit the data to another Raspberry Pi via the Zigbee protocol. The second Raspberry Pi will receive the data and display it via LCD. The Linux kernel image will be built through Buildroot for the Raspberry Pi hardware.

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

## Previously Discussed Content

The [buildroot-base](https://github.com/cu-ecen-aeld/buildroot-assignments-base) which was used in the Assignment #4 and #5 repos will serve as the foundation for the project with the necessary modifications included and utilized.

Other concepts to be used for the project involve using the character driver to interact with the specified device along with timers and scripting.

## New Content

* Customizing Buildroot Images for Raspberry Pi.
* Interfacing sensors
* Developing Zigbee applications
* I2C/SPI Drivers

## Shared Material

## Source Code Organization

* Buildroot for Raspberry Pi Client Zigbee Application: [HERE](https://github.com/anshubreddy/final-project-anshubreddy-client)
* Buildroot for Raspberry Pi Server Zigbee Application: [HERE](https://github.com/cu-ecen-aeld/final-project-anshubreddy)
* Implementation for interfacing with the hardware: [HERE](https://github.com/anshubreddy/final-project-anshubreddy-hw)

## Group Overview

Anshumaan Reddy

## Schedule Page

Link to project schedule: [Schedule](https://github.com/users/anshubreddy/projects/1/views/1)

## Video Links

Wiki page is HERE