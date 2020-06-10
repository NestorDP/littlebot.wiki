# Instalação

## Dependências

Pacote [range_sensor_layer](https://github.com/DLu/navigation_layers) a partir do seu workspace insira os seguintes comandos:

```bash
cd src
git clone https://github.com/DLu/navigation_layers.git
cd ..
catkin_make
```
Para as outras dependências:

```bash
sudo apt install ros-$ROS_DISTRO-robot-localization ros-$ROS_DISTRO-move-base ros-$ROS_DISTRO-controller-manager ros-$ROS_DISTRO-diff-drive-controller ros-$ROS_DISTRO-rqt-controller-manager ros-$ROS_DISTRO-people-msgs ros-$ROS_DISTRO-dwa-local-planner ros-$ROS_DISTRO-hector-gazebo-plugins
```

### Prerequisitos

Para testar o Littlebot em seu sistema você precisa ter instalado o ROS ([melodic](http://wiki.ros.org/melodic/Installation) recomendado). Um erro pode acontecer ao tentar vizualizar o modelo no RVIZ caso isso ocorra pode ser necessário mudar uma variável de ambiente, como segue abaixo:

```bash
export LC_NUMERIC="en_US.UTF-8"
```

### Rodando a simulação

Para simular o Littlebot, o primeiro passo é criar um [workspace ROS](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

```bash
mkdir -p ~/littlebot_ws/src
cd littlebot_ws
catkin_make
```

Após criar o workspace fazer o clone do repositório

```bash
cd src
git clone https://github.com/NestorDP/littlebot.git
cd ..
catkin_make
```

Para rodar a simulção no Gazebo

```bash
roslaunch littlebot_gazebo gazebo.launch
```
