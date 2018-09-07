# pick and place robot

 A pick and place robot is the one which is used to pick up an object and place it in the desired location. It can be a cylindrical robot providing movement in horizontal, vertical and rotational axes, a spherical robot providing two rotational and one linear movement, an articulate robot."[1]

![](http://i.stack.imgur.com/RqzaB.jpg)

                                    fig 1.pick and place robot [5]

## **parts of pick and place robot**  
                            
•	A Rover: It is the main body of the robot consisting of several rigid bodies like a cylinder or a sphere, joints and links. It is also known as a manipulator

•	End Effector: It is the body connected to the last joint of the rover which is used for the purpose of gripping or handling objects. It can be an analogy to the arm of a human being.

•	Actuators: They are the drivers of the robot. It actually actuates the robot. It can be any motor like servo motor, stepper motor or pneumatic or hydraulic cylinders.

•	Sensors: They are used to sense the internal as well as the external state to make sure the robot functions smoothly as a whole. Sensors involve touch sensors, IR sensors etc.

•	Controller: It is used to control the actuators based on the sensor feedback and thus control the motion of each and every joint and eventually the movement of the end effector.[2]


## mechanics involved 
A robotic arm is a type of mechanical arm, usually programmable, with similar functions to a human arm; the links of manipulator are connected by joints allowing either rotational motion or translation displacement. The links of manipulator can be considered to form a kinematic chain. The terminus of the kinematic chain of the manipulator is called the end effectors and it is analogous to human hand.

Degree of freedom is a joint on the arm, a place where it can be bend or rotate or translate. We can typically identify the number of degrees of freedom by the number of actuators on the robot arm. So for simplicity it is treated as separate subsystem in basic robotic arm design.
The robot workspace is a collection of points that the end effector can reach. The workspace is dependent on the DOF angle/translation limitations, the arm link lengths, the angle at which something must be picked up. The workspace is highly dependent on the robot configuration.[2]

### rotation of robot

For rotation of robot we can use a stepper motor or a simple pneumatic can be used. stepper motor needs a electronic circuits for control and an additional bearing support for 360 degree rotation. we prefer stepper motor only.[3]

##  grippers 
grippers are the parts fitted to the robot which are helpful for holding the objects.

types of grippers:-
1.	Vacuum grippers 
2.	Hydraulic grippers 
3.	Servo-electric grippers
4.	Magnetic grippers

###  Hydraulic grippers:-
 The hydraulic gripper provides the most strength and is often used for applications that require significant amounts of force. These robotic grippers generate their strength from pumps that that can provide up to 2000psi.[2]

### Vacuum grippers:-
 The vacuum grippers has been the standard in manufacturing because of its high level of flexibility. This type of robot grippers uses a rubber or polyurethane section cup to pick up items.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/Suction-lifter-one-cup.jpg/1200px-Suction-lifter-one-cup.jpg)

                                        fig 2.vaccum grippers[6]

### Servo-electric grippers:- 
The servo electric gripper appears more and more in industrial settings, due to fact that it is easy to control. Electronic motors control the movement of the gripper jaws.[2]

