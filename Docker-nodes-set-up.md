 Largement inspiré de https://mbaron.developpez.com/tutoriels/ros/environnement-developpement-ros-docker/ qui détaille l’installation sur Linux. Je vous invite à le lire en parallèle pour comprendre ce que vous faîtes.

**Installation de Docker Desktop**

Installation simple, aucune config particulière de mémoire, (ne pas utiliser de conteneur windows)

Installation de la dernière version depuis:
https://docs.docker.com/v17.12/docker-for-windows/install/#download-docker-for-windows
"Get Docker for Windows (Stable)”

Mais comme mon windows n’est pas à jour, j’ai installé la version 2.0.0.3 depuis:
https://docs.docker.com/docker-for-windows/release-notes/


**Dossier dev**

Créer un dossier de travail, par exemple “C:/dev”

Créer les deux fichiers suivants.
Attention !!!  Ces 2 fichiers doivent être en format Unix au niveau des retours à la ligne (EOL). Sur notepad++ : “Édition”, “Convertir les sauts de ligne”, “Convertir au format Unix”

**Fichier DockerFile :**

FROM ros:kinetic

COPY ros_entrypoint.sh /      (Attention différent du tuto initial !!!)

**Fichier ros_entrypoint.sh :**

 `#!/bin/bash`

 `set -e`

 `# setup ros environment`

 `source "/opt/ros/$ROS_DISTRO/setup.bash"`

 `# setup workspace if it exists`

 `if [ -n "$WORKSPACE_NAME" ]; then `

     `if [ ! -e "/root/$WORKSPACE_NAME/devel/setup.sh" ]; then`

         `previousDirectory=$(pwd)`

         `cd /root/$WORKSPACE_NAME`

         `catkin_make`

         `cd $previousDirectory`

     `fi`
     `source "/root/$WORKSPACE_NAME/devel/setup.sh"`
 `fi`

 `exec "$@"`


**Build du docker**

Se placer dans le dossier
“MAJ + clic droit”, “Ouvrir la fenêtre PowerShell ici”
Taper :

`docker build --tag ros:mykinetic .`


* `Sending build context to Docker daemon    469kB`
* `Step 1/2 : FROM ros:kinetic`
* `kinetic: Pulling from library/ros`
* `d3938036b19c: Pull complete`
* `a9b30c108bda: Pull complete`
* `67de21feec18: Pull complete`
* `817da545be2b: Pull complete`
* `d967c497ce23: Pull complete`
* `069aa2123770: Pull complete`
* `2e3034c1bf7f: Pull complete`
* `a8a977fd1bfb: Pull complete`
* `97f33493d5be: Pull complete`
* `e39d37c0ad49: Pull complete`
* `7a1b27f0640b: Pull complete`
* `97a49ac9bdcd: Pull complete`
* `dc6b4c7fd4e4: Pull complete`
* `Digest: sha256:392442dd953baeef86c747753060d1efa34e9a651ebe3ad0f2bc259aded90e9e`
* `Status: Downloaded newer image for ros:kinetic`
* `---> 4b2e99aadf55`
* `Step 2/2 : COPY ./ros_entrypoint.sh /`
* `---> 0cbcdc6508bf`
* `Successfully built 0cbcdc6508bf`
* `Successfully tagged ros:mykinetic`

J’obtiens le warning:
SECURITY WARNING: You are building a Docker image from Windows against a non-Windows Docker host. All files and directories added to build context will have '-rwxr-xr-x' permissions. It is recommended to double check and reset permissions for sensitive files and directories.


Puis

docker images
Doit renvoyer :
REPOSITORY         TAG        IMAGE ID        CREATED          SIZE
ros             mykinetic     f2aae4e9c1fa    3 minutes ago   1.18GB
ros              kinetic      4b2e99aadf55    5 days ago      1.18GB


**Création d’un dossier src**
Créer un dossier src dans un répertoire workspace

**Rendre le disque “partageable” sur windows**
Icône Docker en bas à droite. Clic bouton droit -> Settings  -> “Shared Drives”


**Run et création d’un package ROS de base sur le docker**
Depuis le PowerShell :

