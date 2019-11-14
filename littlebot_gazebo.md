# littlebot_gazebo

No pacote littlebot_gazebo estão os arquivos responsáveis por lanar o modelo do robô e do mundo no gazebo.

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

## littlebot_world.launch

arquivo

## gazebo.launch

Launch file responsável por iniciar a simulação detales do arquivo pode ser visto abaixo:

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