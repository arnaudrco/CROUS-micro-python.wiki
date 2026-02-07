8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

# S3 zero

Tester la mémoire, le fonctionnement audio en mode I2S ? Pas facile de comprendre pourquoi certaines options sont indispensables ; j'ai pris un exemple avec un banc de test webradio avec une sortie sur une prise de type écouteur pour brancher sur un lecteur de CD. [CODE](https://github.com/arnaudrco/CROUS-micro-python/tree/main/esp32S3/jack-camille)

<img width="492" height="511" alt="image" src="https://github.com/user-attachments/assets/4dd60450-a2f4-4af3-82b3-b6afb220cf8b" />


# S3 super mini

<img width="346" height="331" alt="image" src="https://github.com/user-attachments/assets/abeaf646-8c03-415e-91bd-ae226a25884f" />

la version mini a seulement 512 K octets de mémoire "sram" ; prendre la version "zéro" pour certaines applications comme la webradion du "zéro" ; les [touches-capacitives](https://github.com/arnaudrco/CROUS-micro-python/wiki/Touches-capacitives#touches-capacitives-esp32) fonctionnent parfaitement ; la broche 48 sert à la fois pour la LED rouge et la couleur NEOPIXEL

code [touch](https://github.com/arnaudrco/CROUS-micro-python/blob/main/esp32S3/touch.py)




# banc de test S2

<img width="199" height="256" alt="image" src="https://github.com/user-attachments/assets/1cdddcba-6079-423c-b01d-e637845d1061" />

les broches sont sur 4 rangées

<img width="397" height="502" alt="image" src="https://github.com/user-attachments/assets/61150557-ee4d-4b4b-ad29-b101eb3d87de" />


## Une web radio simple avec un S2

La broche SCK doit être mise à 0V (GND ).

<img width="693" height="718" alt="image" src="https://github.com/user-attachments/assets/a1e75963-dccd-4137-8385-eee513524571" />

Lire [webradio](https://github.com/arnaudrco/exemples/wiki/Webradio) 

Code à compiler avec les options  outils > partition > HUGE APP et "enable" SPRAM

https://github.com/arnaudrco/exemples/tree/main/jack3

## web radio S3

<img width="607" height="503" alt="image" src="https://github.com/user-attachments/assets/c5eb76aa-a7a7-4b2a-b42d-571c417727f9" />

code [ICI](https://github.com/arnaudrco/exemples/blob/main/S3-jack/S3-jack.ino)

Code à compiler avec les options outils > partition > HUGE APP et SPRAM > QSPI

## comprendre le fonctionnement

Comment savoir si le signal audio fonctionne ? il utilise le format I2S ; avec un oscilloscope je mesure

signal Bck 700 KHz

<img width="438" height="470" alt="image" src="https://github.com/user-attachments/assets/539e2a98-e762-4be4-a015-f4d21fb98ae8" />

signal Din à 21 KHz environ

<img width="440" height="476" alt="image" src="https://github.com/user-attachments/assets/2d032443-f4aa-4a81-a4e2-2ab842db5469" />

Lire de nombreux essais en [Python](https://github.com/arnaudrco/CROUS-micro-python/wiki) 

# [Webradio](https://github.com/arnaudrco/exemples/wiki/Webradio)

# [Touches sensitives](https://github.com/arnaudrco/CROUS-micro-python/wiki/Touches-capacitives)

# Applications vocales

## mot clé

reconnaissance de mot

<img width="622" height="470" alt="image" src="https://github.com/user-attachments/assets/6448488a-24cb-4362-9c13-b086f2c378e5" />

www.hackster.io/amy/keyword-spotting-on-esp32-s3-with-inmp441-and-max7219-c3de33

## assistant vocal 

<img width="673" height="476" alt="image" src="https://github.com/user-attachments/assets/c6feecb0-79c0-428a-9b47-82a62fc2176d" />

https://github.com/derdacavga/Esp32-Ai-Voice-Assistant

## interface web

web socket 

<img width="639" height="360" alt="image" src="https://github.com/user-attachments/assets/b8a4ee11-3d7e-47bf-ae30-20916eee9701" />

https://github.com/0015/ThatProject/tree/master/ESP32_MICROPHONE/Broadcasting_Your_Voice/wsAudioServer

## LORA 

<img width="729" height="391" alt="image" src="https://github.com/user-attachments/assets/f6c368de-b9b0-475a-b5ec-5dff3a3bb0e7" />

https://github.com/0015/ThatProject/tree/master/ESP32-LoRa/Chat_APP_SX1262
