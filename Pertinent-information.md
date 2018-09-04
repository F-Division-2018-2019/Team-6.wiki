 # **parts pick of pick and place robot**  
                            
•	A Rover: It is the main body of the robot consisting of several rigid bodies like a cylinder or a sphere, joints and links. It is also known as a manipulator

•	End Effector: It is the body connected to the last joint of the rover which is used for the purpose of gripping or handling objects. It can be an analogy to the arm of a human being.

•	Actuators: They are the drivers of the robot. It actually actuates the robot. It can be any motor like servo motor, stepper motor or pneumatic or hydraulic cylinders.

•	Sensors: They are used to sense the internal as well as the external state to make sure the robot functions smoothly as a whole. Sensors involve touch sensors, IR sensors etc.

•	Controller: It is used to control the actuators based on the sensor feedback and thus control the motion of each and every joint and eventually the movement of the end effector.  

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
## mechanics involved 
A robotic arm is a type of mechanical arm, usually programmable, with similar functions to a human arm; the links of manipulator are connected by joints allowing either rotational motion or translation displacement. The links of manipulator can be considered to form a kinematic chain. The terminus of the kinematic chain of the manipulator is called the end effectors and it is analogous to human hand.

Degree of freedom is a joint on the arm, a place where it can be bend or rotate or translate. We can typically identify the number of degrees of freedom by the number of actuators on the robot arm. So for simplicity it is treated as separate subsystem in basic robotic arm design.
The robot workspace is a collection of points that the end effector can reach. The workspace is dependent on the DOF angle/translation limitations, the arm link lengths, the angle at which something must be picked up. The workspace is highly dependent on the robot configuration.

Robot is mainly divided into three parts:-
1.	Robotic arm to hold and release object.
2.	Lead screw assembly to move the arm up and down.
3.	Electronics circuits for the controls.

Types of gripers:-
1.	Vacuum grippers 
2.	Pneumatic grippers
3.	Hydraulic grippers 
4.	Servo-electric grippers
5.	Magnetic grippers

Vacuum grippers:- The vacuum grippers has been the standard in manufacturing because of its high level of flexibility. This type of robot grippers uses a rubber or polyurethane section cup to pick up items.
Hydraulic grippers:- The hydraulic gripper provides the most strength and is often used for applications that require significant amounts of force. These robotic grippers generate their strength from pumps that that can provide up to 2000psi.

Pneumatic grippers:- The pneumatic grippers is popular due to its compact size and light weight. It can easily be incorporated into tight spaces, which can be helpful in the manufacturing industry.
Servo-electric grippers:- The servo electric gripper appears more and more in industrial settings, due to fact that it is easy to control. Electronic motors control the movement of the gripper jaws.

Magnetic grippers:- *electromagnets 
                    *Permanent magnets 

Electromagnets:- Electromagnets grippers include a controller unit and a dc power for handling the materials. This type of grippers is easy to control, and very effective in releasing the part at the end of the operation than the permanent magnets.
Permanent magnets:- Permanent magnets do not require any sort of external power as like the electromagnets for handling the materials. After this grippers grasps a work part, an additional device called astripper push- off pin will be require to separate the work part from the magnet.
 
Design:-
In constructing the arm, we made use of five servo motors since our structure allows movement in all three dimensions. There is a servo motor at the base, which allows for angular movement of the whole structure; other two at the shoulder and elbow to allow the upward and downward movement of the arm; one for the movement wrist while the last servo motor at the end effector allows for the gripping of object.
The serial arm is a four degree of freedom system. Three DOF control the position of arm in the cartesian pace, one for wrist orientation and one additional servo for actuating gripper.

Servo motor:-
Servo motors are dc motors with built in gearing and feedback control loop circuitry and they don’t require motor controllers. These motors are mainly used for robots.
It consist of three wires that is black is for ground, red is for power and yellow is the signal wire. 
These motors are operated under range of voltages from 4.8v-6v.


IR sensor:-
It is an electronic device that use to sense the things around it. It can sensor heat of an object and detects the motion. This does not emit any radiation rather it sense the radiation.

