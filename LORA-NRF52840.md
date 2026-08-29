8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) avec [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

<img width="767" height="729" alt="supermini_nicenano" src="https://github.com/user-attachments/assets/48d823ef-9c82-4dfe-bd0e-aa4df41eb4e6" />

Pour avoir un montage frugal, NRF52840 est idéal.

<img width="388" height="470" alt="image" src="https://github.com/user-attachments/assets/cbd267ea-8cdf-408e-8ae5-cfb69f60136c" />

Réalisation de répéteurs LORA ; la consommation est de l'ordre de 10 mA ( pour 100 pour des esp32 !). Un répéteur autonome ajoute un nœud au réseau : j'ai réussi à joindre un contact en Bretagne grâce à la communauté des répéteurs. 

<img width="814" height="670" alt="image" src="https://github.com/user-attachments/assets/576eb210-5bcd-440a-a744-22889a675d9d" />


Banc de test pour NRF52840.nous allons utiliser un processeur faible consommation ; il est souvent utilisé pour construire des périphériques bluetooth

<img width="855" height="642" alt="image" src="https://github.com/user-attachments/assets/0f132787-f54c-4809-b90b-5cd3cdb1e328" /> 

Puce LORA

<img width="220" height="191" alt="image" src="https://github.com/user-attachments/assets/48986746-5a95-4374-80bd-ce4727806012" />


# Processeur sur Arduino

Pas facile à utiliser le circuit ne répond pas lorsqu'il est branché sur USB ; pour accéder au port USB nrf52840 mettre à zero la broche RESET rapidement

<img width="474" height="357" alt="image" src="https://github.com/user-attachments/assets/e0389a3a-c406-4a2b-8927-4bfd9ac970b2" />

Il gère le chargement d'une batterie bat +/-

<img width="472" height="308" alt="image" src="https://github.com/user-attachments/assets/8b69cc38-6866-4a79-adc5-a326b08bb1e6" />

Comme pour rasberry pico, un dossier est créé automatiquement

<img width="550" height="212" alt="image" src="https://github.com/user-attachments/assets/c1d74e22-aa70-4ff0-84c3-b1af1032ed81" />

    UF2 Bootloader 0.6.4 lib/nrfx (v2.0.0) lib/tinyusb (0.12.0-145-g9775e7691) lib/uf2 (remotes/origin/configupdate-9-gadbb8c7)
    Model: nice!nano
    Board-ID: nRF52840-nicenano
    Date: May 17 2022
    SoftDevice: S140 6.1.1

Pour l'utiliser sur Arduino

    https://adafruit.github.io/arduino-board-index/package_adafruit_index.json

Prendre la carte "Adafruit Feather nRF52840 Express"

https://nicekeyboards.com/docs/nice-nano/getting-started/

[CODE](https://github.com/arnaudrco/exemples/tree/main/NRF52) 


# LORA avec nrf52840 

<img width="603" height="541" alt="image" src="https://github.com/user-attachments/assets/eb3cd7fb-c828-4f93-9209-3abad572d45d" />

https://adrelien.com/diy-meshtastic-how-to-build-your-own-meshtastic-device-with-faketec-pcb-nrf52840/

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


# Meshcore

## logiciel Meshcore

    https://meshcore.io/flasher

<img width="646" height="455" alt="image" src="https://github.com/user-attachments/assets/d3aa1280-5ab3-42e0-92d1-8b096b9a819f" />

https://github.com/arnaudrco/CROUS-micro-python/blob/main/LORA/ProMicro_companion_radio_ble-v1.17.1-d929643.uf2

## fabrication PCB

sur le site adrelien

Navigate to [JLCPCB's quote page](https://cart.jlcpcb.com/quote?spm=Jlcpcb.Homepage.1006&ref=adrelien.com)
Download the latest Gerber files (v4) from the [FakeTec PCB repository](https://github.com/gargomoma/fakeTec_pcb/tree/main/gerbers?ref=adrelien.com)
Upload the Gerber ZIP file to JLCPCB
Keep all the default PCB settings (you can change the PCB color if desired)

# Tester NRF52840 

pas facile à utiliser ; les forums sont compliqués ; j'ai écrit un test pour faire clignoter une simple LED :

* pin 1 0.24
* pin 2 0.10
* pin 3 1.15 

#include <Arduino.h>
#include <Adafruit_TinyUSB.h> // for Serial

int ledPin = 3;    // LED connected to digital pin 1.15

void setup() {
  // nothing happens in setup
    Serial.begin(115200);   // Communication série avec l'ordinateur
}

void loop() {
            Serial.println(ledPin);
  // fade in from min to max in increments of 5 points:
  for (int fadeValue = 0 ; fadeValue <= 255; fadeValue += 5) {
    // sets the value (range from 0 to 255):
    analogWrite(ledPin, fadeValue);
    // wait for 30 milliseconds to see the dimming effect
    delay(30);
  }

  // fade out from max to min in increments of 5 points:
  for (int fadeValue = 255 ; fadeValue >= 0; fadeValue -= 5) {
    // sets the value (range from 0 to 255):

    analogWrite(ledPin, fadeValue);
    // wait for 30 milliseconds to see the dimming effect
    delay(30);
  }
}


# références

## impression 3D

https://github.com/mrekin/MeshtasticCustomBoards/tree/main/Gerbers

https://github.com/BlueDrink9/supermini-nrf52840-kicad

# Liens 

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