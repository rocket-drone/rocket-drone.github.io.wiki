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

[RD-B1A Bill of Materials](https://docs.google.com/spreadsheets/d/1FR3SSG-H6-r_aoeqVhEwChRpdyFCJUtW9kOQEn3YhDU/edit?usp=sharing)

[xCalc Model Setup](http://www.ecalc.ch/xcoptercalc.php?ecalc&lang=en&cooling=good&rotornumber=4&config=flat&frame=250&tiltlimit=90&weight=208&calc=sum&elevation=500&airtemp=25&qnh=1013&batteries=0&battcap=3500&battri=0.0052&battv=3.7&battccont=30&battcmax=60&battweight=70.25&chargestate=0&s=3&p=1&battdisc=0.85&esc=0&esccont=20&escmax=30&escri=0.01&escweight=8&motor=lumenier&accweight=25&type=101|rx1806-14**&gear=1&propeller=gws&diameter=5&pitch=3&blades=3&project=RD-B1A)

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

[xCalc Model Setup](http://www.ecalc.ch/xcoptercalc.php?ecalc&lang=en&cooling=good&rotornumber=4&config=flat&frame=250&tiltlimit=90&weight=208&calc=sum&elevation=500&airtemp=25&qnh=1013&batteries=0&battcap=3500&battri=0.0052&battv=3.7&battccont=30&battcmax=60&battweight=70.25&chargestate=0&s=3&p=1&battdisc=0.85&esc=0&esccont=20&escmax=30&escri=0.01&escweight=8&motor=lumenier&accweight=25&type=101|rx1806-14**&gear=1&propeller=gws&diameter=5&pitch=3&blades=3&project=RD-B1A)

## Block 1 Build

## Block 1 Test
