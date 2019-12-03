**Installation de Gazebo**
>_Référence des commandes : https://github.com/weihangChen/ros_docker_gui/blob/master/commands.md_
* Télécharger https://github.com/weihangChen/ros_docker_gui
* Extraire, ouvrir un powershell dedans
* `docker build -t rosgui .`
* `set-variable -name DISPLAY -value host.docker.internal:0.0`
* `docker run --name rosgui -it --privileged -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix rosgui`
* `source /opt/ros/melodic/setup.bash`
* `roscore`
* Relancer XLaunch en décochant l'option "native openGL" sur la dernière page
* ouvrir un nouveau powershell
* `docker exec -it rosgui bash`
* `gazebo`


**Pour relancer Gazebo**
* Ouvrir un powershell
* `Docker container start rosgui`
* `docker exec -it rosgui bash`
* `source /opt/ros/melodic/setup.bash`
* `roscore`
* Lancer Xlaunch en décochant l'option "native openGL" sur la dernière page
* Ouvrir un second powershell
* `docker exec -it rosgui bash`
* `gazebo`