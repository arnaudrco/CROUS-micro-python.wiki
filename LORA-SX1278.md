8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) avec [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

# Tester le composant SX1278

RA02 est une carte commerciale AI Thinker

<img width="301" height="290" alt="image" src="https://github.com/user-attachments/assets/afd96343-7941-474e-92c1-071702384c8b" />

il existe une version économique plus simple

<img width="619" height="624" alt="image" src="https://github.com/user-attachments/assets/6ddd0c64-e64f-4de8-94e1-d06ce5260be9" />

test avec 2 modules de fabricants différents

<img width="392" height="443" alt="image" src="https://github.com/user-attachments/assets/9e0b9807-73dd-4634-9d8d-7a6d2e3406e3" />


Certains composants sont défectueux ou ils ont des plages de fonctionnement différentes. SX1262 est très courant pour construire des répondeurs LORA. Un banc de test est bien utile !

<img width="447" height="447" alt="image" src="https://github.com/user-attachments/assets/4da99b34-1804-41cd-890f-12f02f44bf4d" />

Source PXL1276-D01 module sans fil est la dernière puce sans fil de technologie de modulation LoRaTM de SEMTECH, le module en plus de la technologie traditionnelle de modulation GFSK, mais utilise également la technologie de spectre étalé LoRa (à distance), avec communication à spectre étalé ultra-longue distance, anti-interférence élevée et minimise la consommation de courant. L'utilisation du mode LoRaTM permet d'atteindre une sensibilité élevée de 148dbm, et avec une puissance de sortie intégrée de + 20 dBm

# avec PCB 

En projet : créer un pcb pour LORA pour mettre ensemble esp , puce 433 et un port I2C pour ajouter un écran et des capteurs

<img width="250" height="183" alt="image" src="https://github.com/user-attachments/assets/c49f16b7-8032-4132-b648-61ebbeb378ad" />


[CODE](https://github.com/arnaudrco/CROUS-micro-python/blob/main/LORA/README.md)

# liens
* [LORA pur](https://github.com/arnaudrco/exemples/wiki/LORA)
* [LORA avec programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) 
* [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros)  
* [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages 
* [LORA faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 
* [applications](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-pratique)

Comprendre les composants

* [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband)
* [stm32](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-STM32)
* [NRF52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840)
* [SX1262](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-SX1262)
* [LCD12864](https://github.com/arnaudrco/CROUS-micro-python/wiki/Affichage-LCD12864)