# Controls

The control system is tasked with listening to desired setpoint commands from the planner and continually producing an effort (force/torque) that is deemed most likely to guide the AUV towards the desired setpoint.

## Table of Contents
- [Overview](#overview)
- [Usage](#usage)
- [Nodes](#nodes)
- [Launch Files](#launch-files)
- [Configuration](#configuration)
- [Dependencies](#dependencies)
- [Contributing](#contributing)
- [License](#license)

## Overview
The controls package has 2 modes of operation: State mode and Superimposer mode. In either case, the control system runs an [action server](http://wiki.ros.org/actionlib) that listens to commands from an action client in the planner package. When the server receives a command, it is processed depending on the mode of operation.

### State Mode
When in state mode the control systems has 3 layers:
1. State Server: The state server listens to state goals from the planner. State goals contain 4 optional degrees of freedom: x,y,z, and orientation. They are optional in the sense that not all DOFs need to be enabled. If a DOF is not enabled, then the control system makes no effort to adjust the AUV's pose in that DOF. For example, if the state server receives a state goal that only specifies a z position, the AUV will descend or ascend to the corresponding depth while not controlling its x and y position or orientation. After receiving a goal, the state server publishes setpoints to the PID nodes. It monitors the progress of the goal and informs the planner when the goal pose has been achieved and maintained for a certain period of time.
2: PID nodes: There are 4 PID nodes: x,y,z and orientation. 

## Usage
Provide instructions on how to use the package once it's installed. This could include how to import/use the package in your code, and any necessary configurations.

## Nodes
List and briefly describe the main ROS nodes included in the package. You can include information about what each node does and how they interact.

### Node 1
Description of what this node does.

### Node 2
Description of what this node does.

## Launch Files
List and describe any important ROS launch files provided by the package. Explain what each launch file is responsible for and how to use them.

## Configuration
If your package has configurable parameters, explain how to configure them. This could involve editing configuration files or using ROS parameter tools.

## Dependencies
List any external dependencies or ROS packages that your package relies on. This will help users understand what needs to be installed for your package to work correctly.

## Contributing
Provide guidelines for others who want to contribute to the development of this package. This could include information on how to submit bug reports, feature requests, and pull requests.

## License
Specify the license under which your package is released. You can use a license badge here for clarity.
