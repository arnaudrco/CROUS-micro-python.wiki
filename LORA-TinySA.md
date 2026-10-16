Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

Spécifications du mode d'entrée élevé :

* Plage de fréquence d'entrée de 240 MHz à 960 MHz Comme il n'y a pas de filtre de bande d'entrée, les signaux forts en dehors de la plage de 240 MHz à 960 MHz peuvent provoquer une distorsion des signaux dans la bande
*     Niveau d'entrée maximal absolu sans atténuation de +10 dBm
*     Point d'interception d'entrée des produits de modulation du troisième ordre (IIP3) de -5 dBm
*     Point de compression de 1 dB à -6 dBm avec atténuation de 0 dB
*     Résolution du détecteur de puissance de 0.5 dB et linéarité par rapport à la fréquence de +/- 1 dB
*     Précision absolue du niveau de puissance après étalonnage du niveau de puissance de +/- 1 dB
*     Signal le plus faible discernable en utilisant une bande passante de résolution de 30 kHz de -115 dBm
*     Précision de fréquence égale à la bande passante de résolution sélectionnée
*     Plage dynamique sans parasites lors de l'utilisation d'une bande passante de résolution de 30 kHz de 50 dB
*     Filtres de résolution sélectionnables (automatiques et manuels) de 3, 10, 30, 100, 300 et 600 kHz
*     Atténuateur d'entrée optionnel dépendant de la fréquence de 25 à 40 dB. L'erreur de niveau de puissance avec cet atténuateur activé atteint +/- 15 dB.
*     Résolution à l'écran de 145 ou 290 points de mesure.
*     Vitesse de numérisation de plus de 1000 points/seconde en utilisant les filtres de plus grande résolution.
*     Optimisation automatique des points de numérisation réels pour garantir la couverture de toute la plage de numérisation, quelle que soit la bande passante de résolution choisie


# Analyse de spectre

L'autotest du TinySA plante  

<img width="759" height="582" alt="image" src="https://github.com/user-attachments/assets/6f0df69e-d2f0-4e16-ac74-e16fd56bd236" />

Si je raccorde High et Low tous les tests réussissent

<img width="352" height="392" alt="image" src="https://github.com/user-attachments/assets/8cbda6d1-5117-4e48-bc9e-4628a585dfa7" />


# Mise à jour du logiciel

<img width="695" height="407" alt="image" src="https://github.com/user-attachments/assets/990f256c-3b2a-44ee-b7fe-063aad7d1242" />


https://dfu.tinydevices.org/tinySA/DFU/tinySA_Firmware_Update_STM32CubeProgrammer.pdf

# Liens 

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
