8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 


# Processeur faible consommation

<img width="472" height="308" alt="image" src="https://github.com/user-attachments/assets/8b69cc38-6866-4a79-adc5-a326b08bb1e6" />

la documentation commerciale est mauvaise 

https://wiki.icbbuy.com/doku.php?id=developmentboard:nrf52840

MESH avec écran OLED 

les modules gérent un bluetooth économe en énergie (BLE) : ils dialoguent en réseau ; avec une radio LORA ils dialoguent en meshtastic 

<img width="581" height="402" alt="image" src="https://github.com/user-attachments/assets/accff314-ca4a-4547-be26-e05ad0529112" />

https://adrelien.com/meshtastic-diy-how-to-build-your-own-meshtastic-node-nrf52840-lora-radio/

    LoRa Module Pin: MISO -> nRF52 Pin: P0.02
    LoRa Module Pin: MOSI -> nRF52 Pin: P1.15
    LoRa Module Pin: SCK -> nRF52 Pin: P1.11
    LoRa Module Pin: NSS -> nRF52 Pin: P1.13
    LoRa Module Pin: DIO0 -> nRF52 Pin: P0.29
    LoRa Module Pin: DIO1 -> nRF52 Pin: P0.10
    LoRa Module Pin: RESET -> nRF52 Pin: P0.09

## installation Meshtastic

    Visit the Meshtastic web flasher
    Select "NRF52 Pro-micro DIY variant" from the list
    Download the UF2 file
    Put your node in DFU mode again
    Drag and drop the downloaded UF2 file onto the drive
    Wait for the device to restart (this may take a minute or two)