_docker run --rm -it -e WORKSPACE_NAME=workspace -v C:/dev/workspace:/root/workspace -w /root/workspace/src ros:mykinetic catkin_create_pkg beginner_tutorials std_msgs rospy_

_Base path: /root/workspace_
_Source space: /root/workspace/src_
_Build space: /root/workspace/build_
_Devel space: /root/workspace/devel_
_Install space: /root/workspace/install_
_Creating symlink "/root/workspace/src/CMakeLists.txt" pointing to "/opt/ros/kinetic/share/catkin/cmake/toplevel.cmake"_
_####_
_#### Running command: "cmake /root/workspace/src -DCATKIN_DEVEL_PREFIX=/root/workspace/devel -DCMAKE_INSTALL_PREFIX=/root/workspace/install -G Unix Makefiles" in "/root/workspace/build"_
_####_
_-- The C compiler identification is GNU 5.4.0_
_-- The CXX compiler identification is GNU 5.4.0_
_-- Check for working C compiler: /usr/bin/cc_
_-- Check for working C compiler: /usr/bin/cc -- works_
_-- Detecting C compiler ABI info_
_-- Detecting C compiler ABI info - done_
_-- Detecting C compile features_
_-- Detecting C compile features - done_
_-- Check for working CXX compiler: /usr/bin/c++_
_-- Check for working CXX compiler: /usr/bin/c++ -- works_
_-- Detecting CXX compiler ABI info_
_-- Detecting CXX compiler ABI info - done_
_-- Detecting CXX compile features_
_-- Detecting CXX compile features - done_
_-- Using CATKIN_DEVEL_PREFIX: /root/workspace/devel_
_-- Using CMAKE_PREFIX_PATH: /opt/ros/kinetic_
_-- This workspace overlays: /opt/ros/kinetic_
_-- Found PythonInterp: /usr/bin/python (found version "2.7.12")_
_-- Using PYTHON_EXECUTABLE: /usr/bin/python_
_-- Using Debian Python package layout_
_-- Using empy: /usr/bin/empy_
_-- Using CATKIN_ENABLE_TESTING: ON_
_-- Call enable_testing()_
_-- Using CATKIN_TEST_RESULTS_DIR: /root/workspace/build/test_results_
_-- Found gmock sources under '/usr/src/gmock': gmock will be built_
_-- Looking for pthread.h_
_-- Looking for pthread.h - found_
_-- Looking for pthread_create_
_-- Looking for pthread_create - not found_
_-- Looking for pthread_create in pthreads_
_-- Looking for pthread_create in pthreads - not found_
_-- Looking for pthread_create in pthread_
_-- Looking for pthread_create in pthread - found_
_-- Found Threads: TRUE_
_-- Found gtest sources under '/usr/src/gmock': gtests will be built_
_-- Using Python nosetests: /usr/bin/nosetests-2.7_
_-- catkin 0.7.11_
_-- BUILD_SHARED_LIBS is on_
_-- Configuring done_
_-- Generating done_
_-- Build files have been written to: /root/workspace/build_
_####_
_#### Running command: "make -j4 -l4" in "/root/workspace/build"_
_####_
_make: Warning: File 'Makefile' has modification time 8.3 s in the future_
_make[1]: Warning: File 'CMakeFiles/Makefile2' has modification time 9.2 s in the future_
_make[1]: warning:  Clock skew detected.  Your build may be incomplete._
_make: warning:  Clock skew detected.  Your build may be incomplete._
_/opt/ros/kinetic/setup.bash_
_Created file beginner_tutorials/package.xml_
_Created file beginner_tutorials/CMakeLists.txt_
_Created folder beginner_tutorials/src_
_Successfully created files in /root/workspace/src/beginner_tutorials. Please adjust the values in package.xml._


**Créer les fichiers talker.py et listener.py sur Windows**
Suivre le tuto, bien penser à convertir les sauts de ligne, pas besoin de rendre les fichiers exécutables.


**Compilation des fichiers sur le docker**
_docker run --rm -it -e WORKSPACE_NAME=workspace -v C:/dev/workspace:/root/workspace -w /root/workspace ros:mykinetic catkin_make_

