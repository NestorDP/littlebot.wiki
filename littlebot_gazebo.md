# littlebot_gazebo

O pacote littlebot_gazebo...

A estrutura de diretórios do pacote littlebot_gazebo é apresentada abaixo:

```text
littlebot_gazebo/
├── launch/
|   ├── gazebo.launch
|   └── littlebot_world.launch
├── world/
|   └── basic.world
├── CMakeLists.txt
└── package.xml
```

## littlebot.rviz

Arquivo de configuração do ambiente Rviz

## littebot_rviz.launch

Com esse launch file você pode testar o modelo do littlebot direto no Rviz sem precisar rodar a simulação ou o robô físico,esta pode ser uma maneira prática de fazer um teste prévio do seu modelo.

O launch carrega o robot_description no servidor de parâmetros do ROS, através do comando abaixo:

```xml
  <param name="robot_description"
    command="$(find xacro)/xacro --inorder '$(find littlebot_description)/urdf/littlebot.xacro'" />
```

O nó abaixo cria uma interface gráfica para que você possa testar as junstas móveis do robô.

``` xml
  <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
    <param name="use_gui" value="TRUE"/>
  </node>
```

``` xml
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>
```

> _Dica !_
>
> Use este launch para testar o modelo de seu robô.