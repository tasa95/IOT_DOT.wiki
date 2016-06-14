Afin d'avoir un écran présent sans souris, nous allons installer les outils unclutter et x11-server-utils : 

> sudo apt-get install x11-xserver-utils unclutter

Dans le dossier du projet, allez dans le dossier chromiumInstall et installez chromium en faisant ces commandes : 

> sudo dpkg -i chromium-codecs-ffmpeg-extra_45.0.2454.85-0ubuntu0.15.04.1.1181_armhf.deb
> sudo dpkg -i chromium-browser-l10n_45.0.2454.85-0ubuntu0.15.04.1.1181_all.deb chromium-browser_45.0.2454.85-0ubuntu0.15.04.1.1181_armhf.deb

Dans le dossier de l'utilisateur pi rajoutez ces deux lignes dans le document .bashrc

> nano /home/pi/.bashrc
> /home/pi/IOT_DOT/init/startPythonWebServer start
> ( /home/pi/IOT_DOT/init/sendIpToApi.sh & ) > /dev/null 2>&1


Dans le dossier du projet (IOT_DOT) ,copiez le fichier autostart dans le dossier /home/pi/.config/lxsession/LXDE-pi/

> cp autostart /home/pi/.config/lxsession/LXDE-pi/autostart

Redémarrez la raspberrie pi
> sudo reboot

Si vous voullez modifier l'url de départ de chromium, modifiez les urls dans le fichier /home/pi/.config/lxsession/LXDE-pi/autostart