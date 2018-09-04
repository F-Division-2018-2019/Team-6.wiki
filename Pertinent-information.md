# pick and place robot

 A pick and place robot is the one which is used to pick up an object and place it in the desired location. It can be a cylindrical robot providing movement in horizontal, vertical and rotational axes, a spherical robot providing two rotational and one linear movement, an articulate robot.

![](http://i.stack.imgur.com/RqzaB.jpg)

# **parts pick of pick and place robot**  
                            
•	A Rover: It is the main body of the robot consisting of several rigid bodies like a cylinder or a sphere, joints and links. It is also known as a manipulator

•	End Effector: It is the body connected to the last joint of the rover which is used for the purpose of gripping or handling objects. It can be an analogy to the arm of a human being.

•	Actuators: They are the drivers of the robot. It actually actuates the robot. It can be any motor like servo motor, stepper motor or pneumatic or hydraulic cylinders.

•	Sensors: They are used to sense the internal as well as the external state to make sure the robot functions smoothly as a whole. Sensors involve touch sensors, IR sensors etc.

•	Controller: It is used to control the actuators based on the sensor feedback and thus control the motion of each and every joint and eventually the movement of the end effector.  


## mechanics involved 
A robotic arm is a type of mechanical arm, usually programmable, with similar functions to a human arm; the links of manipulator are connected by joints allowing either rotational motion or translation displacement. The links of manipulator can be considered to form a kinematic chain. The terminus of the kinematic chain of the manipulator is called the end effectors and it is analogous to human hand.

Degree of freedom is a joint on the arm, a place where it can be bend or rotate or translate. We can typically identify the number of degrees of freedom by the number of actuators on the robot arm. So for simplicity it is treated as separate subsystem in basic robotic arm design.
The robot workspace is a collection of points that the end effector can reach. The workspace is dependent on the DOF angle/translation limitations, the arm link lengths, the angle at which something must be picked up. The workspace is highly dependent on the robot configuration.

### rotation of robot

For rotation of robot we can use a stepper motor or a simple pneumatic can be used. stepper motor needs a electronic circuits for control and an additional bearing support for 360 degree rotation. we prefer stepper motor only.

### grippers 
grippers are the parts fitted to the robot which are helpful for holding the objects.

types of grippers:-
1.	Vacuum grippers 
2.	Pneumatic grippers
3.	Hydraulic grippers 
4.	Servo-electric grippers
5.	Magnetic grippers

Vacuum grippers:- The vacuum grippers has been the standard in manufacturing because of its high level of flexibility. This type of robot grippers uses a rubber or polyurethane section cup to pick up items.
Hydraulic grippers:- The hydraulic gripper provides the most strength and is often used for applications that require significant amounts of force. These robotic grippers generate their strength from pumps that that can provide up to 2000psi.
![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f9/Suction-lifter-one-cup.jpg/1200px-Suction-lifter-one-cup.jpg)

Pneumatic grippers:- The pneumatic grippers is popular due to its compact size and light weight. It can easily be incorporated into tight spaces, which can be helpful in the manufacturing industry.
Servo-electric grippers:- The servo electric gripper appears more and more in industrial settings, due to fact that it is easy to control. Electronic motors control the movement of the gripper jaws.
![](https://cdn.thingiverse.com/renders/ad/62/cc/91/e3/IMG_0367_preview_featured.JPG)

Magnetic grippers:- *electromagnets 
                    *Permanent magnets 

Electromagnets:- Electromagnets grippers include a controller unit and a dc power for handling the materials. This type of grippers is easy to control, and very effective in releasing the part at the end of the operation than the permanent magnets.


Permanent magnets:- Permanent magnets do not require any sort of external power as like the electromagnets for handling the materials. After this grippers grasps a work part, an additional device called astripper push- off pin will be require to separate the work part from the magnet.
 
### design
In constructing the arm, we made use of five servo motors since our structure allows movement in all three dimensions. There is a servo motor at the base, which allows for angular movement of the whole structure; other two at the shoulder and elbow to allow the upward and downward movement of the arm; one for the movement wrist while the last servo motor at the end effector allows for the gripping of object.
The serial arm is a four degree of freedom system. Three DOF control the position of arm in the cartesian pace, one for wrist orientation and one additional servo for actuating gripper.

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

### Proximity perception
Proximity sensors measure the presence of objects within a specified distance range
they are used to grasp objects and avoid obstacles 
Sensors in proximity perception
1.ultrasonic
2.inductive(perceive only ferromagnetic materials under the distance of 1mm)
3.hall effect(perceive only ferromagnetic materials,may be small ,robust, and cheap)
4.capacitive(perceive any object,binary output,high accuracy only when calibrated for a particular object)
5.optical(infrared light)

![](https://www.wayneandlayne.com/files/bricktronics/parts/ultrasonic.png)

### materials required
IR sensor:-
It is an electronic device that use to sense the things around it. It can sensor heat of an object and detects the motion. This does not emit any radiation rather it sense the radiation.

battery:-
it is used for power supply

stepper motor:-
it is used for 360 degree rotation of robot.

bread board:-
it is generally used for prototyping of electronics.

##  existing solutions
### 1. pick and place robotic arm

![](https://2.bp.blogspot.com/-3AedqXgSDiI/UK2Bf26TIrI/AAAAAAAAAZk/ks-hVOsWIqc/s1600/robot%2Barm%2B3.jpg)

### 2. pick and place app control robot

![](https://www.engineersgarage.com/sites/default/files/imagecache/Original/wysiwyg_imageupload/28714/mobile-robot3.gif)

### 3. keyboard robot

![](https://i.stack.imgur.com/Ho1tN.jpg)


|sl.no| components or parts used| mechanism| links|
|-----|----------------|----------|------|
|1.|Ir sensor|it is used to detect obstacles or objects around it|https://www.elprocus.com/infrared-ir-sensor-circuit-and-working/|
|2|stepper motor|it is used to rotation of robot|https://learn.adafruit.com/all-about-stepper-motors/what-is-a-stepper-motor|
|3|bread board|used for prototyping|https://en.wikipedia.org/wiki/Breadboard|
|4|pneumatic gripper|used for holding items|http://www|.agi-automation.com/product-category/pneumatic-grippers/|
|5|Actuators| It actually actuates the robot|https://www.emerson.com/en-in/automation/valves-actuators-regulators/actuators|

# conveyor belt
![](data:image/jpeg;base64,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)


                             
Category: Derive mechanism design
A tension adjustment mechanism for easy adjustment of belt tension  for the work transfer conveyor and its design method are presented here. since rotation torque is  transmitted using friction in a mechanism with a flat belt ,the conveyor belt tension ,the contact angle between the pulley and the belt, and the friction co efficient are  important design  parameters .In particular, the belt tension is a factor directly affecting the force of friction ,and an inappropriately adjusted belt frequently causes problem ,such a modeling .therefore ,the conveyor belt tension adjustment mechanism is a very important system.

![](https://upload.wikimedia.org/wikipedia/commons/b/bd/Roller-Bed-Conveyors.jpg)

(1)Overview of Work Transfer conveyor Belt Holding Mechanism
The tension of the flat belt is generated by the tensile force from the two barrel-like flat belt pulleys held by bearing holder sets pulled toward both ends (see photo 1).the design of the mechanism in which tension is placed on the flat belt (conveyor) when the two flat belt pulleys are in parallel is a feature of the conveyor belt tension adjustment mechanisms. 
        
(2)  construction of conveyor belt tension adjustment mechanism
Photo 2 is an enlarged view of the conveyor belt tension adjustment mechanism. The unit consist of the flat belt pulleys holding the flat belt and the bearing holder sets mounted on an adjusting plate (roller plate), and the adjustment mechanism positions the belts parallel to the roller plate.
This mechanism is composed of misium`s FA standard parts (bracket for adjusting screw,adjusting screw ,and positioning adjusting screw block)

(3)  design of roller plate 
Easy adjustment and maintenance of the assembly are thanks to this construction along with adoption of standard parts for cost reduction 

Materials required for making conveyor belt:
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

MAIN ELEMENTS OF BELT CONVEYORS
 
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
       
                
    