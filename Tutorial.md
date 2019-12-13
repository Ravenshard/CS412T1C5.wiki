# 1. Purpose
***
The purpose of this software is to make a turtlebot robot complete a set of tasks in a controlled environment autonomously. The tasks needed to be completed are trivial compared to the the problems faced with trying to develop autonomous cars, however the goal was for us to learn the basics of ROS and how to handle bot and environment interactions. The following document describes how to set up the software and bot to complete competition 5. It also describes the algorithms used to navigate the course.

Click [comp 5 video](https://github.com/Malcolm1998/CS412T1C4/blob/master/IMG_1204.mp4) for a video of the robot in action.  You may need to download the video file.

# 2. Software Configuration
***
Required: Kobuki Turtlebot, a ASUS RGB-D sensor, a USB Camera and a Logitech Controller.
NOTE: You will need 3 USB ports to run the node.  One for the Turtlebot base, one for the RGB-D sensor, and one for the USB Camera.

First, make sure you have ROS kinetic installed on your machine, follow the tutorial on ROS wiki.

After ROS is installed clone the GitHub repository onto the root of your computer, run the following command line commands:

`cd ~`

`git clone https://github.com/Ravenshard/CS412T1C5.git`

Once you have downloaded the repo, you will have everything you need to run the program. The repo also has all the source code for the node. You do not need to move the folder anywhere special as there is no launch file.

# 3. Hardware Configuration
***
To create a better box pushing experience, attach two foam pads to each side of the front bumper.  See the photos for reference.  The foam pads direct the box in the forward direction and prevent the box from falliing of to one of the sides.  Duct tape was used in our robot to attach the foam pads.

The secondary camera is taped to the bottom of the highest platform.  The camera faces downward and sees the white and red lines in front of the robot.  See the photos for reference.  Using the secondary camera allows for better performance following the white line and stop prior to the red lines.

The primary 3d-sensor camera sets at it's normal position at the back of the robot.  You can add tape to prevent it form moving around, which may occur once the robot is in motion.  The 3d-sensor camera should be minorly tilted downwards.  The bottom of the highest platform should be seen at the top of the image from the 3d-sensors.  A C clamp is also used to secure the 3d-sensor to ensure it does not move.  Be sure to secure the 3d-sensors in such a manner that does not affect the vision of the 3d-sensors.  See the attached photos for how the 3d-sensor was clamped and taped into position.

![img1](https://github.com/Malcolm1998/CS412T1C4/blob/master/IMG_1207.JPG)
![img2](https://github.com/Malcolm1998/CS412T1C4/blob/master/IMG_1208.JPG)
![img3](https://github.com/Malcolm1998/CS412T1C4/blob/master/IMG_1209.JPG)

# 4. Execution
***
You will need at least seven terminals to run the program. There are two more optional programs you can run. Here are the seven commands you will definitely have to run. 

`roslaunch turtlebot_bringup minimal.launch --screen`

`roslaunch ar_track_alvar pr2_indiv.launch cam_image_topic:=/camera/depth-registered/points cam_info_topic:=/camera/rgb/camera_info output_frame:="map" marker_size:=20`

`roslaunch turtlebot_navigation amcl_demo.launch map_file='./map.yaml' rgb_processing:="true" depth_registration:="true" depth_processing:="true"`

`roslaunch turtlebot_rviz_launchers view_navigation.launch`

`rosrun usb_cam usb_cam_node _video_device:="/dev/video1"`

`./line_follower.py`

There are two programs that require you be inside the directory of the repository to run properly, they are `./line_follower.py` and `roslaunch turtlebot_navigation`.  Make sure you navigate to the directory in the terminal window.
In order to run the command `./line_follower.py`, you may need to change the file to be an executable. If you receive an error running that command, run the follow command. The below command changes the file to now be executable.

`chmod +x line_follower.py`


There are two optional files. First is roscore, which is the core service of ros. The second is smach_viewer, which allows you to see the state of the state machine.

`roscore`

`rosrun smach_viewer smach_viewer.py`

It's recommended that you run the programs in the order described above, with the exception being `roscore` and `./line_follower`.  Roscore should always be run first, and `./line_follower` should always be ran last.  Assuming everything is running, you are now good to go! Make sure the robot is at the start position of the course.   Make sure to have a seat belt nearby if your laptop is seated on top of the robot. It is also worth noting that the robot can only do one full lap, but it will attempt and fail to do more. To stop the robot press ctrl-c.  Once you are ready to go, simply press the right trigger on the Logitech controller to start the robot

# 5. State Machine
***
![competition report 5 state machine](https://user-images.githubusercontent.com/35471549/70771122-3f3e4200-1d2d-11ea-8496-c076b854ef4e.png)
<div align="center">
  To get a bigger picture, open the above picture in a new tab
</div>
&nbsp; 

The program starts at the WAIT state where it waits for the connected controller's right trigger to be pressed. After the press, the program will go to the FOLLOW_LINE state. The FOLLOW_LINE state and STOP state that are not in a nested state machine, are used in the default behaviour of the robot, if it does not detect any red lines that represent an event. The FOLLOW_LINE state will make the robot follow the white line until it detects enough red pixels. When it does detect enough red pixels, the robot transfers into the STOP state. The STOP state keeps track of and increments the number of red tapes detected. When FOLLOW_LINE goes to the STOP state, the number of red tapes detected goes up by one, and the robot follows the line a little longer and stops. Depending on the red tap count the robot will either switch back to the FOLLOW_LINE state or to one of the nested state machine events. 

## 5.1 Nested State Machine: EVENT_ONE

EVENT_ONE is the first nested state machine to be called. There are three main states in this nested state machine: ROTATE_LEFT, COUNT, ROTATE_RIGHT. The state machine begins at ROTATE_LEFT, where the robot turns 90 degrees left to face the tubes. The state machine then transitions to COUNT, where the the robot produces a certain amount of sounds based off how many individual red shapes it sees. Then the state machine transitions to ROTATE_RIGHT, where the robot turns 90 degrees right to face the white line. Lastly, the state machine transitions to SUCCESS1.

## 5.2 Nested State Machine: EVENT_TWO

EVENT_TWO is called after EVENT_ONE has been completed, and the respective red tape has been detected. There are five main states in this nested state machine: ROTATE_LEFT, FOLLOW, STOP, CHECK, ROTATE_180. The state machine begins at ROTATE_LEFT, where the robot turns 90 degrees left to face the detour white line. The state machine then transitions to FOLLOW, which is exactly the same as FOLLOW_LINE state. The state machine then transitions to STOP, which is also very similar to STOP in the default behaviour. After the robot stops, the robot will be facing the board with shapes. Which means the state machine will transition to CHECK. CHECK makes the robot produce a certain amount of sounds based off how many shapes it sees. CHECK also stores the shape of the green cutout. After checking the state machine then transitions to ROTATE_180, where the robot turns 180 degrees to face the detour line. The state machine then transitions back to FOLLOW, to follow the detour line back to the main line. Then, once again, the state machine transitions to STOP, to stop on the main white line. the state machine, will once again transition to ROTATE_LEFT, so that the robot faces the main white line, putting the robot back on track. Lasty, the state machine transitions to SUCCESS2

## 5.3 Nested State Machine: EVENT_THREE

EVENT_THREE is called after EVENT_FOUR has been completed, and the respective red tape has been detected. There are five main states in this nested state machine: ODOM_FOLLOW, ROTATE_LEFT, CHECK, ROTATE_RIGHT.
The state machine begins at ODOM_FOLLOW. The ODOM_FOLLOW state makes the robot follow the line for a set distance based of the robot's odometer. The state machine then transitions to ROTATE_LEFT, where the robot turns 90 degrees left to face the shape. The state machine then transitions to CHECK, where the robot will make a sound if sees the shape that it saw in event 2. No sound will be made if there is no shape match. The state machine then transitions to ROTATE_RIGHT, where the robot turns 90 degrees right to face the white line again. The state machine will loop back to ODOM_FOLLOW from ROTATE_RIGHT twice running the same states again for the other two shapes. After all the loops have been completed the state machine transitions from ROTATE_RIGHT to SUCCESS3

## 5.4 Nested State Machine: EVENT_FOUR
EVENT_FOUR is called after EVENT_TWO has completed and before EVENT_THREE has started. The state machine starts at LOCALIZE. LOCALIZE first makes the robot move forward and right a certain distance using odometry. After the odometry move, the robot turns 350 degrees to make sure it is localised with the map. After this state, the remaining states in EVENT_FOUR use move base and maps to navigate. So first the bot goes through BOX states 1, 4 and 5 to find the shape detected in part 2 and park. Each box state has a map position and rotation that the bot must achieve. After the bot has achieved a position and rotation goal, each box state checks which shape the robot is facing. If the robot is facing a shape similar to the green shape in EVENT_TWO, a green and orange light is turned on for 1 seconds, while a sound plays, and then shut off. Next, the state machine transitions to the FIND_MAKRERS state. Here it finds the target marker and box. However, the markers will probably be already found after all the movements previously. If the markers are not found, the bot will keep turn 350 degrees to find them and stop after finding all markers. If no markers are found, the state machine goes into the RETURN state. If the markers are found, a green, red light and sound will start up and stop after 2 seconds. The state machine will either go into the BOX8 or BOX2 state based off how the bot needs to push the box. Generally, the bot will go to the BOX state that is closer to the box than the box target position. After moving to the correct spot the state machine will transitions between three states to push the box: MOVE_CLOSE_TO_BOX, PUSH and REVERSE. MOVE_CLOSE_TO_BOX positions the bot in spot with will result in a good box push to the target box position. When in position, the robot will push the box until the box is in the correct position or, the box is not pushing the middle bumper. If the box is not pushing the middle bumper, the bot will go into the REVERSE STATE until it sees the box marker again and transition into MOVE_CLOSE_TO_BOX. If the box is in the correct position after the push, the program transitions to the RETURN state. This state sets a position and rotation goal which brings the robot to the white line, that leads to the red tap, that starts EVENT_THREE. Finally the machine transitions to SUCCESS4. Lasty, the MOVE_CLOSE_TO_BOX state can transition to the RETURN state if the robot cannot reach the optimal push position.

## 5.5 Other Infomation
DONE, DONE1, DONE2, DONE3 and DONE4 states are used for ending the program when the user presses ctrl-c. DONE actually ends the program, but DONE1, DONE2, DONE3 and DONE4 stop their respective nested state machine before moving the robot state to DONE. SUCCESS1, SUCCESS2, SUCCESS3 and SUCCESS4 are used when a nested state machine event has been successful. The SUCCESS states transitions the state machine to the default FOLLOW_LINE state.

# 6. Code and High Level Descriptions
## 6.1 Line Following
The linear speed is constant with line following, however angular speed uses a PD controller. There are a couple of steps in finding the error. First all the white pixels are extracted from the image taken with the secondary Logitech camera. Then, the white pixels in the top 3/4 of the image are removed leaving some pixels at the bottom. Using the remaining pixels an average x-axis white pixel position is generated. If the average is equal the to half the image width, no angular speed is applied. If they are not equal an error is calculated between the two and angular speed is applied accordingly.

This is the part of the code from the FOLLOW_LINE state:
```python3

# Remove pixels from top 3/4's of page
search_top = 3 * h / 4
search_bot = h
bottom_white_mask = self.callbacks.line_white_mask.copy() # line_white_mask gotten from Callbacks class instance which is gotten from the secondary camera
bottom_white_mask[0:search_top, 0:w] = 0
bottom_white_mask[search_bot:h, 0:w] = 0

M = cv2.moments(bottom_white_mask)
if M['m00'] > 0:
    cx = int(M['m10'] / M['m00']) # Get average x-axis white pixel position
    cy = int(M['m01'] / M['m00'])
    # BEGIN CONTROL
    if self.prev_error is None:
        # If change in error has not been calculated
        error = cx - w / 2  # Get error
        rotation = -(self.Kp * float(error))  # Calculate rotation speed with error (P controller)
        self.prev_error = error
    else:
        error = cx - w / 2  # Get error
        rotation = -(self.Kp * float(error) + self.Kd * (error - self.prev_error)) # Calculate rotation speed with error (PD controller)
        self.prev_error = error
    self.twist.linear.x = self.speed  # self.speed is constant
    self.twist.angular.z = rotation
    self.cmd_vel_pub.publish(self.twist)
```
## 6.2 Map Creation and Navigation
### Creation
We are assuming the robot will be run in the second level robotics lab in CSC, so map creation should not matter to you. However, here is how the map was created. Map creation was pretty hard for us. First of all, slam_gmapping and rosbag could not cooperate with each other using real world data for some reason. So we created a separate program to move the bot with a gaming controller and ran slam_gmapping while we controlled the robot. Before we ran slam_gmapping, we ran this for better mapping results: `rosparam set /slam_gmapping/minimumScore 10000`. After generating and saving a rough map with `rosrun map_server map_saver`, we used amcl with the rough map to get a local cost map. We then saved the local cost map. While referencing the local cost map, we used GIMP to edit the map to smooth it out and fix scaling issues. After all that a good map was created.

Here is the final map of the room:

![competition report 5 map](https://user-images.githubusercontent.com/35471549/70299132-45727280-17b1-11ea-9dae-0cc12578512a.png)

### Navigation
navigation was done using SimpleActionClient. To navigate to a certain spot a MoveBaseGoal() instance was filled out sent to the SimpleActionClient instance. To get the information to fill a MoveBaseGoal() instance three steps were done. First the robot was localised using amcl. Then we manually pushed the bot to the target location. Once in location we would copy the last output from the /amcl_pose topic.

Here is a one box state from EVENT_FOUR. Each box state has very similar code. Please don't confuse this state with the 3d box pushing state PUSH. There is no strong relation map navigation wise. The comments describe the class.
```python3
class Box2(smach.State):
    def __init__(self, callbacks):
        smach.State.__init__(self, outcomes=['done4', 'move_close_to_box'])
        self.client = actionlib.SimpleActionClient('move_base', MoveBaseAction)
        #self.client.wait_for_server()
    
        # The block below sets position and orientation which were measured by grabbing the output of /amcl_pose
        self.target = MoveBaseGoal()
        self.target.target_pose.header.frame_id = "map"
        self.target.target_pose.header.stamp = rospy.Time.now()
        self.target.target_pose.pose.position.x = -2.36646936837
        self.target.target_pose.pose.position.y = -1.27823477483
        self.target.target_pose.pose.orientation.x = 0.0
        self.target.target_pose.pose.orientation.y = 0.0
        self.target.target_pose.pose.orientation.z = -0.558697367983
        self.target.target_pose.pose.orientation.w = 0.829371600074

        # Save position globally to be referenced by a different state. (Global variables == bad, we know)
        global box2_position
        box2_position = Point()
        box2_position.x = self.target.target_pose.pose.position.x
        box2_position.y = self.target.target_pose.pose.position.y

        self.callbacks = callbacks
        self.led_pub = rospy.Publisher('/mobile_base/commands/led1', Led, queue_size=1)

    def execute(self, userdata):
        global shutdown_requested

        self.client.send_goal(self.target)
        self.client.wait_for_result()
        print("Goal reached")

        if shutdown_requested:
            return 'done4'
        else:
            return 'move_close_to_box'
```

Here are all the locations for every box state:

![competition report 5 map labelled](https://user-images.githubusercontent.com/35471549/70771260-acea6e00-1d2d-11ea-81e7-2b2c2db5d1bf.png)

## 6.3 Box Pushing
The camera and bumper are mainly used for box pushing. If the target marker and box have been found and the robot has just completed the BOX1 or BOX8 state in EVENT_FOUR, the box pushing loop starts. The loop has three states, MOVE_CLOSE_TO_BOX, PUSH and REVERSE. MOVE_CLOSE_TO_BOX transitions to PUSH, PUSH transitions to REVERSE, and REVERSE transitions to MOVE_CLOSE_TO_BOX. MOVE_CLOSE_TO_BOX positions the bot so that the box is right between it's target position and the bot. PUSH is responsible for pushing the bot and it mainly uses the middle bumper. If the middle bumper has not been pressed at least once for a long time then, the bot has probably missed the box and the state Machine transitions to REVERSE. If the robot does make contact with the box, the robot starts adjusting it's rotation angle and pushes the box until the box reaches it's target position or the middle bumper has not been pressed for 2 seconds. If the bumper has not received a press for a while, the state machine transitions to REVERSE. The REVERSE state involves reversing the bot until the camera can see the box marker. Once the main camera sees the marker the state machine can transition to MOVE_CLOSE_TO_BOX with the new box position data to find the optimal box pushing position. The loop can be stopped if the box has been pushed to it's target location or MOVE_CLOSE_TO_BOX cannot move the robot to the optimal pushing position.

## 6.4 Shape Detection
Shape detection is done by comparing against model images. Within the shape detection folder, there are six images, two triangles, two squares and two circles. Each camera has their own image files because the camera angles are not the same, and so the shapes are percieved differently by the different cameras. The shape detection function takes two parameters, a colour parameter and a camera parameter. The camera is either 1 or 2, the colour is either green or red. A green shape is detected at event two, and a red shape is detected at event three and four. Camera 2 is used for event three, and camera 1 is used for event two and four.

In the algorithm, the program takes 1000 pictures of the shape. If it is not 90% sure that it is a specific shape, it will take another 1000 pictures. The program repreats taking the 1000 pictures until a 90% certainty is reached or the program has attempted to identify the shape 10 times and failed. The function returns the percieved shape or "no shape found" if it does not find a shape.

The current algorithm uses the matchShapes function in the cv2 library.  This has given us the best result for shape detection, and has a very low fail rate.  Prior to using matchShapes, we tried counting the contours in the detected shape.  This proved very difficult, depending on the angle, the number of contours counted changed.  To combat this, we tried to build a classifer.  Each shape had it's own unique fingerprint; which was the average of each contour counted in a 1000-count loop.  The problem was that triangle and square had very similar fingerprints.  Even taking 10 fingerprints could not give a definitive shape.  Whereas with matchShapes we take less than five fingerprints to match.  It gets it correct on the first run over 80% of the time.

## 6.5 Callbacks class
Here is the class that is used by every state. One instance is created and passed to every state in the beginning. This class only has methods that are called with a callback, and the states just use the class instance variables. The comments describe the class. The comments are not in the source code however.
```python3
class Callbacks:
    def __init__(self):
        self.bridge = cv_bridge.CvBridge()
        self.Kp = 1.0/200.0
        self.Ki = 1.0/200.0
        self.Kd = 1.0/200.0
        self.prev_error = None
        self.past_error = []

        self.twist = Twist()

        self.red_mask = None  # Gotten with secondary camera
        self.line_white_mask = None  # Gotten with secondary camera
        self.symbol_red_mask = None  # Gotten with Main camera
        self.symbol_green_mask = None  # Gotten with Main

        self.main_h = None
        self.main_w = None
        self.main_d = None

        self.secondary_h = None
        self.secondary_w = None
        self.secondary_d = None

        self.bot_odom_position = None
        self.bot_odom_heading = None

        self.bot_map_pose = None
        self.bot_map_position = None
        self.bot_map_heading = None

        self.box_marker_id = 2
        self.box_target_marker_id = 20
        self.box_position = None
        self.box_target_position = None

        self.stopWaiting = False

        self.left_bumper_pressed = False
        self.middle_bumper_pressed = False
        self.right_bumper_pressed = False

        self.move_base_status = None

    # Get bot odometry heading and position. Good for rotation states and checking how far the robot has moved
    def odometry_callback(self, msg):
        self.bot_odom_position = msg.pose.pose.position
        yaw = euler_from_quaternion([
            msg.pose.pose.orientation.x,
            msg.pose.pose.orientation.y,
            msg.pose.pose.orientation.z,
            msg.pose.pose.orientation.w
        ])[2]
        self.bot_odom_heading = (yaw + math.pi) * (180 / math.pi)
        return

    # Get map positions of the markers
    def marker_pose_callback(self, msg):
        if len(msg.markers) > 0:
            for marker in msg.markers:
                if marker.id == self.box_marker_id:
                    self.box_position = marker.pose.pose.position
                elif marker.id == self.box_target_marker_id:
                    yaw = euler_from_quaternion([0.0, 0.0, 0.0889745806541, 0.996033897012])[2]
                    heading = (yaw + math.pi) * (180 / math.pi)
                    self.box_target_position = trig.get_point(marker.pose.pose.position, 0.30, heading)

    # Get position of bot within the map
    def bot_map_pose_callback(self, msg):
        self.bot_map_pose = msg
        self.bot_map_position = msg.pose.pose.position
        yaw = euler_from_quaternion([
            msg.pose.pose.orientation.x,
            msg.pose.pose.orientation.y,
            msg.pose.pose.orientation.z,
            msg.pose.pose.orientation.w
        ])[2]
        self.bot_map_heading = (yaw + math.pi) * (180 / math.pi)

    # Check which bumpers have been pressed
    def bumper_callback(self, msg):
        # bumper = 0 = Left
        # bumper = 1 = Middle
        # bumper = 2 = Right
        if msg.bumper == 0:
            self.left_bumper_pressed = bool(msg.state)
        elif msg.bumper == 1:
            self.middle_bumper_pressed = bool(msg.state)
        else:
            self.right_bumper_pressed = bool(msg.state)

    # Used to get the status of a finished move_base goal
    def move_base_status_callback(self, msg):
        # 1 == active
        # 3 == success
        # 4 == aborted
        if len(msg.status_list) > 0:
            self.move_base_status = msg.status_list[0].status
    
    # Used for shape detection and map navigation
    def main_image_callback(self, msg):
        v2.cam1green_callback(msg)  # For shape detection
        v2.cam1red_callback(msg)  # For shape detection
        image = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
        hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)

        self.main_h, self.main_w, self.main_d = image.shape

        upper_red_a = numpy.array([20, 255, 255])
        lower_red_a = numpy.array([0, 200, 60])
        red_mask_a = cv2.inRange(hsv, lower_red_a, upper_red_a)

        upper_red_b = numpy.array([255, 255, 255])
        lower_red_b = numpy.array([150, 200, 60])
        red_mask_b = cv2.inRange(hsv, lower_red_b, upper_red_b)

        self.symbol_red_mask = cv2.bitwise_or(red_mask_a, red_mask_b)

        upper_green = numpy.array([136, 255, 255])
        lower_green = numpy.array([56, 43, 90])
        self.symbol_green_mask = cv2.inRange(hsv, lower_green, upper_green)
        cv2.waitKey(3)

    # Gets the white and red mask for following lines and stopping on or in front of a red lines
    def secondary_image_callback(self, msg):
        v2.logitechRed_callback(msg) # For shape detection =
        image = self.bridge.imgmsg_to_cv2(msg, desired_encoding='bgr8')
        hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)

        self.secondary_h, self.secondary_w, self.secondary_d = image.shape

        #upper_white = numpy.array([360, 20, 255])
        #lower_white = numpy.array([0, 0, 250])
        upper_white = numpy.array([360, 50, 255])
        lower_white = numpy.array([0, 0, 200])
        self.line_white_mask = cv2.inRange(hsv, lower_white, upper_white)

        upper_red_a = numpy.array([20, 255, 255])
        lower_red_a = numpy.array([0, 100, 100])
        red_mask_a = cv2.inRange(hsv, lower_red_a, upper_red_a)

        upper_red_b = numpy.array([255, 255, 255])
        lower_red_b = numpy.array([150, 100, 100])
        red_mask_b = cv2.inRange(hsv, lower_red_b, upper_red_b)
        self.red_mask = cv2.bitwise_or(red_mask_a, red_mask_b)
```
Here is where the methods are called using callbacks. This is in the main function in line_follower.py
```python3
rospy.Subscriber('/move_base/status', GoalStatusArray, callbacks.move_base_status_callback, queue_size=1)
rospy.Subscriber("/mobile_base/events/bumper", BumperEvent, callbacks.bumper_callback, queue_size=1)
rospy.Subscriber('amcl_pose', PoseWithCovarianceStamped, callbacks.bot_map_pose_callback)
rospy.Subscriber('/usb_cam/image_raw', Image, callbacks.secondary_image_callback)
rospy.Subscriber('ar_pose_marker', AlvarMarkers, callbacks.marker_pose_callback)
rospy.Subscriber('camera/rgb/image_raw', Image, callbacks.main_image_callback)
rospy.Subscriber("odom", Odometry, callbacks.odometry_callback)
```