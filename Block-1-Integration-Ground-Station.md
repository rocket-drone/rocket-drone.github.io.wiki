### Overview

The Block-1 Ground Station is responsible for:

* Aircraft Configuration
* Flight Telemetry Recording
* Mission Planning
* Mission Analysis
* Manual Flight Operations (MFO)
* Emergency Fail-Safe Operations (EFSO)

The Block-1 Ground Station Subsystem will consist of

* [OpenTx Companion v2.1.8](http://www.open-tx.org)
* [APM Planner 2 v2.0.20](http://www.ardupilot.org/planner2)
* [QGroundControl 2.9.7b](http://qgroundcontrol.org/users/start)
* 1 x [MacBook Air Laptop or equivalent](https://www.apple.com/macbook-air/specs.html)
* 1 x [Taranis X9D Plus](http://www.frsky-rc.com/product/pro.php?pro_id=137)
* 1 x [Holybro Radio Telemetry Transceiver 500mW 913MHZ](http://www.holybro.com/product/15)
* 1 x USB 2.0 Type A to Mini B Cable
* 2 x USB 2.0 Type A to Mico B Cable
* 1 x USB 2.0 Powered Hub
* 1 x [5V Battery Pack](http://www.amazon.com)
* 1 x [Hard Shell Case](http://www.amazon.com)
* [Scotch Extreme Mounting Tape](https://goo.gl/HI9WVG)

### Ground Station Build

> NEED LAP BUILD INFO

The RD-B1A Taranis transmitter has been modified to include a 6 position rotary switch on the front left of the transmitter using the following instructions:

[![Adding 6 Position Rotary Switch](http://img.youtube.com/vi/TRGZWFTCx4A/0.jpg)](https://www.youtube.com/watch?v=TRGZWFTCx4A)

### Software Installation

To reduce risk, both Mac OS X 10.11 and Ubuntu 16.04 LTS versions of OpenTx Companion, APM Planner 2 and QGroundControl will be installed:

  [Linux Installation](Block 1 Integration Ground Station Linux)

  [Mac OS X Installation](Block 1 Integration Ground Station Mac OS X)

### Taranis X9D Plus Overview

The [Taranis X9D Plus](http://www.frsky-rc.com/product/pro.php?pro_id=137) is a 16 channel, Mode 2 transmitter with 6 three position switches, 1 two position switch and 1 monetary switch along with four sliding potentiometers.

![Taranis X9D Plus Layout](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/Trananis-X9D-Plus.jpg)

Addition information is available:

* [FySky Quick Start Guide](https://github.com/rocket-drone/rocket-drone.github.io/raw/master/docs/X9D-Quickstart.pdf)
* [FrSky Manual](https://github.com/rocket-drone/rocket-drone.github.io/raw/master/docs/X9D-Manual.pdf)
* [OpenTx Manual](https://docs.google.com/document/d/1qlh09LzxtpPt7j_aqG8yiOu2yoYMzP9XA-PJA81rDJQ/export?format=pdf)
* [OpenTx University](http://open-txu.org)
* [Comprehensive Videos from Painless 360](https://www.youtube.com/watch?v=WpYO7HkjxGQ&list=PLYsWjANuAm4rtLZuLU2eSTc3svqWx-pa1)

### Transmitter Setup

##### Design
The [[Block 1 Test Plan]] calls for two flight modes: 

  * Stabilized
  * Altitude Hold 

along with the a motor kill switch for safety. 

To simplified pilot training, the transmitter setup will strive use the same layout for both the the [ArduoCopter](http://ardupilot.org/copter/docs/introduction.html) and [PX4 Pro](http://px4.io/user-guide) Flight Control Stacks. The following channel/switch assignments will be used for the Block-1 aircraft:

| Channel | Control | Position | Description          |
| ------- |:-------:|:--------:|:-------------------- |
|       1 |   J1    |   N/A    | Roll Command         |
|       2 |   J2    |   N/A    | Pitch Command        |
|       3 |   J3    |   N/A    | Throttle Command     |
|       4 |   J4    |   N/A    | Yaw Command          |
|       5 |   SG    |    ^     | Stabilize Mode       |
|         |         |    -     | Altitude Hold        |
|       6 |   SF    |    v     | Motor Kill Switch    |
|       7 |   SC    |    -     | ArduCopter Save Trim |

Due to lack of accurate/complete documentation for either [ArduCopter](http://ardupilot.org/copter/docs/common-frsky-telemetry.html) or the [PX4](https://pixhawk.org/peripherals/telemetry/frsky) FrSky Telemetry setup, telemetry configuration will be differed until integration of the Flight Control Stack with the Ground Control Station where the OpenTx Telemetry Detect Sensor functionality can be used.

This following section will generally follow the OpenTx Companion GUI Layout.

##### Initial Transmitter Setup

1. Reset Transmitter
2. Calibrate Stick and Potentiometers

##### Initial OpenTX Companion Setup

1. Create OpenTx Companion directory structure

   ```
      mkdir -p ~/Flight-Stack/taranis/sd-card
      mkdir -p ~/Flight-Stack/taranis/backup
      mkdir -p ~/Flight-Stack/taranis/downloads
      wget -P ~/Flight-Stack/taranis/downloads https://github.com/rocket-drone/flight-stack/raw/master/3dr-party/OpenTX-2.1-Amber-Sounds.zip
      wget -P ~/Fligt-Stack/taranis/downloads https://github.com/rocket-drone/flight-stack/raw/master/3dr-party/SD-Card-Contents%E2%80%93Taranis-X9D.zip
   ```





##### General Radio Setup

##### Switch and Channel Mapping
 
[![ArduCopter Trimming](http://img.youtube.com/vi/5z0zuwicZh8/default.jpg)](https://www.youtube.com/watch?v=5z0zuwicZh8)
