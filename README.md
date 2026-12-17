# cruisecontrol

A ROS 1 (catkin) package with one node. The node is a proportional cruise
controller: it compares the vehicle's longitudinal speed with a commanded set
speed and publishes a saturated acceleration command.

The C++ source was generated from the Simulink model `cruisecontrol` (model
version 1.42, Simulink Coder R2025b). To change the controller, edit the
Simulink model and generate the code again. Changes made by hand to the
generated files are lost when the code is generated again.

## Node: `cruisecontrol`

The default node name is `cruisecontrol`. A launch file can override it with `name=`.

### Subscribed topics

| Topic             | Type              | Units | Description |
|-------------------|-------------------|-------|-------------|
| `car/state/vel_x` | `std_msgs/Float64` | m/s   | Current longitudinal speed of the ego vehicle. |
| `acc/set_speed`   | `std_msgs/Int16`   | m/s   | Desired cruise speed. It is an integer, so the resolution is 1 m/s. |

### Published topics

| Topic       | Type               | Units | Rate  | Description |
|-------------|--------------------|-------|-------|-------------|
| `cmd_accel` | `std_msgs/Float64` | m/s²  | 20 Hz | Commanded longitudinal acceleration, saturated to the range [-3.0, 1.5]. |

All topic names are relative, so they resolve in the node's namespace and can
be remapped. Every publisher and subscriber uses a queue size of 1.

### Parameters

None.

## Behavior

At each step (every 50 ms, from a ROS wall timer, which gives 20 Hz) the node:

1. Reads the latest message on each subscribed topic. If no new message has
   arrived since the last step, it keeps the last value it received. Before
   the first message arrives, the value is 0.
2. Computes the control law:

   ```
   cmd_accel = clamp( 0.8 * (set_speed - vel_x), -3.0, 1.5 )
   ```

   | Constant | Value | Units |
   |----------|-------|-------|
   | Proportional gain | 0.8 | 1/s |
   | Max acceleration | 1.5 | m/s² |
   | Max deceleration | -3.0 | m/s² |

3. Publishes `cmd_accel`.

The node publishes at 20 Hz whether or not its input topics are publishing. Until
`acc/set_speed` receives a message, the set speed is 0. In that case the node
commands deceleration whenever the vehicle is moving.

## Build and run

```bash
cd ~/catkin_ws
catkin_make            # or: catkin build cruisecontrol
source devel/setup.bash

rosrun cruisecontrol cruisecontrol
# Give it a set speed of 30 m/s:
rostopic pub acc/set_speed std_msgs/Int16 "data: 30" -r 10
```

Dependencies: `roscpp`, `std_msgs`.
