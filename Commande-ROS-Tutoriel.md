Voici la liste des commandes à effectuer dans l'ordre pour accéder aux commandes du TurtleBot 3 avec ROS

0. Allumer le Meerkat. Attendre qu'il se connecte au wifi (peut prendre plus d'une minute)

1. lancer la machine virtuelle

2. Ouvrir un terminal 
- lancer roscore: `roscore`

3. ouvrir un nouveau terminal 
- lancer la commande `ssh pi@10.40.22.15`

4. ouvrir un nouveau terminal 
- lancer la commande `bin/bringup-robot.sh`

5. ouvrir un nouveau terminal
- lancer la commande `ssh pi@10.40.22.15 ` 
- lancer la commande `bin/bringup-camera.sh`

6. ouvrir un nouveau terminal
- lancer la commande `bin/bringup` 

7. ouvrir un nouveau terminal
- lancer la commande `rviz` 
- lancer la commande `rqt`