8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

Commencer une installation complète de [Domotique](https://github.com/arnaudrco/exemples/wiki/Domotique) n'est pas facile. J'ai réalisé un appareil de mesure autonome pour regarder travailler le Linky et relever les informations ; il n'y a pas de logiciel à développer : je paramètre une version de TASMOTA bien pratique et la sonde opto-coupleur a été simplifiée au maximum


# Capteur LINKY

Qui veut lire sa consommation sans application à télécharger ? Optocoupleur avec une LED qui s'allume avec le signal 

<img width="384" height="422" alt="image" src="https://github.com/user-attachments/assets/8083a576-c307-469b-be2d-d078816d18fe" />


Nous avons 2 fils L1 et L2 disponibles sur le bornier LINKY

![bornier](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/bornier.png)

Le schéma électrique du bornier avec les 2 fils L1 et L2 de sortie

![opto](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/TIC.png)

Nous isolons par un opto-coupleur la sortie L1 L2 venant du compteur  

![opto](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/opto817.png)

la résistance est optionnelle si vous utilisez le mode PULLUP des entrées esp ; avec une diode LED nous avons un opto-coupleur très simple qui allume la LED en présence du signal L1 L2

![image](https://user-images.githubusercontent.com/90700891/217182671-38679142-15ae-42a1-b27f-a4fae8b25ef2.png)

On peut faire plus compliqué. Le montage décrit dans le site https://miniprojets.net/index.php/2019/06/28/recuperer-les-donnees-de-son-compteur-linky/ utilise un PC814 et 2 résistances. Il est aussi possible d'utiliser les connecteurs C1 C2 pour remonter l'information si vous n'avez pas l'option heure creuse

![C1C2](https://github.com/arnaudrco/exemples/blob/main/connaitre-sa-consommation/C1C2.png)

Nous avons maintenant l'information de notre consommation. Nous pouvons aller plus loin en suivant notre consommation avec un serveur : enedis pour le compteur linky ou notre propre serveur avec Home Assistant ou Domoticz

il est préférable d'isoler le signal TIC ; j'utilise un opto coupleur avec une LED

## signal 

lecture du signal 50 KHz

<img width="734" height="328" alt="image" src="https://github.com/user-attachments/assets/a4c0d392-37aa-4b2e-b521-c6234cad511b" />



## avec oscilloscope

l'oscilloscope donne des suites de "0" et "1"

<img width="502" height="468" alt="image" src="https://github.com/user-attachments/assets/4bb17fd1-124c-4257-bf72-f49493634f3b" />

a la fin d'une trame, le signal est continu 

<img width="293" height="137" alt="image" src="https://github.com/user-attachments/assets/23eb4509-634f-4c98-8250-c4fc3c962863" />

voici le signal complet

<img width="1144" height="765" alt="image" src="https://github.com/user-attachments/assets/382cb1e9-ef24-4a93-8266-247beeb54c4d" />



# Liens

avec un esp et un HC 12

<img width="417" height="404" alt="image" src="https://github.com/user-attachments/assets/3b4fabb3-37e0-423b-bcf6-fd011d05440f" />



* [LINKY-avec-un-simple-esp](https://github.com/arnaudrco/exemples/wiki/Relever-sa-comsommation-LINKY-avec-un-simple-esp)
* [Router-solaire](https://github.com/arnaudrco/exemples/wiki/Router-solaire)
* [ Domotique / Énergie / Objets connectés](https://github.com/arnaudrco/exemples/wiki/Domotique)
* [Lampe connectée](https://github.com/arnaudrco/exemples/wiki/Une-lampe-connect%C3%A9e-LED-multicolore)
* [Escape Game](https://github.com/arnaudrco/exemples/wiki/Escape-Game)
* [réseau MQTT](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-un-r%C3%A9seau-sans-logiciel-de-domotique-avec-MQTT)
* [Réalisations Énergie renouvelable](https://github.com/anumby-source/developpement-voiture/wiki/Energie-renouvelable)
* [Photovoltaïque : 3 installations](https://github.com/arnaudrco/exemples/wiki/R%C3%A9aliser-une-installation-photo-volta%C3%AFque)
* [Eolienne](https://github.com/arnaudrco/exemples/wiki/Eolienne)
* [Tournesol : Commande de cellule solaire](https://github.com/arnaudrco/exemples/wiki/Projet-Tournesol-:-Commande-de-cellule-solaire)
* [Contrôleur MPPT](https://github.com/arnaudrco/exemples/wiki/PWM-et-MPPT)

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