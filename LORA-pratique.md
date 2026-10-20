8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

Applications pratiques de LORA ; monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique. 

# puits canadien

Qustion de Philippe : contrôle d'un ventilateur en fonction de la température et/ou de l'hygrométrie. L'idée est d'utiliser un puits canadien sous-dimensionné au mieux : le dispositif couperait en intersaison selon des seuils haut et bas de température et d'hygrométrie. J'ai la possibilité de commencer avec un Raspberry mais je cherche une solution plus légère avec un ESP32? ou plus intégrée comme une solution à base de modules Shelly. 

<img width="677" height="421" alt="image" src="https://github.com/user-attachments/assets/9b141cfe-a4cb-46e0-abad-5270c71c4a4a" />

Pour commander à distance le ventilateur d'un puits canadien, il est recommandé d'installer un système automatique piloté par un thermostat extérieur, permettant de réguler l'entrée d'air et d'optimiser le rafraîchissement selon les conditions climatiques

* Marche/arrêt à distance : un relais connecté commande l’alimentation du ventilateur depuis une application ou une interface domotique.
* Réglage de la vitesse : possible seulement si le moteur le permet. Un variateur ordinaire n’est pas compatible avec tous les ventilateurs ; il faut vérifier le type de moteur et les indications du fabricant.
* Commande automatique : des sondes de température, et éventuellement d’humidité ou de CO₂, déclenchent ou arrêtent la ventilation selon des seuils définis.
* Commande manuelle à distance : elle peut compléter l’automatisme, par exemple avec les modes « Auto », « Marche forcée » et « Arrêt ».

Source https://www.reno-info-maison.com/puits-canadien-interet-et-prix-_r_32_a_713.html

## fonctionnement été/hiver

<img width="386" height="268" alt="image" src="https://github.com/user-attachments/assets/a6601de1-21c9-4fe1-9ef2-ff81606badfb" />

En été, le sol étant plus frais que l’air extérieur, et le puits permet de rafraîchir le logement. Tandis qu’en hiver, l’air contenu dans les tuyaux (enterrés dans le sol) est plus chaud que l’air ambiant, ce qui contribue à réchauffer l’habitation. En effet, la température du sol à une profondeur de 2 m est d’environ 15° en été et 5° en hiver (mais elle peut varier considérablement en fonction du climat)

<img width="456" height="324" alt="image" src="https://github.com/user-attachments/assets/99cf0a8e-7cbb-4294-8d50-84dd8106bd69" />

source https://www.toutvert.fr/puits-canadien

# balise connectée pour pression, humidité et température

