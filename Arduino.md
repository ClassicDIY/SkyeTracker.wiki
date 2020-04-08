This page describes the Arduino version of the SkyeTracker system.

The circuit for Arduino includes a LM2596-12 buck regulator to supply a steady 12v to a L298 dual Full H Bridge Motor Controller. The unit is intended to be used with a 24V solar system.

## Parts

You'll need the following parts:

- Arduino board
- 2 x [Linear Actuator](https://www.ebay.com/itm/Electric-Linear-Actuator-DC-12V-24V-Motor-2-18-Stroke-Auto-Marine-Robotics-3A/142889801236)
- [L298 dual Full H Bridge Motor Controller](https://www.ebay.com/itm/Stepper-Motor-Drive-Controller-Board-Module-L298N-Dual-H-Bridge-DC-For-Arduino/170926726867)
- [Anemometer Wind Speed Sensor](https://www.adafruit.com/product/1733)
- [LM2596-12 Buck Regulator](https://www.ebay.com/itm/DC-DC-LM2596-Adjustable-Buck-Converter-Step-Down-Module-Power-Supply-1-23V-30V/312870654440)
- [DS1307 Realtime Clock](https://www.ebay.com/itm/Arduino-I2C-RTC-DS1307-AT24C32-Real-Time-Clock-Module-For-AVR-ARM-PIC-SMD/170910326110)
- [HC-06 Bluetooth adapter](https://www.ebay.com/itm/1PCS-Slave-HC-06-Wireless-Bluetooth-Transeiver-RF-Master-Module-for-Arduino/201415076859)

## Wiring

Device Pin | Arduino |
--- | --- |
DS1307 SDA | A4 |
DS1307 SCL | A5 |
Anemometer Signal | A3 |
HS-06 Bluetooth `RXD` | 12 |
HS-06 Bluetooth `TXD` | 13 |
L298 Motor Controller - Enable1 | 7 |
L298 Motor Controller - IN1 | 2 |
L298 Motor Controller - IN2 | 3 |
L298 Motor Controller - Enable2 | 6 |
L298 Motor Controller - IN3 | 4 |
L298 Motor Controller - IN4 | 5 |

## Prototype circuit

![](https://github.com/ClassicDIY/SkyeTracker/blob/master/Pictures/Fritzing.PNG)