_/opt/ros/kinetic/setup.bash_
_Base path: /root/workspace_
_Source space: /root/workspace/src_
_Build space: /root/workspace/build_
_Devel space: /root/workspace/devel_
_Install space: /root/workspace/install_
_####_
_#### Running command: "cmake /root/workspace/src -DCATKIN_DEVEL_PREFIX=/root/workspace/devel -DCMAKE_INSTALL_PREFIX=/root/workspace/install -G Unix Makefiles" in "/root/workspace/build"_
_####_
_-- Using CATKIN_DEVEL_PREFIX: /root/workspace/devel_
_-- Using CMAKE_PREFIX_PATH: /root/workspace/devel;/opt/ros/kinetic_
_-- This workspace overlays: /root/workspace/devel;/opt/ros/kinetic_
_-- Using PYTHON_EXECUTABLE: /usr/bin/python_
_-- Using Debian Python package layout_
_-- Using empy: /usr/bin/empy_
_-- Using CATKIN_ENABLE_TESTING: ON_
_-- Call enable_testing()_
_-- Using CATKIN_TEST_RESULTS_DIR: /root/workspace/build/test_results_
_-- Found gmock sources under '/usr/src/gmock': gmock will be built_
_-- Found gtest sources under '/usr/src/gmock': gtests will be built_
_-- Using Python nosetests: /usr/bin/nosetests-2.7_
_-- catkin 0.7.11_
_-- BUILD_SHARED_LIBS is on_
_-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~_
_-- ~~  traversing 1 packages in topological order:_
_-- ~~  - beginner_tutorials_
_-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~_
_-- +++ processing catkin package: 'beginner_tutorials'_
_-- ==> add_subdirectory(beginner_tutorials)_
_-- Configuring done_
_-- Generating done_
_-- Build files have been written to: /root/workspace/build_
_####_
_#### Running command: "make -j4 -l4" in "/root/workspace/build"_
_####_


**Exécution de l’exemple**

_docker network create ros_
_9602c12e629a33ef27859fdaa13d0f9b4fa55ed8fc0eba30e7119837b8c129cb_



_docker network ls_
_9e9c7638aaa2        bridge              bridge              local_
_4523411e4251        host                host                local_
_50afa90b1502        none                null                local_
_9602c12e629a        ros                 bridge              local_


**Dans 3 PowerShells différents :**

_docker run --rm -it --net ros --name roscore ros:kinetic roscore_

_/opt/ros/kinetic/setup.bash_
_... logging to /root/.ros/log/1bc24550-4544-11e8-b32d-0242ac120002/roslaunch-81974c0026b0-1.log_
_Checking log directory for disk usage. This may take awhile._
_Press Ctrl-C to interrupt_
_Done checking log file disk usage. Usage is <1GB._

_started roslaunch server http://81974c0026b0:36093/_
_ros_comm version 1.12.13_


_SUMMARY_
_========_

_PARAMETERS_
 _* /rosdistro: kinetic_
 _* /rosversion: 1.12.13_

_NODES_

_auto-starting new master_
_process[master]: started with pid [59]_
_ROS_MASTER_URI=http://81974c0026b0:11311/_

_setting /run_id to 1bc24550-4544-11e8-b32d-0242ac120002_
_process[rosout-1]: started with pid [72]_
_started core service [/rosout]_



_docker run --rm -it -e WORKSPACE_NAME=workspace --net ros --name talker -e ROS_MASTER_URI=http://roscore:11311 -v C:/dev/workspace:/root/workspace -w /root/workspace ros:mykinetic rosrun beginner_tutorials talker.py_
_[INFO] [1519060948.447008]: hello world 1519060948.45_
_[INFO] [1519060948.549300]: hello world 1519060948.55_
_[INFO] [1519060948.649580]: hello world 1519060948.65_
_[INFO] [1519060948.750334]: hello world 1519060948.75_
_[INFO] [1519060948.848382]: hello world 1519060948.85_
_docker run --rm -it -e WORKSPACE_NAME=workspace --net ros --name talker -e ROS_MASTER_URI=http://roscore:11311 -v C:/dev/workspace:/root/workspace -w /root/workspace ros:mykinetic rosrun beginner_tutorials talker.py[INFO] [1519060948.950392]: hello world 1519060948.95_
_[INFO] [1519060949.049760]: hello world 1519060949.05_