[READ-ME](https://github.com/arnaudrco/exemples/tree/main/LORA-blink)

<img width="255" height="78" alt="image" src="https://github.com/user-attachments/assets/e92a2d3a-a515-480d-827e-804d12327c24" />

l'ancienne version en bas avec ecran nokia 5110 et la nouvelle avec LORA

<img width="394" height="428" alt="image" src="https://github.com/user-attachments/assets/51cf2f68-a006-44a9-9a29-6ab38f3f46eb" />

# réseau de capteurs

Une multitude de capteur pour un récepteur ? chaque capteur a une adresse, le récepteur utilise l'adresse "FF" qui collecte les données ; c'est simple avec LORA ; nous utilisons le mode "monitoring" en bas à droite

##  modes de transmission

<img width="599" height="373" alt="image" src="https://github.com/user-attachments/assets/f60b2e93-da87-4427-b494-a0f3d946382b" />

https://mischianti.org/ebyte-lora-e32-micropython-a-deep-dive-into-transmission-types-4/


## capteurs multiples 

mode "monitoring" 

    MasterNode = 0xFF;     
    Node1 = 0xBB;
    Node2 = 0xCC; 

<img width="467" height="295" alt="image" src="https://github.com/user-attachments/assets/4a9dde1a-ce7c-4a80-943e-edca8db2896d" />

source https://www.electroniclinic.com/multiple-lora-nodes-communication-with-the-master-lora-node/

## surveillance d'un jardin

<img width="686" height="500" alt="image" src="https://github.com/user-attachments/assets/c783f0b5-b43d-4e74-b841-058db944effc" />

capteur d'humidité

<img width="704" height="300" alt="image" src="https://github.com/user-attachments/assets/56b7965a-fce2-4d09-bde8-c7cf42c2c10c" />


source https://iotprojectsideas.com/multiple-lora-nodes-communication-with-master-lora-node/

# réseau LORA urbain

<img width="339" height="252" alt="image" src="https://github.com/user-attachments/assets/8302f9f3-af08-48eb-991c-0b0a2cb0dfd8" />

 les îlots de chaleur urbains

L’ICU est la différence entre la température dans la ville et celle  relevée en périphérie rurale « froide ». 

   " La surchauffe urbaine est liée avant tout aux surfaces et aux volumes bâtis et artificialisés qui restituent la nuit la chaleur emmagasinée pendant la journée. C’est la raison pour laquelle l’ICU est essentiellement un phénomène nocturne : il disparaît le jour et se reforme en début de nuit pour atteindre une intensité maximale en milieu ou en fin de nuit. .

Par ailleurs, la moindre présence de végétation en ville fait que l’énergie disponible sert effectivement à chauffer les basses couches de l’atmosphère (transfert de chaleur sensible) tandis qu’en zone rurale l’énergie disponible est davantage utilisée pour la transpiration des végétaux (transfert de chaleur latente) ; ce phénomène explique aussi pourquoi les parcs et jardins urbains sont un peu moins chauds que les quartiers urbanisés situés autour et apparaissent comme de petit îlots de fraîcheur .

Enfin, de manière secondaire contrairement à une idée reçue, la production plus importante d’énergie par les véhicules, chauffages et industries fournit une quantité supplémentaire de chaleur en ville.

    L’intensité de l’ICU dépend de la taille de la ville, de sa densité, des matériaux qui la composent, de sa végétalisation. Elle dépend aussi des conditions météorologiques : l’ICU est plus intense lors des situations dites « radiatives » c’est à dire avec peu de nuages et du vent faible. L’ICU n’est donc pas seulement « nocturne », il est aussi plus fréquent  et intense l’été, saison pendant laquelle les situations radiatives  prédominent généralement "

Source https://www.urba-clim.com/fr/home


# Objet connecté avec LORA

les modules SX127x comme le SX1278 en 433 MHz n'ont pas de broche "busy" ni de gestion d'interruption 

<img width="222" height="177" alt="image" src="https://github.com/user-attachments/assets/26cc1905-3431-46e3-b475-8771ab2598ba" />

Très pratique pour réaliser un système d’irrigation IoT basé sur ESP8266 et Lora : le capteur envoie ses données via LORA

https://www.moussasoft.com/comment-module-sx1278-avec-arduino-et-esp8266/

# Surveillance de ruches

Laurent, un bénévole d'Orsay a lancé un projet éducatif pour les élèves de MONDETOUR en 433 MHz autour de ruches : nous avons déjà un jeu de 3 ou 4 répondeurs 

<img width="331" height="265" alt="image" src="https://github.com/user-attachments/assets/5d2ef612-390c-46b8-8dff-585df4e1ccd2" />


[433 MHz](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable#balise-lora-433)


## module de contrôle LORA frugal 

avec un micro contrôleur faible consommation, voici une communication de capteurs avec de multiples modules LORA ; le PCB est le même que celui de [NRF52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840) avec un simple LORA pur

<img width="601" height="416" alt="image" src="https://github.com/user-attachments/assets/6f5235e5-98cc-48ed-9544-77c59bf4b7bc" />

/*
 * Arduino Sketch for 18650 Li-ion Battery powered nRF52840 ProMicro
 * This code is designed to facilitate sensor communication using 
 * multiple LoRa modules. The nRF52840 ProMicro is interfaced with 
 * an HT-RA62 LoRa module to send and receive data.
 */

#include <SPI.h>
#include <LoRa.h>

// Pin definitions for nRF52840 ProMicro
#define NSS_PIN 113
#define MOSI_PIN 115
#define MISO_PIN 2
#define SCK_PIN 111
#define RST_PIN 600
#define DIO1_PIN 10
#define BUSY_PIN 29

void setup() {
  // Initialize serial communication
  Serial.begin(9600);
  while (!Serial);

  // Initialize LoRa module
  LoRa.setPins(NSS_PIN, RST_PIN, DIO1_PIN);
  if (!LoRa.begin(915E6)) {
    Serial.println("Starting LoRa failed!");
    while (1);
  }
  Serial.println("LoRa Initializing OK!");
}

void loop() {
  // Send a message every 5 seconds
  Serial.println("Sending packet...");
  LoRa.beginPacket();
  LoRa.print("Hello, LoRa!");
  LoRa.endPacket();
  delay(5000);
}



# Surveillance de clôture avec LORA

Philippe Demerliac utilise LORA pour récolter les informations des clôtures  

<img width="717" height="273" alt="image" src="https://github.com/user-attachments/assets/04e89d5e-bbfb-45da-9858-cc176c90fc5b" />

page internet de la surveillance à distance

<img width="630" height="431" alt="image" src="https://github.com/user-attachments/assets/4f17c51d-7213-40de-ab6f-8936663a6d8e" />

capteur donnant le potentiel 

<img width="613" height="480" alt="image" src="https://github.com/user-attachments/assets/4314b76f-0073-4c4e-a369-9494e74f4013" />

montage dans le boîtier

<img width="650" height="480" alt="image" src="https://github.com/user-attachments/assets/8d5c22c4-d055-4962-9380-42134b87849b" />

https://philippe-demerliac.pages-perso.free.fr/



# Liens 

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