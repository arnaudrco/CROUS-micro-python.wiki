8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/ateliers-numeriques-blog/) 

le nouveau processeur W600 est économique, peu puissant avec 1Mo de mémoire mais très agréable avec le wifi que n'avait pas le raspberry pico d'origine

# interface

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/b210428d-7e63-4b0e-b786-af91b7430a24)

# faire clignoter la LED interne

    from machine import Pin
    import time
    led = Pin(Pin.PA_00, Pin.OUT, Pin.PULL_FLOATING)
    while True:
         led.value(1)
         time.sleep(0.2)
         led.value(0)
         time.sleep(0.2)

# connexion internet

la bibliothèque easyw600 est très intéressante

     import easyw600
     easyw600.connect("NAME OF ACCESS POINT","PASSWORD")

# création d'un point d'accès internet

     import easyw600
     easyw600.createap()

# création d'un serveur ftp

     import easyw600
     easyw600.ftpserver()

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/cd9809f3-299e-4ebf-9deb-7636824f7696)

Les transferts de fichiers sont possibles : ici, j'ai pris Filezilla sous Linux

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/760b758f-3a64-4869-a6b2-187ce09b895c)

# un switch WIFI 

un switch WIFI pour une installation de domotique [ici](https://sigmdel.ca/michel/ha/w600/first_look_w600_en.html)

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/a58b7ac8-ec8a-45a8-98c1-2d1b957f6137)

# un serveur WIFI
 


![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/3e12bb48-3d57-4708-9d06-1663a3828dc5)



# essai avec le microPython livré en usine

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/37ca1403-fec6-4037-9e3f-4757d19a7606)

avec un bouton 

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/96e0e9e5-fec6-473a-9005-e70448976939)

J'ai utilisé le mode d'emploi du constructeur [ici]( https://www.wemos.cc/en/latest/tutorials/w600/get_started_with_micropython_w600.html)

j'utilise l'interface arduino pour allumer la LED interne 

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/920d52c0-d7c0-4cc9-85f5-70c8e139f674)


MicroPython v1.10-282-g6a9b3cb-dirty on 2019-09-17; WinnerMicro module with W600


Type "help()" for more information.


>>> from machine import Pin


>>> led = Pin(Pin.PA_00, Pin.OUT, Pin.PULL_FLOATING)


>>> led.value(1)


>>> led.value(0)


>>> led.value(1)


>>> led.value(0)


>>> help()


Welcome to MicroPython on the W600!





For generic online docs please visit http://docs.micropython.org/





For access to the hardware use the 'machine' module:





import machine


pb26 = machine.Pin(machine.Pin.PB_26, machine.Pin.OUT, machine.Pin.PULL_DOWN)


pb26.value(1)


pb27 = machine.Pin(machine.Pin.PB_27, machine.Pin.IN, machine.Pin.PULL_UP)


print(pb27.value())





Basic WiFi configuration:





import network


sta_if = network.WLAN(network.STA_IF)


sta_if.active(True)


sta_if.scan()                             # Scan for available access points


sta_if.connect("<AP_name>", "<password>") # Connect to an AP


sta_if.isconnected()                      # Check for successful connection





Control commands:


  CTRL-A        -- on a blank line, enter raw REPL mode


  CTRL-B        -- on a blank line, enter normal REPL mode


  CTRL-C        -- interrupt a running program


  CTRL-D        -- on a blank line, do a soft reset of the board


  CTRL-E        -- on a blank line, enter paste mode





For further help on a specific object, type help(obj)


For a list of available modules, type help('modules')


>>> led.value(0)


>>> led.value(1)


>>> led.value(0)

# référence

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/bc2473ed-3df5-4bc2-aedb-0f03a6a1f9c9)

https://sigmdel.ca/michel/ha/w600/second_look_w600_en.html


aller plus loin avec des [Exemples de montages faciles](https://github.com/arnaudrco/exemples) et le cours micro python de Chris [ici](https://github.com/arnaudrco/CROUS-micro-python/blob/main/microPython-2.pptx)