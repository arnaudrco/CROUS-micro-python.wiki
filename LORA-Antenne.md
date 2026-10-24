Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

<img width="131" height="266" alt="image" src="https://github.com/user-attachments/assets/5105a1d0-65b0-4701-8465-88aea43c01e5" />


# comparer 2 antennes 

1. Le NanoVNA (L'analyseur d'antenne par excellence)
Le NanoVNA (Vector Network Analyzer) est un appareil de mesure ultra-compact et économique (souvent moins de 50 à 75 €) très populaire chez les radioamateurs et passionnés de technologie (Meshtastic, LoRa, Wi-Fi).
Amazon +1

    À quoi ça sert ? Il sert principalement à mesurer et régler (accorder) les antennes.
    NanoRFE +1
    Mesures clés : Il affiche le SWR / ROS (Rapport d'Onde Stationnaire) pour voir si l'antenne est bien adaptée, l'impédance (via l'abaque de Smith) et les pertes.
    YouTube·RADIOAMATEUR - PAR F4HTZ +2
    Gamme de fréquences : Selon les modèles (comme le NanoVNA-H4 ou le NanoVNA-F V3), il couvre généralement de 50 kHz jusqu'à 1,5 GHz, 3 GHz ou 6 GHz.

2. Le tinySA (L'analyseur de spectre complémentaire)
Souvent associé au NanoVNA dans les ateliers radio, le tinySA (Spectrum Analyzer) remplit une fonction différente mais complémentaire :

    À quoi ça sert ? Contrairement au NanoVNA qui injecte un signal pour tester un composant, le tinySA écoute l'environnement. Il sert à visualiser les signaux radio ambiants, détecter les interférences et analyser la puissance d'un émetteur.


Voici la méthode pas à pas pour y parvenir :
Le matériel requis

    Votre tinySA.
    Les deux antennes 868 MHz à comparer (Antenne A et Antenne B).
    Une source d'émission constante à 868 MHz placée à distance (par exemple votre Heltec avec une 3eme antenne ou celle du tinySA).

Étape 1 : Configurer le tinySA

    Allumez le tinySA et réglez la fréquence centrale (CENTER) sur 868 MHz.
    Réduisez la largeur de bande (SPAN) à environ 500 kHz pour bien zoomer sur le signal.

    Lisez la valeur sur l'axe vertical (l'amplitude), qui s'exprime en dBm (décibels par rapport à 1 milliwatt).
        Rappel technique : Plus le chiffre en dBm est proche de 0 (ou positif), plus le signal est fort. Par exemple, -45 dBm est un signal beaucoup plus puissant que -60 dBm

Étape 2 : Mettre en place l'environnement de test (Crucial)
Pour que la mesure soit juste, rien ne doit bouger en dehors de l'antenne testée :

    Placez votre source émettrice à 868 MHz à une distance fixe (par exemple, à 2 ou 3 mètres sur une table). Elle doit émettre en continu ou par impulsions régulières.
    Posez le tinySA sur la table et ne le touchez plus pendant les mesures (le corps humain perturbe les ondes à ces fréquences).

Étape 3 : La mesure comparative

    Vissez l'Antenne A sur le tinySA.
    Regardez le sommet du pic sur l'écran. Utilisez la fonction MARKER > SEARCH > PEAK pour que le tinySA affiche précisément la valeur exacte en dBm (par exemple : -52 dBm). Notez cette valeur.
    Dévissez délicatement l'Antenne A sans faire bouger le tinySA.
    Vissez l'Antenne B exactement au même endroit.
    Notez la nouvelle valeur affichée par le marqueur sur le pic (par exemple : -47 dBm).

Interpréter le résultat
Faites une simple soustraction : Valeur Antenne B - Valeur Antenne A.

    Dans notre exemple : -47 dBm - (-52 dBm) = +5 dB.
    Conclusion : L'antenne B offre un gain supérieur de 5 dB par rapport à l'antenne A dans cette configuration. Elle est donc nettement plus efficace pour capter (et émettre) le signal.

⚠️ Trois règles d'or pour éviter les erreurs :

    Attention à l'orientation : Les deux antennes testées doivent être positionnées exactement dans le même sens (généralement à la verticale) que l'antenne de l'émetteur.
    Ne restez pas à côté : Reculez-vous d'un mètre pendant que le tinySA mesure, car vos mouvements modifient les réflexions des ondes dans la pièce.
    Ne branchez jamais un émetteur en direct : L'entrée du tinySA supporte au maximum +6 dBm (environ 4 milliwatts). Si vous y branchez directement un module radio de 100 mW ou 500 mW, vous allez détruire instantanément le tinySA à moins d'utiliser un atténuateur RF adapté (de 30 ou 40 dB)
