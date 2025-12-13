8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

# Recevoir la radio par internet

La reception de la bande FM est mauvaise ? Vous voulez une "webradio" qui n’existe pas sur DAB+ ? La réalisation est possible pour quelques euros

[comment-ecouter-radio-france](https://www.radiofrance.fr/comment-ecouter-radio-france)


<img width="659" height="300" alt="image" src="https://github.com/user-attachments/assets/6de56067-c9ba-469d-9c38-2c3ac3713c87" />

## adresse URL


Stations France Inter

    France Inter : https://stream.radiofrance.fr/franceinter/franceinter.m3u8?id=radiofranceBose
    La Musique d'Inter : https://stream.radiofrance.fr/franceinterlamusiqueinter/franceinterlamusiqueinter.m3u8?id=radiofranceBose

Stations Mon Petit France Inter

    Mon Petit France Inter : https://stream.radiofrance.fr/monpetitfranceinter/monpetitfranceinter.m3u8?id=radiofranceBose

Stations franceinfo

    franceinfo : https://stream.radiofrance.fr/franceinfo/franceinfo.m3u8?id=radiofranceBose

Stations France Culture

    France Culture : https://stream.radiofrance.fr/franceculture/franceculture.m3u8?id=radiofranceBose

Stations ici

    100% Chanson Française : https://stream.radiofrance.fr/fbchansonfrancaise/fbchansonfrancaise.m3u8?id=radiofranceBose

## [sortie haut parleur](https://www.otronic.nl/fr/schemas-de-raccordement-et-code-dexemple/schema-de-connexion-pour-la-radio-wifi-max98357a-e/)

<img width="803" height="503" alt="image" src="https://github.com/user-attachments/assets/563072d1-b113-4df3-915e-7a012ba56169" />

## sortie jack


// TEST OK sur carte LOLIN S3 MIni, le 22/12/2024
//
// Source :  https://www.xtronical.com/i2sinternetradio/
// IDE Arduino 2.3.4
// Core  ESP32 d'Espressif en version 3.1.0  
// Bibliothèque : https://github.com/schreibfaul1/ESP32-audioI2S  ( en VERSION  3.0.12)
// Selectionner pour Partition Scheme  une option laissant au moins 2MB pour le code

#include "Arduino.h"
#include "WiFi.h"
#include "Audio.h"

// GPIOs utilisés ici pour l'ampli BF I2S  MAX98357A, autres choix possibles
#define I2S_DOUT      10  // DIN connection 
#define I2S_BCLK      11  // Bit clock 
#define I2S_LRC       12  // Left Right Clock

Audio audio;

String ssid =     "YYYYYYYYYYYYYYYY";
String password = "ZZZZZZZZZZZZZZZZ";


void setup() {
  Serial.begin(115200);
  WiFi.disconnect();
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid.c_str(), password.c_str());
  while (WiFi.status() != WL_CONNECTED) delay(1500);
  audio.setPinout(I2S_BCLK, I2S_LRC, I2S_DOUT);
  audio.setVolume(6); // 0...21

  audio.connecttohost("http://icecast.radiofrance.fr/fipjazz-midfi.mp3");
  //audio.connecttohost("http://icecast.radiofrance.fr/fipworld-midfi.mp3");
  //audio.connecttohost("http://icecast.radiofrance.fr/fip-midfi.mp3");
  //audio.connecttohost("http://icecast.radiofrance.fr/franceinfo-midfi.mp3");
  //audio.connecttohost("http://tsfjazz.ice.infomaniak.ch/tsfjazz-high.mp3");
}


void loop()
{
  audio.loop();
}

// optional
void audio_info(const char *info) {
  Serial.print("info        "); Serial.println(info);
}
void audio_id3data(const char *info) { //id3 metadata
  Serial.print("id3data     "); Serial.println(info);
}
void audio_eof_mp3(const char *info) { //end of file
  Serial.print("eof_mp3     "); Serial.println(info);
}
void audio_showstation(const char *info) {
  Serial.print("station     "); Serial.println(info);
}
void audio_showstreaminfo(const char *info) {
  Serial.print("streaminfo  "); Serial.println(info);
}
void audio_showstreamtitle(const char *info) {
  Serial.print("streamtitle "); Serial.println(info);
}
void audio_bitrate(const char *info) {
  Serial.print("bitrate     "); Serial.println(info);
}
void audio_commercial(const char *info) { //duration in sec
  Serial.print("commercial  "); Serial.println(info);
}
void audio_icyurl(const char *info) { //homepage
  Serial.print("icyurl      "); Serial.println(info);
}
void audio_lasthost(const char *info) { //stream URL played
  Serial.print("lasthost    "); Serial.println(info);
}
void audio_eof_speech(const char *info) {
  Serial.print("eof_speech  "); Serial.println(info);
}