If Gazebo fails for whatever reason and closes, you may see an error that says that the gazebo process has died.

To fix this you may need to first do Ctrl C to stop the program and then you can try to run the simulation again. If Gazebo is not working after this then run the command:  
`killall roscore`  
and then:  
`killall rosmaster`  
This should reset everything so that when the simulation is started it should run like the first time.
