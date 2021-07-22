## Car Object
The car object allows the user to create a car and give a route to follow through the simulation. The car has four attributes name, route, distance, and lane. An example of each is given below.

`Car.name = "carName"`

> The car name must be unique.

`Car.route = ["startRoad", "endRoad"]`

> The road names can be found in the *.net.xml files when clicking on the edges. To make a specific route add more road names between startRoad and endRoad.

`Car.distance = 10`

> Sets the spawn distance from the node at which the car spawns.

`Car.lane = 0`

> Specifies the lane to spawn the vehicle on when the road has more than 1 lane.
## Traffic Light Object
The traffic light object allows the user to create a traffic light in the scene and set the phases of the traffic light. The traffic light object controls sidewalks as well. The traffic light has three attributes name, state, and duration. Examples are as follows:

`tL.name = "trafficLight"`

> The names for the lights must be unique.

`tL.state = "GGGgrrrrGGGgrrrr,yyyyrrrryyyyrrrr,rrrrGGGgrrrrGGGg"`

> Each string of letters seperated by a comma represents one state that the traffic light will do. The size of the string may be smaller or larger for different kinds of traffic lights. For example, an intersection with three roads and one lane for each would be smaller than an intersection with four roads and two lanes for each road. 

G - denotes a right of way green light  
g - denotes a turning light in which the driver must check traffic before  entering the intersection  
y - denotes a yellow light  
r - denotes a red light  

## Pedestrian Object
The pedestrian object allows the user to create a pedestrian and assign them a path to follow throughout the simulation. The pedestrian object has five attributes name, route, departTime, distance, and arrivalPos. Examples are as follows:

`person.name = "Bill"`  
> The pedestrian's name must be unique.

`person.route = ["startRoad", "endRoad"]`
> The route must have a sidewalk or cross walk for the pedestrian to be able to complete the path.

`person.departTime = 0`  
> The pedestrian will be delayed until the depart time matches the step in the simulation.

`person.distance = 0`  
> The pedestrian will be placed 10 units away from the starting node.

`person.arrivalPos = 10`
> Sets the pedestrians arrival position.
