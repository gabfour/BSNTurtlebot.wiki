Cas d’un poste avec Windows comme système d’exploitation (SE)

0 - Il faut avoir fait la procédure de démarrage de ROS et du turtlebot au préalable

S'assurer que le service de connexion à distance est activé: 

Commande "Windows + R" saisir `services.msc`.
rechercher "Service Bureau à distance".
Vérifier que son "Etat" est "En cours".
sinon double cliquer pour le démarrer.

1 – Télécharger le logiciel Putty (selon le type du SE : 32 bits ou 64 bits)

2 – Installer Putty

3 – Lancer et configurer Putty

Category :

     Session
           IP address (saisir l’adresse IP du Meerkat (machine physique))
           Port 22 par défaut
           Connection type (cocher SSH)
           Close window on exit (cocher Never)

     Connection
          SSH (dérouler SSH, puis cliquer sur X11)
               X11 forwarding (cocher Enable X11 forwarding)

    Session
       Saved Sessions
          Sélectionner « Default Settings » puis cliquer sur « Save » pour sauvegarder la configuration

4 – Cliquer sur Open (deux fenêtres vont s’ouvrir)

    Putty Security Alert (cliquer sur « Non »)
    Un Terminal nommé : Adresse IP du Meerkat – Putty
          Saisir le login ou Nom d’utilisateur du Meerkat `turtlebot`
          Saisir le password ou mot de passe du Meerkat 

5 – Terminal du Meerkat accessible 

    Se connecter en SSH à la machine virtuelle (VM) du Meerkat
         ssh turtlebotuser@IP_VM 

6 - Executer la commande :

`roslaunch ~/catkin_ws/src/turtlebot3/turtlebot3_teleop/launch/teleop_de_heidi.launch`

(Procédure ici [Controle clavier du Turtlebot](https://github.com/gabfour/BSNTurtlebot/wiki/CONTR%C3%94LE-CLAVIER-du-TurtleBot3))

