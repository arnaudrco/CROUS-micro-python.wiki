8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) avec les ateliers et projets réalisés au repair café [festisol](https://github.com/arnaudrco/festisol/wiki) animations et projets réalisés pendant FESTISOL et à la MJC ; [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) animations et projets commencés au CROUS et poursuivis pendant les ateliers numériques ; [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) une nouvelle passion réalisée à coup de marteau [visio](https://github.com/arnaudrco/visio/wiki) et communication ; [jouets](https://github.com/anumby-source/jouets/wiki) réparations, récréations mathématiques, création de nouveaux jouets [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) robot, intelligence artificielle ; [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) et micro-python ; [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) Blog Mots [clés](https://github.com/arnaudrco/visio/wiki/Mots-cl%C3%A9s) 

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) avec [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

Pas facile à utiliser. Il existe des modules LORA commandé par un contrôleur STM32

<img width="172" height="169" alt="image" src="https://github.com/user-attachments/assets/8dc73faa-ff7f-4675-a1f9-6e6619ae963a" />


# installation sur interface arduino

Dans les préférences ajouter 

    https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json

<img width="826" height="390" alt="image" src="https://github.com/user-attachments/assets/aec65f6e-d1fa-45fe-973e-690a0267ea5e" />

https://github.com/stm32duino/Arduino_Core_STM32

# outils STM

<img width="454" height="150" alt="image" src="https://github.com/user-attachments/assets/854b3978-c04a-4b24-8bdd-b6b1039742d8" />

Ce n'est pas simple ; il faut installer le "cube"

<img width="426" height="180" alt="image" src="https://github.com/user-attachments/assets/1ff73cea-9efc-4720-a362-f70f87ef85c5" />

    sudo ./SetupSTM32CubeProgrammer-2.23.0.linux

j'ai demandé à IA qui répond 

1. Installer STM32CubeProgrammer

    https://www.st.com/en/development-tools/stm32cubeprog.html

Prends la version Windows / Linux / Mac selon ton PC. 

Pendant l’install coche : USB driver + CLI2. Ajouter au PATH

Après install, STM32CubeProgrammer met le CLI ici :OSChemin par défautWindowsC:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\binLinux/usr/local/STMicroelectronics/STM32Cube/STM32CubeProgrammer/binMac/Applications/STMicroelectronics/STM32Cube/STM32CubeProgrammer/STM32CubeProgrammer.app/Contents/MacOs/binAjoute ce dossier au PATH puis relance ton terminal/VSCode.Test rapide :javascriptSTM32_Programmer_CLI -vSi tu vois la version = c’est bon3. Si tu es sous PlatformIO
Dans platformio.ini ajoute ça pour forcer l’upload via STLink/DAP :ini[env:dxsmart_lr30]

    platform = ststm32
    board = genericSTM32F103C8
    framework = arduino
    upload_protocol = stlink

debug_tool = stlinkPuis flash avec le bouton → ou pio run -t uploadSi tu n’as pas de STLink, passe en DFU :Mets BOOT0 à 1 et resetupload_protocol = dfu4. Alternative sans STM32CubeProgrammer
Tu peux aussi utiliser st-flash ou dfu-util mais PlatformIO cherche par défaut le CLI de ST.Commande directe si tu as le .bin :javascriptSTM32_Programmer_CLI -c port=swd -w firmware.bin 0x08000000 -v -rstEn résumé : installe STM32CubeProgrammer → ajoute .../bin au PATH → relance VSCode.

<img width="1020" height="697" alt="image" src="https://github.com/user-attachments/assets/ffefedb6-1cf1-4ae9-b6b8-53699af612fa" />

# liens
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