8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

Comment réaliser des touches sensitives ? Il me manque une interface pour créer des boutons sans mécanique ; cela existe sur des esp ; j'ai testé le fonctionnement des touches capacitives

# [esp32-S2-ou-S3](https://github.com/arnaudrco/CROUS-micro-python/wiki/esp32-S2-ou-S3)

banc de test

# Touches capacitives esp32

En touchant le fil j'allume la LED !

<img width="638" height="651" alt="image" src="https://github.com/user-attachments/assets/d45aa050-503d-47b4-8418-a50eaae7a563" />

C'est magique ; on peut les utiliser pour remplacer les boutons-poussoirs : la fonction touchread donne directement une valeur très faible (ici 270) lorsque je touche le fil 

<img width="147" height="106" alt="image" src="https://github.com/user-attachments/assets/5cbad07a-e4ab-4eb2-b534-2bc4911f4c1f" />

les broches capacitives sont en vert

<img width="702" height="335" alt="image" src="https://github.com/user-attachments/assets/49c7db9a-1e6d-451b-b314-be41f03196d3" />

* T0 	GPIO 4
* T1 	GPIO 0
* T2 	GPIO 2
* T3 	GPIO 15
* T4 	GPIO 13
* T5 	GPIO 12
* T6 	GPIO 14
* T7 	GPIO 27
* T8 	GPIO 33
* T9 	GPIO 32

https://github.com/espressif/arduino-esp32/blob/master/libraries/ESP32/examples/Touch/TouchRead/TouchRead.ino

/*
This is an example how to use Touch Intrrerupts
The bigger the threshold, the more sensible is the touch
*/

int threshold = 0;  // if 0 is used, benchmark value is used. Its by default 1,5% change, can be changed by touchSetDefaultThreshold(float percentage)

bool touch1detected = false;
bool touch2detected = false;

void gotTouch1() {
  touch1detected = true;
}

void gotTouch2() {
  touch2detected = true;
}

void setup() {
  Serial.begin(115200);
  delay(1000);  // give me time to bring up serial monitor

  //Optional: Set the threshold to 5% of the benchmark value. Only effective if threshold = 0.
  touchSetDefaultThreshold(5);

  Serial.println("ESP32 Touch Interrupt Test");
  touchAttachInterrupt(T2, gotTouch1, threshold);
  touchAttachInterrupt(T3, gotTouch2, threshold);
}

void loop() {
  if (touch1detected) {
    touch1detected = false;
    Serial.println("Touch 1 detected");
  }
  if (touch2detected) {
    touch2detected = false;
    Serial.println("Touch 2 detected");
  }
}

## Touches capacitives S2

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

# microPython 

La fonction TouchPad() allume la LED 

<img width="421" height="341" alt="image" src="https://github.com/user-attachments/assets/d4f7655b-a7b9-4c80-89dc-bfb54e5a3ce5" />


https://github.com/arnaudrco/CROUS-micro-python/blob/main/esp32S3/touch.py

### banc de test

Comment fonctionne les touches "capacitives" ? banc de test avec une boucle pour lire la fonction ; les sorties varient de 150 à zéro 

<img width="629" height="417" alt="image" src="https://github.com/user-attachments/assets/1da2c805-b6cb-4ee1-83f9-9369503650bf" />

Code [TouchRead](https://github.com/arnaudrco/CROUS-micro-python/blob/main/TouchRead.ino)
