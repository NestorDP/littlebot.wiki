# TUTORIAL

## Simulção gazebo

Para a rodar a simulação no gazebo abra um terminal (_Ctrl+t_) e execute o comando:

```bash
roslaunch littlebot_gazebo gazebo.launch
```

Ao ser executado o comando abre o gazebo com a simulação do littlebote, como mostra a figura abaixo

![gazebo](https://ap.imagensbrasil.org/images/2020/03/22/gazebo_littlebot.png)

Em seguida, em outro terminal, rode o launch para lançar o _Rviz_ e o _rqt

```bash
roslaunch littlebot_gazebo gazebo.launch
```

Através do Rviz e do rqt podemos interagir com a simulção, permitindo vizualizar a resposta de sensores, movimentação do modelo no mapa...

![rviz](https://ap.imagensbrasil.org/images/2020/03/22/rviz_littlebot.png)

![rqt](https://ap.imagensbrasil.org/images/2020/03/22/rqt.png)

## Navigation