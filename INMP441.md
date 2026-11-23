8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

# Baregraph

<img width="504" height="351" alt="image" src="https://github.com/user-attachments/assets/15dd341f-2e47-40a7-b184-4fe6b164ec10" />
 
afficher l'amplitude du son (rms) 

<img width="166" height="163" alt="image" src="https://github.com/user-attachments/assets/7e56b3a8-7373-45b7-af70-72d8b8d58120" />

[CODE](https://github.com/arnaudrco/CROUS-micro-python/tree/main/inmp-rms)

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

## broches

Pas facile d'utiliser la numérotation ; traduction en plaçant les définitions dans le code

// left side (top to bottom)

    #define D0 (0ul) // P0.06 (TX)
    #define D1 (1ul) // P0.08 (RX)
    #define D2 (2ul) // P0.17 (SCK)
    #define D3 (3ul) // P0.20 (MISO)
    #define D4 (4ul) // P0.22 (MOSI)
    #define D5 (5ul) // P0.24 (CS)
    #define D6 (6ul) // P1.00 (SDA)
    #define D7 (7ul) // P0.11 (SCL)
    #define D8 (8ul) // P1.04
    #define D9 (9ul) // P1.06

    #define D10 (10ul) // P0.09 (NFC1)
    #define D11 (11ul) // P0.10 (NFC2)
    #define D12 (12ul) // P1.11
    #define D13 (13ul) // P1.13 (SDA1)
    #define D14 (14ul) // P1.15 (SCL1)
    #define D15 (15ul) // P0.02/AIN0 (A0)
    #define D16 (16ul) // P0.29/AIN6 (A1)
    #define D17 (17ul) // P0.31/AIN7 (A2)

// extra center pins (left to right)

    #define D18 (18ul) // P1.01 (SCK1)
    #define D19 (19ul) // P1.02 (MISO1)
    #define D20 (20ul) // P1.07 (MOSI1)


// LEDs

    #define PIN_LED (22) // USR LED is P0.15
    #define LED_PWR (PINS_COUNT) // no LED_PWR
    #define PIN_NEOPIXEL (PINS_COUNT) // no neopixel
    #define NEOPIXEL_NUM 0
    #define LED_BLUE PIN_LED // required by bluefruit library
    #define LED_BUILTIN PIN_LED
    #define LED_STATE_ON 1 // State when LED is on

https://github.com/FastLED/FastLED/issues/2422

# Liens

<img width="386" height="382" alt="image" src="https://github.com/user-attachments/assets/c1c43792-d496-4627-805d-5bb1d8f4e4ea" />

* [Banc-de-test-microphone-MEMS](https://github.com/anumby-source/jouets/wiki/Banc-de-test-microphone-MEMS)
* [ampli-microphone](https://github.com/anumby-source/jouets/wiki/Pr%C3%A9ampli-microphone)
* [baregraph](https://github.com/arnaudrco/festisol/wiki#sonom%C3%A8tre-%C3%A0-baregraph)