_docker run --rm -it -e WORKSPACE_NAME=workspace -e ROS_MASTER_URI=http://roscore:11311 --net ros --name listener -v C:/dev$(pwd)/workspace:/root/workspace -w /root/workspace ros:mykinetic rosrun beginner_tutorials listener.pydocker run --rm -it -e WORKSPACE_NAME=workspace -e ROS_MASTER_URI=http://roscore:11311 --net ros --name listener -v C:/dev/workspace:/root/workspace -w /root/workspace ros:mykinetic rosrun beginner_tutorials listener.py_
_[INFO] [1519060974.951692]: /listener_1_1519060974752I heard hello world 1519060974.95_
_[INFO] [1519060975.051022]: /listener_1_1519060974752I heard hello world 1519060975.05_
_[INFO] [1519060975.149728]: /listener_1_1519060974752I heard hello world 1519060975.15_
_[INFO] [1519060975.251297]: /listener_1_1519060974752I heard hello world 1519060975.25_
_[INFO] [1519060975.351836]: /listener_1_1519060974752I heard hello world 1519060975.35_
_[INFO] [1519060975.453088]: /listener_1_1519060974752I heard hello world 1519060975.45_
_[INFO] [1519060975.550020]: /listener_1_1519060974752I heard hello world 1519060975.55_
_[INFO] [1519060975.650819]: /listener_1_1519060974752I heard hello world 1519060975.65_
_[INFO] [1519060975.752685]: /listener_1_1519060974752I heard hello world 1519060975.75_


Ca y est on a 2 noeuds ROS qui communiquent :-)


docker run --rm -it -e WORKSPACE_NAME=workspace -e ROS_MASTER_URI=http://roscore:11311 --net ros --name listener -v C:/dev$(pwd)/workspace:/root/workspace -w /root/workspace ros:mykinetic rosrun beginner_tutorials listener.pyV-E - Exécution de l'exemple Publieur/Consommateur sans l'outil rosrun (solution alternative)

Tuer les 3 conteneurs roscor, talker, listener en faisant ctrl+C dans les trois terminals.

Relancer roscore dans le premier terminal:

docker run --rm -it --net ros --name roscore ros:mykinetic roscore

Lancer talker.py dans le deuxième terminal: 

docker run --rm -it -e WORKSPACE_NAME=workspace -e ROS_MASTER_URI=http://roscore:11311 --net ros -v C:/dev/workspace:/root/workspace -w /root/workspace/src/beginner_tutorials/src ros:mykinetic python talker.py

Lancer listener.py dans le troisième terminal: 

docker run --rm -it -e WORKSPACE_NAME=workspace -e ROS_MASTER_URI=http://roscore:11311 --net ros -v C:/dev/workspace:/root/workspace -w /root/workspace/src/beginner_tutorials/src ros:mykinetic python listener.py

V-F - Automatiser l'exécution de l'exemple Publier/Consommateur

Créer le fichier C:/dev/docker-compose.yml (toujours avec des sauts de ligne au format UNIX):

version: '3'

services:
  master:
    image: ros:mykinetic
    container_name: roscore
    command:
      - roscore

  talker:
    image: ros:mykinetic
    container_name: talker
    volumes:
      - ./workspace:/root/workspace
    working_dir: /root/workspace
    depends_on:
      - master
    environment:
      ROS_MASTER_URI: http://roscore:11311
      WORKSPACE_NAME: workspace
    command: rosrun beginner_tutorials talker.py

  listener:
    image: ros:mykinetic
    container_name: listener
    volumes:
      - ./workspace:/root/workspace
    working_dir: /root/workspace
    depends_on:
      - master
    environment:
      ROS_MASTER_URI: http://roscore:11311
      WORKSPACE_NAME: workspace
    command: rosrun beginner_tutorials listener.py

networks:
  default:
    external:
      name: ros

Lancer : 

$ docker-compose up -d
Creating roscore ... done
Creating talker   ... done
Creating listener ... done

Afficher les logs:

`Docker-compose logs`

Ou avec le nom du service dont on veut les logs: 

`docker-compose logs listener`
