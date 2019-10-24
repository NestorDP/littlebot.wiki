# Pacotes

Nessa página você entenderá a estrutura dos pacotes do robô littlebot e como esles se relacionam, as mensagens geradas, nós e tudo que precisa saber para entender seu funionamento.


## littlebot_description

O pacote littlebot_description é o local onde se encontra a descrição do modelo do robô que será representado de forma gráfica no gazebo e/ou Rviz e de forma lógica em toda estrutura do ROS, através da árvore de TF. 

A estrutura de diretórios do pacote littlebot_description é apresentada abaixo:

littlebot_description
    |-> launch
    |       |--littlebot.rviz
    |       |--littlebot_rviz.launch
    |-> meshes
    |       |--(arquivos .dae do modelo)
    |-> urdf
    |       |--littlebot.xacro
    |       |--rodas.xacro
    |       |--sonar.xacro

### littlebot.rviz

Arquivo de configuração do ambiente Rviz

### littebot_rviz.launch

Com esse launch file você pode testar o modelo do littlebot direto no Rviz sem precisar rodas a simulação ou o robô físico,esta pode ser uma maneira prática de fazer um teste prévio do seu modelo.

O launch carrega o robot_description no servidor de parâmetros do ROS, através do 


```xml
<?xml version="1.0"?>
<launch>
  <param name="robot_description"
    command="$(find xacro)/xacro --inorder '$(find littlebot_description)/urdf/littlebot.xacro'" />

  <!-- send fake joint values -->
  <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
    <param name="use_gui" value="TRUE"/>
  </node>

  <!-- Combine joint values -->
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>

  <!-- Show in Rviz   -->
  <node name="rviz" pkg="rviz" type="rviz" args="-d $(find littlebot_description)/launch/littlebot.rviz"/>

</launch>
```