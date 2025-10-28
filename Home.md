8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog  

![image](https://github.com/arnaudrco/exemples/assets/90700891/61cd93e8-2e1a-4734-9a72-ab0152bac30d)

# esp32sxx

Chapter 8 AD Converter .............................................. 121
Project 8.1 Read the Voltage of Potentiometer......................................................................................................... 121
Chapter 9 Potentiometer & LED ............................... 128
Project 9.1 Soft Light........................................................................................................................................................... 128
Chapter 10 Photoresistor & LED ............................... 132
Project 10.1 NightLamp ..................................................................................................................................................... 132
Chapter 11 Thermistor ................................................. 137
Project 11.1 Thermometer ................................................................................................................................................ 137
Chapter 12 Bluetooth ................................................... 143
Project 12.1 Bluetooth Low Energy Data Passthrough............................................................................................ 143
Project 12.2 Bluetooth Control LED ............................................................................................................................... 155
Chapter 13 WiFi Working Modes ............................. 162
Project 13.1 Station mode................................................................................................................................................. 162
Project 13.2 AP mode ......................................................................................................................................................... 167
Project 13.3 AP+Station mode ........................................................................................................................................ 171
Chapter 14 TCP/IP ......................................................... 175
Project 14.1 As Client .......................................................................................................................................................... 175
Project 14.2 As Server......................................................................................................................................................... 187
Chapter 15 Camera Web Server ............................... 192

# Affichage sur écran OLED

Une [télécommande](https://github.com/anumby-source/developpement-voiture/wiki/T%C3%A9l%C3%A9commande-esp%E2%80%90now) pour commander un drone

<img width="579" height="590" alt="image" src="https://github.com/user-attachments/assets/2906325f-5f01-423b-b0f7-56141f6132ae" />

SCL(fil vert) et SDA(fil jaune) sont reliés aux broches 3 et 4 

# Développement micropython

Pas facile à utiliser Python ? Gilles a rédiger un guide ; suivez la fiche sur le développement micropython pour le contrôleur de vol esp-drone avec installation sur esp32 [ici](https://github.com/gildeb/Drone-Anumby/tree/main/Micropython)

<img width="848" height="716" alt="image" src="https://github.com/user-attachments/assets/29373488-c312-4388-9b34-92cdb1ebd3c8" />




# Premiers essais

Pas facile de commencer ; souvent une erreur de port et rien ne marche ; c'est simple sous Linux avec Thonny

voir aussi https://github.com/anumby-source/raspberry-pico/wiki

    sudo apt-get install thonny

Pensez à ouvrir les ports de communication

    sudo chmod 777 /dev/tty*

# cours 

Pour commencer je recommande de le cours-d'électricité [ICI](https://github.com/arnaudrco/visio/wiki/cours-d'%C3%A9lectricit%C3%A9)

Le repair café a fait des séances de réparation au CROUS pendant le confinement en rencontrant beaucoup d'étudiants désemparés. Certains avaient des projets numériques. Il existe des kits très bien faits dans le commerce mais souvent peu accessibles. Comment faire simple et avec peu de moyens avec des modules esp à 2 euros ou [raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki) ?

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/5f65b87f-a153-4409-a0d6-e60072dacaeb)

L'univers [Arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino) est vaste ; découvrez des  [montages](https://github.com/anumby-source/jouets/wiki/Montages) en quelques clics pour faire des [jouets](https://github.com/anumby-source/jouets/wiki) avec des [arduino](https://github.com/arnaudrco/CROUS-micro-python/wiki/Arduino), les nouveaux modules [raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki) ou avec du wifi les petits esp [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki)

# micro-python

Gilles donne un cours de micro-python en utilisant un mini esp32 C3

![image](https://github.com/user-attachments/assets/a7e8d7ae-e281-4a10-b99e-21a311270131)

Tuto Micropython [ICI](https://github.com/anumby-source/Tuto-Micropython) avec de nombreux exemples : allumer la LED interne ( pin 8 ), lire le bouton BOOT ( pin 9 ), créer des interruptions, activer un servo moteur ...

![image](https://github.com/user-attachments/assets/c2371a82-7d39-41dc-a7cf-9917994c7b43)

## Ultrason

Capteur ultrason sur esp8266 [ici](https://randomnerdtutorials.com/micropython-hc-sr04-ultrasonic-esp32-esp8266/)

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/788520b0-c878-49b1-aeb9-950e54c6e236)

code sur esp8266 [ici](https://raw.githubusercontent.com/RuiSantosdotme/Random-Nerd-Tutorials/master/Projects/ESP-MicroPython/HCSR04/hcsr04.py)

## projets 

![image](https://user-images.githubusercontent.com/90700891/192459679-fff69088-7235-44be-8eaf-7a2785e6f754.png)

Mettez un python dans un esp : le module peut être programmé en micro-python et elle répond en ouvrant une console arduino. Les environnements de développement sont très sympathiques en Python : Thonny, Mu ou uPyCraft.

## avec Windows 

Avec Windows, j'aime bien utiliser Thonny 

![image](https://user-images.githubusercontent.com/90700891/193312182-a6631a5b-289e-4d03-8a9d-2a139ecef178.png)

Amusez vous à installer uPyCraft 

![image](https://user-images.githubusercontent.com/90700891/194524873-9b93b36e-e422-416a-9d6e-82a16b4859bd.png)



## avec Linux

uPyCraft est une version téléchargeable au format appimage : je lui donne les droits pour s'exécuter
![image](https://user-images.githubusercontent.com/90700891/194856655-8eac8e8c-a61f-461b-b305-25442e88511a.png)


![image](https://user-images.githubusercontent.com/90700891/194526370-4a435506-7300-4124-b338-7243d832ddc2.png)

Amusez vous à installer Mu. Il n'y a pas de bouton d’arrêt d'urgence comme pour uPyCraft mais il est très pratique pour les débutants. Appuyez sur tidy ![image](https://user-images.githubusercontent.com/90700891/195032682-372afc03-9d2b-4f18-9802-4540bf92dd11.png) pour une jolie mise en forme ou vérifier![image](https://user-images.githubusercontent.com/90700891/195033119-f3bb60ab-2a12-4c46-99dc-213db3db3dd5.png)
 ! 

![image](https://user-images.githubusercontent.com/90700891/194855365-98318fd3-3cb9-45f9-b3af-00565f4172fe.png)

Choisissez le mode ESP micropython

![image](https://user-images.githubusercontent.com/90700891/194857119-1aa9f1ab-05f5-47e5-b336-2834861499b0.png)

cliquez sur lancer
![image](https://user-images.githubusercontent.com/90700891/194855991-68383103-763a-43ce-9da5-3ef0cea5c2dd.png)

installez Micropython suivant la dernière version esp8266-20210902-v1.xx.bin la version 17 est disponible [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/esp8266-20210902-v1.17.bin). Version pour esp32 [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/esp32-20220618-v1.19.1.bin)

    esptool.py --port /dev/ttyUSB0 --baud 460800 write_flash --flash_size=detect 0 esp8266-20210902-v1.17.bin

L'installation échoue si le port USB est déjà utilisé par un autre programme comme une console arduino ouverte par ailleurs. Si l'installation est faite en mode portable, je dois vérifier que le groupe dialout est créé , et déclarer le port USB est ouvert en écriture si une erreur apparaît sur la lecture du port se terminant par ttyxxx ou ACMxxx. Mais heureusement cette installation est faite en installant complètement l'interface de développement (IDE) arduino

    sudo usermod -a -G dialout <mon-nom-utilisateur>
    sudo chmod a+rw /dev/ttyACM0

Le logiciel crée automatiquement un programme boot.py qui fait clignoter la LED interne 

![image](https://user-images.githubusercontent.com/90700891/192722481-f27702ef-8fbe-4f38-9802-07e1f8e61947.png)

Avec un esp8266, la LED interne est connectée sur GPIO 2 : ce programme allume la LED

    from machine import Pin
   
    led=Pin(2,Pin.OUT)   

    led.value(1)

code en python [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/clignote.py)

![image](https://user-images.githubusercontent.com/90700891/192726218-e2588286-5498-43df-8e77-4b56eeaafa10.png)

Pour un esp32, amusez vous à utiliser Thonny pour enregistrer micropython en ouvrant la boîte de dialogue en bas

![image](https://user-images.githubusercontent.com/90700891/192988079-e3978f57-381f-4b57-9aca-94a6d16c05c9.png)

Maintenant, vous pouvez allumer la LED bleue de cet esp !

![image](https://user-images.githubusercontent.com/90700891/193066432-0491841f-751c-4c21-ac68-1d4b087b9c36.png)



## faire tourner un servo moteur avec une ligne de commande !

Ateliers du CROUS pour des montages simples en python (pico) ou en C (esp C3) avec des vidéos [ici](https://github.com/arnaudrco/CROUS-micro-python#readme)

![image](https://user-images.githubusercontent.com/90700891/191561828-e5605053-27a2-478b-a89a-efa0267f1a6c.png)


Le [servo-moteur](https://github.com/arnaudrco/exemples/wiki/servomoteurs) est commandé en python

    servo.duty(30) # butée basse 0°

    servo.duty(122) # butée haute 180°

essayer une boucle avec un angle négatif servo.duty(10) : le servo va faire des tours complets !

code en python [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/servo-moteur/servo-moteur.py)

## faire clignoter une led multicolore

![image](https://user-images.githubusercontent.com/90700891/191563844-20fd9733-dfb5-4abb-8dd4-08b39d7a42dd.png)


[Montage d'une led multicolore avec un nouveau module esp32-c3](https://github.com/arnaudrco/CROUS-micro-python/tree/main/C3-neo)

## Site web programmé en Python

Amusez vous à allumer une lampe avec une interface web

![image](https://user-images.githubusercontent.com/90700891/192981340-45a13656-ec5d-4f7b-9b7c-b834e81a976b.png)

code en python [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/boot.py)

La page web est écrite en langage lisible sur n'importe que navigateur en HMTL. Cela parait compliqué. Le HTML (HyperText Markup Language) est un langage utilisant des balises. Ici, nous ouvrons une page par la balise \<html> et nous la fermons par \</html>.  Il permet de créer et structurer des pages Web. Par définition, toutes les pages Web utilisent le format HTML.

    html = """<html><head> <title>ESP Web Server</title> <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="icon" href="data:,"> <style>html{font-family: Helvetica; display:inline-block; margin: 0px auto; text-align: center;}
    h1{color: #0F3376; padding: 2vh;}p{font-size: 1.5rem;}.button{display: inline-block; background-color: #e7bd3b; border: none; 
    border-radius: 4px; color: white; padding: 16px 40px; text-decoration: none; font-size: 30px; margin: 2px; cursor: pointer;}
    .button2{background-color: #4286f4;}</style></head><body> <h1>ESP Web Server</h1> 
    <p>GPIO state: <strong>""" + gpio_state + """</strong></p><p><a href="/?led=on"><button class="button">ON</button></a></p>
    <p><a href="/?led=off"><button class="button button2">OFF</button></a></p></body></html>"""

## Répéteur WiFi programmé en Python

Répéteur WiFi programmé en Python est [ici](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)

# Pico W600

Exemple de montage d'un W600

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/36761133-4650-4460-b8b7-7185f3594e96)
 
https://github.com/arnaudrco/CROUS-micro-python/wiki/Pico-W600


Pages connexes :

1. [Ateliers du CROUS](#projets)
1. [Tableau de correspondance GPIO DATA](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
1. [Raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki)
1. [développement IA en python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
1. [Développements de code anumby](https://github.com/anumby-source/developpements_raspberry)
1. [Serveur Web en micropython](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Serveur-Web)
1. [Répéteur WiFi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
1. [Pico W600](https://github.com/arnaudrco/CROUS-micro-python/wiki/Pico-W600)
1. [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
1. [Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
1. [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
1. [Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
1. [Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
1. [Visio](https://github.com/arnaudrco/visio/wiki/Visio)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

aller plus loin avec des [Exemples de montages faciles](https://github.com/arnaudrco/exemples) et le cours micro python de Chris [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/microPython-2.pptx)


[Mots clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s)

A [Actionneurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)
[Afficheurs](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs)
[Animations2021](https://github.com/arnaudrco/visio/wiki/Animations-2021)
[Animations2022](https://github.com/arnaudrco/visio/wiki/Animations-2022)
[Animations2023](https://github.com/arnaudrco/visio/wiki/Animations-2023)
[Animations2024](https://github.com/arnaudrco/visio/wiki/Animations-2024)
[Archives](https://github.com/arnaudrco/exemples/wiki/Archives)
B
[Boite à outils](https://github.com/anumby-source/jouets/wiki#%C3%A9tape-1--la-bo%C3%AEte-%C3%A0-outils)
[Boomerang](https://github.com/arnaudrco/exemples/wiki/Boomerang)
C
[Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)
[CLIMAT](https://github.com/arnaudrco/visio/wiki/CLIMAT)
[code anumby](https://github.com/anumby-source/developpements_raspberry)
[CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki)
[cymbales électroniques](https://github.com/arnaudrco/festisol/wiki/Reparation-de-jouets)
D
[Développements](https://github.com/arnaudrco/visio/wiki/D%C3%A9veloppements)
[Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
E
[électricité](https://github.com/arnaudrco/exemples/wiki/Installation-%C3%A9lectrique)
[Electroménager](https://github.com/arnaudrco/exemples/wiki/%C3%A9lectrom%C3%A9nager)
[Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
[Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
F
[Festisol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Festisol](https://github.com/arnaudrco/festisol/wiki/Festisol-2022)
G
[Gometz le Chatel](https://github.com/arnaudrco/visio/wiki/REPAIR-CAFE-%C3%A0-GOMETZ-LE-CHATEL)
[GPIO](https://github.com/arnaudrco/CROUS-micro-python/wiki/Tableau-de-correspondance-GPIO-DATA)
I
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[Instruments](https://github.com/arnaudrco/exemples/wiki/G%C3%A9n%C3%A9rateurs-et-mesures)
[IR](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[jardin solaire](https://github.com/arnaudrco/festisol/wiki/Animation-Panneaux-solaires)
J
[Jeux informatiques anciens](https://github.com/arnaudrco/exemples/wiki/Jeux-anciens)
[Jouets](https://github.com/anumby-source/jouets/wiki)
[Jouets pour petit](https://github.com/arnaudrco/exemples/wiki/Jouets-%C3%A0-construire-pour-tout-petit)
[Jouets amusants](https://github.com/arnaudrco/exemples/wiki/Jouets-amusants)
L
[Logiciels](https://github.com/arnaudrco/exemples/wiki/Logiciels-libres-PC)
[Low-Tech](https://github.com/arnaudrco/visio/wiki/Low-Tech)
[LUDOMAT](https://github.com/arnaudrco/visio/wiki/LUDOMAT)
[ludothèque](https://github.com/arnaudrco/exemples/wiki/Ludoth%C3%A8que)
M
[Machine à café](https://github.com/arnaudrco/exemples/wiki/Machine-%C3%A0-caf%C3%A9)
[Math](https://github.com/anumby-source/jouets/wiki/Math)
[micropython](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki/Serveur-Web)
[Mini-Austin-avec-batterie-plomb](https://github.com/arnaudrco/exemples/wiki/Mini-Austin-avec-batterie-plomb)
[Mode-d'emploi](https://github.com/arnaudrco/visio/wiki/Mode-d'emploi-pour-ajouter-des-animations)
[Montages](https://github.com/anumby-source/jouets/wiki/Montages)
N
[nvme](https://github.com/arnaudrco/exemples/wiki/Carte-m%C3%A8re-PC-avec-acc%C3%A9l%C3%A9ration-nvme)
O
[Olympiade](https://github.com/arnaudrco/visio/wiki/OLYMPIADE)
[Organigramme](https://github.com/arnaudrco/visio/wiki/Organigramme)
P
[PC](https://github.com/arnaudrco/exemples/wiki/Tour-PC)
[Photovoltaïque](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
[Pico W600](https://github.com/arnaudrco/CROUS-micro-python/wiki/Pico-W600)
[Piscine](https://github.com/arnaudrco/exemples/wiki/Piscine)
[Processeur](https://github.com/anumby-source/raspberry-pico/wiki)
[Proto](https://github.com/arnaudrco/exemples/wiki/Proto-204)
[python](https://github.com/anumby-source/developpement-voiture/wiki/d%C3%A9veloppement-IA-en-python)
R
[Raspberry pico](https://github.com/anumby-source/raspberry-pico/wiki)
[Répéteur WiFi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
[Robot éclairé Festisol 2021](https://github.com/anumby-source/developpement-voiture/wiki/voiture-%C3%A9clair%C3%A9e)
[Robot tournesol](https://github.com/anumby-source/developpement-voiture/wiki/Robot-voiture-tournesol-Festisol-2021)
[Robot](https://github.com/arnaudrco/exemples/wiki/robot-%C3%A0-deux-roues-motoris%C3%A9es#odom%C3%A9trie###)
[Rust](https://github.com/anumby-source/jouets/wiki/Rust)
S
[Service Jeunesse](https://github.com/anumby-source/RobotServiceJeunesse2023/wiki)
[Simulateur](https://github.com/arnaudrco/exemples/wiki/simulateur-de-vol)
[Smartphone](https://github.com/arnaudrco/exemples/wiki/Telephone-portable)
[Sonnette programmable](https://github.com/anumby-source/jouets/wiki/Sonnette-programmable)
[Status](https://github.com/arnaudrco/visio/blob/main/Statuts%20RCO%20TMP.pdf)
[Stockage](https://github.com/arnaudrco/exemples/wiki/stockage-d'%C3%A9nergie)
T
[télécommande IR pour tractopelle](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande-IR)
[Télécommandes diverses](https://github.com/arnaudrco/exemples/wiki/T%C3%A9l%C3%A9commande)
[Tiers Lieu](https://github.com/arnaudrco/visio/wiki/Tiers-Lieu)
[Tournesol](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
[Transmission](https://github.com/arnaudrco/visio/wiki/Transmission-des-savoirs)
V
[Video](https://github.com/arnaudrco/visio/wiki/Video)
[Visio](https://github.com/arnaudrco/visio/wiki/Visio)
Z [Zéro déchet](https://github.com/arnaudrco/visio/wiki/D%C3%A9fi-Z%C3%A9ro-D%C3%A9chet)





