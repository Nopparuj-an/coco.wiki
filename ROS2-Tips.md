## Getting Started with ROS

1. create a folder `/FRA501_ws`
2. create `/src` in `/FRA501_ws`
3. edit `~/.bashrc`
```bash
source /opt/ros/humble/setup.bash
source ~/FRA501_ws/install/setup.bash
```
4. in `/FRA501_ws` folder, run
```bash
colcon build
```
5. in `/src` folder, run
```bash
git clone https://github.com/tchoopojcharoen/turtlesim_plus
```
6. go back to `/FRA501_ws`, run build. Or use `coco`, [Get it here](https://github.com/Nopparuj-an/coco)
```bash
colcon build
```
7. run
```bash
ros2 run turtlesim_plus turtlesim_plus_node.py
```

***

## Exploring ROS2 Command

While the `turtlesim_plus` is running:
- Show available node
```bash
ros2 node list
```
- Show node info
```bash
ros2 node info /turtlesim_plus_node
```
- Show node graph
```bash
ros2 run rqt_graph rqt_graph
```
- Show available topic
```bash
ros2 topic list
```
- Read from topic
```bash
ros2 topic echo /mouse_position
```
- Show topic type
```bash
ros2 topic type /mouse_position
```
- Send command to turtle
```bash
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "linear:
  x: 0.5
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.5"
```
- Show available service
```bash
ros2 service list
```
- Show service type
```bash
ros2 service type <something>
```
- Call service
```bash
ros2 service call <something> std_srvs/srv/Empty
```
- Show available parameter
```bash
ros2 param list
```
- Show parameter value
```bash
ros2 param get /turtlesim_plus_node background_r
```
- Set parameter value
```bash
ros2 param set /turtlesim_plus_node background_r 255
```

***

## Building package

1. Install the tool
```bash
git clone https://github.com/tchoopojcharoen/ROS2_pkg_cpp_py
```
2. Use the tool
```bash
. ROS2_pkg_cpp_py/install_pkg.bash FRA501_ws/ my_controller
```
3. This should run without issue
```bash
ros2 run my_controller dummy_script.py
```
4. Now edit `dummy_script.py` node.

***

**Adding more script to a package**
1. Create the file. For example in `src/my_controller/scripts/my_controller.py`
2. Add the file to `CMakeLists.txt` of that package folder.

***

## Creating custom msg and srv

Reference https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html
1. While inside `FRA501_ws/src/`, run
```bash
ros2 pkg create --build-type ament_cmake my_controller_interface
```
2. Create `srv` folder inside `my_controller_interface`
3. Create `SetTarget.srv` inside `srv` folder
4. Write the service file
```yaml
geometry_msgs/Point target
---
bool result
```
5. Edit `CMakeLists.txt` of `my_controller_interface` and add
```cmake
find_package(geometry_msgs REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "srv/SetTarget.srv"
  DEPENDENCIES geometry_msgs # Add packages that above messages depend on, in this case geometry_msgs for Sphere.msg
)
```
6. Edit `package.xml` of `my_controller_interface` and inside `<package>`, add
```xml
<depend>geometry_msgs</depend>
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```
7. After building, you can now use the service in `my_controller` package
```py
from my_controller_interface.srv import SetTarget
```

***

## Receiving parameters in a node

1. Import
```py
from rclpy.parameter import Parameter
```
2. Initialize
```py
self.declare_parameter('length',3.0)
self.declare_parameter(‘area’,12.0)
```
3. Get
```py
L = self.get_parameter('length').value
p = Parameter('area', Parameter.Type.DOUBLE, L*W)
```
4. Set
```py
self.set_parameters([p])
```

***

## Creating Launch Script

1. Download `https://github.com/kittinook/FRA501/tree/launch-exercise`
2. Launch `turtlesim`
```sh
ros2 run turtlesim turtlesim_node
```
3. Launch Controller
```sh
ros2 run turtlesim_control controller.py --ros-args -r __ns:=/turtle1 -p angular_gain:=10.0
```
4. Launch Scheduler
```sh
VP_FILE=~/FRA501_ws/src/turtlesim_control/via_point/via_point_01.yaml
ros2 run turtlesim_control scheduler.py --ros-args -r __ns:=/turtle1 -f $VP_FILE
```

***

## Creating Launch Script

1. In `turtlesim_control` create folder `launch` and add it to `cmakelist`