8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

# afficher en python sur écran lcd 2004

Comment lire facilement des données d'un capteur ? les afficheurs LCD1602 (16x2) ou LCD2004(20x4) ont respectivement 16 et 20 caractères sur 2 et 4 lignes ; très pratique pour lire les données d'un joystick ou de la centrale inertielle d'un drone !

<img width="795" height="660" alt="image" src="https://github.com/user-attachments/assets/9d5475c5-5955-4ef4-98cc-3454874cf867" />

cablage

<img width="288" height="193" alt="image" src="https://github.com/user-attachments/assets/1ee99f67-fed0-4f24-bd26-b141c24d033c" />

[CODE](https://github.com/arnaudrco/CROUS-micro-python/tree/main/C3-blink)


Avec un esp32 C3 , j'ajoute LCD_Display.py dans lib

<img width="623" height="385" alt="lcd" src="https://github.com/user-attachments/assets/444d9cf2-078e-4ab7-a44d-a8430ea18d21" />

# comprendre comment ajouter une bibliothèque 

Très pratique avec une focntion "feed" pour remplir l'écran https://github.com/Danielerikrust/LCD-20x4-Feed

<img width="586" height="487" alt="image" src="https://github.com/user-attachments/assets/f694b447-aa06-4dd4-a807-f8a7e7400531" />

Pas facile : pour ajouter la bibliothèque, clic dans lib ( "appareil micropython") , puis clic sur le fichier ("cet ordinateur") puis télécharger vers /lib 

<img width="737" height="321" alt="image" src="https://github.com/user-attachments/assets/e8100dd0-9206-4146-adcd-36b22bdc7645" />

    import time
    from machine import I2C, Pin
    from LCD_Display import LcdApi, I2CLcd

    i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400000) 
    lcd = I2CLcd(i2c, 0x27, 4, 20)

    lcd.putstr("Demo Drone ANUMBY")
    lcd.move_to(0, 1)
    lcd.putstr("ESP32-C3 OK!")



* [références robots](https://github.com/arnaudrco/visio/wiki/R%C3%A9f%C3%A9rences#robots)
* [Code robot SJ2022](https://github.com/anumby-source/RobotServiceJeunesse2022/blob/main/code/auto-test-multicouleur/READ-ME.md)
* [Code robot SJ2022 avec télécommande IR](https://github.com/gildeb/Voitures/blob/main/Robot%20Jerome/README.md)

1. [socle en bois](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Projet Anumby](#developpement-voiture)
1. [Cas d'utilisation pour le développement logiciel](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-logiciel)
1. [Robot Service Jeunesse 2023](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
* [Electronique-de-commande IR](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/%C3%A9lectronique-de-commande)
* [Robot Caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)
* [Commande vocale Mirza](https://github.com/anumby-source/developpement-voiture/wiki/Robot-%C3%A0-commande-vocale-Mirza)
* [Robot avec traitement d'images](https://github.com/arnaudrco/exemples/wiki/Robot-traitement-d'images-%C3%A0-r%C3%A9seau-de-neurones)
1. [Robot coloré à ultrason Festisol 2022](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
1. [Robot Service Jeunesse 2022](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki)
1. [Robot tournesol Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
1. [Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
1. [Électronique du kit](https://github.com/anumby-source/developpement-voiture/wiki/3-Modeles-d'%C3%A9lectronique-de-voiture)
1. [Connectique du kit](https://github.com/anumby-source/RobotServiceJeunesse2022/wiki/Connectique-des-capteurs#capteur-ultrason-avec-led-multicolore)
1. [Tableau de correspondance GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Atelier Bois pour capteur ultrason](https://github.com/anumby-source/developpement-voiture/wiki/Atelier-Bois)
1. [Développement Python sur K210](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Derniers projets](https://github.com/arnaudrco/exemples/wiki/Derniers-projets)
1. [Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)
1. [Mode d'emploi pour ajouter des animations](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
1. [Mode d'emploi pour utiliser le processeur ULP](https://github.com/anumby-source/developpement-voiture/wiki/D%C3%A9veloppement-sur-le-coeur-faible-consommation-ULP-d'un-esp32)