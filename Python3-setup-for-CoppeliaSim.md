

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