8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

![image](https://user-images.githubusercontent.com/90700891/210764132-2e332095-5003-462e-837e-8cc9216c13ac.png)

# installation  

https://platformio.org/platformio-ide

Platformio a longtemps était très complexe à utiliser ; il me manquait les fichiers "ini" d'initialisation ; l'interface s'est bien améliorée 



    [platformio]
    # esp32S2  or  esp32
    default_envs = esp32S2
    #Uncomment only one of the folders to select what example to run:
    #src_dir = tests/1-hello-world
    #src_dir = tests/wifi/1-connect


    [env:esp32S2]
    platform = https://github.com/platformio/platform-espressif32.git#feature/idf-v4.0
    board = esp32dev
    framework = arduino
    board_build.mcu = esp32s2