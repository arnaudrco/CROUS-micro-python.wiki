Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

# NanoVNA Plus

pour aller jusqu'à 2.7 GHz ; test d'une antenne 868 MHz ( tracé jaune )

<img width="1094" height="741" alt="image" src="https://github.com/user-attachments/assets/32c715af-a5ba-44a8-aafe-3590f06313aa" />


# Analyse vectorielle 

NanoVNA donne l'impédance ( partie réelle et imaginaire ) 

<img width="788" height="595" alt="image" src="https://github.com/user-attachments/assets/846c8c8a-fd73-42a8-a8d2-0f7d24762096" />

Très bizarre cet appareil sans documentation  ; je déplace le curseur sur le diagramme de Smith de gauche à droite ; j'ai connecté une antenne adaptée 433 sur CH0 et je lis sur la ligne jaune la réponse avec un creux d'impédance vers 50 ohms ; très pratique pour régler  une antenne non accordée 

"NanoVNA Saver est un logiciel multiplateforme qui relie un NanoVNA à un ordinateur pour afficher et analyser les mesures, effectuer des balayages plus détaillés et enregistrer les données, des graphiques Smith, phase et ROS, des marqueurs et une fonction TDR pour mesurer des câbles". 

# longueur de cable

un cable cassé ? grace à l'analyse TDR, je sais ou s'est pordui la fracture ; j'evoie une impulsion, le signal est renvoyé au niveau de la fracture par réflexion, et j'analyse le signal reçu 

<img width="767" height="568" alt="image" src="https://github.com/user-attachments/assets/0f1f7c8b-b8fb-458e-af37-40eb9833102e" />

## TDR

Le NanoVNA peut fonctionner en réflectomètre temporel (TDR) pour estimer la longueur d’un câble coaxial et repérer des défauts ou discontinuités

source https://www.gunthard-kraus.de/fertig_NanoVNA/English/NanoVNA%20H2_English.pdf

# Test antenne

## mesure d'impédance

l'impédance est complexe au sens mathématique ; une résistance se mesure sur l'axe central des abcisses

<img width="688" height="428" alt="image" src="https://github.com/user-attachments/assets/8db453b2-e8ef-4a72-91b5-5f68289a26ed" />

avec un simple fil

<img width="321" height="274" alt="image" src="https://github.com/user-attachments/assets/78a338f7-9008-4b89-ac0d-a6ccbdac481a" />


## TOS

Le TOS (taux d'onde stationnaire) mesure l’adaptation de l’antenne à votre poste : tos-mètre intercalé entre les deux 

<img width="474" height="355" alt="image" src="https://github.com/user-attachments/assets/372f687c-b717-48cb-b5b7-a2f4f0f5278d" />

source http://nwatl.free.fr/Content/radio/tos.htm

## analyse vectorielle NanoVNA

Nano a 2 ports noté CH0 (port 1) et CH1

<img width="474" height="246" alt="image" src="https://github.com/user-attachments/assets/bbad9d68-ed7c-4bed-8c55-62aef0faa365" />

    S11 est le coefficient de réflexion à l’entrée 
    S21 est le coefficient de transmission du port 1 vers le port 2 

Une valeur de S11 très négative en dB indique une faible réflexion ; une valeur de S21 proche de 0 dB indique une faible perte de transmission. Pour passer sur un adaptateur coaxial

<img width="393" height="362" alt="image" src="https://github.com/user-attachments/assets/743be69e-66fc-4fa3-8e91-6c35f918b521" />


<img width="340" height="262" alt="image" src="https://github.com/user-attachments/assets/c16c511c-05e9-4e79-952b-1686ec5a33ea" />

pour installer le logiciel NanoVNA-Saver

    pipx install git+https://github.com/NanoVNA-Saver/nanovna-saver

<img width="442" height="176" alt="image" src="https://github.com/user-attachments/assets/f02ab43b-13ba-48a9-b712-413da14e7f43" />

    NanoVNASaver

pour installer Qt

    sudo apt update
    sudo apt install libxcb-cursor0


Cliquez pour connecter

<img width="257" height="179" alt="image" src="https://github.com/user-attachments/assets/9ea237ba-8542-4f1b-a0c2-f864c1a2d728" />

## calibration

<img width="647" height="540" alt="image" src="https://github.com/user-attachments/assets/a6049ca2-0fd8-4490-bf8a-b11f2ba2fda4" />

Pas facile avec le manuel ; j'utilise l'assistant de calibration avec les bouchons "LOAD" ( résistance 30 ohms ) "OPEN" et "SHORT" ( court circuit )

<img width="285" height="277" alt="image" src="https://github.com/user-attachments/assets/028c408a-0715-4f47-a8ce-9948f66be187" />

## Screen Shot

Pas facile à trouver ; "manage device" fait apparaître le menu 

<img width="457" height="397" alt="image" src="https://github.com/user-attachments/assets/f6fc4ac9-6c3a-4271-a8f5-bcca04f83e04" />


https://nanovna.com/?page_id=2

# Liens 

* [analyse spectrale](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-TinySA)

LORA
* [LORA pur](https://github.com/arnaudrco/exemples/wiki/LORA)
* [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros)  
* [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages 
* [frugal](https://github.com/arnaudrco/exemples/wiki/LORA-frugal)  

Comprendre les composants
* [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) 
* [propagation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Propagation)
* [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband)
* [stm32](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-STM32)
* [NRF52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840)
* [SX1262](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-SX1262)
* [LCD12864](https://github.com/arnaudrco/CROUS-micro-python/wiki/Affichage-LCD12864)
* [LLCC68](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-LLCC68)
