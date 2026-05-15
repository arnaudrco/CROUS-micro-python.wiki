8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

# afficher en python sur écran lcd 2004

Comment lire facilement des données d'un capteur ? les afficheurs LCD1602 (16x2) ou LCD2004(20x4) ont respectivement 16 et 20 caractères sur 2 et 4 lignes ; très pratique pour lire les données d'un joystick ou de la centrale inertielle d'un drone !

<img width="795" height="660" alt="image" src="https://github.com/user-attachments/assets/9d5475c5-5955-4ef4-98cc-3454874cf867" />

cablage

<img width="288" height="193" alt="image" src="https://github.com/user-attachments/assets/1ee99f67-fed0-4f24-bd26-b141c24d033c" />

[CODE](https://github.com/arnaudrco/CROUS-micro-python/tree/main/C3-blink)

# librairie écran lcd 2004 

Très pratique avec une focntion "feed" pour remplir l'écran https://github.com/Danielerikrust/LCD-20x4-Feed

<img width="586" height="487" alt="image" src="https://github.com/user-attachments/assets/f694b447-aa06-4dd4-a807-f8a7e7400531" />

Avec un esp32 C3 , j'ajoute LCD_Display.py dans lib

<img width="385" height="623" alt="image" src="https://github.com/user-attachments/assets/10fa7140-3a28-4922-99f9-da4fdcea7e5a" />

CODE

    import time
    from machine import I2C, Pin
    from LCD_Display import LcdApi, I2CLcd

    i2c = I2C(0, sda=Pin(8), scl=Pin(9), freq=400000) 
    lcd = I2CLcd(i2c, 0x27, 4, 20)

    lcd.putstr("Demo Drone ANUMBY")
    lcd.move_to(0, 1)
    lcd.putstr("ESP32-C3 OK!")

<img width="976" height="412" alt="image" src="https://github.com/user-attachments/assets/3c95f3f2-806d-4c2c-a18b-88a152ead60d" />
