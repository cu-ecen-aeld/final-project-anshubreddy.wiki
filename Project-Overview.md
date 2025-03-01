# Greenhouse Monitor

## Overview

The project's goal is to demonstrate that sensor data about temperature and humidity can be observed and communicated by utilizing two Raspberry Pi 3B boards. Moreover, this transference of sensor data can be done using a low-power wireless protocol like Zigbee. This overall capability can be used in greenhouses. To achieve this goal, the data is read from a BME280 sensor, which tracks both temperature and humidity, through the client Raspberry Pi board and then is transmitted to the server Raspberry Pi board via Zigbee. The Linux kernel image will be built through Buildroot for the Raspberry Pi hardware.

### Project Goals

* Build appropriate Linux images for Raspberry Pi hardware.
* Develop Zigbee client and server applications.
* Integration of Zigbee applications with Linux build.
* Interfacing sensor and exploring respective device driver required for interface.

### Block Diagram

![image](https://github.com/user-attachments/assets/d86fa3dc-b3f8-44dd-983f-5827be182522)

### Motivation

A greenhouse is a controlled environment designed to optimize plant growth by managing factors such as temperature and humidity. It provides a protective barrier against adverse weather conditions and pests, ensuring a stable and favorable climate for cultivating a wide variety of plants. This design shows a capability that can be leveraged to build larger systems for greenhouses.

## Target Build System

Buildroot will be the preferred build system for setting up the Linux kernel image to be deployed onto the Raspberry Pi boards.

## Hardware Platform

The following hardware to be used for this project involves:

* Raspberry Pi 3B (2x)
* Humidity and Temperature Sensor (BME280)
* XBee modules (2x)
* XBee breakbout boards/adapters (2x)
* Jumper wires
* USB cables

## Open Source Projects Used

* [Zigbee](https://www.digi.com/products/embedded-systems/digi-xbee/digi-xbee-tools/xctu)
* [BME280](https://learn.adafruit.com/adafruit-bme280-humidity-barometric-pressure-temperature-sensor-breakout/python-circuitpython-test)

## Previously Discussed Content

The [buildroot-base](https://github.com/cu-ecen-aeld/buildroot-assignments-base) which was used in the Assignment #4 and #5 repos will serve as the foundation for the project with the necessary modifications included and utilized.

## New Content

* Customizing Buildroot Images for Raspberry Pi: Exploring Buildroot's capabilities for creating custom Linux image for Raspberry Pi 3B boards
* Interfacing BME280 sensor: Working with sensor in Buildroot
* Developing Zigbee applications: Installing and using Zigbee for server-client communication
* I2C Driver: Configuring and using I2C protocol to read sensor data
* LCD: Configuring and using LCD to display sensor data

## Shared Material

* Project involves Buildroot setup
* Enabling I2C for BME280: https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints#i2c
* BME280 Sensor Datasheet: https://cdn-learn.adafruit.com/downloads/pdf/adafruit-bme280-humidity-barometric-pressure-temperature-sensor-breakout.pdf
* Raspberry Pi Buildroot Support: https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support

## Source Code Organization

* Buildroot for Raspberry Pi Client: [HERE](https://github.com/anshubreddy/final-project-anshubreddy-client)
* Buildroot for Raspberry Pi Server: [HERE](https://github.com/cu-ecen-aeld/final-project-anshubreddy)
* Implementation for interfacing with the hardware (Zigbee Application): [HERE](https://github.com/anshubreddy/final-project-anshubreddy-hw)

## Group Overview

Anshumaan Reddy

## Schedule Page

Link to project schedule: [Schedule](https://github.com/users/anshubreddy/projects/1/views/1)

## Video Links

Wiki page is [HERE](https://github.com/cu-ecen-aeld/final-project-anshubreddy/wiki/Anshu-Reddy's-Final-Project-Video)