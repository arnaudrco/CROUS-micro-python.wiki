8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

Tester la mémoire, le fonctionnement audio en mode I2S ? Pas facile de comprendre pourquoi certaines options sont indispensables ; j'ai pris un exemple avec un banc de test webradio 

# banc de test S2

<img width="199" height="256" alt="image" src="https://github.com/user-attachments/assets/1cdddcba-6079-423c-b01d-e637845d1061" />

les broches sont sur 4 rangées

<img width="397" height="502" alt="image" src="https://github.com/user-attachments/assets/61150557-ee4d-4b4b-ad29-b101eb3d87de" />

## Touches capacitives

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


