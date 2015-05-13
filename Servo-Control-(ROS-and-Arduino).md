# Summary
In order to localize our RMC robot, we will use a camera to locate ARUCO markers that are glued to the dumping bin. Basically, they're like QR codes that we will see on  the camera and figure out where we are relative to them.

The current design involves mounting a camera on a servo (so it rotates to search for the visual markers). Our software system uses ROS and it runs on the computers (laptop, or ARM boards, etc.) These can't directly control the servos. So I'm interfacing ROS and the servo using a Teensy 3.0 (basically, a super-beefed-up Arduino).

I'm using the rosserial_arduino library to interface with the Teensy. Essentially, what happens is that the Teensy acts like a ROS node, and it can send and receive most kinds of ROS messages (at least the basic ones). All you have to do (after installation and stuff) is to write your code in the Arduino IDE (it's like half-ROS half-Arduino code, i.e. it uses both libraries at the same time), and then upload it to the Teensy. Once the Teensy is running and connected over USB port, you run the rosserial node to translate what the Teensy is saying into standard ROS messages. Now, it's as if your Teensy is a real ROS node sending/receiving ROS messages.


# How do I get started?
* First you need to install the Arduino IDE and the Teensyduino library as described [here](http://www.pjrc.com/teensy/td_download.html).
* Now [set up rosserial_arduino](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup). Note that installation using binaries (section 3.1) will not work according to this [ROS answer](http://answers.ros.org/question/110556/error-creating-ros_lib-with-groovy/?answer=110616#post-id-110616).
* Now you can plug in the Teensy and upload some code to it (you might have to manually press the button during upload).
* Once the Teensy is plugged in and has the code uploaded to it, you need to run the rosserial node so it can relay information from the Teensy to ROS: `rosrun rosserial_python serial_node.py _port:=/dev/ttyACM0`.

# Tasks
 - [x] Instead of an Arduino, I'm attempting to use a [Teensy 3.0](http://www.pjrc.com/teensy/index.html), since it's mostly compatible with Arduino. Confirmed working with rosserial.
 - [x] Simple servo controller (ADC) with ~~feedback (hacked from linear potentiometer in servo).~~ We decided to go without feedback, because we can keep the servo motion increments (sweep-like) small enough so that we assume our servo position is the same as the command we give it.
 - [x] incorporate feedback to broadcast transform for camera frame
 - [x] Subscribe to ARUCO transform message to determine how to rotate servo.

# Specs for teensy node (not finalized yet)
## Subscribed Topics
* `/transform` from ARUCO node of type `geometry_msgs/TransformStamped`: This transform message contains the tf from camera to the ARUCO board. The node calculates the yaw angle error using arctan(x/z), where x and z are obtained from the transform message. If the angle error is greater than some threshold, then turn the servo in that direction.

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
- [ ] ~~handle multiple ARUCO boards~~
- [ ] ~~consider delay before broadcasting tf (to make sure servo reaches that position before broadcasting)~~
- [x] ~~fix inconsistent Timer1 interrupt value. This might be an issue with rosserial or with Servo library.~~ **(using IntervalTimer instead)
- [x] ~~stop rotating upon immediate loss of aruco board (two-stage lost_callback). This is to minimize movement so we can re-find the aruco target. If we still can't find it, we go back to sweep.~~ **implemented two-stage mode with it first sweeping and then publishing lost message after a longer period.