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

#### Airframe

Since we want small (250mm class Quad-Rotor) indoor/outdoor platform a propeller protect system 

<a href="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-angle-top.jpg"><img src ="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-angle-top.jpg" height="200" width="200"/></a>
<a href="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-front.jpg"><img src ="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-front.jpg" height="200" width="200" /></a>
<a href="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-back.jpg"><img src ="https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/lumenier-danaus-back.jpg" height="200" width="200" /></a>

#### Propulsion

[Custom Battery Design](http://scriptasylum.com/rc_speed/lipo.html)

[Source for LG 18650 HG2 Batteries](http://www.batteryspace.com/lg-lithium-18650-rechargeable-cell-3-6v-3000mah-10-8wh-20a-rate---lg-18650hg2---iec-un38-3-passed.aspx)

[DYI Lithium-Ion Battery Pack](http://www.instructables.com/id/DIY-Battery-Pack-for-Quadcopter-recycling-18650-ce/?ALLSTEPS)

#### Flight Control

#### Telemetry

#### Analysis

Below is a base analysis of the Block-1 configuration. _**Note this is incomplete at this point.**_

[![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1-RX1806-14-2300-setup.png)](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1-RX1806-14-2300-setup.png)

[![](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1-RX1806-14-2300-graph.png)](https://media.githubusercontent.com/media/rocket-drone/rocket-drone.github.io/master/images/rd-b1-RX1806-14-2300-graph.png)

[Parameterized eCalc setup](http://www.ecalc.ch/xcoptercalc.php?ecalc&lang=en&cooling=good&rotornumber=4&config=flat&frame=400&tiltlimit=90&weight=208&calc=sum&elevation=500&airtemp=25&qnh=1013&batteries=0&battcap=3500&battri=0.0033&battv=3.7&battccont=30&battcmax=90&battweight=70&chargestate=0&s=3&p=1&battdisc=0.85&esc=0&esccont=20&escmax=30&escri=0.01&escweight=8&motor=lumenier&type=101|rx1806-14**&gear=1&propeller=gemfan&diameter=5&pitch=3&blades=3&project=RD-B1)