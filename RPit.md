The RPit

Resources go here.

Here are some now:

1 to start the robot open three terminal windows:

the first to run roscore

the second to run:

rosrun rosserial_python serial_node.py /dev/ttyACM1

the third to run:

roslaunch realsense2_camera rs_camera.launch filters:=pointcloud


2

3

4

5

Return to top
[Return to top](https://github.com/xibrah/Golem-frameout/wiki)
