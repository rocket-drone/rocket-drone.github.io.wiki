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

To reduce reduce risk, both Mac OS X 10.11 and Ubuntu 16.04 LTS will be configured.

### Installation

  [Linux Installation](Block 1 Integration Ground Station Linux)

  [Mac OS X Installation](Block 1 Integration Ground Station Mac OS X)

### Transmitter Setup

The [Taranis X9D Plus](http://www.frsky-rc.com/product/pro.php?pro_id=137) is a Mode 2 transmitter with 6 three position switches, 1 two position switch and 1 monetary switch along with four sliding potentiometers.

| Switch |    Side     |   Type    |
|:------:|:-----------:|:---------:|
|   SA   | Left/Top    | 3 Pos     |
|   SB   | Left/Top    | 3 Pos     |
|   SC   | Right/Top   | 3 Pos     |
|   SD   | Right/Top   | 3 Pos     |
|   SE   | Left/Front  | 3 Pos     |
|   SF   | Left/Front  | 2 Pos     |
|   SG   | Right/Front | 3 Pos     |
|   SH   | Right/Front | Momentary |
|   S1   | Left/Top    | Slider    |
|   S2   | Right/Top   | Slider    |
|   LS   | Left/Side   | Slider    |
|   RS   | Right/Side  | Slider    |
 
The [[Block 1 Test Plan]] calls for two flight modes: 

  * Stabilized
  * Altitude Hold 

along with the a motor kill switch for safety.



This following section will generally follow the OpenTx Companion GUI Layout.

##### Firmware Update

##### Potentiometer Calibration

##### General Radio Setup

##### Switch and Channel Mapping
 
[![ArduCopter Trimming](http://img.youtube.com/vi/5z0zuwicZh8/default.jpg)](https://www.youtube.com/watch?v=5z0zuwicZh8)
