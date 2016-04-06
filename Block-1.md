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

### Airframe Subsystem

Since we want a small (250mm class Quad-Rotor) indoor/outdoor platform, a propeller/human/house protection system seems like a good idea. Propeller protection is integrated into the [Lumenier Danaus](http://www.lumenier.com/products/multirotors/danaus) airframe.

<a href="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-angle-top.jpg"><img src ="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-angle-top.jpg" height="200" width="200"/></a>
<a href="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-front.jpg"><img src ="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-front.jpg" height="200" width="200" /></a>
<a href="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-back.jpg"><img src ="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-back.jpg" height="200" width="200" /></a>

According the Lumenier the Danaus:

* Frame Plate Thickness: 1.6mm
* Airframe: 205g (with PDB, landing gear and hardware)
* All up Weight (AUW): ~580g (includes all flight electronics and FPV gear).

Given all the electronics need for indoor/outdoor flight RB-B[1-4] will likely have a much higher AUW with a matching decrease in flight time and agility.  Determining the Block-1 MFW is a key goal of the initial development efforts.

### Propulsion Subsystem

Propulsion Subsystem design is an iterative process balancing payload lift capability verses flight time.  [xCalc](http://www.ecalc.ch/xcoptercalc.php?ecalc&lang=en) to analyse and optimize the propulsion subsystem.  The initial analysis will only include the weight of the airframe and propulsion subsystems.  This will be enhanced as the Block-1 design progresses.

#### Propellers

The Danaus airframe is a 250 class mini quad-rotor airframe capable of swinging up to a 5" propeller. Generally with other things being equal (i.e. size, pitch, air foil, material) 3 blade propellers generate more thrust with less efficiency than to 2 blade propellers. Two and three blade propellers from three manufactures will be analysed with [xCalc](http://www.ecalc.ch/xcoptercalc.php?ecalc&lang=en):

[Propeller Analysis Model Setup](Propeller Model Setup)

The follow model setup will be used:

General: 
* Model Weight: 208g
* Frame Size: 250mm

Battery:
* Type: Generic LiPo
* Capacity: 3000mAH
* Discharge Rate: 65C/100C
* Configuration: 3S1P
* Weight: 84g per cell

Controller:
* Type: Generic
* Current: 20A/20A
* Weight: 25g

Motor:
* Manufacture: Lumenier
* Model: RX1806-14
* Kv: 2300
* Weight: 22g

Results for xCalc Hover State:

| Manufacturer | Size | Pitch | Blades | Current(A) | Specific Thrust (g/W) | Time (Min) |
| ------------ |:----:|:-----:|:------:| ---------- | ---------------------:| ----------:|
| Gemfan       |   5  |   3   |    2   |       3.97 |                     4 |        9.6 |
| Gemfan       |   5  |   3   |    3   |       3.78 |                   4.2 |       10.1 |
| HQ           |   5  |   3   |    2   |       4.29 |                  3.71 |        8.9 |
| HQ           |   5  |   3   |    3   |       4.09 |                  3.89 |        9.3 |
| GWS          |   5  |   3   |    2   |       3.42 |                  4.64 |       11.2 |
| GWS          |   5  |   3   |    3   |       3.25 |                  4.87 |       11.8 |

[Raw Propeller Analysis(CVS)](https://github.com/rocket-drone/rocket-drone.github.io/raw/master/docs/eCalc-Propeller.csv)

[xCalc Propeller Analysis](http://www.ecalc.ch/xcoptercalc.php?ecalc&lang=en&cooling=good&rotornumber=4&config=flat&frame=250&tiltlimit=90&weight=208&calc=sum&elevation=500&airtemp=25&qnh=1013&batteries=lipo_3000mah_-_65/100c&chargestate=0&s=3&p=1&battdisc=0.85&esc=max_20a&motor=lumenier&type=101|rx1806-14**&gear=1&propeller=gws&diameter=5&pitch=3&blades=3&project=RD-B1)

#### Motors

#### Electronic Speed Control (ESC)

#### Battery
[Battery Technology Review](http://dronesarefun.com/BatteriesForUAV.html)

[Custom Battery Design](http://scriptasylum.com/rc_speed/lipo.html)

[Source for LG 18650 HG2 Batteries](http://www.batteryspace.com/lg-lithium-18650-rechargeable-cell-3-6v-3000mah-10-8wh-20a-rate---lg-18650hg2---iec-un38-3-passed.aspx)

[DYI Lithium-Ion Battery Pack](http://www.instructables.com/id/DIY-Battery-Pack-for-Quadcopter-recycling-18650-ce/?ALLSTEPS)

### Flight Control Subsystem

### Telemetry Subsystem

### Ground Station Subsystem

### Analysis

Below is a base analysis of the Block-1 configuration. _**Note this is incomplete at this point.**_

[![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1-RX1806-14-2300-setup.png)](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1-RX1806-14-2300-setup.png)

[![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1-RX1806-14-2300-graph.png)](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1-RX1806-14-2300-graph.png)

[Parameterized eCalc setup](http://www.ecalc.ch/xcoptercalc.php?ecalc&lang=en&cooling=good&rotornumber=4&config=flat&frame=400&tiltlimit=90&weight=208&calc=sum&elevation=500&airtemp=25&qnh=1013&batteries=0&battcap=3500&battri=0.0033&battv=3.7&battccont=30&battcmax=90&battweight=70&chargestate=0&s=3&p=1&battdisc=0.85&esc=0&esccont=20&escmax=30&escri=0.01&escweight=8&motor=lumenier&type=101|rx1806-14**&gear=1&propeller=gemfan&diameter=5&pitch=3&blades=3&project=RD-B1)