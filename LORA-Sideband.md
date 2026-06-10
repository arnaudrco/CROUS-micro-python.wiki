8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) avec [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

Sideband est une nouvelle technologie complexe ; l'usage est facile : faisons comme dans la BD les Bidochon "usent le forfait" : amusons nous avec des vieux telephones

<img width="239" height="322" alt="image" src="https://github.com/user-attachments/assets/0c076ac8-6622-496d-9dd0-fbef4577d6b8" />

https://www.bdphile.fr/album/bd/999-les-bidochon-17-les-bidochon-usent-le-forfait

Pour installer l'application sideband , entrez

    pip install sbapp

# Boitier 

Les modules "tout fait" peuvent aussi être réalisés avec une imprimante 3D ; j'ai imprimé le clone du HELTEC V2 ; il était sur thingiverse

<img width="179" height="218" alt="image" src="https://github.com/user-attachments/assets/84048e25-4e25-4d45-8000-1851b6c510a8" />

https://www.thingiverse.com/thing:3783207

# Serveur de messagerie avec Raspberry zéro

<img width="576" height="436" alt="image" src="https://github.com/user-attachments/assets/0d653916-ffb4-409f-a7ed-7bea1ec55fd8" />

Code [autorépondeur](https://github.com/arnaudrco/CROUS-micro-python/blob/main/LORA/autorepondeur.py) avec Serveur de messagerie

Installation d'un serveur de messages avec gestion de messagerie ; la consommation est de 400 mA sous 5V ( 2 W ) : 200 pour raspberry et 200 pour module HELTEC V2

<img width="390" height="363" alt="image" src="https://github.com/user-attachments/assets/3087622c-e334-4637-8423-1c83781cf99f" />


La première version consommait 4 W avec un écran et un rpi 3. 

<img width="666" height="548" alt="image" src="https://github.com/user-attachments/assets/29af2959-7d9f-4ffd-9bb9-f73145d6f704" />

Les prix des Raspberry ont flambé ; pour monter LORA avec reticulum, j'ai acheté sur kubii des anciens rpi 0 : pratique d'avoir un revendeur en France qui a du stock ! La nouvelle version est frugale ( 1 W )

<img width="461" height="403" alt="image" src="https://github.com/user-attachments/assets/a56964de-9b1f-436c-a3e8-7e176e65e1b8" />


interface PC ; En final en ajoutant du Bluetooth vers le heltec et du wifi pour se connecter, ça fonctionne , j’ai mis aussi un répondeur… qui répond : cpu du Rpi à 5% …


<img width="836" height="469" alt="image" src="https://github.com/user-attachments/assets/85beb77c-52bc-4698-952e-17cf6081064f" />


pour arrêter la teche rnsd

    systemctl --user stop rnsd

voici le fichier [config pour le PC](https://github.com/arnaudrco/CROUS-micro-python/blob/main/LORA/config(1))

## bluetooth

comment éviter de trop consommer ? le bluetooth relie le rpi au module HELTEC LORA

    bluetoothctl

<img width="497" height="89" alt="image" src="https://github.com/user-attachments/assets/b5a00a03-2193-4faa-b70d-c4b79afdcea7" />


# installation avec stick HELTEC

<img width="471" height="517" alt="image" src="https://github.com/user-attachments/assets/7991b32e-581b-4dad-8545-f2a57fcb0ea3" />

# installation avec esp32s3 

SX126xInterface(cs=8, irq=14, rst=12, busy=13)

# installation avec nrf52

<img width="517" height="410" alt="image" src="https://github.com/user-attachments/assets/8947b261-042d-46d5-aa7f-624f28dec3a4" />

# SIDEBAND / nomadnet

https://github.com/markqvist/nomadnet une version en ligne SIDEBAND 

<img width="344" height="371" alt="image" src="https://github.com/user-attachments/assets/0a22ba6a-a7d6-49f0-b39a-fea5d9cc5012" />

mode d'emploi pour connecter SIDEBAND entre PC et smartphone

<img width="564" height="258" alt="image" src="https://github.com/user-attachments/assets/0e2db159-7a5e-435e-b6b5-fbd9bcf048b9" />

# Controle à distance 

le serveur est dans un beau boitier sur le toit ; il y a même du courant dans une boite étanche !

<img width="208" height="175" alt="image" src="https://github.com/user-attachments/assets/2cbd3f0b-a46e-4709-a8c0-797cf410a0f4" />


## ssh

Comment accéder à distance ? Avec la commande ssh pour l'utilisateur "ar" 

    ssh ar@reticulum-ar.local

## lingering

Le lingering est utile pour faire démarrer automatiquement des services utilisateurs (systemctl --user) au démarrage de la machine, même sans ouverture de session graphique ou SSH.

Il faut autoriser le lingering 
 
    loginctl show-user ar | grep Linger -> doit voir no 
    sudo loginctl enable-linger ar

et tu reboote le rpi3 

# RNODE avec Pi

<img width="671" height="343" alt="image" src="https://github.com/user-attachments/assets/15c3ffdb-c474-44ac-8585-63920160617a" />

## Config

<img src="../_resources/e90557b0da9b8b0f83e9428694d44c65.png" alt="e90557b0da9b8b0f83e9428694d44c65.png" width="540" height="188" class="jop-noMdConv">

## Installation

`yay -S sideband`

Branche les modules Heltec V2 en USB -> /dev/ttyUSB0

On doit faire parti du group uucp (`sudo usermod -aG uucp $USER newgrp uucp`)

`rnodeconf /dev/ttyUSB0 --autoinstall --baud-flash 115200`

Verif

`rnodeconf /dev/ttyUSB0 --info`

Dans ~/.reticulum/config

\[Interfaces\]

\[\[RNode LoRa\]\]  
  type = RNodeInterface  
  interface_enabled = True  
  port = /dev/ttyUSB0  
  frequency = 868000000  
  bandwidth = 125000  
  txpower = 7  
  spreadingfactor = 7  
  codingrate = 5

Install de rnsd : `yay -S python-rns`

`lance le demon : rnsd -v` on  a des erreurs d'accès au module mais ca se stabilise ensuite

## Run

sideband

conversion il faut échanger la clé Identity Hash —  dans : ⚙ Paramètres → About / À propos Tu devrais voir un hash de 20 caractères hexadécimaux, quelque chose comme a1b2c3d4e5f6.... C'est l'adresse que tu donnes au PC 2 pour l'ajouter en contact. Tu peux aussi la voir en ligne de commande : `rnid`

puis on ajoute le contact

## PB

- Lien avec le Heltec pas super stable : bug dans RNodeInterface.py , ajout d'un sleep(1.0) pour éviter l'écriture avec l'ouverture du port cf pulling request de JP https://github.com/samuk/Reticulum/pull/1
- en attendant on patch le code ligne 431 après thread.start() , on ajoute sleep(1.0)

## Augmenter la portée

| dBm | mW  |
| --- | --- |
| 0 dBm | 1 mW |
| 3 dBm | 2 mW |
| 7 dBm | ~5 mW |
| 10 dBm | 10 mW |
| 14 dBm | 25 mW |
| 17dBm | 50 mW |

- txpower = 17 (max en France)
- spreadingfactor = 9 (on pourrait aller ->11) au détriment du débit
- frequency = 868200000 (pour eviter les interférences)

|     |     |
| --- | --- |
| SF7 | \-123 dBm |
| SF8 | \-126 dBm |
| SF9 | \-129 dBm |
| SF10 | \-132 dBm |
| SF11 | \-134.5 dBm |
| SF12 | \-137 dBm |

## Répondeur

### Sur le PC HP

- rnsd -vv
- Install yay -S python-lxmf et  Run : python lxmf_autoresponder.py (dans partage sur le PC EndaevourOs)

### Sur le PC HP

- rnsd -vv
- Sideband

## Attentes de portée selon Claude IA

**Antenne** — le Heltec V2 a une petite antenne stub par défaut. Une antenne quart d'onde externe ou une antenne directionnelle peut faire gagner 5-10 dB facilement, ce qui double ou triple la portée effective.

**Attentes réalistes en urbain dense :**

- En intérieur à intérieur : 100-300m
- En extérieur avec ligne de vue dégagée : 1-2 km
- Avec antennes surélevées (fenêtre haute, toit) : jusqu'à 3-4 km

### Mesures

- Repondeur sur le Bureau : txpower = 7 , sf =7 -> bas de chez Arnaud
- Repondeur sur le volet du balcon: txpower = 14 , sf =7 -> Abri Bus N118 , BatiColor , pas de réponse à la Troche ou sur le Plateau
- Repondeur sur le volet du balcon : txpower = 17, sf =9 -> contre la fenetre du salon chez Arnaud

### Adresses

- Répondeur automatique :  d4858077db7446c990b36e8ad78ebb43
- JP : db2a126920752429bfc27b05ecf13f77
- Arnaud : 2d6d525231d363738360a95a3ef0adf4

### .reticulum/config (Lora)

`[[RNode.LoRa]]`  
         `   type = RNodeInterface`  
         `   interface_enabled = True`  
         `   port = /dev/ttyUSB0`  
         `   speed = 115200`  
         `   frequency = 868200000`  
         `   bandwidth = 125000`  
         `   txpower = 17`  
         `   spreadingfactor = 9`  
         `   codingrate = 5`

### Stockage des messages

Ajouter dans .reticulum/config

\[lxmf\]  
 propagation_node = db2a126920752429bfc27b05ecf13f77  
 try_propagation_on_fail = yes

## Raspberry

### Config

- Raspberry Pi3 model A+ d'Arnaud : 512MB RAM et 15Gb carte flash , 1USB + le Wifi + 1HDMI non utilisé
- Il faut du 64bits

<img src="../_resources/63c4a0c8e5604869f28d394ba5dde4d4.png" alt="63c4a0c8e5604869f28d394ba5dde4d4.png" width="755" height="532" class="jop-noMdConv">

### Installation sur Rpi 3 model a+

- Flash l'image Debian 13 64b (Raspberry PI Imager) , OS lite (64bits) no desktop avec Wifi (configuré) et ssh ->
    - hostname reticulum-jp , user jp/ciel2000
    - hostname reticulum-ar , user ar/aaa
- Démarre et connexion via ssh
    - jp@reticulum-jp.local
    - ar@reticulum-ar.local
- Test `raspi-config` en local pour changer le wifi : semble OK
- Mise à jour : `apt update / apt full-upgrade / apt autoremove`
- RAM Disk 
    
    Créer un tmpfs de 60 Mo 
    
    - Édite /etc/fstab : sudo nano /etc/fstab
        - Ajoute : tmpfs /mnt/ramdisk tmpfs defaults,noatime,size=60m 0 0
    - sudo mkdir /mnt/ramdisk
    - sudo mount -a
    - Vérifie : df -h | grep ram
- apt install pip
- En mode user
    - pip install rns
    - Modif de RNodeInterface.py
    - pip install lxmd
- rns -vv (démon reticulum à lancer via systemd)
- écriture du script de répondeur via l'IA
- Mise en route de la messagerie lxmd
- Config reticulim avec mode transport et accès client via le Wifi

`[reticulum]`  
      `  enable_transport = Yes`  
      `  share_instance = Yes`  
      `  instance_name = default`
* * *
* * *

`[logging]`  
   ` loglevel = 4`

`[interfaces]`  
   ` [[RNode.LoRa]]`  
         `   type = RNodeInterface`  
         `   interface_enabled = True`  
         `   port = /dev/ttyUSB0`  
         `   speed = 115200`  
         `   frequency = 868200000`  
         `   bandwidth = 125000`  
         `   txpower = 17`  
         `   spreadingfactor = 9`  
         `   codingrate = 5`

`[[LocalTCP]]`  
         `   type = TCPServerInterface`  
         `   enabled = yes`  
         `   listen_ip = 0.0.0.0`  
         `   listen_port = 4242`

`[lxmf]`  
         `   propagation_node = db2a126920752429bfc27b05ecf13f77`  
         `   try_propagation_on fail = yes`

Sur le PC prendre  type = TCPClientInterface (pas server)

# Comprendre le fonctionnement

## processus à distance

Comment savoir se qui tourne sur le raspberry à distance ; top est une commande bien pratique 

    top

<img width="755" height="462" alt="image" src="https://github.com/user-attachments/assets/b99f9be2-9fee-4786-82a3-85d15b9207f1" />


* [Flipper](https://github.com/arnaudrco/exemples/wiki/Banc-de-test-Flipper)
* [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
* [pico](https://github.com/anumby-source/raspberry-pico/wiki)
* [esp](https://github.com/arnaudrco/CROUS-micro-python/wiki)
