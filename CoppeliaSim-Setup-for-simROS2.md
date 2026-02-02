## Add the following lines in COPPELIASIM_ROOT_DIR/programming/ros2_packages/sim_ros2_interface/meta/interfaces.txt

```txt
std_msgs/msg/MultiArrayLayout
std_msgs/msg/MultiArrayDimension
std_msgs/msg/Float32MultiArray
std_msgs/msg/Float64MultiArray
geometry_msgs/msg/PoseStamped
geometry_msgs/msg/TwistStamped
sensor_msgs/msg/JointState
```

## Set the paths and build

```shell
# Set the correct path
export COPPELIASIM_ROOT_DIR=~/Downloads/CoppeliaSim_Edu_V4_7_0_rev4_Ubuntu24_04
export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:$COPPELIASIM_ROOT_DIR
export CoppeliaSim_DIR=$COPPELIASIM_ROOT_DIR
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$COPPELIASIM_ROOT_DIR
export QT_QPA_PLATFORM_PLUGIN_PATH=$COPPELIASIM_ROOT_DIR
```


```shell
cd $COPPELIASIM_ROOT_DIR/programming/ros2_packages
colcon build
```