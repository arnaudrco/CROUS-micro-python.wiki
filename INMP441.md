8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

# [Banc-de-test-microphone-MEMS](https://github.com/anumby-source/jouets/wiki/Banc-de-test-microphone-MEMS)

<img width="386" height="382" alt="image" src="https://github.com/user-attachments/assets/c1c43792-d496-4627-805d-5bb1d8f4e4ea" />


# micro Bluetooth

micro Bluetooth avec une ProMicro nRF52840 + INMP441. C’est le combo classique pour un micro BLE audio.

1. Câblage nRF52840 ProMicro <-> INMP441 I2S

<img width="767" height="729" alt="image" src="https://github.com/user-attachments/assets/dd53284c-bb1d-4a0c-ab70-509071b39231" />

*INMP441*	*nRF52840 ProMicro*	*Note*
* VDD	3V3	3.3V uniquement
* GND	GND	Masse
* SD	P0.25	I2S DIN
* WS	P0.24	I2S LRCLK
* SCK	P0.23	I2S SCLK
* L/R	GND	Canal gauche. Mets à VDD pour droit

2. Code Arduino avec Bluefruit nRF52
Installe le core Adafruit nRF52 dans l’IDE Arduino.

3. Points clés

    I2S vs PDM : L’INMP441 sort en I2S. Le nRF52840 gère I2S mais la lib PDM est plus simple. Ça marche car PDM = I2S 1-bit. Qualité OK pour voix
    Débit BLE : 16kHz mono 16-bit = 256kbit/s. Le BLE 4.2 du nRF52 tient ∼200kbit/s réel. Donc 16kHz c’est le max fiable. Pour 32kHz passe en BLE 5.0 2M PHY
    Buffer : Envoie par paquets de 20 à 512 octets via BLEUart. Au-delà ça fragmente
    Conso : ∼8mA en streaming. Une LiPo 500mAh = 60h


4. Côté réception
App nRF Connect ou appli custom qui lit le service Nordic UART. Tu récupères du PCM 16kHz 16-bit brut.

[CODE](https://github.com/arnaudrco/CROUS-micro-python/blob/main/NRF52840/nrf-inmp.ino)
