

```shell
cd ~/git/sas_unitree_b1z1_control_template
docker build -f devel/coppeliasim_simros2/Dockerfile -t coppeliasim_simros2 .
```

```shell
cd ~/git/sas_unitree_b1z1_control_template/devel/minimal_example
xhost +local:root
docker compose up --build
```


### Real Platform (Desktop computer 192.168.8.100)

```shell
cd ~/git/sas_unitree_b1z1_control_template/devel/control_example_real_robot_desktop_com
xhost +local:root
docker compose up --build

```

# Real Platform

### Build image on the Desktop computer 

```shell
cd ~/git/sas_unitree_b1z1_control_template/
docker build -f devel/sas_unitree_b1z1_control_template/Dockerfile -t sas_unitree_b1z1_control_template .
```

### Save the image

```shell
docker save -o sas_unitree_b1z1_control_template.tar.gz sas_unitree_b1z1_control_template:latest
```

### Send the image to the White robot (192.168.8.170)

```shell
scp -r sas_unitree_b1z1_control_template.tar.gz unitree@192.168.8.170:/home/unitree/
```

### Enter into the B1 onboard computer

```shell
ssh unitree@192.168.8.170
```

### Load the Docker image

```shell
docker load --input  sas_unitree_b1z1_control_template.tar.gz
```

### Run the container

```shell
./run_container.sh sas_unitree_b1z1_control_template sas_unitree_b1z1_control_template
```


### In the container

```shell
buildros2
source install/setup.bash
ros2 launch control_example control_example_b1z1_white_full_drivers_launch.py
```
