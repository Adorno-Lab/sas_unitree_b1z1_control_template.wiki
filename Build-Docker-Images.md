

```shell
cd ~/git/sas_unitree_b1z1_control_template
docker build -f devel/coppeliasim_simros2/Dockerfile -t coppeliasim_simros2 .
```

```shell
cd ~/git/sas_unitree_b1z1_control_template/devel/minimal_example
xhost +local:root
docker compose up
```