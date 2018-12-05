CLUSTERING OF GLASS BOX
![](https://user-images.githubusercontent.com/42735484/49519090-34ed9a80-f8c6-11e8-88d1-1230002318d8.png)

IDENTIFYING THE SUB SYSTEMS
1.	Picking and placing unit.
2.	 sensing unit.
3.	Power supply and conveyor unit.
INTERACTION BETWEEN THE SYSTEMS
1. PICKING AND PLACING UNIT
UNIT	INTERACTION	COLOR SENSING UNIT	POWER SUPPLY AND CONVEYOR UNIT
Picking and placing unit	Material	Yes	Yes
Picking and placing unit	Data	Yes	No
Picking and placing unit	Energy	No	Yes
Picking and placing unit	Spatial	Yes	Yes
•	Picking and placing unit needs material for color sensing.
•	Picking and placing unit needs material which is provided from the conveyor.
•	The robot to pick and place the color sensing boxes must have data/programming in it.
•	The robot must have the energy from power supply unit to work.
•	The pick and placing unit must have some degree of freedom to work.
•	The conveyor unit must have the degree of freedom to work.
2. COLOR SENSING UNIT
UNIT	INTERACTION	PICKING AND PLACING UNIT	POWER SUPPLY AND CONVEYOR UNIT
Color sensing unit	Material	Yes	Yes
Color sensing unit	Data	Yes	No
Color sensing unit	Energy	No	Yes
Color sensing unit	Spatial	Yes	Yes
•	Color sensing unit needs material for pick and placing.
•	Color sensing unit needs material which is provided from the conveyor.
•	Color sensing needs data/programming for pick and placing.
•	The robot must have the energy from power supply unit to work.
•	The robot must have a spatial geometric dimension to work.
•	The robot must have a certain degree of freedom to work.
3. POWER SUPPLY AND CONVEYOR UNIT
UNIT	INTERACTION	COLOR SENSING UNIT	PICK AND PLACING UNIT
Power supply and conveyor unit	Material	Yes	Yes
Power supply and conveyor unit	Data	No	No
Power supply and conveyor unit	Energy	Yes	Yes
Power supply and conveyor unit	Spatial	Yes	Yes
•	Energy must be given to robot to pick and place.
•	Energy must be given to robot to color sense.
•	The conveyor unit must have material to pick and place and color sense.
•	The conveyor unit must have certain degree of freedom to color sense and pick and place the boxes.

