In a terminal set up the source using the command:  
     `source ~/catkin_ws/devel/setup.bash`

To check that the source is set up correctly:  
     `roscd`

Then launch the simulation using the following command:
	`roslaunch bwi_launch simulation_v3.launch`

At this point a few windows should open up. The first window to open is the RViz window and this allows you to see all the Gazebo data or real world data depending on if you are using a simulation or a real robot. The next window is the Gazebo simulation which will simulate the robot moving around. The last window to open is a multi-level-map window which can be ignored at this point. Now click on the Gazebo window and zoom out, you should see these two buildings. If you have trouble adjusting the camera you can refer to the last section of this link: http://gazebosim.org/tutorials?cat=guided_b&tut=guided_b2 which talks about the mouse controls.

The program starts you zoomed in one the building on the left; however the segbot is not in that building so you must adjust the camera to the next building on the right. 

**Warning**: Try not to click the walls when dragging otherwise you will move the building instead of moving the camera angle and the doors are not connected to the buildings.

**Important note**: If you happened to move the building or want to reset the map back the original positions, then click Reset Model Poses under Edit at the top of the window.

After moving the camera to the next building you should see that the segbot is in the center of an opening around the middle of the building.

Now that we have found the segbot we can now learn how to control the segbot.
