# ReRo Hackathon ROS Bot Documentation
## Hackathon Challenge Brief

### Challenge Overview 
Task is to create an autonomous mapping solution using our provided ROS-enabled robot. You'll be implementing SLAM (Simultaneous Localization and Mapping) in a single Python file that will run as a ROS node.



### The Robot 
You'll be working with our custom ROS-enabled robot platform:
- Base: Differential drive mobile robot
- Sensor: 360° 2D LIDAR Scanner
- Maximum velocities are limited
- ROS2 Humble is version of ROS to be used.

### What's Provided 
1. **ROS Topics**:
   ```
   ## Publishing (Control)
   Topic: /cmd_vel
   Type: geometry_msgs/Twist
   
   ## Subscribing (Sensor Data)
   Topic: /scan
   Type: sensor_msgs/LaserScan
   Topic: /map
   Type: nav_msgs/OccpancyGrid
   Topic: /odom
   type: nav_msgs/Odometery
   ```

2. **Testing Environment**:
   - Indoor area with a specific track which has to be traversed
   - Starting position will be consistent across runs


### Challenge Requirements 📋

#### Must Have:
1. Single Python file implementation
2. Create and update a map using LIDAR data
3. Autonomous navigation
4. Proper handling of ROS shutdown
5. Code must run without errors for the full duration


### Testing Process 
1. Submit your code file
2. We'll load it onto the robot
3. Your code runs for maximum 30 minutes
4. Map quality assessment
5. Multiple attempts allowed within the allotted time limit

### Important Notes 
1. **Code Restrictions**:
   - Only standard Python libraries allowed
   - ROS packages: rospy, geometry_msgs, sensor_msgs, Nav2, tf transformations
   - No external mapping libraries
   - No pre-built SLAM solutions



### FAQ 

### Contact 

