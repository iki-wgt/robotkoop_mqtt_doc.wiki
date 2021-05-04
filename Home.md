Welcome to the RobotKoop MQTT protocol documentation.

This protocol is used to communicate between the robot, speech interfaces and 
display system.

The following topics are available:
- [/dialogue/task](Dialogue-Task)  
  Used to request task execution from robot.
- [/robots/task](Robots-Task)  
  Used to request task execution from speech-interface.
- [/dialogue/display](Dialogue-Display)  
  Used to display text or icons via beamer.
- [/robots/capabilities](wiki/Robot-Capabilities)  
  Used to publish robot capabilities.
- [/robots/direction](wiki/Robot-Direction)  
  Used to broadcast robots moving direction as linear and angular speed. 
- [/robots/status](Robot-Status)  
  Current robot status is published.
- [/robots/occupancy](Robot-Occupancy)  
  Robots occupancy grid.

Each topic has its own page as documentation.


