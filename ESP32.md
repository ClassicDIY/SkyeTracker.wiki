This page describes the ESP32 version of the SkyeTracker system.

## Parts

You'll need the following parts:

- ESP32 board
- 2 x [Linear Actuator](https://www.ebay.com/itm/Electric-Linear-Actuator-DC-12V-24V-Motor-2-18-Stroke-Auto-Marine-Robotics-3A/142889801236)
- [Dual DC Motor Driver Board H-Bridge](https://www.aliexpress.com/item/32821835744.html?spm=a2g0o.productlist.0.0.1e817501MJYbYr&algo_pvid=a486cb93-3348-4bdd-9e9e-e138d92e8bbc&algo_expid=a486cb93-3348-4bdd-9e9e-e138d92e8bbc-28&btsid=0ab6d70515842269997617572e56f1&ws_ab_test=searchweb0_0,searchweb201602_,searchweb201603_) or [BTS7960 H-Bridge Motor Driver](https://www.ebay.com/itm/BTS7960-43A-High-Power-H-Bridge-PWM-Motor-Driver-For-Arduino-Smart-Car-Robot-/262515259037)
- [Anemometer Wind Speed Sensor](https://www.adafruit.com/product/1733)

## Wiring

Device Pin | ESP32 |
--- | --- |
Anemometer Signal | 34 |
Motor Controller - Enable1 | 12 |
Motor Controller - IN1 | 13 |
Motor Controller - IN2 | 14 |
Motor Controller - Enable2 | 26 |
Motor Controller - IN3 | 27 |
Motor Controller - IN4 | 25 |
