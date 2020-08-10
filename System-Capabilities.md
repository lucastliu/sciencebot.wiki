# Sensor Capabilities

## DWM1001 Positioning Modules

10Hz maximum rate. Accuracy < 10 cm (+-5cm). Tested with one tag, one initiator, and 2 anchors. Anchors and initiator arranged along an isosceles right triangle with  identical leg lengths of 2 meters. Optionally can have more tags and / or anchors in the system.  [Full datasheet](https://www.decawave.com/sites/default/files/dwm1001_datasheet.pdf) , [Performance Overview](https://www.decawave.com/sites/default/files/dwm1001_system_overview.pdf)


## BNO055 IMU

Many functionalities, including heading, can be sampled at 100Hz. angle measurements accurate to .1 degrees, possibly more accurate. [More info](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-bno055-absolute-orientation-sensor.pdf)

# sciencebot Capabilities

Capable of consistently reaching within a 20 cm radius of a target XY location. Can be further tuned to a 15 cm radius for specific distances, but other target distances will suffer. Primary barrier to improvement is the granularity of the DWM1001 positioning sensor network. To a lesser degree, delay between motor command send and real motor response is also a barrier.

Capable of turning to +- 5 degrees of a target heading. IMU heading can give highly accurate information, but smarter software or better wheels / motors are required for higher precision. Currently, sciencebot uses skid steer drivetrain for turning, which is difficult to be precise with, especially considering real frictional forces. See [skid steer wiki page](https://github.com/lucastliu/sciencebot/wiki/Skid-Steer) for more details.