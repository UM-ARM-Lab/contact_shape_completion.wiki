These are instructions for how to launch the live shape completion using the kinect

`roslaunch shape_completion_visualization live_shape_completion.launch`

Start the Kinect
```
ssh loki
rcblizzard
roslaunch mps_launch_files kinect_vicon_real_robot.launch pov:="victor_head"
```

Start the segmenter
```
ssh armada
(Verify gpu and rosmaster)
roslaunch object_segmentation ycb_segmentation.launch
```


Start the shape completer (Work in progress)
```
shape_completion_robot_demo/wip_contact_demo.py
```
