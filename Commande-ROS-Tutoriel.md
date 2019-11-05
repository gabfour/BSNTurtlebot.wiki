Voici la liste des commandes à effectuer dans l'ordre pour accéder aux commandes du TurtleBot 3 avec ROS

0. Allumer le Meerkat. Attendre qu'il se connecte au wifi (peut prendre plus d'une minute)

1. lancer la machine virtuelle

2. Ouvrir un terminal 
- 2.1 lancer roscore: `roscore`

3. ouvrir un nouveau terminal 
- 3.1 lancer la commande `ssh pi@10.40.22.15`

4. ouvrir un nouveau terminal 
- 4.1 lancer la commande `bin/bringup-robot.sh`

5. ouvrir un nouveau terminal
- 5.1 lancer la commande `ssh pi@10.40.22.15 ` 
- 5.2 lancer la commande `bin/bringup-camera.sh`

6. ouvrir un nouveau terminal
- 6.1 lancer la commande `bin/bringup` 

7. ouvrir un nouveau terminal
- 7.1 lancer la commande `rviz` 
- 7.2 lancer la commande `rqt`