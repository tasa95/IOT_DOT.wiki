## Configuration de la langue et de l'espace de stockage

en cas de démarrage de l'interface graphique, l'accès au 1er terminal se fait par le raccourci "ctrl + alt + f1"
Attention : le clavier à l'installation est en qwerty.
en effectuant la commande : 


> sudo raspi-config 


Vous avez accès au menu de configuration de la raspberry PI.
* Faites expand filesystem pour étendre l'actuel partition de la distribution linux à la totalité de l'espace de votre carte SD.
* Pour configurer le clavier aller dans Internationalisation Option.

Attention :  la modification est effective après avoir redémarrer la Raspberry Pi.
Pour redémarrer en ligne de commande : 


> sudo reboot


## Configuration du wi-fi en ligne de commande
Effectuer une recherche des réseaux wi-fi disponible : 


> sudo iwlist wlan0 scan | grep ESSID


Configurer le fichier wpa_supplicant.conf (/etc/wpa_supplicant/wpa_supplicant.conf) avec votre éditeur de texte préféré de tel sorte que celui-ci se présente de cette façon : 

> sudo nano /etc/wpa_supplicant/wpa_supplicant.conf

```bash
country=GB
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
netword ={
      ssid="MonSSID"
      psk="PASSWORD"
}
```

redémarrer l'interface wi-fi par les commandes

> sudo ifdown wlan0

> sudo ifup wlan0

En cas d'erreur effectuer un reboot de la machine