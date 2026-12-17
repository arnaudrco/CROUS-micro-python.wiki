Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) avec [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

# Meshcore HT-CT62

<img width="474" alt="image" src="https://github.com/user-attachments/assets/046daa42-ce2e-429b-ae83-7408f26bd7cb" />

Heltec a un module spécifique. Le module HT-CT62 contient à la fois esp32c3 et sx1262 ; il se soude sur un PCB. 

     https://dt267.github.io/lpf-web-flasher/

<img width="989"  alt="image" src="https://github.com/user-attachments/assets/b67f1e75-4551-4a84-b04c-6544bea30ad0" />

Pour le module Heltec HT-CT62 (ESP32-C3 + SX1262)
* carte « ESP32 C3 Dev Module », 
* SPI.begin(10, 6, 7) avant radio.begin(), 
* SX1262 radio = new Module(8, 3, 5, 4) // (NSS=8, DIO1=3, RST=5, BUSY=4). ⁠

L'ESP32-C3 n'a qu'un seul bus SPI (FSPI) — pas de choix VSPI/HSPI comme sur l'ESP32 classique.
Ces broches ne sont pas les pins par défaut de l'IO MUX du FSPI (qui seraient GPIO 11/13/12), donc le bus passe par la GPIO matrix et la vitesse max est limitée à ~40 MHz (suffisant pour le SX1262 qui est limité à ~32 MHz).
Si tu branches un second périphérique SPI (OLED, carte SD…), il faudra utiliser les broches restantes (GPIO 18/19 pour I²C, ou d'autres GPIO libres) via SPI1.begin() ou SPI2 selon la librairie

-D P_LORA_SCLK=10
-D P_LORA_MISO=6
-D P_LORA_MOSI=7
-D P_LORA_NSS=8
-D P_LORA_RESET=5
-D P_LORA_BUSY=4
-D P_LORA_DIO_1=3   

# Nouveaux boutons 

<img width="704"  alt="image" src="https://github.com/user-attachments/assets/91bc2a65-29ff-42c4-b8c0-9f12e733b892" />


enregistrement du logiciel pour Jean Pierre sur une version commerciale Heltec

    https://meshcore.co.uk/flasher.html

<img width="1225"  alt="image" src="https://github.com/user-attachments/assets/886d3c19-cdec-412a-b63a-5438dcf30031" />

le Heltec v2 est reconnu ; en appuyant sur le bouton "user" en haut à gauche, les menus défilent 

<img width="856"  alt="image" src="https://github.com/user-attachments/assets/14a337a1-4996-49a4-89f6-a8c9b5c48e5c" />

merci Pascal pour la préparation de l'impression 3D sur le PCB Faketec ! 

<img width="835" alt="image" src="https://github.com/user-attachments/assets/fc2d4424-b0c0-4c5b-b154-49a6d9f90920" />


# boîtier 3D



<img width="245"  alt="image" src="https://github.com/user-attachments/assets/de9c3ad1-6692-45ae-ac57-030e81e840a7" />

[STL](https://github.com/arnaudrco/CROUS-micro-python/blob/main/LORA/faketec-case-model_files.zip)

voici notre module à moins de 10 euros ; la consommation est extrêmement réduite avec le [nrf52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840) ; les 2 puces sont standards 

<img width="550"  alt="image" src="https://github.com/user-attachments/assets/a0609ec0-c85d-49b2-89cd-c55de6600b83" />

869.618 MHz • BW = 62.5 kHz • SF = 8 • CR = 8 • Région fr

<img width="715"  alt="image" src="https://github.com/user-attachments/assets/bae13444-5ef9-4371-9c2b-6028f8a4ac48" />


installation du logiciel 

    https://meshcore.co.uk/configurator/

<img width="749"  alt="image" src="https://github.com/user-attachments/assets/2f8ce860-680e-432f-8217-76a683198ac6" />

envoi et réception de message EU en 869,618 MHz avec BW=62.5 KHz, SF=8, CR=8, avec l'application téléphone "meshcore" ou une connexion sur PC 

    https://app.meshcore.nz/

<img width="497"  alt="image" src="https://github.com/user-attachments/assets/5a7feb10-47ea-472b-ae09-c1c7e766da80" />

Construisez vous même votre répéteur LORA Meshcore ou Meshstatic avec l'impression 3D d'un boitier et un circuit PCB. Moins de 10 € !

<img width="392"  alt="image" src="https://github.com/user-attachments/assets/33bc4d1a-68e0-4de0-982e-1382afc9db55" />

fichier d'impression [STL](https://github.com/arnaudrco/exemples/blob/main/LORA-blink/Heltec%20V2%20boitier/Bottom_Test01%2B.stl)

<img width="349"  alt="image" src="https://github.com/user-attachments/assets/bcc7eaa9-4c30-4962-a617-854a70d7fce6" />

# Module C3

Sur une seule puce  C3 et LORA : HT-CT62 ESP32C3 SX1262 

<img width="472"  alt="image" src="https://github.com/user-attachments/assets/d29af9fd-046c-43d5-b5b5-69a15b05ec36" />

https://github.com/joyel24/CheapMesh

pour le logiciel https://github.com/f4goh/CheapMesh/tree/main/firmware

# Logiciel Meshcore

Une multitude de constructeurs 

<img width="919"  alt="image" src="https://github.com/user-attachments/assets/a4a77926-50ac-414a-80b9-645ab2b1a473" />

https://meshcore.co.uk/flasher.html

écran avec l'application android LIAM COTTLE 

<img width="239"  alt="image" src="https://github.com/user-attachments/assets/bdef9c55-1997-40a2-95b8-aec308695790" />

https://github.com/meshcore-dev/meshcore

# Construction de modules

* Rechercher et installer des répéteurs aux points hauts 
* Imprimer des boîtiers 3d
* réaliser de circuits imprimés (PCB) pour nrf meshcore
* Réduire la consommation avec des composants frugaux NRF, RPI0 ST7568 ...


<img width="213"  alt="image" src="https://github.com/user-attachments/assets/efc6ada5-9456-464d-adeb-ddd567b03b11" />

# répéteur MeshCore

Pour utiliser un T114 comme répéteur MeshCore, voici le setup :

1. Matériel T114  
Le T114 = Heltec V3 avec SX1262. Parfait pour MeshCore. Flash le firmware répéteur.

2. Flash du firmware répéteur MeshCore
bash
git clone https://github.com/meshcore-dev/MeshCore
cd MeshCore/firmware
Utilise PlatformIO ou l'outil web http://flash.meshcore.dev  
Choisis heltec_v3 + rôle Repeater

3. Config importante pour répéteur  
Une fois flashé, connecte-toi en USB-série à 115200 bauds :
set role repeater
set lora.region EU433
set lora.sf 10
set lora.bw 250
set lora.cr 5
set name REP-T114-01
save
reboot
4. Positionnement
- Mets-le en hauteur, antenne dégagée
- Alim permanente USB ou panneau solaire + batterie
- Portée LoRa : 2 à 10km selon dégagement

5. Vérif qu'il répète  
Dans l'app MeshCore, menu Nodes. Tu dois voir ton répéteur. Envoie un msg d'un bout à l'autre du réseau : le compteur hops doit s'incrémenter quand il passe par le T114.

Points clés T114 en répéteur :
1. Conso : ∼60mA en RX continu. Prévoir 5W solaire mini si autonome
2. Antenne : Change l'antenne stock. Une 3-5dBi 433MHz change tout
3. Boîtier : IP65 si dehors. Le T114 chauffe peu
4. SF/BW : Tous les nœuds doivent avoir les mêmes réglages LoRa

# Meshcore en île de France

Message de Thibault

<img width="721"  alt="image" src="https://github.com/user-attachments/assets/a441edf3-7b97-4536-a740-8bc79884faf8" />


Meshtastic a une approche sans infrastructure : les messages sont relayés par les appareils utilisés pour communiquer, donc portés par les utilisateurs. C'est complètement peer-to-peer. L'approche est pratique et viable quand les gens se rassemblent pour des évènements par exemple, mais elle a prouvé ses limites dans le contexte d'une agglomération ou d'un pays. Raisons techniques assez évidentes... Donc Meshcore prend le relais en introduisant un maillage de répéteurs, pour résoudre plusieurs problèmes. Tout en ayant un mode "dégradé" pour l'utiliser quand même en absence de couverture.

Note : tout matériel identifié comme compatible "Meshtastic" est dans 99% des cas reprogrammable pour Meshcore. C'est juste que Meshcore est encore jeune, déployé depuis à peine un an.

Donc sur Meshcore il faut :
* Un appareil dit "companion" qui est utilisé pour communiquer sur le réseau. Il contient la radio LoRa. Certains sont tout intégrés avec écran et clavier, c'est marrant, mais en réalité la plupart des gens en portent des miniatures sur eux (juste un bouton). Et alors le smartphone est utilisé comme interface. Les deux communiquent en Bluetooth LowEnergy. Exemple d'un tout petit que j'utilise et qui reste dans ma poche : https://www.seeedstudio.com/SenseCAP-Card-Tracker-T1000-E-for-Meshtastic-p-5913.html Passer à plus gros a surtout pour intérêt d'y mettre de meilleures antennes ou d'en changer selon les besoins. Pour plus gros je pourrai faire des suggestions aussi, ou commenter vos choix si vous voulez.
* Et si vous voulez aussi contribuer au maillage du réseau, il faut un répéteur. Ici on a une explosion multi dimensionnelle des possibilités donc je ne peux pas répondre de manière universelle. En plus l'environnement radio autour de vous (antennes de téléphonie mobile) peut nécessiter des éléments supplémentaires comme des filtres si vous voulez améliorer les performances de votre répéteur. Mais si je ne dois montrer qu'un seul produit, bon pour démarrer, ce serait : https://www.seeedstudio.com/SenseCAP-Solar-Node-P1-Pro-for-Meshtastic-LoRa-p-6412.html Mais avant tout installation il faut étudier la carte des répéteurs de la région parisienne pour comprendre la situation, les besoins, et si un matériel va suffire.

Et bien sûr on n'est pas obligé d'acheter ces produits finis dans un cas où d'autre, il existe des briques de base nues à assembler. Comme l'écosystème Arduino disons. Et la communauté a pour ça aussi beaucoup recours à l'impression 3D, fabrique ses propres antennes, etc.
Le logiciel Meshcore est d'ailleurs opensource et pas sous la gouvernance d'une entreprise.

La France est en retard :) quand on regarde chez nos amis Allemand c'est impressionnant la couverture qu'ils ont sur le pays. Nous on a des îlots sur chaque agglomération juste, et quasi pas de liens entre elles.

Carte officielle des répéteurs et autres nœuds qui identifient leur position : https://map.meshcore.io

Carte sur un outil géré par la communauté parisienne : https://map.meshcore.paris
Plus pratique, avec des outils pour calculer les lignes de vue entre relais et sites potentiels.

# références

<img width="470" alt="image" src="https://github.com/user-attachments/assets/b088c4ad-c46f-47f8-b7ca-acdf6f6e6495" />

https://www.la-resilience.fr/2026/05/fabriquer-un-repeteur-territorial-meshcore/

* [Règles de base : fréquences, nommage, canaux, régions](https://gaulix.fr/docs-parametrage/regles-de-nommage-meshcore/)…
* [Flash / Paramétrage rapide répéteur / room server](https://gaulix.fr/docs-parametrage/parametrage-repeteur-meshcore/)
* [Mettre à jour un répéteur (sans fil / OTA)](https://gaulix.fr/docs-parametrage/mettre-a-jour-un-repeteur-meshcore-sans-fil-ota-esp32-nrf52840/)
* [L’intégralité des paramètres de l’application officielle expliqués](https://gaulix.fr/docs-parametrage/parametrage-avance-meshcore-parametres-application/)
* [Installation et paramètres de l’application open-source Meshcore-Open](https://gaulix.fr/docs-parametrage/application-open-source-meshcore-open/)
* [Administration à distance d’un répéteur](https://gaulix.fr/docs-parametrage/parametrage-avance-administration-a-distance-repeteur-meshcore/)
* [Création d’une carte de couverture](https://gaulix.fr/docs-parametrage/creer-une-carte-de-couverture-meshcore-wardriving/)

LORA
* [LORA pur](https://github.com/arnaudrco/exemples/wiki/LORA)
* [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros)  
* [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages 
* [frugal](https://github.com/arnaudrco/exemples/wiki/LORA-frugal)  

Comprendre les composants
* [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) 
* [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband)
* [stm32](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-STM32)
* [NRF52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840)
* [SX1262](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-SX1262)
* [LCD12864](https://github.com/arnaudrco/CROUS-micro-python/wiki/Affichage-LCD12864)
* [LLCC68](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-LLCC68)

