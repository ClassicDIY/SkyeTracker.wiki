This page describes the serialization protocol that the Bluetooth communication uses.

The SkyeTracker device (e.g. Arduino or ESP32) uses Bluetooth to control system settings
and send out updates to other applications, like the Android app.

## Configuration

The configuration data uses the following format:

```
Cf|{"d":true,"a":45.936527,"o":-75.091255,"e":90,"w":270,"n":0,"x":90,"lh":12,"lv":8,"sh":31,"sv":31,"an":false}
```

| Property | Description |
| --- | --- |
| `d` | `true` if the system uses dual-axis, `false` for single-axis systems |
| `a` | Latitude |
| `o` | Longitude |
