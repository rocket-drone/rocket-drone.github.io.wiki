A multi-rotor aircraft is a 6 DOF fly-by-wire platform requiring continuous management of the propulsion subsystem to achieve flight.  Corrado Santor posted a [overview](http://www.slideshare.net/corradosantoro/quadcopter-31045379) of the mathematics and physics of multi-rotor aircraft. 

The multi-rotor community has identified three mission profiles and built flight controller and firmware around them:

1. Aerial Photography ([3DR](https://3dr.com]), [DJI](http://www.dji.com))
2. Sport/FPV ([Serious Pro](http://seriouslypro.com), [ImersionRC](http://www.immersionrc.com))
3. Autonomous Operations ([PX4Hawk](https://pixhawk.org), [ArduPilot](http://ardupilot.org/copter/index.html))

### Hardware

As a research platform, the Rocket Drone project is [focused](https://github.com/rocket-drone/rocket-drone.github.io/wiki#design-goals) on the Autonomous Operations profile with a emphasis on the integration of emerging autonomous technologies. Both [PX4Hawk](https://pixhawk.org), [ArduPilot](http://ardupilot.org/copter/index.html) are primarily open source (and members of the [DroneCode](https://www.dronecode.org) project) flight control firmware stack running on a selection of hardware platforms.

ArduPilot supports:

* [Pixhawk](https://pixhawk.org/modules/pixhawk)
* [PixRacer](https://pixhawk.org/modules/pixracer)
* [NAVIO+](http://www.emlid.com)
* [Erle-Brain Linux Autopilot](http://erlerobotics.com/blog/erle-brain)
* [Qualcomm Snapdragon Flight Kit](https://www.intrinsyc.com/vertical-development-platforms/qualcomm-snapdragon-flight)
* [Parrot Bebop Autopilot](https://us.store.parrot.com/en/accessoires/247-main-board-3520410021619.html)
* [AeroCore v2](https://store.gumstix.com/expansion/overo-expansion/aerocore-2-for-overo.html)

PixHawk supports:

* [Qualcomm Snapdragon Flight Kit](https://www.intrinsyc.com/vertical-development-platforms/qualcomm-snapdragon-flight)
* [Pixhawk](https://pixhawk.org/modules/pixhawk)
* [Pixfalcon](http://www.pixfalcon.com/)
* [PixRacer](https://pixhawk.org/modules/pixracer)
* [AeroCore v2](https://store.gumstix.com/expansion/overo-expansion/aerocore-2-for-overo.html)

The Rocket Drone project and the RD-B1 platform will use the PixRacer V1 hardware in combination with recommended ACPS4 power distribution board. 

[PixRacer Specifications](http://www.auav.co/product-p/xr-v1.htm):
* Integrated Wifi telemetry and boot loading through ESP8266 (config and firmware)
* Invensense ICM-20608 Accel / Gyro (4 KHz)
* Invensense MPU9250 Accel / Gyro / Mag (4 KHz)
* Honeywell HMC5983 magnetometer with temperature compensation
* Measurement Specialties MS5611 barometer
* JST GH connectors
* microSD
* Futaba S.BUS and S.BUS2 / Spektrum DSM2 and DSMX / Graupner SUMD / PPM input / Yuneec ST24
* FrSky telemetry port
* OneShot PWM out (configurable)

From the designer of the PixRacer:

> Some have asked if it was a mistake to name our board “PixRacer”, be assured this was a well thought out decision. DIY flight controller software development in and for the FPV / FPV Racing communities are pushing the limits, capabilities and ease of use. Like many other complimentary industries we will all benefit. Think about the technology that has filtered from car racing to the average consumer automobiles or the various space agency derived tech that we use each and every day.

The PixRacer Open Source Hardware Design files are available on github [here](https://github.com/AUAV-OpenSource/FMUv4-PixRacer).

### Firmware

The PixRacer is supported by two related open source Flight Control Stacks:

1. [ArduPilot](https://github.com/ArduPilot/ardupilot)
2. [PixHawk](https://github.com/PX4/Firmware)

The select of PixRacer firmware will be deferred until the [Block-1 Testing](https://github.com/rocket-drone/rocket-drone.github.io/wiki/Block-1#block-1-test) phase.