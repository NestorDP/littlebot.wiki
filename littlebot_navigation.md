# littlebot_navigation

No pacote littlebot_navigation estão os arquivos responsáveis por...

A estrutura de diretórios do pacote littlebot_navigation é apresentada abaixo:

```text
littlebot_navigation/
├── config/
|   ├── costmap_common.yaml
|   ├── costmap_global_ranger.yaml
|   ├── costmap_global_static.yaml
|   ├── costmap_local.yam
|   └── planner.yaml
├── launch/
|   └── little_move_base.launch
├── CMakeLists.txt
└── package.xml
```

## littlebot_world.launch

Arquivo de configuração para o mundo ultilizado na simulação do littlebot

## navigation.launch

Launch file responsável por iniciar a simulação detales do arquivo pode ser visto abaixo:

```xml
  <arg name="paused"        default="false"/>
  <arg name="use_sim_time"  default="true"/>
  <arg name="gui"           default="true"/>
  <arg name="headless"      default="false"/>
  <arg name="debug"         default="false"/>
  <arg name="model"         default="$(find littlebot_description)/urdf/littlebot.xacro"/>
```

Nas primeras linhas do código são passados valores para argumentos que serão ultilizados pelos nós que serão iniciados. Os argumentos podem receber valores diferente no memento em que o launch é chamado pelo terminal, por exemplo:

```bash
roslaunch littlebot_navigation navigation.launch paused:=true
```

``` xml
  <include file="$(find navigation_ros)/launch/empty_world.launch">
    <arg name="world_name"    value="$(find littlebot_navigation)/worlds/basic.world"/>
    <arg name="debug"         value="$(arg debug)" />
    <arg name="gui"           value="$(arg gui)" />
    <arg name="paused"        value="$(arg paused)"/>
    <arg name="use_sim_time"  value="$(arg use_sim_time)"/>
    <arg name="headless"      value="$(arg headless)"/>
  </include>
```

No código acima o mundo é lançado à simulação.

``` xml
  <param name="robot_description" command="$(find xacro)/xacro $(arg model)"/>
```