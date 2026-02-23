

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

