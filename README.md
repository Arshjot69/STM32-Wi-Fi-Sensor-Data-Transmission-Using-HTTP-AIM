STM32 Wi-Fi Sensor Data Transmission Using HTTP
AIM

To establish Wi-Fi connectivity and transmit sensor data to a remote server using HTTP requests with the STM32 Discovery Kit.

Project Overview

This project demonstrates how an STM32 Discovery Kit can connect to a Wi-Fi network and send real-time sensor data to a remote server using the HTTP protocol. The implementation illustrates basic IoT edge-node communication where embedded devices collect environmental data and publish it to cloud or web-based platforms for monitoring and analysis.

The system acquires sensor readings such as temperature, humidity, pressure, or motion data and transmits them over Wi-Fi using HTTP GET or POST requests.

Features
Wi-Fi connectivity using STM32 Discovery Kit
HTTP client communication
Real-time sensor data transmission
Structured telemetry data handling
STM32 HAL library implementation
IoT edge-node communication example
STM32CubeIDE compatible project
Hardware Requirements
STM32 Discovery Kit
Wi-Fi Module (ESP8266 / onboard Wi-Fi module if available)
Environmental Sensors:
HTS221 (Temperature & Humidity)
LPS22HB (Pressure)
LSM6DSL (Accelerometer)
USB Cable for programming and power
Internet connection
Software Requirements
STM32CubeIDE
STM32CubeMX
HTTP Server / Cloud Platform for receiving sensor data
Working Principle
System clock and communication peripherals are initialized.
The STM32 establishes connection with the Wi-Fi network.
Sensors are initialized and configured.
Real-time sensor readings are acquired periodically.
Sensor data is formatted into a structured telemetry frame.
HTTP requests are generated containing the telemetry data.
The STM32 transmits the data to a remote server over Wi-Fi.
The remote server receives and processes the transmitted sensor information.
Example HTTP Request
POST /sensor-data HTTP/1.1
Host: example-server.com
Content-Type: application/json

{
  "temperature": 28.4,
  "humidity": 62.1,
  "pressure": 1011.8
}
Applications
IoT monitoring systems
Smart environmental sensing
Remote industrial monitoring
Cloud-connected embedded devices
Smart agriculture and automation
