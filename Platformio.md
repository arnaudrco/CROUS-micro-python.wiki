8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

Platformio a longtemps était très complexe à utiliser ; il me manquait les fichiers "ini" d'initialisation ; l'interface s'est bien améliorée 



[platformio]
# esp32S2  or  esp32
default_envs = esp32S2
#Uncomment only one of the folders to select what example to run:
#src_dir = tests/1-hello-world
#src_dir = tests/wifi/1-connect
src_dir = tests/wifi/server
#src_dir = tests/wifi/mdns
#src_dir = tests/protocols/udp
#src_dir = tests/protocols/udp-decompress-brotli
#src_dir = tests/protocols/http-client
#src_dir = tests/sleep-modes/deepsleep
#src_dir = tests/peripherals/pwm
#src_dir = tests/peripherals/i2c ; needs *-libs env
#src_dir = tests/peripherals/i2c-scanner

[env:esp32S2]
platform = https://github.com/platformio/platform-espressif32.git#feature/idf-v4.0
board = esp32dev
framework = arduino
board_build.mcu = esp32s2