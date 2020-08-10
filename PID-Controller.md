# PID Controller

## What is a PID Controller?

A PID controller, or Proportional Integral Derivative Controller, is a type of control mechanism that uses feedback loops where continual modulated control is desirable. PID has seen widespread use in robotics, industrial control systems, and other applications for precise and optimized control. Though the basic form only has 3 adjustable constants, one each for P, I, and D, their interaction is capable of outstanding results for complicated dynamic systems, and much work has been done to develop tuning methods.

A continually calculated error serves as input to the system. At a basic level, the proportional component takes into consideration the size of the current error, and contributes a proportional response. The integral term considers the accumulated error over time. The derivative error factors in the change in error. Together, an aggregate response is designed to reduce the error, thus bringing the system to its desired setpoint. Not all systems require the use of all 3 terms for acceptable performance. For instance, a PI controller does not consider the derivative of the error.

To learn more, see the [Wikipedia page](https://en.wikipedia.org/wiki/PID_controller)

## How sciencebot Uses PID Controllers

PID control is useful for vehicle movement and orientation.

Firstly, an angular controller (whose input is the difference between the vehicle's current heading and its desired heading) can be used to instruct the vehicle to rotate to a desired heading in an efficient manner.

A linear controller can be used to inform the vehicle how fast to move based on an error of distance to the target location.

When these two controllers are combined, a waypoint seeking control system can be developed to move your vehicle to a desired location. A well tuned system will not only efficiently navigate to the waypoint, but is also robust to differences between theoretical motion and real movement. On each loop, the PID controller gets a chance to adjust its response based on new error feedback.

Experience this waypoint system in action with the ROS turtlesim demo, and play with the control parameters yourself! See README section turtlesim PID Control.

Vehicles with wheel encoders are often implement velocity PID, which you can learn more about (here)[https://deltamotion.com/support/webhelp/rmctools/Controller_Features/Control_Modes/Velocity_PID.htm]