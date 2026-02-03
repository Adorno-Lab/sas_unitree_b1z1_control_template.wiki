

Define Python path in the `usrset.txt`

To know where the `usrset.txt` is, you can type in the Lua commander the following:

```shell
sim.getStringParam(sim.stringparam_usersettingsdir)
```

```shell
vim .CoppeliaSim/usrset.txt 
```

```python3
defaultPython = /home/juanjqo/coppeliasim_venv/bin/python3 // e.g. c:/Python38/python.exe
```

Create a virtual environment

```shell
cd ~
python3 -m venv coppeliasim_venv
```

Activate the venv
```shell
cd ~
source coppeliasim_venv/bin/activate
```

Install dependencies

```shell
cd ~ /coppeliasim_venv/bin
python3 -m pip install pyzmq cbor2 dqrobotics setuptools pyyaml
```

### Minimal Example

```python3
import time

def sysCall_init():
    print("From non-threaded Python child script, sysCall_init")
    sim = require('sim')
    simUI = require('simUI')
    xml ='<ui title="Custom UI"> <button text="Click me!" on-click="systemCallback"/> </ui>'
    global ui
    ui=simUI.create(xml)

def sysCall_actuation():
    print("From non-threaded Python child script, sysCall_actuation, sim time: {:.3f}".format(sim.getSimulationTime()))

def sysCall_sensing():
    print("From non-threaded Python child script, sysCall_sensing, sim time: {:.3f}".format(sim.getSimulationTime()))

def sysCall_cleanup():
    print("From non-threaded Python child script, sysCall_cleanup")
    simUI.destroy(ui)

def systemCallback(ui,button):
    startTime = time.time()
    print("button was clicked!")
    print("Elapsed time: {:.3f}".format(time.time() - startTime))
```


### Output

```shell
From non-threaded Python child script, sysCall_init
From non-threaded Python child script, sysCall_actuation, sim time: 0.000
From non-threaded Python child script, sysCall_sensing, sim time: 0.000
From non-threaded Python child script, sysCall_actuation, sim time: 0.050
```


### Minimal Example using rclpy

```python
import rclpy
from rclpy.node import Node

class PrintForever(Node):
    """A ROS2 Node that prints to the console periodically."""

    def __init__(self):
        super().__init__('print_forever')
        timer_period: float = 0.5
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.print_count: int = 0

    def timer_callback(self):
        """Method that is periodically called by the timer."""
        #self.get_logger().info(f'Printed {self.print_count} times.')
        self.print_count = self.print_count + 1
        print(f"Printed {self.print_count} times.'") 



def sysCall_init():
    
    self.ros_initialized = False
    self.print_forever_node = None
    try:
        if not self.ros_initialized:
            rclpy.init()
            self.ros_initialized = True
        
        # Create node only once
        if self.print_forever_node is None:
            self.print_forever_node = PrintForever()
            
        print("ROS 2 node initialized successfully")
        
    except Exception as e:
        print(f"Error initializing ROS 2: {e}")

def sysCall_actuation():
    
    # Process ROS 2 callbacks (non-blocking)
    if self.print_forever_node is not None:
        rclpy.spin_once(self.print_forever_node, timeout_sec=0.0)
       

def sysCall_sensing():
    # put your sensing code here
    pass

def sysCall_cleanup():
    
    # Clean up ROS 2 resources
    if self.print_forever_node is not None:
        self.print_forever_node.destroy_node()
        self.print_forever_node = None
    
    if ros_initialized:
        rclpy.shutdown()
        ros_initialized = False
        
    print("ROS 2 cleaned up")
```