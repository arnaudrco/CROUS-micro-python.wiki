8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)


monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

# LORA sans programmer

n'hesitez pas à jouer avec les commandes "AT" ; avec LORA construisez une [balise](https://github.com/arnaudrco/exemples/wiki/LORA#comprendre-lora-avec-une-simple-balise) ; en cas d'erreur il existe une commande de retour aux paramètres "usine"

    AT+FACTORY


<img width="461" height="256" alt="image" src="https://github.com/user-attachments/assets/0ec56abf-8f0e-4b7c-8b40-235041db9406" />


Ouvrez une interface série à 9600 bauds comme celle d'arduino ; régler 9600 et "CR NL"

<img width="728" height="245" alt="image" src="https://github.com/user-attachments/assets/ae85bebf-dbf8-4d02-b974-d777a18d0e45" />

pour entrer en mode communication "AT" , taper "+++"

<img width="338" height="342" alt="image" src="https://github.com/user-attachments/assets/a885531f-0115-4d3e-8237-a79cfdddef3a" />

Vous recevez ce qu'envoie la balise 

<img width="262" height="92" alt="image" src="https://github.com/user-attachments/assets/38f024ef-ebe0-4bc4-a5ed-329e446086d4" />

avec une interface série, quelques commande "AT"

<img width="557" height="507" alt="image" src="https://github.com/user-attachments/assets/2dc8d234-c935-4dc4-9fe8-c0b99f35ac01" />

Pour modifier , ajouter "=8" ou "8" 

    AT+SF 8

Pour un module en 868 MHz 

    AT+SF=8
    AT+CR=1     # Coding Rate 4/5
    AT+IPR=9600 # Baudrate UART
    AT+W=21,868 # Fréq 868.0 MHz
    AT+SAVE     # Sauve en EEPROM
    AT+RESET    # Redémarre

Et voila ! SF (Spreading Factor) passe à 8 ; amusez vous a jouer sur les paramètres pour augmenter la distance de transmission au détriment de la rapidité : en lançant sur un LR02

    AT+HELP

<img width="259" height="297" alt="image" src="https://github.com/user-attachments/assets/8eafc094-3d89-4466-a015-67e64b093549" />

Réponse pour un LR22

<img width="252" height="279" alt="image" src="https://github.com/user-attachments/assets/167316a7-bb84-40d2-8412-7534353916b3" />

Les modules n'ont pas les même paramètres. Bon courage : il existe un peu de documentation pour DX-SMART par exemple

https://github.com/DX-SMART/LoRaModule/blob/main/DX-LR01%2602-900Mhz%20Development%20%26%20User%20Information.rar

Fréquence exprimée sous forme hexadécimale de 00 à A0 par pas de 0,5 MHz

   AT+CHANNELxx 

canal 00 = 850 MHz
canal 24 = 868 MHz

Finalement la documentation n'est pas si compliquée . Avec la commande AT+RESET le module sauvegarde la configuration . LEVEL3 donne SF 9

## AT+MODE0 transparent

<img width="632" height="303" alt="image" src="https://github.com/user-attachments/assets/f34a0e40-4e7e-4f0e-b7da-00654120a246" />

le mode transparent est le mode par défaut pour communiquer avec tous les modules du même canal

1. Connect the two DX-LR02-900T22D modules to the serial port and power supply.
2. send +++, let the module into the AT command mode.
3. use AT+MODE0 to set both modules in transparent transmission mode.
4. use AT+LEVEL to configure two LR02-900T22D modules for the same rate level, for example: set
the level to 1, send instructions
AT+LEVEL1.
(Only when the RF parameters of the two modules are the same can the data be transmitted. If
the parameters are configured by yourself, you can use AT+HELP to compare whether the
basic RF parameters of the two modules are the same.)
5. Power off and restart the module or use AT+RESET to restart, and the instructions will take
effect after restarting.
6. a module to send data, another module can receive data.
(Note: lora is a half-duplex protocol, so only one module can be sent at a time)

## AT+MODE1 point à point

dans ce mode un seul module du même canal reçoit le message 

<img width="423" height="222" alt="image" src="https://github.com/user-attachments/assets/baffb85f-b41d-44d2-8d93-d5c37a707edc" />

## AT+MODE2 broadcast

<img width="429" height="213" alt="image" src="https://github.com/user-attachments/assets/3a6c6c60-a2e2-48bf-bc9e-c5f44b9d0793" />

dans ce mode tous les modules du même canal reçoivent le message quelque soit leur adresse

## Puissance du signal (RSSI)

Receive Signal Strength Indication (RSSI)

<img width="1107" height="512" alt="image" src="https://github.com/user-attachments/assets/e8d682ae-4d02-4428-82e9-7fb39becb1a8" />

La transmission entre 2 modules A et B va dépendre du matériel et des conditions exterieures
* puissance émetteur A
* sensibilité du récepteur B 
* propagation entre A et B

<img width="717" height="440" alt="image" src="https://github.com/user-attachments/assets/271c69d3-708b-4b60-9f3a-8a476f39e38e" />

* niveau de bruit ambiant 

Des modules comme le LR03 ont une puissance de 30 dbm

    AT+DRSSI1
