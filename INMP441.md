8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

# Test esp-sr

Pas facile à faire fonctionner sous arduino ; voici les paramètres qui marchent

* Gestionnaire de cartes > esp32 > version 3.3.11
* Outils > Type de carte : ESP32S3 Dev Module
* Outils > Flash Size : 16MB (128Mb) -> c'est ça qui te manquait, tu étais en 4MB
* Outils > Partition Scheme : ESP SR 16M (3MB APP / 7MB SPIFFS / 2.9MB MODEL)
* Outils > PSRAM : OPI PSRAM -> N16R8 = 8MB PSRAM en OPI, obligatoire
* Outils > Flash Mode : QIO
* Outils > Erase All Flash Before Sketch Upload : Enabled


<img width="739" height="171" alt="image" src="https://github.com/user-attachments/assets/7b398994-bbe6-4812-80c5-f349ffa2eafc" />

     Quantized wakenet9: wakeNet9_v1h24_Hi,ESP_3_0.63_0.635, tigger:v4, mode:4, p:0
     Quantized8 Multinet5: MN5Q8_v2_english_8_0.9_0.90, beam search:v2


Il existe des micros intelligents ; nous allons fabriquer les notres ; maquette avec INMP441 avec esp32s3 

<img width="394" height="348" alt="image" src="https://github.com/user-attachments/assets/6eac799a-9551-4c55-87d6-a78f9eb5721b" />


# Double microphone

le composant INMP441 gère une voie audio et nous pouvons en mettre 2 ( droit et gauche ) pour améliorer le filtrage

<img width="353" height="349" alt="image" src="https://github.com/user-attachments/assets/3d4339e9-35be-4ce1-a01e-062ad8da72aa" />

Filtrage des échos ( si haut parleur intégré )

<img width="366" height="225" alt="image" src="https://github.com/user-attachments/assets/bf3e7113-0403-416b-b51d-cdebaf761cf9" />


filtrage audio AFE

<img width="813" height="424" alt="image" src="https://github.com/user-attachments/assets/eb7f62f9-b82c-4c23-ae5f-abc3fc1311cc" />

suppression du bruit NS

<img width="475" height="276" alt="image" src="https://github.com/user-attachments/assets/cecf2166-82e0-4a73-a609-9f41868ae5df" />


# reconnaissance de mot clé

<img width="281" height="180" alt="image" src="https://github.com/user-attachments/assets/a04c76d5-b32b-4773-8c6a-d0fc7ad637d4" />

Bonjour ESP ! Je réveille un appareil avec le  mot clé ; dans toutes les langues !

<img width="604" height="450" alt="image" src="https://github.com/user-attachments/assets/1c2f781d-e6e1-4930-90f4-b5451fbd7457" />

librairie ESP-SR "WakeNet"

<img width="534" height="369" alt="image" src="https://github.com/user-attachments/assets/63954c56-942d-4d37-900b-f463226e52a3" />

https://github.com/espressif/esp-sr

déploiement

<img width="832" height="637" alt="image" src="https://github.com/user-attachments/assets/248b625d-f5fb-43ed-9b90-aca4380b097d" />

le nuage de points

<img width="464" height="277" alt="image" src="https://github.com/user-attachments/assets/b8e4140f-a0dc-402b-8866-af3091a3fc21" />

https://github.com/edgeimpulse/example-standalone-inferencing-multi-impulse-arduino-esp32/tree/main

[CODE](https://github.com/arnaudrco/CROUS-micro-python/tree/main/Inference-inmp)

### liens 

Mathématiquement , nous pouvons aussi trier par une analyse par composantes principales 

https://bookdown.org/evraloui/lbira2110/analyse-en-composantes-principales-acp.html

<img width="759" height="517" alt="image" src="https://github.com/user-attachments/assets/b585df6e-b313-444e-bc41-ba489433a120" />

[tri geometrique par K plus proches voisins ](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on)

# classification

comment faire de la reconnaissance multi-locuteurs ; on peut déjà reconnaître un locuteur ; mode d'emploi donné par IA 

### 1. Dans Edge Impulse Studio

Tu crées pas un projet "keyword", tu crées un projet *Audio Classification*.

Tes classes :
- `silence`
- `bruit`
- `locuteur_1` (toi)
- `locuteur_2` (l'autre personne)
- `inconnu`

Il faut *au minimum 2 min par locuteur*, dans 2 pièces différentes, proche / loin du micro. Sinon le modèle apprend la pièce, pas la voix.

Processing block : `MFE` + `Spectral Features`
Learning block : `Classification (Keras)`

Fenêtre : 1 seconde, c'est le meilleur compromis pour l'ESP32.

### 2. Tu déploies pour ESP32

`Deploy > Arduino library > Build`
Tu récupères le .zip, tu l'installes dans Arduino IDE.

### 3. Code ESP32 + INMP441

C'est le code officiel `esp32_microphone_continuous` mais modifié pour l'INMP441 :
#include <EdgeImpulse_Locuteur_inferencing.h>
#include "driver/i2s.h"

#define I2S_SD 32
#define I2S_WS 25
#define I2S_SCK 26

// Buffer Edge Impulse
static int16_t audio_buffer[EI_CLASSIFIER_RAW_SAMPLE_COUNT];
static int audio_idx = 0;

void setupI2S() {
  i2s_config_t cfg = {
    .mode = (i2s_mode_t)(I2S_MODE_MASTER | I2S_MODE_RX),
    .sample_rate = EI_CLASSIFIER_FREQUENCY, // 16000 Hz
    .bits_per_sample = I2S_BITS_PER_SAMPLE_32BIT,
    .channel_format = I2S_CHANNEL_FMT_ONLY_LEFT,
    .communication_format = I2S_COMM_FORMAT_STAND_I2S,
    .intr_alloc_flags = 0,
    .dma_buf_count = 8,
    .dma_buf_len = 1024,
    .use_apll = false
  };
  i2s_pin_config_t pins = {
    .bck_io_num = I2S_SCK,
    .ws_io_num = I2S_WS,
    .data_out_num = I2S_PIN_NO_CHANGE,
    .data_in_num = I2S_SD
  };
  i2s_driver_install(I2S_NUM_0, &cfg, 0, NULL);
  i2s_set_pin(I2S_NUM_0, &pins);
}

void loop() {
  // 1. On remplit le buffer avec l'INMP441
  size_t bytes_read;
  int32_t raw[512];
  i2s_read(I2S_NUM_0, raw, sizeof(raw), &bytes_read, portMAX_DELAY);
  int samples = bytes_read / 4;
  for (int i = 0; i < samples; i++) {
    audio_buffer[audio_idx++] = raw[i] >> 14; // 32 bits -> 16 bits
    if (audio_idx >= EI_CLASSIFIER_RAW_SAMPLE_COUNT) {
      audio_idx = 0;
      // 2. On lance l'inférence
      signal_t signal;
      signal.total_length = EI_CLASSIFIER_RAW_SAMPLE_COUNT;
      signal.get_data = [](size_t offset, size_t length, float *out) {
        for (size_t i = 0; i < length; i++) out[i] = audio_buffer[offset+i];
        return 0;
      };
      ei_impulse_result_t result;
      run_classifier(&signal, &result, false);
      // 3. Résultat
      for (size_t i = 0; i < EI_CLASSIFIER_LABEL_COUNT; i++) {
        if (result.classification[i].value > 0.7) {
          Serial.printf("C'est : %s (%.0f%%)\n", result.classification[i].label, result.classification[i].value*100);
        }
      }
    }
  }
}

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


