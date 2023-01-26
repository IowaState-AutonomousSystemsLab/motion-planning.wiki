Welcome to the motion-planning wiki!
This wiki is used by the duckietown team on ISU to keep the code used for motion planning class. 

Our current architecture plan is to provide an interface where we will allow an input of coordinates and enqueue those to the path. We then will keep those points in the queue until the robot has reached the point at which point they will be dequeued. This will use the action [communication pattern](https://wiki.ros.org/ROS/Patterns/Communication). This is covered in more detail [here](https://wiki.ros.org/actionlib)

This functionality is not yet implemented, and we are currently working on the following:
* Simple motion of the bot
* Write a node to set wheel speed (PID speed control loop)
* Wheel odometry node