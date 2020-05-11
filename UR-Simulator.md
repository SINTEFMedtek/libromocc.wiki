In order to run the code without connecting to a physical robot, it is possible to use the simulator provided by 
Universal robots. It can be downloaded from their [support site](https://www.universal-robots.com/download/).

### Download steps:
* **Select robot type**: Choose the control box you want to simulate. The module libromocc should support both control boxes, and is tested with CB-Series version 3.0.X and e-Series 5.3.0. 
* **Select type of download**: Select _Software_
* **Select type of software**: Select _Offline simulator_
* **Select operating system**: The simulators supports some versions of Linux, but we have experienced some issues with Ubuntu 18 and newer java versions. To avoid this, it is possible to choose the _Non Linux_ and install this on a virtual machine. We have tested this with [VMWare player](https://my.vmware.com/en/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/15_0) as suggested by Universal robots in the install description.

### Setting up the simulator on a Virtual machine
Follow the instructions provided [here](https://www.universal-robots.com/download/?option=50692#section41570).

Power on the virtual machine, and select the UR robot to use by clicking the desktop icon (either URSim UR5 or URSim UR10). A new window similar to the following should pop up: 

[[images/ur_sim_startup.png|width=512px]]

Click the red bottom next to "Power off" and follow the instructions to initialize the robot. After the brakes 
are released and the robot is in Normal mode, exit and change to Move tab for visualization. The window should
now look similar to:

[[images/ur_sim_move_tab.png|width=512px]]

### Connecting to the machine from libromocc
An easy way to find the IP of the VM is to open the terminal (CTRL+ALT+T) and run ```ifconfig```. It is listed
under inet addr for the ethernet link, e.g. ```inet addr:192.168.153.131```. Copy this IP and use it with the example code provided in the repository to get started.

### Example
```
#include "romocc/Robot.h"
using namespace romocc;

auto robot = Robot::New();
robot->configure(Manipulator(), "192.168.153.131", 30003);
robot->connect()

std::cout << robot->getCurrentState()->getJointConfig << std::endl;

```

