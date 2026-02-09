8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

![image](https://user-images.githubusercontent.com/90700891/210764132-2e332095-5003-462e-837e-8cc9216c13ac.png)

Nous avons une multitudes de "plateformes" électroniques avec des controleurs perfectionnés , des commandes de boutons, des écrans tactiles ; amusez vous à reprendre des projets : un simple écran tactile avec un controleur, une station météo, une radio 

# [radio](https://github.com/arnaudrco/exemples/wiki/Webradio#prototype-avec-un-s3-super-mini) 

Pas facile à programmer ? utilisez PlatformIO pour monter une radio économique  avec un-s3-super-mini et un module "jack" ou "HP" et en recyclant une enceinte

# reprendre les projets arduino 

Pas facile de changer pour les habitués du monde arduino ; Platformio compile par défaut /src et les fichiers "ino" sont reconnus ; je peux les compiler directement dans le répertoire d'origine en ajoutant ou en placant le fichier dans un répertoire /src

    [platformio]
    src_dir = ( ce que vous voulez )

j'installe les bibliothèques dans platformio.ini ; je peux même préciser la version !

<img width="184" height="64" alt="image" src="https://github.com/user-attachments/assets/06c6ce98-bd79-445a-80c9-2ac62b68141c" />

l'IDE esp chinois est très lourd et le nouvel IDE arduino "2.0" qui est commercial maintenant, ne prend pas bien les cartes esp32 nouvelles versions S3, C3 etc ; finalement, une fois compris la création des fichiers d'initialisation "platformio.ini" le compilateur est 10 fois plus rapide, la gestion des bibliothèques plus simples : en les déclarant sur "lib_deps" tout simplement, et je n'ai plus à rentrer individuellement chaque fois tous les paramètres additionnels : type de carte, mémoire sdram, "huge app" . J'ai mis en fin de page un exemple modèle ( station météo ) et des exemples de fichiers "ini" bien pratiques

# installation  

https://platformio.org/platformio-ide

Platformio a longtemps était très complexe à utiliser ; il me manquait les fichiers "ini" d'initialisation ; l'interface s'est bien améliorée 

## arduino nano 3

    [env:wavgatnano]
    platform = atmelavr
    board = wavgatnano
    framework = arduino
    platform-package = framework-arduino-avr-lgt8f
    upload_protocol = arduino

## Pour un esp32S2

    [env:esp32S2]
    platform = https://github.com/platformio/platform-espressif32.git#feature/idf-v4.0
    board = esp32dev
    framework = arduino
    board_build.mcu = esp32s2

## Pour un esp8266

    [env:featheresp8266]
    platform = espressif8266
    framework = arduino
    board=huzzah

[CODE](https://github.com/arnaudrco/CROUS-micro-python/blob/main/platformio.ini)

Pour un esp32 

    [env:esp32dev]
    platform = espressif32 
    board = esp32dev
    framework = arduino
    lib_deps =
         adafruit/Adafruit GFX Library@^1.11.5
        adafruit/Adafruit ST7735 and ST7789 Library@^1.10.0
        adafruit/Adafruit LittlevGL Glue Library@^2.1.4
        adafruit/SdFat - Adafruit Fork@^2.2.1
        lvgl/lvgl@^8.3.7

modèle avec écran

<img width="276" height="360" alt="image" src="https://github.com/user-attachments/assets/73a6a1dc-5b11-45f2-b932-72a7675c2003" />

# météo des aéroports


<img width="562" height="541" alt="image" src="https://github.com/user-attachments/assets/b222a8f7-1533-4adc-8121-747ffd8c58fc" />

pas simple d'utilisation ; prenez l'exemple et suivez le tuto https://github.com/OttoMeister/ESP32-1732S019/blob/main/ESP32-1732S019_Display1.ino

Montage d'un écran S3-1732s019 avec platformio en 3 étapes : indiquez le dossier (1) ou se trouve les fichiers (2) puis utiliser (3) pour compiler et télécharger

    git clone https://github.com/OttoMeister/ESP32-1732S019
    cd ESP32-1732S019/
    platformio run 
    platformio run --upload-port  /dev/ttyUSB0 -t upload
    platformio run --monitor-port /dev/ttyUSB0 -t monitor

Pour avoir la météo locale, mettre à jour le code de l’aéroport le plus proche ( LFPO pour Orly par exemple )
 
    const char* metar = "https://aviationweather.gov/api/data/metar?ids=LFPO&format=json";// LFPO = Orly (France)

code [ICI](https://github.com/arnaudrco/exemples/blob/main/ESP32-1732S019-main/ESP32-1732S019_Display1.ino)

### fichier de configuration

c'est déroutant pour les utilisateurs arduino  ; il faut créer un fichier d'initialisation ; plus besoin de préciser le type de carte et les options de compilation après cela

platformio.ini contient des données d'environnement 

platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
board_upload.flash_size = 16MB
board_build.partitions = default_16MB.csv
lib_deps = 
    bodmer/TFT_eSPI@^2.5.34
    arduino-libraries/NTPClient@^3.2.1
    amcewen/HTTPClient@^2.2.0
    bblanchon/ArduinoJson@^7.0.3


<img width="341" height="518" alt="image" src="https://github.com/user-attachments/assets/038215fe-668e-436c-b546-2f9db45ea329" />



# [Afficheur-meteo](https://github.com/arnaudrco/exemples/wiki/Afficheur-meteo)
 
<img width="593" height="634" alt="image" src="https://github.com/user-attachments/assets/53a6e009-3db4-4fd6-9d4a-72a057490e6e" />

[Platformio.ini](https://github.com/arnaudrco/CROUS-micro-python/blob/main/LAUNCHER_CYD-2432S028.ini)

# Comprendre

##  bibliothèque d'écrans tactiles 

<img width="711" height="335" alt="image" src="https://github.com/user-attachments/assets/993a9342-5fc0-488e-a2b2-574563d3be20" />

https://github.com/rzeldent/platformio-espressif32-sunton/tree/main

Lorsque le tuto ne fonctionne pas, je suis perdu ; une des étapes bloque ; amuusez vous à faire un projet plus simple ou réalisez le par partie pour comprendre le fonctionnement : amusez vous avec les "boards"

https://randomnerdtutorials.com/programming-esp32-cyd-cheap-yellow-display-vs-code/

test écran [esp32r024](https://github.com/arnaudrco/CROUS-micro-python/blob/main/esp32r024/esp32r024.ino)


### "boards"

les constructeurs ont des listes de description de carte dans un drôle de format composé d'une structure d'accolades "JSON" 
<img width="344" height="150" alt="image" src="https://github.com/user-attachments/assets/c6decb65-e387-411a-9098-8d785a391225" />

le fichier est à installer dans le répertoire  "/boards"

<img width="523" height="313" alt="image" src="https://github.com/user-attachments/assets/7f5170eb-d481-42ed-8ab3-3c0f30e2aaac" />

Liste de fichiers d'un fabricant https://github.com/rzeldent/platformio-espressif32-sunton

## Fichiers d'initialisation tout pret

pas facile de créer chaque fois son fichier ; pensez à renommer les fichiers en platformio.ini ; collection de fichiers d'initialisation [ICI](https://github.com/arnaudrco/exemples/tree/main/PlatformIO)

