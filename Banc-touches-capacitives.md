8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

Il me manque une interface pour créer des boutons sans mécanique ; cela existe sur des esp ; j'ai testé le fonctionnement des touches capacitives


# esp32

<img width="147" height="106" alt="image" src="https://github.com/user-attachments/assets/5cbad07a-e4ab-4eb2-b534-2bc4911f4c1f" />

les broches capacitives

<img width="776" height="330" alt="image" src="https://github.com/user-attachments/assets/7656d5ac-423f-4ba0-a7db-cb65535ab498" />

https://github.com/espressif/arduino-esp32/blob/master/libraries/ESP32/examples/Touch/TouchRead/TouchRead.ino

## Touches capacitives S2

<img width="236" height="173" alt="image" src="https://github.com/user-attachments/assets/a2fae0ef-fd10-434f-bc38-77e8c650df9c" />

* T0 	GPIO4
* T1 	GPIO0
* T2 	GPIO2
* T3 	MTDO
* T4 	MTCK
* T5 	MTDI
* T6 	MTMS
* T7 	GPIO27
* T8 	32K_XN
* T9 	32K_XP

### banc de test

Comment fonctionne les touches "capacitives" ? banc de test avec une boucle pour lire la fonction ; les sorties varient de 150 à zéro 

<img width="629" height="417" alt="image" src="https://github.com/user-attachments/assets/1da2c805-b6cb-4ee1-83f9-9369503650bf" />

Code [TouchRead](https://github.com/arnaudrco/CROUS-micro-python/blob/main/TouchRead.ino)
