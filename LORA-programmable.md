8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

# Montée en compétence

Les objets informatiques sont de plus en plus complexes, avec des logiciels au mieux non controlable au pire malveillant  ; comment faire face aux géants du web ? L'association se prépare à relever des nouveaux défis pour avoir des prises connectés reprogrammées ou avec une association de Bures des connexions LORA sans internet 

# LORA sans programmer

<img width="461" height="256" alt="image" src="https://github.com/user-attachments/assets/0ec56abf-8f0e-4b7c-8b40-235041db9406" />

Fréquence exprimée sous forme hexadécimale de 00 à A0 par pas de 0,5 MHz

   AT+CHANNELxx 

canal 00 = 850 MHz
canal 24 = 868 MHz

Finalement la documentation n'est pas si compliquée . Avec la commande AT+RESET le module sauvegarde la configuration . Mode3 donne SF 9

## AT+MODE0 transparent
## AT+MODE1 point à point
## AT+MODE2 broadcast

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

<img width="626" height="621" alt="image" src="https://github.com/user-attachments/assets/89c1cd9b-90e1-4a8f-ba72-3be8af0ee6b1" />


# SIDEBAND

<img width="344" height="371" alt="image" src="https://github.com/user-attachments/assets/0a22ba6a-a7d6-49f0-b39a-fea5d9cc5012" />

mode d'emploi pour connecter SIDEBAND / RETICULUM entre PC et smartphone

<img width="564" height="258" alt="image" src="https://github.com/user-attachments/assets/0e2db159-7a5e-435e-b6b5-fbd9bcf048b9" />

# RNODE avec Pi

<img width="671" height="343" alt="image" src="https://github.com/user-attachments/assets/15c3ffdb-c474-44ac-8585-63920160617a" />


* [Flipper](https://github.com/arnaudrco/exemples/wiki/Banc-de-test-Flipper)
* [Montages](https://github.com/anumby-source/jouets/wiki/Montages)
* [pico](https://github.com/anumby-source/raspberry-pico/wiki)
* [esp](https://github.com/arnaudrco/CROUS-micro-python/wiki)
