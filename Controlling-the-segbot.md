For the basic navigation controls you can refer to this link: https://github.com/utexas-bwi/documentation/wiki/Navigation-Tutorial here it talks about autonomous control, passing obstacles, teleoperation, changing location, analyzing laser sensor output, and how to use it with kinect.

## Autonomous control
To use autonomous control, first click on the RViz window. From here you click the “2D Nav Goal” button at the top of the window and then click and drag on a location on the map. The location that you initially click will be the location that the root moves to and the direction that you drag is the direction the robot will face after it finishes moving.

## Passing obstacles
The robot is also able to move around objects and we can see this by adding objects to the map. To do this go to the Gazebo window and look at the top of the tool bar where the objects are. As you can see there are only three objects that can be added, a cube, a sphere, or a cylinder. Although there are only three shapes you can add, you can also create models of other objects using those shapes and then add those models to the map. After adding the shape to the map you can move the robot again and see that it will navigate around the newly added shape.

## Teleoperation
This allows you to manually operate the robot and move it to the location that you want. To activate it first open up a new terminal and run the command to connect the source to right location:  
    `source ~/catkin_ws/devel/setup.bash`  
After that then run the command:  
    `rosrun segbot_bringup teleop_twist_keyboard`  
Once you run this command, you should get commands to move around and control the robot.

## Changing locations
From the RViz window you can also change where the robot thinks it is. Using the “2D Pose Estimate” button, just click a location and orientation by clicking and dragging and this would make the robot is at this new location. Note that this is not recommended since the robot will have a difficult time recovering. However you may be able to use this if you want to ask a human for help if it lost.

If you want to try this out in a different platform or want more information on analyzing laser sensor output and how to use the robot with a kinect camera or you want more information on the other things talked about in this section then just click the link found the top of this section. It will have a command for a different map than the BWI one and also has more information that may be useful.

