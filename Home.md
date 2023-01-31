Welcome to the motion-planning wiki!
This wiki is used by the duckietown team on ISU to keep the code used for motion planning class. 

Our current architecture plan is to provide an interface where we will allow an input of coordinates and enqueue those to the path. We then will keep those points in the queue until the robot has reached the point at which point they will be dequeued. This will use the action [communication pattern](https://wiki.ros.org/ROS/Patterns/Communication). This is covered in more detail [here](https://wiki.ros.org/actionlib)

This functionality is not yet implemented, and we are currently working on the following:
* Simple motion of the bot
* Write a node to set wheel speed (PID speed control loop)
* Wheel odometry node

Here is a simple flow chart:


***
```mermaid
---
title: Motion Planning
---
flowchart LR


    odo -- odo_estimate ---> spn
    spn -- trajectory --> ppc
    lwenc[left_wheel_encoder_node] -- tick --> wenc
    rwenc[right_wheel_encoder_node] -- tick --> wenc

    subgraph perception
    imu[IMU]-- some topic ---> odo[Odometry]
    wenc[OdometryEncoder]-- some other topic---> odo
    end

    subgraph planning
    spn[some planning node]
    end

    subgraph control
    ppc[Pure Pursuit Controller]
    end
```

Where the wheel encoder node will just find out how much the wheel has turned, The IMU is not yet integrated, and the odometry node is trying to figure out how the robot has moved since the last point. For now it will just act as a pass thru for wheel encoder node, but will take IMU into account at some point