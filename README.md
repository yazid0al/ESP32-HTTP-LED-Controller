# ESP32 HTTP LED Controller
This project is a simple Internet of Things (IoT) application that connects an ESP32 microcontroller to a WiFi network and polls a specified web server. The ESP32 reads the HTTP response payload and controls its built-in LED, turning it on if the server returns a "1" and turning it off otherwise.

## Overview
This repository contains the Arduino code for an ESP32-based IoT device that controls its built-in LED based on data retrieved from a web server. It acts as a basic HTTP client that continuously polls a specific URL and parses the response payload.

## Features
* **WiFi Connectivity:** Connects to a specified local WiFi network.
* **HTTP GET Requests:** Periodically polls an HTTP endpoint every 5 seconds to fetch the latest state.
* **Hardware Control:** Parses the server's string payload to control the `LED_BUILTIN`. 
  * If the payload is exactly `"1"`, the LED turns on.
  * For any other payload, the LED turns off.

## Hardware Requirements
* ESP32 Development Board
* Micro-USB or USB-C cable (depending on your board)

## Visual Reference
Below is the expected behavior of the ESP32 based on the server's response:
* **LED_On**: Demonstrates the board's state when the server payload is `"1"`, illuminating the blue built-in LED.
![LED_On](./images/LED_On.jpeg)
* **LED_Off**: Demonstrates the board's state when the payload is anything else, leaving only the red power indicator on.
![LED_Off](./images/LED_Off.jpeg)

## Setup & Installation

1. **Configure the Arduino IDE:** Ensure you have the ESP32 board manager installed in your Arduino IDE.
2. **Update WiFi Credentials:** 
   Open `BasicHTTPClient.ino` and replace the placeholder credentials with your actual WiFi network details:
   ```cpp
   wifiMulti.addAP("Your wifi name", "password");
   ```
3. **Update the Target URL:** Modify the HTTP request line to point to the web server or text file you want the ESP32 to read from
   ```cpp
      http.begin("Your website page to read from it");
   ```

   ---
   *Yazid*
