
# Two-Node Wireless Temperature & Humidity Monitoring

## Project Overview

A two-node wireless monitoring project built with Arduino. One node measures temperature and humidity using a DHT11 sensor and transmits the readings wirelessly using nRF24L01 modules. The receiving node displays the received measurements on an I2C LCD.

## System Architecture

**1. Transmitter (TX)**
- Reads temperature and humidity from the DHT11 sensor.
- Sends measurements wirelessly using the nRF24L01 module.

**2. Receiver (RX)**
- Receives transmitted data using an nRF24L01 module.
- Displays temperature and humidity on a 16x2 I2C LCD.

## Main Features

- Wireless temperature monitoring.
- Wireless humidity monitoring.
- Two-node communication using nRF24L01 modules.
- Display of received readings on an I2C LCD.
- Separate transmitter and receiver programs.

## Hardware Components

- 2 Arduino boards.
- DHT11 temperature and humidity sensor.
- 2 nRF24L01 wireless modules.
- 16x2 LCD with I2C interface.
- Jumper wires and suitable power supplies.

## Software and Libraries

- Arduino IDE
- RF24 Library
- DHT Sensor Library
- LiquidCrystal_I2C Library

## Repository Files

- `TX.ino`: Transmitter code.
- `RX.ino`: Receiver code.
- `README.md`: Project documentation.

## How to Run

1. Install Arduino IDE.
2. Install the required libraries.
3. Connect the DHT11 and nRF24L01 to the transmitter Arduino according to `TX.ino`.
4. Connect the nRF24L01 and I2C LCD to the receiver Arduino according to `RX.ino`.
5. Upload `TX.ino` to the transmitter board.
6. Upload `RX.ino` to the receiver board.
7. Power both Arduino boards.
8. Check the LCD for the received temperature and humidity readings.

## Important Notes

- Both nRF24L01 modules must have matching communication settings.
- Use a stable 3.3V supply for the nRF24L01 modules. Do not connect VCC to 5V.
- Check the pin definitions in both source files before wiring.
- The LCD I2C address depends on the module used.