+DRSSI=1

le niveau de bruit du canal est accessible par

   AT+ERSSI

le module répond -128 

<img width="167" height="39" alt="image" src="https://github.com/user-attachments/assets/1170641c-97e8-455f-b970-4afed883d421" />

Les changements entre les versions du logiciel "AT" sont importants. Pour LR02 et LR03 

<img width="423" height="169" alt="image" src="https://github.com/user-attachments/assets/1b4ae406-862c-4fcc-a5e4-00fed9b9ddd9" />

Le LR02 chauffe moins donc les fabricants mettent souvent des MCU moins chers type STM8 ou N76E003. Résultat : firmware AT plus limité, parfois pas de AT+RSSI?.Si AT+RSSI? répond ERROR, 2 options :Flasher un firmware REYAX RYLR998 compatible. Il tourne sur LR02.Passer en SPI avec RNode_Firmware sur RP2040. Là tu bypass l’AT et t’as RSSI/SNR garantis.



# Balise [LORA](https://github.com/arnaudrco/exemples/wiki/LORA) "433"

avec un petit affichage ; montage sur LORA-02 (LX1262) très économique en 433 MHz

<img width="382" height="401" alt="image" src="https://github.com/user-attachments/assets/57ee3a91-1042-48a0-9ac6-6d9c5f48e12d" />

version soudée ; pour 433 Mhz les modules sont moins faciles pour accéder au mode spi ; très compact ensuite

https://github.com/user-attachments/assets/68290c73-0ada-4fe9-8b02-d03fa0723fb4

