This page describes the ESP32 version of the SkyeTracker system.

## Parts

You'll need the following parts:

- [ESP32 board](https://www.amazon.ca/Development-Wireless-Module-Bluetooth-Arduino/dp/B07HG5XHLB/ref=sr_1_7?crid=2TVCRO81CV0D4&keywords=esp32+development+board&qid=1580566571&sprefix=esp32%2Caps%2C367&sr=8-7)
- 2 x [Linear Actuator](https://www.ebay.com/itm/Electric-Linear-Actuator-DC-12V-24V-Motor-2-18-Stroke-Auto-Marine-Robotics-3A/142889801236)
- [Dual DC Motor Driver Board H-Bridge](https://www.aliexpress.com/item/32821835744.html?spm=a2g0o.productlist.0.0.1e817501MJYbYr&algo_pvid=a486cb93-3348-4bdd-9e9e-e138d92e8bbc&algo_expid=a486cb93-3348-4bdd-9e9e-e138d92e8bbc-28&btsid=0ab6d70515842269997617572e56f1&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) or [BTS7960 H-Bridge Motor Driver](https://www.ebay.com/itm/BTS7960-43A-High-Power-H-Bridge-PWM-Motor-Driver-For-Arduino-Smart-Car-Robot-/262515259037)
- [Anemometer Wind Speed Sensor](https://www.adafruit.com/product/1733) (Optional)

## ESP32 Pin assigment

Device Pin | ESP32 |
--- | --- |
Anemometer Signal | GPIO36 |
Motor Controller - Enable1 | GPIO12 |
Motor Controller - IN1 | GPIO13 |
Motor Controller - IN2 | GPIO14 |
Motor Controller - Enable2 | GPIO26 |
Motor Controller - IN3 | GPIO27 |
Motor Controller - IN4 | GPIO25 |


## Wiring

Dual DC Motor Driver | ESP32 Pin |
--- | --- |
+5V | VIN pin 1 |
DIR1 | GPIO13 pin 3 |
PWM1 | GPIO12 pin 4 |
DIR2 | GPIO27 pin 6 |
PWM2 | GPIO26 pin 7 |
GND | GND pin 2 |

* Pins GPIO14 and GPIO25 not required on some motor controllers.

![HBridge](https://github.com/ClassicDIY/SkyeTracker/blob/master/Pictures/Prototype_ESP32.PNG)

![Prototype](https://github.com/ClassicDIY/SkyeTracker/blob/master/Pictures/TestCircuit.png)

