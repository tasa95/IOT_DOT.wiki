Récupération du serveur

Dans le home de l'utilisateur Pi créer le dossier Server

> mkdir Server

allez dedans et récupérer l'intégralité du projet 

> cd Server

Effectuez une mise à jour de la liste des package et installer les outils git

> sudo apt-get update

> sudo apt-get install git

Récupérez l'ensemble du projet IOT_DOT

> git clone https://github.com/tasa95/IOT_DOT.git

Modifiez le fichier  /etc/sudoers de tel sorte que l'utilisateur nobody soit capable d'executer ce script et seulement celui-ci sans utiliser de mot de passe.

> sudo nano /etc/sudoers
rajouter cette ligne au document
```bash
nobody ALL=(ALL) NOPASSWD:/chemin/vers/le/projet/cPartFolder/codesend

```
