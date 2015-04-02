# Summary
We will need to control a servo (and get feedback) that rotates the mounted camera. This will be done through a ROS node that talks to an Arduino, most likely using [rosserial_arduino](http://wiki.ros.org/rosserial_arduino).

* First you need the Arduino IDE and the [Teensyduino](http://www.pjrc.com/teensy/td_download.html) installed.
* Now [setup rosserial_arduino](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup). Note that installation using binaries will not work according to this [ROS answer](http://answers.ros.org/question/110556/error-creating-ros_lib-with-groovy/?answer=110616#post-id-110616).
* Once the Teensy is plugged in and has the code uploaded to it, you need to run the rosserial node so it can relay information from the Teensy to ROS: `rosrun rosserial_python serial_node.py _port:=/dev/ttyACM0`.

# First attempt: using a Teensy
 - [x] Instead of an Arduino, I'm attempting to use a [Teensy 3.0](http://www.pjrc.com/teensy/index.html), since it's mostly compatible with Arduino. Confirmed working with rosserial.
 - [x] Simple servo controller (ADC) with ~~feedback (hacked from linear potentiometer in servo).~~ We decided to go without feedback, because we can keep the servo motion increments (sweep-like) small enough so that we assume our servo position is the same as the command we give it.
 - [x] incorporate feedback to broadcast transform for camera frame
 - [ ] Subscribe to ARUCO transform message to determine how to rotate servo.

# Specs for teensy node (not finalized yet)
## Subscribed Topics
* `/transform` from ARUCO node of type `geometry_msgs/TransformStamped`: This transform message contains the tf from camera to the ARUCO board. The node will extract the y-component of this tf and based on this value, will control the servo to go left or right. For now, we will simply check whether the transform (and hence, the board relative to the camera) is to the left or to the right (using just one dimension), and that will determine what direction (not angular speed) we will rotate the servo at. Also, once the transform is within a certain threshold of the center, we will not rotate (to avoid jittering back and forth trying to center it).

## Published TF (no topics)
* parent: servo_mount
* child: camera
The node uses the position of the servo to determine its rotation angle, and then broadcast a TF based on that.

# Miscellaneous Tips
* If you have trouble uploading the code to the Teensy, and it complains about the board not responding to USB-based request (even if you're pressing the button), just make sure your permissions when running the Arduino program are good (just use `sudo` as a hack).
* If the rosserial node complains about not being able to sync with the device, just make sure your node executes the spin (you can't omit that).

# TODO
- [ ] fix stupid udev rules so that I don't have to use `/dev/ttyACM0` every time (does it change based on host device?)
- [ ] fix permission error so I don't need to run Arduino using `sudo`