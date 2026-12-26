Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) avec [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

# sx1262 avec RP2040

Raspberry Pi zero avec XIAO sx1262 avec les broches du SPI0 ; ça marche !

<img width="393"  alt="image" src="https://github.com/user-attachments/assets/fa1db2e4-76d2-4614-bd09-a6a068d10f4e" />

     https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json

arduino-pico (Earle Philhower) : 

SPI = SPI0 sur GP2/GP3/GP4/GP5, 

SPI1 = SPI1 sur GP14/GP12/GP15/GP13

# XIAO

<img width="186" alt="image" src="https://github.com/user-attachments/assets/c651af11-fe72-431f-8870-ea3472e0c606" />

les couples SX1262 et esp32 ou RP2040 sans PCB ; assemblage facile sans soudure ; SX1262 avec broche XIAO

<img width="536" alt="image" src="https://github.com/user-attachments/assets/265c9b7a-39f5-4f9e-85d1-266088b830ee" />

XIAO esp32s3

<img width="457" " alt="image" src="https://github.com/user-attachments/assets/5401618b-e733-4575-b0aa-5ac12e655446" />

processeur XIAO rp2040

<img width="444"  alt="image" src="https://github.com/user-attachments/assets/57dcebd7-09e4-4086-b824-bfd21f3b81f0" />

[CODE](https://github.com/arnaudrco/CROUS-micro-python/blob/main/LORA/README.md)

# Tester le composant SX1262

Il est sous différentes versions sans ou avec protection métallique

<img width="302" height="302" alt="image" src="https://github.com/user-attachments/assets/9ec5154b-abdf-4ff2-8af1-692fd5fdde91" />

modèle ra62, puissance d'émission RX 22

<img width="293" height="301" alt="image" src="https://github.com/user-attachments/assets/64753e70-4a5f-4258-9c3f-c427118c52c3" />

modèle xiao : le processeur s'empile sur le dessus 

<img width="252" height="219" alt="image" src="https://github.com/user-attachments/assets/4420ab26-c95f-4872-96e8-0193d1429d49" />

Certains composants sont défectueux ou ils ont des plages de fonctionnement différentes. SX1262 est très courant pour construire des répondeurs LORA. Un banc de test est bien utile !

<img width="476" height="394" alt="image" src="https://github.com/user-attachments/assets/9f05fd3d-b34d-4749-b1fa-491f8090cf9c" />

Test avec la bibliothèque RadioLib :
  - pins (SPI slave select, DIO1, DIO2, BUSY pin)
  - carrier frequency
  - bandwidth
  - spreading factor
  - coding rate
  - sync word
  - output power during transmission
  - CRC
  - preamble length
  - TCXO voltage
  - DIO2 RF switch control


La puissance n'est pas toujours compatible avec la puce ; coding rate de 2 ne passe pas toujours ; cela m'a évité d'avoir une erreur "mismatch" en lançant une application ! 

[CODE](https://github.com/arnaudrco/CROUS-micro-python/blob/main/LORA/README.md)

# liens
* [LORA pur](https://github.com/arnaudrco/exemples/wiki/LORA)
* [LORA avec programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) 
* [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros)  
* [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages 
* [LORA faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

Comprendre les composants
* [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband)
* [stm32](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-STM32)
[NRF52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840)
[SX1262](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-SX1262)
[LCD12864](https://github.com/arnaudrco/CROUS-micro-python/wiki/Affichage-LCD12864)