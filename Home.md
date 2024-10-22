# ReRo Hackathon ROS Bot Documentation
## Hackathon Challenge Brief

### Challenge Overview 🎯
Task is to create an autonomous mapping solution using our provided ROS-enabled robot. You'll be implementing SLAM (Simultaneous Localization and Mapping) in a single Python file that will run as a ROS node.



### The Robot 🤖
You'll be working with our custom ROS-enabled robot platform:
- Base: Differential drive mobile robot
- Sensor: 360° 2D LIDAR Scanner
- Maximum velocities:
  - Linear: ±1.0 m/s
  - Angular: ±1.0 rad/s

### What's Provided 🛠️
1. **ROS Topics**:
   ```
   ## Publishing (Control)
   Topic: /cmd_vel
   Type: geometry_msgs/Twist
   
   ## Subscribing (Sensor Data)
   Topic: /scan
   Type: sensor_msgs/LaserScan
   ```

2. **Testing Environment**:
   - Indoor arena with various obstacles
   - Arena size: 8m x 8m
   - Multiple rooms and corridors
   - Starting position will be consistent across runs


### Challenge Requirements 📋

#### Must Have:
1. Single Python file implementation
2. Create and update a map using LIDAR data
3. Autonomous navigation
4. Proper handling of ROS shutdown
5. Code must run without errors for the full duration

#### Should Have:
1. Efficient exploration strategy
2. Obstacle avoidance
3. Coverage tracking
4. Clean, commented code

#### Nice to Have:
1. Visualization of mapping progress
2. Dynamic speed adjustment
3. Recovery behaviors
4. Loop closure detection

### Testing Process 🧪
1. Submit your code file
2. We'll load it onto the robot
3. Your code runs for maximum 10 minutes
4. Map quality assessment
5. Multiple attempts allowed within the hackathon time limit

### Important Notes ⚠️
1. **Code Restrictions**:
   - Only standard Python libraries allowed
   - ROS packages: rospy, geometry_msgs, sensor_msgs
   - No external mapping libraries
   - No pre-built SLAM solutions

3. **Safety Requirements**:
   - Maximum linear velocity: 1.0 m/s
   - Maximum angular velocity: 1.0 rad/s
   - Must implement basic collision avoidance


### Emergency Procedures 🚨
- Stop button on the code upload platform
- 
- 

### FAQ ❓

### Contact 📞


Good luck, and may the best team win🏆