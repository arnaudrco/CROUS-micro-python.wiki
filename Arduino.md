8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

# le monde arduino

## une famille de cartes

Beaucoup de cartes différentes sont gérés par le même environnement "arduino IDE" ; je peux changer la carte en utilisant pour rasberry pico :

    https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json

Pour installer le clone nano 3 de la carte arduino nano V3.0 :

    https://raw.githubusercontent.com/dbuezas/lgt8fx/master/package_lgt8fx_index.json

Pour l'environnement esp32

    https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

<img width="800" height="588" alt="image" src="https://github.com/user-attachments/assets/4ff0157f-b92e-41dd-b578-69d5e3ca6fd2" />

Pour l'environnement esp8266

    http://arduino.esp8266.com/stable/package_esp8266com_index.json


Une fois installée, je choisis la carte

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/2072782d-3094-41ce-92e0-f7be3af52c33)



## une multitude de bibliothèques

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/0b65fe50-a625-4370-bc1e-639dd0047ac8)

## Des composants multiples

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/5cd9b8c3-09ce-4d90-be7a-6048a3dae786)

## Allumer des LEDs

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/a4bb9b4e-eb91-4d4f-8792-412affbbc5b8)

## Afficher sans consommer

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/629f63bc-c171-4576-86ed-ab1107243e02)

## Des circuits pour mesurer

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/42e13c87-00ee-4700-a3b5-829822760c1f)

## Peser : réparation d’une balance de ménage à piles

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/97fbccd1-b3c4-420b-bce4-09ff4415a078)

J'ai réalisé un prototype numérique

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/2a5383f7-e06d-4e63-934d-c9918d4bbdeb)

# Projets arduino uno

Le modèle arduino uno est mon préféré : faites un [caméléon](https://github.com/arnaudrco/exemples/wiki/Cam%C3%A9l%C3%A9on) qui adopte la couleur de la surface sur lequel il est posé !

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/92f0f243-8a35-4858-af87-b9a1e6e7ad33)

# Projets arduino nano

Les [Montages](https://github.com/anumby-source/jouets/wiki/Montages) ou les 
[jouets](https://github.com/anumby-source/jouets/wiki) sont réalisés en quelques clics en ajoutant un [Processeur](https://github.com/anumby-source/raspberry-pico/wiki#s%C3%A9ances-crous) un  [afficheur](https://github.com/arnaudrco/exemples/wiki/Les-afficheurs#%C3%A9cran-nokia-5110) des [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs) des [servomoteurs](https://github.com/arnaudrco/exemples/wiki/servomoteurs)

# Projets esp

A réaliser dans le wiki [Domotique](https://github.com/arnaudrco/exemples/wiki/Domotique)

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/cf349a62-78d7-4cb5-98a5-8de20fdb469c)

Nous obtenons une lampe connectée 

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/76c0e34e-324a-4fd4-881a-05fcda987a48)


# archive des montages 

Les codes des montages sont archivés dans un [répertoire](https://github.com/anumby-source/jouets) en vrac. Pour les montages sans soudure, j'ai utilisé le terme "board" suivi du nom des composants

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/7f4d29db-525f-495b-8d56-f2c7c9346cfe)

Le répertoire est dans le dépôt jouets

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/36c69634-1de1-492c-b991-c5fa974e8059)

En prenant le programme, j'ai la licence d'utilisation suivi des définitions des pins

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/54bea345-9715-4f6e-a4c3-40a242e7b50f)

Certains noms sont peu explicites : 5110 est utilisé pour l'afficheur Nokia 5110. De nombreux composants sont très peu gourmands en énergie : nous les alimentons directement avec les sorties arduino ou esp ! 

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/0fa3a82d-4d65-4ec9-a617-c8d0a5f52b99)

Les bibliothèques ne sont pas toujours stables. Elles sont à recopier en version compressée zip ou à enregistrer en utilisant arduino >> outils >> gérer les bibliothèques

![image](https://github.com/arnaudrco/CROUS-micro-python/assets/90700891/30242cf6-0877-42fa-8fc2-37ed009f1e78)

1. [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
1. [Lampe connectée](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore)
1. [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
1. [ Lire-sa-consommation-avec-un-module-PZEM](https://github.com/arnaudrco/exemples/wiki/Lire-sa-consommation-avec-un-module-PZEM)
1. [ Lire sa consommation avec un esp relié au compteur LINKY](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)
1. [un réseau sans logiciel de domotique avec MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)
1. [un répéteur wifi](https://github.com/arnaudrco/exemples/wiki/R%C3%A9p%C3%A9teur-WiFi-programm%C3%A9-en-Python)
1. [les logiciels de domotique](https://github.com/arnaudrco/exemples/wiki/Domotique#automatismes)
1. [Pour aller plus loin pour connaître sa consommation](https://github.com/arnaudrco/exemples/wiki/Connaitre-sa-consommation)
1. [Video](https://github.com/arnaudrco/visio/wiki/Video)

[Proto 204](https://github.com/arnaudrco/exemples/wiki/Proto-204)
