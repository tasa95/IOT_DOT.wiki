# Installation des raspberry Pi pour le projet DOT (Installation OSX)
## Installation de la carte SD en ligne de commande

Effectuer la ligne de commande diskutil list pour repérer le disque ou installer la distribution debian :

``
diskutil list
``

Selectionner le disque ou faire l'installation et procéder au retrait du disque (diskn)

``
 unmountDisk /dev/disk1
``

Installer la distribution debian

``
sudo dd bs=1m if=image.img of=/dev/rdisk1
``
en appuyant sur "ctrl + T" vous récupérerai des informations sur la progression de l'installation

