Here are the basic tasks of the robot: https://github.com/utexas-bwi/

To control the segbot, we need to open another terminal and set up the source again:  
`source ~/catkin_ws/devel/setup.bash`

From the take_human_input.py file in catkin_ws/src/bwi_common/bwi_tasks/src you can find a list of all the people, rooms, and doors.

## Go to a location
The most basic operation is to go to a location. To do this use the command:  
`rosrun bwi_tasks go_to_location_node _location:=<location>`  
If you were watching the bot, then the bot moved its location, opened the door, and then moved inside the room.  
To specify a specific location to go to we can add _location:=<location> to the parameters.  
Example: rosrun bwi_tasks go_to_location_node _location:=l3_414a

## Go to a door
Similar to going to a location, we can also go to a door. To do this use the command:  
`rosrun bwi_tasks go_to_door_node _door:=<door>`  
Now instead of going through the door it just stops in front of it.  
To specify a specific location to go to we can add _door:=<door> to the parameters.  
Example: rosrun bwi_tasks go_to_door_node _door:=d3_422

## Move between two locations
To move back and forth between two locations use the command:  
`rosrun bwi_tasks back_and_forth_node _a:=<locationA> _b:=<locationB>`  
As a default, location a is l3_414b and location b is l3_516. The segbot would move to location b and then after reaching location b will be sent to location a. This would repeat until stopped. It can be stopped with Ctrl C or Ctrl Z. Note: Ctrl C or Ctrl Z will stop it from repeating but if it was told to move to a location, then it will continue to move to that location until it reaches it then it will stop.  
Example:  rosrun bwi_tasks back_and_forth_node _a:=l3_414a _b:=l3_414b

## Move between two doors
To move back and forth between two doors use the command:  
`rosrun bwi_tasks between_door _a:=<locationA> _b:=<locationB>`  
As a default, door a is d3_414b1 and door b is d3_414b2. The segbot would move to door b and then after reaching door b will be sent to door a. This would repeat until stopped. It can be stopped with Ctrl C or Ctrl Z. Note: Ctrl C or Ctrl Z will stop it from repeating but if it was told to move to a location, then it will continue to move to that location until it reaches it then it will stop.  
Example:  rosrun bwi_tasks between_door a:=d3_422 _b:=d3_502

## Visit door list
If we want to visit more than just two doors we can use the command:  
`rosrun bwi_tasks visit_door_list`  
The list of doors that are visited are d3_414b1, d3_414b2,  d3_414a1, d3_414a2, and d3_418. This command would visit these doors in this order and then repeat over and over until stopped. It can be stopped with Ctrl C or Ctrl Z. Note: Ctrl C or Ctrl Z will stop it from repeating but if it was told to move to a location, then it will continue to move to that location until it reaches it then it will stop. Since there are no parameters for this command if we want to change which rooms are visited then we have to go into the visit_door_list.cpp file and change the doors visited. Note: doing this will require us to rebuild the bwi package.

## Message delivery
To deliver a message use the command:  
`rosrun bwi_tasks message_delivery _location:=<location> _message:=<message> _speed:=<speed> _voice:=<voice> _pitch:=<pitch>`  
The default values are “”, “”, 160, “default”, and 50 respectively. Note: if the location is “” and does not change then nothing will happen. After changing these values the segbot will go to the specified location and say the message with the pitch, speed, and voice specifications. For the voice parameter, we can use different languages to change how the words are pronounced. Note: it does not change the words to the specified language but just pronounces the words in the specified language.


### Commands that do not work as is:
* go to object
* hri tasks → wait for service
* filtering tasks → look for person
* learning tasks → look for person
* look for person
* meeting experiment
* simulator learning tasks
* visit and ask
* visit door list gui

