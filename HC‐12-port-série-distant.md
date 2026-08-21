8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

Applications pratiques de LORA ; monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique. 


<img width="581" height="394" alt="image" src="https://github.com/user-attachments/assets/8d24e882-de7f-4fbd-a941-a45fd2315052" />

Comment réaliser un port série distant ? HC 12 remplace une liaison filaire

<img width="248" height="167" alt="image" src="https://github.com/user-attachments/assets/71b5a004-1755-4829-8102-fe07fac53544" />

Le HC-12 433 MHz est un module émetteur-récepteur radio longue portée (jusqu'à 1 000 m en champ libre). Il émule un port série UART transparent, permettant de relier facilement un microcontrôleur comme un Arduino ou un Raspberry Pi sans configuration complexe


    Silicon Labs Si4463 RF chip and an 
    STM8 microcontroller. 
    UART connection up to 1.8 kilometers in open space, operating across
    100 channels between 433.4 MHz and 473.0 MHz

modes de fonctionnement

<img width="324" height="311" alt="image" src="https://github.com/user-attachments/assets/9cfb63c3-d1c0-484a-91fa-55cf85b39d23" />


Dimensions

<img width="408" height="256" alt="image" src="https://github.com/user-attachments/assets/d58bfb90-562c-432e-95a7-78cec1dbdb28" />

# Essai mode AT

Branchez sur un adaptateur UART avec un seul HC-12 : Le HC12 passe en mode AT à 9600 bps quand SET est à la masse.

<img width="915" height="686" alt="image" src="https://github.com/user-attachments/assets/31ac9685-328f-45ec-9d4d-9b2fe13a39c8" />

je tape "AT" pour recevoir "OK, "AT+RP" me donne la puissance

    AT+RP

<img width="825" height="315" alt="image" src="https://github.com/user-attachments/assets/700835ab-04a4-4d0e-a85e-21d43115529f" />

Si SET est à la masse avant d’alimenter en 5V, on genère un reset à la config de base 9600,F3,C001,100mW.

-  Prendre "Les deux NL et CR"
-  Entrer AT puis clic sur "Envoyer" (ou "Entrée" au clavier, c’est equivalent).

La réponse du module commence toujours par "OK". Par exemple AT+RX imprime les 4 lignes de paramètres

OK+B9600 //vitesse de la liaison série

OK+RC007 //Canal 7

OK+RP :+20dBm //Puissance ici 100mW

OK+FU3 //Mode de transmission

tuto https://loutrel.org/TutoHC12.html

#  Balise avec un arduino

HC est branché sur pin 10 et 11 ( jaune et vert )

<img width="238" height="301" alt="image" src="https://github.com/user-attachments/assets/d5caed83-faca-43e5-a6ea-fd45dc76e1cb" />


voici le message reçu 

<img width="516" height="323" alt="image" src="https://github.com/user-attachments/assets/6a30bbbd-bfcd-44e0-b1ef-9f1e3afd599e" />

source  https://www.moussasoft.com/utilisation-de-module-hc-12-si4463-avec-arduino/

<img width="369" height="460" alt="image" src="https://github.com/user-attachments/assets/62e76fbc-f0b9-44f3-bf13-092c94932106" />



# Affichage [linky](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp) avec hc-12

<img width="513" height="1024" alt="image" src="https://github.com/user-attachments/assets/3043a53a-e9f0-4d5b-9bce-8560843b04dd" />

lecture du signal 50 KHz

<img width="734" height="328" alt="image" src="https://github.com/user-attachments/assets/a4c0d392-37aa-4b2e-b521-c6234cad511b" />


L'association d'un compteur Linky et d'un module radio HC-12 (433 MHz) permet de déporter sans fil les informations de la TIC (Téléinformation Client) vers un système de suivi (comme un ESP32, un Arduino ou un serveur domotique) situé à distance. 
Branchement et Principe

    Relier la sortie TIC du compteur Linky (bornes I1 et I2 ou TIC) à l'entrée d'un optocoupleur ou directement sur le port série (RX/TX) via une adaptation de niveau si nécessaire.
    Connecter la broche TX du flux de données Linky vers la broche RX du module émetteur HC-12. 
    Configurer les modules HC-12 à une vitesse stable (généralement 9600 bauds) pour limiter les erreurs de transmission des trames série. 
    Utiliser un second module HC-12 relié au récepteur (ex. ESP32) pour récupérer les trames et les injecter dans un ecran ou un logiciel de domotique. 

https://f1atb.fr/fr/domotique/esp32/affichage-linky-en-temps-reel/

[LINKY](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)

# Liens 

https://datacapturecontrol.com/articles/data-communication/wireless/rf/hc12/hc12-module

<img width="779" height="246" alt="image" src="https://github.com/user-attachments/assets/0b48d603-23e1-40c1-a6ad-32769ae99111" />


https://statics3.seeedstudio.com/assets/file/bazaar/product/HC-12_english_datasheets.pdf

LORA
* [LORA pur](https://github.com/arnaudrco/exemples/wiki/LORA)
* [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros)  
* [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages 
* [frugal](https://github.com/arnaudrco/exemples/wiki/LORA-frugal)  

Comprendre les composants
* [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) 
* [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband)
* [stm32](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-STM32)
* [NRF52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840)
* [SX1262](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-SX1262)
* [LCD12864](https://github.com/arnaudrco/CROUS-micro-python/wiki/Affichage-LCD12864)
* [LLCC68](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-LLCC68)
