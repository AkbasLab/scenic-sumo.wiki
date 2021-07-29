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

`Car.xPos = 0`  
> Specifies the x position. Point 0,0 cannot be used, otherwise vehicle will spawn at regular spawn node.

`Car.yPos = 0`  
> Specifies the y position.

`Car.angle = 10`  
> Specifies the spawn angle of the car. Will change after the car enters the route.

`Car.vehPlacement = 1`  
> Specifies how the car will be placed in the scene. If not specified than option 1 will be chosen.  
0 - The car will be placed on any edge and the edge will be the vehicles route.  
1 - The car will be placed on the nearest edge to from the x and y position given.  
2 - The car will be placed on the coordinates given.  

`Car.speed = 10`  
> Sets the cars speed to the value given. If speed is -1 than the car will assume the speed given by the road it is on.

`Car.track = 0`
> Sets the gui to track the car. If not specified than option 0 will be chosen.  
0 - The car will not be tracked.
1 - The car will be tracked buy the gui.

`Car.color = [255,0,0,255]`  
> Sets the color for the highlight on a car. The color given above is red.

`Car.size = 5`  
> Sets the size of the highlight circle. The preset is 5.  

## Traffic Light Object
The traffic light object allows the user to create a traffic light in the scene and set the phases of the traffic light. The traffic light object controls sidewalks as well. The traffic light has three attributes name, state, and duration. Examples are as follows:

`tL.name = "trafficLight"`

> The names for the lights must be unique.

`tL.state = "GGGgrrrrGGGgrrrr,yyyyrrrryyyyrrrr,rrrrGGGgrrrrGGGg"`

> Each string of letters seperated by a comma represents one state that the traffic light will do. The size of the string may be smaller or larger for different kinds of traffic lights. For example, an intersection with three roads and one lane for each would be smaller than an intersection with four roads and two lanes for each road.  
> G - denotes a right of way green light  
> g - denotes a turning light in which the driver must check traffic before  entering the intersection  
> y - denotes a yellow light  
> r - denotes a red light  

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
