Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) avec [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 

# Outils pour réseau

Comment mesurer efficacement les antennes ? il est simple d'avoir l'impédance de son antenne avec les diagrammes de [Smith](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-nanoVNA#test-antenne) ; LORA fournit aussi des indications sur la propagation avec RSSI et SNR ; pour Paris j'utilise [analyzer](https://analyzer.meshcore.paris/#/map) 

<img width="839" height="639" alt="image" src="https://github.com/user-attachments/assets/6b5b5b35-360a-45d8-b0f1-840a7bda5e52" />

Source https://analyzer.meshcore.paris/#/map

# Troposphere

<img width="807" height="554" alt="image" src="https://github.com/user-attachments/assets/e59608cc-cb47-4ffb-9f68-a047275b9932" />

La propagation est caprieuse ; comme la météo, il existe des prévisions ; pour suivre la propagation troposphérique (ducting) au-dessus de l’Île-de-France, consultez la carte de DMR75 

<img width="672" height="548" alt="image" src="https://github.com/user-attachments/assets/1a5f6384-cc9f-412d-bce1-d573f3a22270" />

Source https://dmr75.fr/tropo/  

# Fabriquer son antenne

<img width="602" height="447" alt="image" src="https://github.com/user-attachments/assets/e037b935-c41b-483a-aec7-5dcefe911c8b" />


source https://www.framboise314.fr/antenne-moxon-meshtastic-diy/
# Analyseur de fréquence

avec LORA, je peux m'amuser à faire de la radio et étudier la propagation, faire des communications à distance en utilisant le protocole LORA , contribuer à la recherche sur la construction d'un nouveau réseau décentralisé

<img width="508" height="275" alt="image" src="https://github.com/user-attachments/assets/a7b63ead-525b-4cf2-b2d4-a169933ee5df" />

https://medium.com/@androidcrypto/build-a-lora-frequency-analyzer-with-esp32-development-boards-475a1fb57eb2

Avec de la chance 200 km de portée  https://gaulix.fr/propagation-une-sympathique-invitee/

<img width="322" height="385" alt="image" src="https://github.com/user-attachments/assets/070e9abd-5780-44cc-be70-4ff8e180fed9" />


le grand réseau de vidéosurveillance iranien, équipé avec un logiciel de reconnaissance faciale russe, a été piraté ! Un réseau sans internet fonctionne avec Reticulum, Meshcore ou Meshstatic. 


## bande de fréquence 

<img width="694" height="204" alt="image" src="https://github.com/user-attachments/assets/a2820650-6c86-4c70-a646-629a8384d860" />

http://workig.free.fr/ch08s06.html

Faire un réseau complet avec meshtastic ou Gaulix :  

* Envoyer des messages au travers d'un réseau présente des difficultés s'il n'a pas beaucoup de "noeuds" 
* meshtactic ne prend pas en charge que les dernières versions commerciales : HELTEC V2 disparait au profit des versions V3 et V4 
* les surcouches de chiffrages sont sélectives ( Gaulix a une carte d'abonnés peu fournie ... ) 

la prise en main de LORA m'a semblé plus simple. Mes conseils

<img width="339" height="148" alt="image" src="https://github.com/user-attachments/assets/6e98c5f2-99ab-4ae3-8b09-f076f488ba49" />


* connaitre la propagation et faire un bilan de la chaine globale emetteur/récepteur en revenant à de la physique simple
* ajouter le chiffrage une fois le réseau local mieux connu
* ne pas hésiter à tester plusieurs solutions 433 MHz, 868, Zigbee ... 

<img width="800" height="455" alt="image" src="https://github.com/user-attachments/assets/0740ef2f-4396-43b1-b3bc-96ecba2c8a26" />

https://hackaday.com/2018/10/19/which-wireless-is-right-wireless/

# References

pour la propagation de LORA excellent document

<img width="1200" height="459" alt="image" src="https://github.com/user-attachments/assets/65540767-1185-4a74-87da-3ee4329fbde4" />


https://lora.readthedocs.io/en/latest/

<img width="743" height="510" alt="image" src="https://github.com/user-attachments/assets/f1180e82-3994-4e0d-9cb8-57dba62aed66" />

https://github.com/xreef/EByte_LoRa_E220_micropython_library






# Une invention française

<img width="300" height="82" alt="image" src="https://github.com/user-attachments/assets/02a5c465-bb0c-4d24-a4b0-7821d0bd515c" />

LoRa (Long Range) : En 2009, deux ingénieurs français développent à Grenoble le transport des données sur une très longue distance en consommant un minimum d’énergie avec une technique de modulation à étalement de spectre ordinairement utilisée pour les sonars maritimes. 



# carte du réseau

<img width="237" height="209" alt="image" src="https://github.com/user-attachments/assets/360b4d99-c5ff-4f6c-84bb-b0d398561dde" />

https://wiki.mesh-idf.fr/fr/Carte/Carte

Message de Fred : des appareils qui utilisent Lora pour créer un réseau meshtastic. C'est plutôt pas mal car en achetant un simple modem à 20 € qui se branche sur le téléphone ou un device complet pour 30 € (cardputer adv) à 70 € (lilygo t deck), on peut échanger des messages individuellement ou en groupe, sans avoir aucun abonnement ni opérateur ! On recrute donc comme un opérateur mais gratuit et libre

<img width="219" height="253" alt="image" src="https://github.com/user-attachments/assets/a8195f31-5a7e-4f27-976b-5cce7ec15125" />

# [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)


## réseau LORA

* End Points: Des cartes électroniques avec des modules LoRa et un/des capteurs
implémentés. Ces cartes sont localisées à distance. cette distance peut varier de 20km
en zone rurale à 1km en zone urbaine
* LoRa Gateway : Les passerelles ou antennes reçoivent les données du module radio
LoRa puis les transfèrent sur un système de raccordement. Cette partie du réseau LoRa
peut être Ethernet ou tout autre type de télécommunication avec ou sans fils
* Server : Le serveur du réseau LoRa gère le flux de données arrivant des antennes
(Gateway). Le serveur agit pour éliminer les paquets dupliqués et adapte le débit des
données.
* PC distant : Un ordinateur peut contrôler les actions des modules radios ou rassembler
leurs données, le réseau LoRa étant quasi-transparent

<img width="1371" height="365" alt="image" src="https://github.com/user-attachments/assets/561436ec-aa75-4023-bc3f-e5ac646e2ea7" />

# références

## antennes

Comment choisir une bonne antenne ? La longueur d'onde l est donné par la vitesse de propagation c et temps t ( 1/f ) soit  250 mm pour 868 MHz

    l = c x t

<img width="552" height="491" alt="image" src="https://github.com/user-attachments/assets/45231419-165d-49d9-8023-40e8808f909f" />

Antenne Moxon

<img width="710" height="454" alt="image" src="https://github.com/user-attachments/assets/b1c57e83-e046-49c5-b19d-7cefd59111c3" />

L'antenne a un diagramme de rayonnement en forme de coeur comme les microphones dits cardioides ne prenant que le son devant 

<img width="467" height="533" alt="image" src="https://github.com/user-attachments/assets/45930131-1ee9-48b2-9480-faea396b5501" />


https://wiki.mesh-idf.fr/fr/Antennes/Antennes

* Privilégier les antennes accordées : Les antennes large bande (dites “wideband”) sont rarement optimales. On privilégiera au contraire une antenne précisément accordée à la fréquence utilisée (868 MHz en Europe).
* Tenir compte de l’environnement radio : En zone urbaine, les bruits électromagnétiques et la pollution radio liés au GSM (notamment autour de 900 MHz) peuvent réduire fortement les performances. Bien choisir son emplacement et éviter les zones saturées est primordial.
* Utiliser des filtres adaptés (saw & cavités) : Un [filtre SAW](https://www.passion-radio.fr/ism/868-saw-830.html) est vraiment utile en milieu urbain, il agit comme une barrière sélective qui ne laisse passer que la fréquence utile, un peu comme un tamis très fin qui retient tout ce qui est hors bande. Un résonateur ou un filtre cavité pour séparer proprement les signaux TX/RX et réduire l’impact des perturbations parasites est pertinent dans certains rôles d’infrastructure tel que relais répéteur.
* Soigner les câbles et connectiques : Les pertes dues à des câbles bas de gamme ou trop longs peuvent anéantir tout gain théorique de l’antenne. Toujours choisir des câbles de qualité, blindés, et limiter au maximum la longueur. Quand c’est possible, il vaut mieux rapprocher le nœud Meshtastic de l’antenne plutôt que l’inverse.
* Trouver le bon compromis de gain :
* Pour le maillage de proximité, on préférera une antenne à faible gain omnidirectionnelle, qui couvre uniformément dans toutes les directions.
* Pour l’interconnexion longue distance, une antenne à plus fort gain, de type directive (Yagi ou panneau), sera plus adaptée afin de concentrer l’énergie dans une direction précise.

https://www.la-resilience.fr/2025/09/meshtastic-usages-avances-3-4/

## outils Rtl-sdr



<img width="756" height="349" alt="image" src="https://github.com/user-attachments/assets/1989e289-755f-400b-8075-e5c496af3c5f" />

à lire sur https://osmocom.org/projects/rtl-sdr/wiki/Rtl-sdr

# tests

https://valentin-saugnier.fr/article/bidouille/scanner-wifi-aprs-lora-ttgo-esp32/

<img width="933" height="735" alt="image" src="https://github.com/user-attachments/assets/9a56ab11-172a-4e80-a439-1a4559a0ca58" />


# références

https://lora.readthedocs.io/en/latest/

##  LORA et LibreMesh

<img width="294" height="171" alt="image" src="https://github.com/user-attachments/assets/ec5bc24b-05e6-44af-bf02-88f33be9a9bf" />

reportage sur Arte https://youtube.com/watch?v=UTWrq_nS56A 

<img width="807" height="405" alt="image" src="https://github.com/user-attachments/assets/e25ddfd1-6a58-4ad6-a2c5-17133b152627" />

# Liens

* [Banc de test](https://github.com/arnaudrco/exemples/wiki/Banc-de-test)
* [Banc de test LORA](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-nanoVNA)

LORA
* [LORA pur](https://github.com/arnaudrco/exemples/wiki/LORA)
* [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros)  
* [Meshcore](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Meshcore)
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
