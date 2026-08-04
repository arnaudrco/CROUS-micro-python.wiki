8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), avec [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) avec [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique 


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