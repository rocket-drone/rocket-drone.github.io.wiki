# Airframe, Propulsion, Flight Control and Telemetry

To build a small, agile platform for experimenting with autonomous indoor/outdoor aerial robots we need an easy to build airframe with ample space for equipment including:

* Power Management
* Propulsion Management
* Flight Control and Management
* Remote Manual Control and Override
* Data and Video Telemetry
* Position and Velocity Sensors
* SLAM and Trajectory Planning Sensor/Compute Suite

> WOW This is a lot of equipment, No way....

The Block-1 aircraft designated RB-B1A be used as a platform for integrating airframe, propulsion, flight control and telemetry subsystems.  Key focus areas are:

* Airframe to subsystem interfaces (i.e. build techniques)
* Aircraft to Manual Flight Control integration (Transmitter Set-up)
* Aircraft to Ground Station Integration (PC Telemetry Collection)

RB-B1A testing will determine baseline:

* Minimum Flight Weight (MFW): including Propulsion, Flight Control and Telemetry.
* Flight Control Tuning: Proportional, Integral, Derivative Gain set-up.
* Max Hover Time: Accuracy limited by manual flight control.
* Max Vertical Climb Rate: Accuracy limited by manual flight control.

## Block 1 Design

Subsystem Design:

* [Airframe Subsystem](Block 1 Design Airframe)
* [Propulsion Subsystem](Block 1 Design Propulsion)
* [Flight Control Subsystem](Block 1 Design Flight Control)
* [Air Ground Communications Subsystem](Block 1 Design Air Ground Communications)
* [Ground Station Subsystem](Block 1 Design Ground Station)

RD-B1A Specification:

| Parameter        |         Value |
| ---------------- | -------------:|
| AUW (g)          |           597 |
| Hover Time (min) |          17.2 |
| Max Speed (km/h) |            57 |
| Climb Rate (m/s) |           9.8 |
| Thrust-Weight    |	     2.2:1 |
| Cost             |       $887.89 |

[Budgetary RD-B1A Bill of Materials](https://docs.google.com/spreadsheets/d/1FR3SSG-H6-r_aoeqVhEwChRpdyFCJUtW9kOQEn3YhDU/edit?usp=sharing)

[Design xCalc Model Setup](http://goo.gl/LYGa4M)

## Block 1 Build

A complete BOM for building the RD-B1A aircraft and a build can be found here:

* [Build RD-B1A Bill of Materials](https://docs.google.com/spreadsheets/d/1JH7qyUzvvCGVKN6KcFoJgT51YJCWoA5yxYiKdsoCjgg/edit?usp=sharing)
* [RD-B1A Build Log](Block 1A Build Log)

During the RD-B1A build-out an interface mismatch between the between the [Lumenier RX1806-14 2300Kv Motors](http://goo.gl/aWV0FK) and the [GWS 5x3x3 Propellers](http://goo.gl/4JrqYV) was discovered.  The RX1806-14 have an integrated M5 propeller mount while the GWS props have an M3 hub.  There are three choices to resolve this problem:

1. Choose different motors.
2. Choose different propellers.
3. Modify existing propellers to fix the M5 mount. 

Option 1 and 2 will affect the designed performance while option 3 has the potential to weaken the motor/prop interface when reducing the prop hub material by 2mm. The [Gemfan 5x3x3 Propellers](http://goo.gl/OGoFR5) is one of the recommended propellors for the Danaus airframe and we will use these instead.

The completed RD-B1A as an AUW of 650-653g, depending the variance in battery weight, 9.4% increase in AUW over the design specification. This weight increase can be attributed to cabling, mounting and other build techniques not accounted for during the design.

Running an [xCalc Model Analysis](http://goo.gl/PPzRaH) on the as-built RD-B1A aircraft produces the following performance specifications:

| Parameter        |   Design | As Built | Variance % |
| ---------------- | --------:| --------:| ----------:|
| AUW (g)          |      597 |      653 |        9.3 |
| Hover Time (min) |     17.2 |     12.9 |      -25.0 |
| Max Speed (km/h) |       57 |       51 |      -10.5 |
| Climb Rate (m/s) |      9.8 |      7.6 |      -22.4 |
| Thrust-Weight    |    2.2:1 |    1.8:1 |      -18.1 |

Hmm, this sucks... The 9.3% increase in weight and the move to GemFan props results in an 25% decrease in the critical Block-1A metric: Hover Time. A comparison between the GWS and GenFan props with an AUW of 653g provide these results

| Parameter        |      GWS |   GemFan | Variance % |
| ---------------- | --------:| --------:| ----------:|
| Hover Time (min) |     15.0 |     12.9 |      -14.0 |
| Max Speed (km/h) |       55 |       51 |       -7.2 |
| Climb Rate (m/s) |      8.8 |      7.6 |      -13.6 |
| Thrust-Weight    |    2.0:1 |    1.8:1 |      -10.0 |

According to xCalc, the GenFan props offer 10% worse performance than the GWS ones. In [[Block 2]], the motors will replaced with [KDEDirect KDE1806XF-2350](https://www.kdedirect.com/products/kde1806xf-2350) which have M4 motor mounts.  An attempt to expand the GWS hub diameter from 3MM to 4MM will be made.

## Block 1 Integration

* [Ground Station Subsystem Setup](Block 1 Integration Ground Station Subsystem)
* [Transmitter Setup](Block 1 Integration Transmitter for Manual Flight Operations)
* [Flight Control Stack Configuration](Block 1 Integration Flight Control Stack)

## Block 1 Test