[CODE](https://github.com/arnaudrco/exemples/tree/main/LORA-blink)

avec un affichage en dB de la transmission (-46 dB ici ) : 

<img width="1093" height="602" alt="image" src="https://github.com/user-attachments/assets/24184d48-af61-4a7d-a519-2c7024a38f55" />

## objet connecté avec LORA

les modules SX127x comme le SX1278 en 433 MHz n'ont pas de broche "busy" ni de gestion d'interruption 

<img width="222" height="177" alt="image" src="https://github.com/user-attachments/assets/26cc1905-3431-46e3-b475-8771ab2598ba" />

Très pratique pour réaliser un système d’irrigation IoT basé sur ESP8266 et Lora : le capteur envoie ses données via LORA

https://www.moussasoft.com/comment-module-sx1278-avec-arduino-et-esp8266/


<img width="453" height="263" alt="image" src="https://github.com/user-attachments/assets/70e5b3dd-1beb-4d0b-bdb9-ac016601f66a" />


# LORA 868 MHz

Pas facile d'utiliser les anciens modules sx1262 qui ont une broche "DUTY" et une gestion d'interruption ; la consommation est un peu réduite ; j'ai créé un montage qui affiche le RSSI 

<img width="909" height="655" alt="image" src="https://github.com/user-attachments/assets/2ecc8fe7-0e8e-41c1-b1d3-06a71bc5ffcd" />

2 montages affichent un RSSI excellent (-5) : les antennes sont côte à côte !

[CODE](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/1262-spi.ino)

## portée

| Fréquence | 433 MHz | 868 MHz |
| --- | --- | --- |
| Longueur d'onde | ~69 cm | ~35 cm |
| Atténuation en espace libre | -6 dB (meilleure) | 0 dB (référence) |
| Portée typique (SF9, 14 dBm) | 1-2 km urbain, 5-10 km ligne de vue | 0.5-1 km urbain, 2-5 km ligne de vue |
| Pénétration obstacles | Meilleure (λ plus grande) | Moyenne |
| Antenne | Plus grande (λ/4 ~17 cm) | Plus petite (λ/4 ~8.6 cm) |
| Réglementation EU | 10 mW (10 dBm) max, sans licence | 25 mW (14 dBm) max, sans licence |
| Bruit RF | Plus de bruit industriel | Généralement plus propre |

Pourquoi 433 MHz a souvent plus de portée ?
1. Moins d'atténuation : Les ondes 433 MHz traversent mieux les obstacles (murs, végétation)
2. Meilleure diffraction : Les λ plus grandes "contournent" les obstacles
3. Antenne : Une antenne 433 MHz est 2x plus grande, donc souvent plus efficace si bien conçue

Quand choisir 868 MHz ?
1. Taille : Besoin d'une antenne très compacte (<5 cm)
2. Débit | SF : Même SF, le 868 MHz est un peu plus rapide (BW équivalent)
3. Réseau dense : Plus de canaux disponibles en 868 MHz (EU)
4. Consommation : Un peu moins de courant en TX (dB perdus en ligne)

Exemple concret
- 433 MHz : Idéal pour des capteurs extérieurs, champs, compteurs, alarme anti-intrusion
- 868 MHz : Plutôt pour des objets connectés urbains, smart home, trackers, avec antenne PCB

Facteurs qui influencent plus que la fréquence
1. SF (Spreading Factor) : SF12 = 10x plus de portée que SF7
2. Antenne : Une antenne mal adaptée = -10 dB direct
3. Hauteur : 10 m de haut = +10 dB vs 1 m
4. Obstacles : Béton armé = -20 dB, forêt dense = -30 dB

## version mixte 433/868

    // Interface 1 : E220-433
    #define E220_TX_PIN   17
    #define E220_RX_PIN   18  
    #define E220_M0_PIN   4
    #define E220_M1_PIN   5
    #define E220_AUX_PIN  6

    // Interface 2 : LLCC68-868
    #define LLCC68_SCK_PIN    12
    #define LLCC68_MISO_PIN   13
    #define LLCC68_MOSI_PIN   11
    #define LLCC68_NSS_PIN    10
    #define LLCC68_RST_PIN    14
    #define LLCC68_BUSY_PIN   9
    #define LLCC68_DIO1_PIN   8

plus de fils ; les avantages sont considérables

<img width="531" height="272" alt="image" src="https://github.com/user-attachments/assets/320dbc4a-e00e-4f03-88bb-6035ee2ad49d" />



Pour créer un nœud physique

<img width="286" height="290" alt="image" src="https://github.com/user-attachments/assets/c2498751-2bbb-4ba2-8465-639f5844aaef" />

sur un esp32 

<img width="386" height="301" alt="image" src="https://github.com/user-attachments/assets/43a8ef6c-9dfb-4b9f-88c4-e1b4ef879040" />

à monter soi même ; cela parait simple sur le papier ; les 2 modules 

<img width="573" height="400" alt="image" src="https://github.com/user-attachments/assets/79205989-62b4-4adf-b3fb-5a7c822a5548" />

le montage demande de la soudure ; le boitier est compact 

<img width="572" height="520" alt="image" src="https://github.com/user-attachments/assets/eabfd9fb-d47b-4e10-8548-87bbee5bab74" />

après soudure ; long mais économique 

<img width="413" height="391" alt="image" src="https://github.com/user-attachments/assets/02440b7c-928f-4e81-be0d-b4d40c9a21ea" />


programmation avec ESPConnect

    https://thelastoutpostworkshop.github.io/ESPConnect/

 ESP32-C3 <------------> DX-LR30 (SX1262)

-------------------------------------------

GPIO10 ---------------> SCK (Horloge SPI)

GPIO6 <---------------- MISO (SPI)

GPIO7 ----------------> MOSI (SPI)

GPIO5 ----------------> NSS / CS (Sélection de l'esclave SPI)

GPIO20 <--------------- DIO1 (IRQ)

GPIO4 <---------------- BUSY

GPIO21 ---------------> RESET

GPIO2 ----------------> RXEN

GPIO3 ----------------> TXEN

3V3 -------------------> VCC (n’utilisez que 3.3v)

GND ------------------> GND

-----------------| DIO2 (ne pas connecter)

"Le module Lora SX1262 est couramment utilisé dans les dispositifs meshtastic. Je voulais tester meshtastic et j'ai des cartes de développement ESP32 et ESP C3. Je viens d'acheter le module Lora DX-LR30 qui est livré avec une grande antenne (pas l'antenne parfaite à la fin) mais elle est super pour tester. N'oubliez pas de sélectionner la bande de votre module et l’antenne selon votre région et les règles locales. Pour commencer, ce sera une configuration minimale afin de tester : juste le module Lora et la carte de développement microcontrôleur, pas de boutons, pas d'écran, pas de GPS, pas de capteurs. "

<img width="581" height="687" alt="image" src="https://github.com/user-attachments/assets/69b473f0-dfad-4560-a6fa-d4377419187a" />


A lire https://www.reddit.com/r/meshtastic/comments/1rijgsb/ready_to_use_firmware_to_esp32_c3_super_mini/

# durée de transmission

<img width="852" height="446" alt="image" src="https://github.com/user-attachments/assets/2667277d-8bf8-43e8-b978-b1c20a9188d2" />

    https://www.loratools.nl/#/airtime

# SIDEBAND / nomadnet

https://github.com/markqvist/nomadnet une version en ligne SIDEBAND 

<img width="344" height="371" alt="image" src="https://github.com/user-attachments/assets/0a22ba6a-a7d6-49f0-b39a-fea5d9cc5012" />

mode d'emploi pour connecter SIDEBAND entre PC et smartphone

<img width="564" height="258" alt="image" src="https://github.com/user-attachments/assets/0e2db159-7a5e-435e-b6b5-fbd9bcf048b9" />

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

# References

pour la propagation de LORA excellent document

<img width="1200" height="459" alt="image" src="https://github.com/user-attachments/assets/65540767-1185-4a74-87da-3ee4329fbde4" />


https://lora.readthedocs.io/en/latest/


# Montée en compétence

Les objets informatiques sont de plus en plus complexes, avec un système au mieux non controlable au pire malveillant  ; comment faire face aux géants du web ? L'association se prépare à relever des nouveaux défis pour avoir des prises connectés reprogrammées ou avec une association de Bures des connexions LORA sans internet 


* [Flipper](https://github.com/arnaudrco/exemples/wiki/Banc-de-test-Flipper)
* [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
* [pico](https://github.com/anumby-source/raspberry-pico/wiki)
* [esp](https://github.com/arnaudrco/CROUS-micro-python/wiki)