![](https://cdn.thingiverse.com/renders/ad/62/cc/91/e3/IMG_0367_preview_featured.JPG)

                                       fig 3.servo electric grippers[7]

 ### Magnetic grippers:- 
*electromagnet *Permanent magnets 

 ### Electromagnets:- 
Electromagnets grippers include a controller unit and a dc power for handling the materials. This type of grippers is easy to control, and very effective in releasing the part at the end of the operation than the permanent magnets.[2]


###  Permanent magnets:- 
Permanent magnets do not require any sort of external power as like the electromagnets for handling the materials. After this grippers grasps a work part, an additional device called astripper push- off pin will be require to separate the work part from the magnet.[2]
 
##  design
In constructing the arm, we made use of five servo motors since our structure allows movement in all three dimensions. There is a servo motor at the base, which allows for angular movement of the whole structure; other two at the shoulder and elbow to allow the upward and downward movement of the arm; one for the movement wrist while the last servo motor at the end effector allows for the gripping of object.
The serial arm is a four degree of freedom system. Three DOF control the position of arm in the cartesian pace, one for wrist orientation and one additional servo for actuating gripper.[2]

## Sensors  
Sensors allow a robot to accomplish more complex tasks autonomously.
two main categories
1.internal sensors 
2.external sensors.
other classification
1.passive sensors(measure a physical property)
2.active sensors(emitter + detector)
sensor may be classified according to what they measure
1.distance
2.proximity
3.contact 
4.force and torque
5.vision
6.position

###  Proximity perception
Proximity sensors measure the presence of objects within a specified distance range
they are used to grasp objects and avoid obstacles 
Sensors in proximity perception
1.ultrasonic
2.inductive(perceive only ferromagnetic materials under the distance of 1mm)
3.hall effect(perceive only ferromagnetic materials,may be small ,robust, and cheap)
4.capacitive(perceive any object,binary output,high accuracy only when calibrated for a particular object)
5.optical(infrared light)[4]
![](http://i.ebayimg.com/00/s/ODAwWDgwMA==/z/qjYAAOxyNo9Swu3S/$_3.JPG?set_id=880000500F)

                                          fig 5.ir sensor[9]

##  microcontrollers
A microcontroller is a small computer (SoC) on a single integrated circuit containing a processor core, memory, and programmable input/output peripherals. Program memory in the form of Ferroelectric RAM, NOR flash or OTP ROM is also often included on chip, as well as a typically small amount of RAM.[10]
###  types of microcontrollers
Common MCUs include the Intel MCS-51, often referred to as an 8051 microcontroller, which was first developed in 1985; the AVR microcontroller developed by Atmel in 1996; the programmable interface controller (PIC) from Microchip Technology; and various licensed ARM microcontrollers.
1. AVR microcontroller
AVR is a family of microcontrollers developed by Atmel beginning in 1996 (later Microchip Technology acquired Atmel in 2016). These are modified Harvard architecture 8-bit RISC single-chip microcontrollers. AVR was one of the first microcontroller families to use on-chip flash memory for program storage, as opposed to one-time programmable ROM, EPROM, or EEPROM used by other microcontrollers at the time. 
![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0d/Atmel_89c2051_gfdl.jpg/1200px-Atmel_89c2051_gfdl.jpg)

                                        fig.atmel microcontroller[25]
2.arduino 
Arduino is an open source computer hardware and software company, project, and user community that designs and manufactures single-board microcontrollers and microcontroller kits for building digital devices and interactive objects that can sense and control objects in the physical and digital world.

Arduino software
The Arduino Integrated Development Environment - or Arduino Software (IDE) - contains a text editor for writing code, a message area, a text console, a toolbar with buttons for common functions and a series of menus. It connects to the Arduino and Genuino hardware to upload programs and communicate with them. 
![](https://www.arduino.cc/en/uploads/Main/ArduinoUno_R3_Front.jpg)[26]

##  materials required

### IR sensor:-
It is an electronic device that use to sense the things around it. It can sensor heat of an object and detects the motion. This does not emit any radiation rather it sense the radiation.

![](http://i.ebayimg.com/00/s/ODAwWDgwMA==/z/qjYAAOxyNo9Swu3S/$_3.JPG?set_id=880000500F)

                                          fig 5.ir sensor[9]

### battery:-
it is used for power supply

![](http://blog.alldiagtool.com/wp-content/uploads/2017/01/Battery.jpg)

                                            fig 6.battery [10]

### bread board:-
it is generally used for prototyping of electronics.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/73/400_points_breadboard.jpg/1200px-400_points_breadboard.jpg)

                                          fig 7.bread board [11]

### ball bearings:-
it is used to reduce rotational friction. it is a type of rolling element bearing that use balls to maintain the separation between the bearing races.

![](http://image.made-in-china.com/2f0j00KBqTPnHywSks/Ball-Bearings-6204ZZ-.jpg)

                                         fig 8.ball bearings [12]

### motor shield:-
it is a driver modulus for motors that allows you to use Arduino to control the working speed and direction of motor.

![](https://statics3.seeedstudio.com/images/product/4A%20motor%20shield.jpg)

                                         fig 9.motor shield [13]

### servo motor:-
a servo motor is a closed loop servomechanism that uses position feedback to control its motion and final position. It accepts either analogue or digital input and depending on position commanded for the output shaft.so in place of stepper motor we can use servo motor for mechanical purpose of robot.

![](https://www.hiwin.com/images/100w_r_large.jpg)

                                         fig 10.servo motor [14]

### spur gear:-
spur gears are used to transmit motion between two parallel shaft. because of their shapes they are called as cylindrical gears.

![](http://www.amtechinternational.com/wp-content/uploads/2014/02/spur-gears-manufacturer.jpg)

                                          fig 11.spur gear [15]

### shaft:-
a shaft is a rotating machine, usually circular in cross section, which is used to transmit power from one part to another.

![](http://image.made-in-china.com/2f0j00IKpQLcUsqEqr/Power-Steering-Pump-Shaft.jpg)

                                           fig 12.shaft [16]

### pvc sheet

![](https://www.tapplastics.com/uploads/products/foamed_pvc_white-xl.jpg)

                                         fig 13.pvc sheet [17]

##  existing solutions
### 1. pick and place robotic arm

![](https://2.bp.blogspot.com/-3AedqXgSDiI/UK2Bf26TIrI/AAAAAAAAAZk/ks-hVOsWIqc/s1600/robot%2Barm%2B3.jpg)

                                          fig 14.robot [18]

2.octamotion pick and place robot

![](https://www.tu-eshop.com/image/cache/data/k/pick%201-500x500.jpg)

                                       fig 15.octamotion robot[24]





## direct solutions

1.pick and throw robot

![](https://i.ytimg.com/vi/hM3UeUVdzlM/hqdefault.jpg)

2.arduino pick and place robot

3.vaccum pick and place robot

## DIY videos
1. https://www.youtube.com/watch?v=5DF0G3qc4DY&pbjreload=10

2. https://www.youtube.com/watch?v=D_x6r8lFoCE

3. https://www.youtube.com/watch?v=A7oBrYpgfFw

4. https://www.youtube.com/watch?v=GQxF7YhjjIw

5.https://www.youtube.com/watch?v=lu735ECpGXc

6.https://www.youtube.com/watch?v=KyQNon1qLBM

7.https://www.youtube.com/watch?v=MPqUGUGXCVo

8.https://www.youtube.com/watch?v=LP9sav1rGQo

9.https://www.instructables.com/id/Pick-and-Place-Robotic-Arm/

10.https://www.youtube.com/watch?v=lu735ECpGXc

11.https://www.youtube.com/watch?v=KyQNon1qLBM


### imformation collected from various sources

|sl.no| components or parts used| mechanism| links|
|-----|----------------|----------|------|
|1.|Ir sensor|IR photodiode is sensitive to IR light of same wavelength produced by IR LED.When IR light falls on the photodiode the resistances and these output voltages, change in proportion to the magnitude of IR light received.|https://www.quora.com/How-does-an-IR-sensor-work|
|2|servo motor|it uses the theory of operations for magnets to make the motor shaft turn a precise distance when a pulse of electricity is provided|https://www.electrical4u.com/what-is-servo-motor/|
|3|bread board|breadboard consists of holes which are used for placing the component terminals and then these tholes are connected to each other by wires|https://www.elprocus.com/a-brief-on-breadboard-basics-and-connections/\
|4|pneumatic gripper|pneumatic grippers work using a piston to open and close their fingers/jaws. Air is compressed in the chamber of the piston and, according to the piston size, when it has enough pressure the air will make the piston move.|https://blog.robotiq.com/bid/65604/How-Pneumatic-End-Effectors-Work|
|5|Actuators|The rotor and stator assemblies. These are commonly known as the primary and secondary windings within the motor. Voltage is applied to the stator assembly – the primary winding – which results in inducing the flow of current to the rotor assembly, or the secondary winding. The interaction of these two creates a magnetic field which results in motion|http://www.tigertek.com/servo-motor-resources/how-actuators-work-in-motion-control.html|
|6|ball bearings|There are two main loads for bearings: radial and axial. Radial loads on bearings are perpendicular to the long axis of the shaft. The force exerted by the shaft of a giant electric motor’s rotor on the case is an example of a radial load. Ball bearings are great at handling radial loads, but roller bearings, with more surface area along the roller than the point contact of a ball, are even better.An axial load might be a CNC router’s spindle being pressed up into the motor during an overly ambitious plunge cut with an end mill. Because the grooves in the inner and outer races of these bearings can’t be very deep, there’s not much for the rolling element to press against in the axial direction, resulting in poor performance in that dimension|https://hackaday.com/2018/02/14/mechanisms-bearings/|
|7|motor shield|it is a driver modulus for motors|https://robokits.co.in/arduino/shield/l293d-based-arduino-motor-shield|
|8|DC Motor|electric energy is converted to mechanical energy|https://www.ijert.org/phocadownload/V2l12/IJERTV2ls120131.pdf|
|9|conveyor belt|A drive mechanism for a belt conveyor system having a driven pulley and a belt trained thereon, the mechanism including a speed reducer disposed in the pulley and having coaxial input and output shafts, the output shaft being a reaction shaft for the rotatable housing of the speed reducer.|https://patents.google.com/patent/US4047452|
# conveyor belt
                             
Category: Derive mechanism design
A tension adjustment mechanism for easy adjustment of belt tension  for the work transfer conveyor and its design method are presented here. since rotation torque is  transmitted using friction in a mechanism with a flat belt ,the conveyor belt tension ,the contact angle between the pulley and the belt, and the friction co efficient are  important design  parameters .In particular, the belt tension is a factor directly affecting the force of friction ,and an inappropriately adjusted belt frequently causes problem ,such a modeling .therefore ,the conveyor belt tension adjustment mechanism is a very important system.[5]

![](https://upload.wikimedia.org/wikipedia/commons/b/bd/Roller-Bed-Conveyors.jpg)

                                     fig 15.conveyor belt [19]

(1)Overview of Work Transfer conveyor Belt Holding Mechanism
The tension of the flat belt is generated by the tensile force from the two barrel-like flat belt pulleys held by bearing holder sets pulled toward both ends (see photo 1).the design of the mechanism in which tension is placed on the flat belt (conveyor) when the two flat belt pulleys are in parallel is a feature of the conveyor belt tension adjustment mechanisms. 
)
 ![](http://www.misumi-techcentral.com/tt/en/lca/images/089_01.gif)

                                     fig 16.conveyor belt [20]
  
(2)  construction of conveyor belt tension adjustment mechanism
Photo 2 is an enlarged view of the conveyor belt tension adjustment mechanism. The unit consist of the flat belt pulleys holding the flat belt and the bearing holder sets mounted on an adjusting plate (roller plate), and the adjustment mechanism positions the belts parallel to the roller plate.
This mechanism is composed of misium`s FA standard parts (bracket for adjusting screw,adjusting screw ,and positioning adjusting screw block)

 ![](http://www.misumi-techcentral.com/tt/en/lca/images/089_02.gif)

                                    fig 16.conveyor belt [21]

(3)  design of roller plate 
Easy adjustment and maintenance of the assembly are thanks to this construction along with adoption of standard parts for cost reduction 

### Materials required for making conveyor belt:
*2 long pieces of steel bar or L-bar, preferably with 8mm holes or slots. This should be wider than 30mm –I used 38mm L bar.
*lengths of 25 mm outer diameter PVC tube often sold in 2 meter lengths with a tulip end .
*Roller skate bearings-cheap ones are fine
*8 mm nuts n bolts 
*8 mm threaded rod.1 m was enough for me 
*2 cable tighteners with 8 mm holes 
*some `waxed` table cloth cut to size 
*some sandpaper or anti-slip sticky tape 
*some wide sticky tape or a needle and thread 
*A 22 mm rubber bung with no hole, or a hole <8 mm
*some plywood
*A stepper motor and suitable controller  

### MAIN ELEMENTS OF BELT CONVEYORS
 
The belt conveyors basically consists of the following components;
1. Aluminium profile conveyor belt supports 
2. Driving unit 
2.1 Driving unit 
2.2 Motor bracket 
2.3 Counter-bearings 
2.4 Drive (electrical)
3. Extremaly unit 
3.1Extremaly pulley 
3.2 Extremity parts (such as clamping straps)

## sources: 

youtube videos, journals, patents, books, local shops and online sites.



1.https://www.instructables.com/id/Pick-and-Place-Robotic-Arm/

2.https://www.youtube.com/watch?v=lu735ECpGXc

3.https://www.youtube.com/watch?v=5DF0G3qc4DY

4.https://www.youtube.com/watch?v=KyQNon1qLBM

       
## reference
1. https://www.robots.com/applications/pick-and-place
   https://www.youtube.com/watch?v=IfojHo9cVOk

2.https://www.elprocus.com/pick-n-place-robot/

3.https://www.slideshare.net/IndusRoboticsClub/pick-and-place-mechanism-54482997?qid=4a605636-820b-4c12-9458-ddb4f65d1c2c&v=&b=&from_search=1

4.https:/http://www.coalhandlingplants.com/conveyor-belt//www.engineersgarage.com/articles/sensors
http://home.deib.polimi.it/restelli/MyWebSite/pdf/sensor-actuators.pdf

5.https://www.bastiansolutions.com/solutions/technology/industrial-robotics/industrial-robotic-solutions/pick-and-place

6.https://en.wikipedia.org/wiki/Vacuum

7.http://ardupilot.org/copter/docs/common-gripper-servo.html

8.https://en.wikipedia.org/wiki/Sensor

9.https://www.elprocus.com/infrared-ir-sensor-circuit-and-working/

10.https://en.wikipedia.org/wiki/Microcontroller

11.https://en.wikipedia.org/wiki/AVR_microcontrollers

12.https://www.arduino.cc/en/Guide/Environment

13.https://en.wikipedia.org/wiki/Electric_battery

14.https://en.wikipedia.org/wiki/Breadboard

15.https://en.wikipedia.org/wiki/Ball_bearing

16.https://robokits.co.in/arduino/shield/l293d-based-arduino-motor-shield

17.https://en.wikipedia.org/wiki/Servomotor

18.https://science.howstuffworks.com/transport/engines-equipment/gear2.htm

19.https://en.wikipedia.org/wiki/Shaft

20.http://www.pvc.org/en/p/what-is-pvc

21.https://www.edgefx.in/how-to-make-robotic-arm-along-working/

22.https://en.wikipedia.org/wiki/Conveyor_belt

23.https://www.globalspec.com/SpecSearch/SearchForm/material_handling_packaging_equipment/material_handling_equipment/conveyor_belts

24.http://www.jlsautomation.com/automated-food-packaging/talon-packaging-systems.php

25.https://en.wikipedia.org/wiki/Arduino

### other links

1.https://www.youtube.com/watch?v=lu735ECpGXc

2.https://en.wikipedia.org/wiki/Industrial_robot

3.https://www.robots.com/applications/pick-and-place

4.http://www.iosrjournals.org/iosr-jeee/Papers/Vol12%20Issue%202/Version-3/F1202033841.pdf
