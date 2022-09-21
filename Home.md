Welcome to the CROUS-micro-python wiki!

# CROUSmicro-python
8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

Sommaire:

1. [Ateliers du CROUS](#projets)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
***

# projets 

Ateliers du CROUS pour des montages simples en python (pico) ou en C (esp C3) 

![image](https://user-images.githubusercontent.com/90700891/191561828-e5605053-27a2-478b-a89a-efa0267f1a6c.png)


esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect 0 esp8266-20210902-v1.17.bin

servo-moteur :

servo.duty(30) butée basse 0°

servo.duty(122) butée haute 180°

essayer une boucle avec un angle négatif servo.duty(10) : le servo va faire des tours complets !

code en python [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/servo-moteur/servo-moteur.py)

Derniers ajouts

[Montage d'une led multicolore avec un nouveau module esp32-c3](https://github.com/arnaudrco/CROUS-micro-python/tree/main/C3-neo)

La progression par niveaux des [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) est importante pour aborder des projets de plus en plus ambitieux. Compléter votre boite à outils avec des [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs), des [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs) en utilisant des [Instruments de mesure](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures). Regarder les [Videos](https://github.com/arnaudrco/visio/wiki/Video) et montez vos propres projets pour construire des [jouets](https://github.com/anumby-source/jouets/wiki), refaire les jeux du festival [festisol](https://github.com/arnaudrco/festisol/wiki) et commencer à utiliser les nouveaux [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki). Voulez-vous nous aider à développer d'autres applications ? Commencez un peu de code [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki), participez au [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) Anumbyithub.com/arnaudrco/CROUS-micro-python/blob/main/read-me-esp-C3.pdf)

Autres liens

[Montages en python sur rasberry pico](https://github.com/anumby-source/raspberry-pico)

[Exemples de montages faciles](https://github.com/arnaudrco/exemples)
