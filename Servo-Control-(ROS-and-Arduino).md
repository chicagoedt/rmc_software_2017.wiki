# Summary
We will need to control a servo (and get feedback) that rotates the mounted camera. This will be done through a ROS node that talks to an Arduino, most likely using [rosserial_arduino](http://wiki.ros.org/rosserial_arduino).

* [Setup Link](http://wiki.ros.org/rosserial_arduino/Tutorials/Arduino%20IDE%20Setup). Note that installation using binaries will not work according to this [ROS answer](http://answers.ros.org/question/110556/error-creating-ros_lib-with-groovy/?answer=110616#post-id-110616).

# First attempt: using a Teensy
Instead of an Arduino, I'm attempting to use a [Teensy 3.0](http://www.pjrc.com/teensy/index.html), since it's mostly compatible with Arduino.