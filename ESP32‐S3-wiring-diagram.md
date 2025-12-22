This page describes the ESP32-S3 version of the SkyeTracker system.

## Parts

You'll need the following parts:

- [ESP32-S3 board](https://www.aliexpress.com/item/1005008750977454.html)
- 2 x [Linear Actuator](https://www.amazon.com/ECO-WORTHY-330lbs-Tracker-Actuator-Multi-function/dp/B00NM8H5SW/ref=sr_1_1_sspa)
- [Dual DC Motor Driver Board H-Bridge](https://www.aliexpress.com/item/32821835744.html?spm=a2g0o.productlist.0.0.1e817501MJYbYr&algo_pvid=a486cb93-3348-4bdd-9e9e-e138d92e8bbc&algo_expid=a486cb93-3348-4bdd-9e9e-e138d92e8bbc-28&btsid=0ab6d70515842269997617572e56f1&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) or [BTS7960 H-Bridge Motor Driver](https://www.amazon.com/HiLetgo-BTS7960-Driver-Arduino-Current/dp/B00WSN98DC/ref=sr_1_1_sspa)
- [Anemometer Wind Speed Sensor](https://www.adafruit.com/product/1733) (Optional)

## ESP32 Pin assigment

Device Pin | ESP32-S3 |
--- | --- |
Anemometer Signal | A0 | GPIO36 |
Motor Controller - ENABLE_H | GPIO5 |
Motor Controller - PWMa_H | GPIO4 |
Motor Controller - PWMa_V | GPIO7 |
Motor Controller - ENABLE_V | GPIO15 |
Motor Controller - PWMb_H | GPIO6 |
Motor Controller - PWMb_V| GPIO16 |


## Wiring

Dual DC Motor Driver | ESP32-s3 Pin |
--- | --- |
+5V  | VIN    |
DIR1 | GPIO4  |
PWM1 | GPIO5  |
DIR2 | GPIO7  |
PWM2 | GPIO15 |
GND  | GND |

* Pins GPIO16 and GPIO6 not required on some motor controllers.

![HBridge](https://github.com/ClassicDIY/SkyeTracker/blob/master/Pictures/Prototype_ESP32.PNG)

![Prototype](https://github.com/ClassicDIY/SkyeTracker/blob/master/Pictures/TestCircuit.png)

