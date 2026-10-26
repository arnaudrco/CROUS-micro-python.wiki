Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

Comment savoir ce qui est envoyé sur les ondes ? Pendant les manifestations du 17 octobre 2026, des communications passaient en 430 MHz 

<img width="376" height="501" alt="image" src="https://github.com/user-attachments/assets/bb7a45f5-5b5e-4093-9ae2-378536638a19" />


Il faut étalonner, passer le "mode input" de low a high,  régler la bande d'analyse de 869 à 870 MHz, et je vois fonctionner LORA en mode Meshcore , le pic est presque sur 869,618 MHz

<img width="887" height="700" alt="image" src="https://github.com/user-attachments/assets/72b29f22-2dc2-4319-a6be-0e8d14d9c695" />


#  Lecture des fréquences avec TinySA 

Passer de low a high : je dois faire manuellement le passage entre les 2 entrées ; réponse IA

*Méthode rapide :*

1.  Tu branches ton antenne/câble sur la prise du haut marquée *HIGH* (celle du bas c'est LOW)
2.  Sur le tinySA, clic sur la molette (ou appui sur `MENU`)
3.  `Mode` -> `High input`

C'est tout. L'écran passe en fond rouge/orange pour te prévenir que tu es en HIGH.

Pour repasser en LOW :
`MENU` > `Mode` > `Low input` + tu rebranches sur la prise LOW.

---

*Notes importantes :*

- *tinySA normal :* LOW = 0.1 à 350 MHz / HIGH = 240 à 960 MHz
- *tinySA Ultra :* LOW = 0.1 à 800 MHz / HIGH = 800 MHz à 6 GHz. Sur l'Ultra tu as 4 modes dans `MODE`: `LOW IN`, `HIGH IN`, `LOW OUT`, `HIGH OUT`.

- En HIGH, il est beaucoup plus fragile : *max 0 dBm / 10mW*. Ne mets jamais un émetteur direct sans atténuateur, tu le crames. En LOW tu peux monter à +10 dBm.

- Si tu restes en `Low input` mais branché en HIGH, tu n'auras rien à l'écran. Et inversement.

# Documentation commerciale 

High input mode spec:
* Input frequency range from 240MHz to 960MHz
* As there is no input bandfilter strong signals outside the 240MHz to 960MHz range can cause distortion of the in band signals
* Absolute maximum input level without attenuation of +10dBm
* Input Intercept Point of third order modulation products (IIP3) of -5dBm
* 1dB compression point at -6dBm with 0dB attenuation
* Power detector resolution of 0.5dB and linearity versus frequency of +/-1dB
* Absolute power level accuracy after power level calibration of +/- 1dB
* Lowest discernible signal using a resolution bandwidth of 30kHz of -115dBm
* Frequency accuracy equal to the selected resolution bandwidth
* Spur free dynamic range when using a 30kHz resolution bandwidth of 50dB
* Selectable (automatic and manual) resolution filters of 3, 10, 30, 100, 300 and 600kHz
* Optional 25dB to 40dB frequency dependent input attenuator. The power level error with this attenuator activated increases to +/- 15dB
* On screen resolution of 145 or 290 measurement points.
* Scanning speed of over 1000 points/second using largest resolution filters.
* Automatic optimization of actual scanning points to ensure coverage of the whole scan range regardless of the chosen resolution bandwidth

Source https://fr.manuals.plus/tinysa/100khz-960mhz-spectrum-analyzer-manual

Dans le mode Spectrum Analyzer :

* Réglez une fréquence de début et une fréquence de fin, ou le centre et le span (la largeur de la plage observée).
* Lancez le balayage.
* Repérez les pics à l’écran : un pic correspond à un signal détecté à cette fréquence.
* Placez un marqueur sur un pic pour lire sa fréquence et, selon le modèle et le réglage, son niveau approximatif.

Pour commencer, choisissez une plage assez large, puis réduisez-la autour du signal recherché. Une plage plus étroite facilite l’observation des détails.

## comparaison avec SDR

Ce qui est bien avec TinySA , c'est voir le signal comme sur un oscilloscope très performant sans passer par un PC et mesurer la puissance 

<img width="832" height="423" alt="image" src="https://github.com/user-attachments/assets/ec880053-6db2-4f95-82eb-946366f1fd7c" />

[rtl-sdr](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Propagation#outils-rtl-sdr)

<img width="1024" height="925" alt="image" src="https://github.com/user-attachments/assets/559dd563-a3fc-41ad-8b90-99887cdf31ee" />

# Analyse de spectre

L'autotest du TinySA plante  

<img width="759" height="582" alt="image" src="https://github.com/user-attachments/assets/6f0df69e-d2f0-4e16-ac74-e16fd56bd236" />

Si je raccorde High et Low tous les tests réussissent

<img width="352" height="392" alt="image" src="https://github.com/user-attachments/assets/8cbda6d1-5117-4e48-bc9e-4628a585dfa7" />


# Mise à jour du logiciel

<img width="695" height="407" alt="image" src="https://github.com/user-attachments/assets/990f256c-3b2a-44ee-b7fe-063aad7d1242" />


https://dfu.tinydevices.org/tinySA/DFU/tinySA_Firmware_Update_STM32CubeProgrammer.pdf

# Liens 

* [rtl-sdr](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Propagation#outils-rtl-sdr)
* [nanoVNA](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-nanoVNA)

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
