Welcome to the sas_unitree_b1z1_control_template wiki!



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
python3 -m pip install pyzmq cbor2 dqrobotics
```