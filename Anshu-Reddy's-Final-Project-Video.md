# Overview

This page is a summary of the issues related to the project along with a link to the video demonstration.

# Video

Link to video demonstration: [LINK](https://youtu.be/55NEnxqbN_M)

## Obstacles

The biggest issue was accomplishing the goals of the project while minimizing the complexity.

## Takeaways

The major obstacle that was resolved was overcoming the initial vision of the project to show the output of the client sensor data and the same communicated data to the server on a separate host computer. 

In the end, it seemed that tailoring the application to the way the application would be used in the field made sense for meeting the project's schedule as the demonstration of this project was a proof-of-concept.

It was decided that both the client and the server would have their own monitor and keyboard attached to demonstrate the goals of the project.

The only use for the separate host computer was to do the builds and program the microSD card with the Buildroot images.

The other smaller issues that were resolved was by minimizing hardware complexity by doing things such as:

* Leveraging the Raspberry Pi GPIO as much as possible to minimize the need to solder. In the end, no soldering was required.
* Establishing communication between the XBee modules by leveraging the XCTU software which could be downloaded and used to configure and program the XBee coordinator (associated with client RPi 3B) and receiver (associated with server RPi 3B) modules.
* Reading reference material to generate the driver code for reading the sensor data for the BME280 and activating the Zigbee between client and server.

If this project was used in a real application, the client would be represented with a Raspberry Pi Zero as it consumes the least amount of power. There would be many clients communicating with a single server in a star topology. The clients would probably relay the temperature and humidity data to the server for every configured amount of time (e.g., 10 minutes) and then go to sleep. In this way, the clients could probably run off a battery without having a dedicated power supply. The server would consolidate all the data received from the clients and perhaps relayed to another computer to be displayed on a web application. The user's interface would be the web application. Thus, there could be multiple of these star topologies distributed over a large greenhouse.