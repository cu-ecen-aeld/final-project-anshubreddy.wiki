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
* Humidity Sensor
* Temperature Sensor

## Open Source Projects Used

## Previously Discussed Content

The Assignment #4 repo will serve as the foundation for the project with the necessary modifications included and utilized.

## New Content

* Customizing Buildroot Images for Raspberry Pi.
* Interfacing sensors
* Developing Zigbee applications
* I2C/SPI Drivers

## Shared Material

## Source Code Organization

## Group Overview

Anshumaan Reddy

## Schedule Page

## Video Links