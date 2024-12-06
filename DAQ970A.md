# Overview
The DAQ970A is a measurement device which records and stores readings. It has 20 connections on the front for sensors. Each one corresponds to channel 301 through 320 from left to right. There is a USB B port on the back which connects to your computer with USB A. This will let you run SCPI commands to control the machine and read from its memory.

## Interface
The DAQ970A has a small display on the front. An array of buttons below the screen navigate the current menu, while the buttons to the screen's right choose the current menu.

The green start/scan button initiates a scan and grabs measurements from each of the selected channels. While connected with USB to a computer, the device is under remote control and the start/scan button has no function.

![(image) Front of the DAQ970A](https://www.batronix.com/images/generated/daq970a-front-735x450-White-b.jpg)

TODO: document device interface

## SCPI
TODO: document SCPI usage in the program
This software uses a relatively low amount of the available SCPI commands on the DAQ. Most notably the command 'READ?' is used to get the current measurement from the instrument.

To send a SCPI command to the DAQ, a connection is required.

More on the SCPI commands can be found in the programming guide linked at the bottom of this page under Helpful Links 

## Helpful Links
NOTE: To view/download these manuals, you have to give an email address

[User Manual](https://www.keysight.com/zz/en/assets/9018-04738/user-manuals/9018-04738.pdf)

[Programming Guide](https://www.keysight.com/in/en/assets/9018-04756/programming-guides/9018-04756.pdf)