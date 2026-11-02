Dépôts [exemples](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki)  [jouets](https://github.com/anumby-source/jouets/wiki) [developpement](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry](https://github.com/anumby-source/raspberry-pico/wiki) [Blog](https://www.repaircafe-orsay.org/category/blog/)

Comment savoir ce qui est envoyé sur les ondes ? Pendant les manifestations du 17 octobre 2026, des communications passaient en 430 MHz 

<img width="376" height="501" alt="image" src="https://github.com/user-attachments/assets/bb7a45f5-5b5e-4093-9ae2-378536638a19" />

#  Lecture des fréquences avec TinySA 

Il faut étalonner, passer le "mode input" de low a high,  régler la bande d'analyse de 869 à 870 MHz, et je vois fonctionner LORA en mode Meshcore , le pic est presque sur 869,618 MHz

<img width="887" height="700" alt="image" src="https://github.com/user-attachments/assets/72b29f22-2dc2-4319-a6be-0e8d14d9c695" />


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

# Mode d'emploi


Pour analyser précisément vos trames MeshCore LoRa en France sur la fréquence exacte de 869,618 MHz (canal privilégié avec SF8, CR8 et une bande passante de 62,5 kHz), votre tinySA est redoutable. Comme le LoRa émet par impulsions très courtes (bursts), un réglage standard de l'appareil ne vous montrera rien. [1] (https://rf-market.fr/blogs/135_guide-meshcore.html)
Pour capturer et mesurer vos nœuds MeshCore (Heltec V3, Lilygo T-Deck, etc.), appliquez la configuration chirurgicale suivante : [1] (https://rf-market.fr/blogs/135_guide-meshcore.html)

1. Le réglage "Chasse au LoRa" sur le tinySA

Pour zoomer sur le signal sans rater les paquets éphémères, configurez vos menus ainsi :
• FREQUENCY :
 • CENTER : 869.618 MHz (la fréquence nominale du preset France).
 • SPAN : 500 kHz (permet de bien voir la forme de la modulation chirps de 62,5 kHz et les bruits adjacents). [1] (https://rf-market.fr/blogs/135_guide-meshcore.html), [2] (https://groups.io/g/tinysa/topic/settings_for_measure_lora/111700313)
• TRACE :
 • Sélectionnez une trace (ex: Trace 1) et activez le mode MAX HOLD.
 • Pourquoi ? Le LoRa émet par impulsions. Le mode MAX HOLD va "garder en mémoire" le sommet de chaque impulsion. Après quelques transmissions MeshCore, vous verrez se dessiner la signature spectrale parfaite (un rectangle plat très net de la largeur de votre bande passante). [1] (https://groups.io/g/tinysa/topic/settings_for_measure_lora/111700313)
• DISPLAY :
 • Activez le mode WATERFALL (spectrogramme défilant). C'est l'outil ultime pour le MeshCore : il vous permet de voir l'historique des trames sous forme de lignes lumineuses qui descendent sur l'écran, ce qui permet de mesurer visuellement le Duty Cycle (temps d'occupation du canal). [1] (https://rf-market.fr/blogs/148_meshcore-le-guide-complet-pour-debutants.html), [2] (https://tinysa.org/wiki/pmwiki.php?n=Main.MenuTree), [3] (https://www.localmesh.nl/en/meshcore-performance-tuning/)

2. Pièges et précautions : Attention à la casse ! ⚠️

• Ne connectez JAMAIS votre nœud LoRa en direct sur le tinySA avec un câble, à moins d'utiliser un atténuateur RF d'au moins 20 dB ou 30 dB. Les modules LoRa crachent généralement jusqu'à +22 dBm (160 mW). Or, l'entrée du tinySA (Basic ou Ultra) tolère au maximum +6 dBm à +10 dBm. Sans atténuateur, vous allez griller instantanément le mélangeur d'entrée de votre tinySA. [1] (https://www.passion-radio.fr/index.php?controller=attachment&id_attachment=1234), [2] (https://tinysa.org/wiki/pmwiki.php?n=Main.FirstUse)
• La méthode sûre (Over-The-Air) : Vissez la petite antenne fouet fournie sur le tinySA. Placez votre nœud MeshCore à 1 ou 2 mètres de distance et lancez un ping ou un message de télémétrie. C'est amplement suffisant pour capturer le signal proprement. [1] (https://www.localmesh.nl/en/meshcore-performance-tuning/), [2] (https://tinysa.org/wiki/pmwiki.php?n=Main.FirstUse)

3. Les documentations indispensables à télécharger

Pour vous accompagner pas à pas sur le terrain, téléchargez ces documents de référence :
• Le manuel complet en français : Traduit par la communauté, le Guide utilisateur TinySA en français par Kurt (OZ7OU) est disponible en téléchargement direct chez Passion Radio. Il détaille parfaitement l'usage des marqueurs de mesure. [1] (https://www.passion-radio.fr/appareils-mesure-rf/tiny-sa-1075.html), [2] (https://tinysa.org/wiki/pmwiki.php?n=Main.MenuTree)
• Pour la version Ultra (si vous l'avez) : Le Manuel TinySA Ultra en français (PDF) explique comment utiliser le grand écran et le bouton rotatif pour analyser les signaux UHF complexes. [1] (https://www.researchgate.net/publication/392472598_tinySA_ULTRA_Spectrum_Analyzer_User_Guide), [2] (https://www.passion-radio.fr/index.php?controller=attachment&id_attachment=1234)
• L'arborescence des menus : Pour retrouver instantanément où se cachent le Max Hold ou le Waterfall, gardez sous les yeux le Tableau de structure des menus TinySA. [1] (https://www.passion-radio.fr/index.php?controller=attachment&id_attachment=1233)
Une fois votre profil de transmission capturé en MAX HOLD, vous pourrez placer un MARKER au centre pour vérifier que votre module ne dérive pas en fréquence et que sa puissance relative est correcte par rapport à vos autres nœuds ! [1] (https://tinysa.org/wiki/pmwiki.php?n=Main.MenuTree)
Pour affiner l'analyse, possédez-vous le tinySA classique (petit écran) ou la version tinySA Ultra (écran 4 pouces) ? Dites-moi également si vous observez des pertes de paquets ou des problèmes de portée sur votre réseau MeshCore.


C'est un excellent début d'utiliser le tinySA ! C'est un outil formidable pour repérer où une antenne rayonne (le pic d'émission) ou analyser la pureté d'un signal. Cependant, pour mesurer efficacement et régler une antenne, le tinySA montre ses limites car il ne mesure que la puissance brute. [1] (https://www.reddit.com/r/amateurradio/comments/lhmzoe/tinysa_or_nanovna/?tl=fr), [2] (https://www.youtube.com/watch?v=Xb5NvqfSJi4&t=2)
Pour aller plus loin, les radioamateurs utilisent un VNA (Vector Network Analyzer), généralement le très populaire et abordable NanoVNA. [1] (https://www.youtube.com/watch?v=CPBmGfs4J8U&t=41), [2] (https://www.reddit.com/r/amateurradio/comments/lhmzoe/tinysa_or_nanovna/?tl=fr)
Voici la documentation essentielle et la méthode pour passer à la vitesse supérieure, ainsi que les pistes pour dénicher votre "nid" de radioamateurs.

1. Pourquoi le VNA est indispensable (et complémentaire au tinySA)

Là où le tinySA écoute le signal ambiant, le VNA injecte son propre signal dans l'antenne pour mesurer ce qui lui revient. Il permet de mesurer : [1] (https://www.sdrstore.eu/nanovna-setup-guide-calibration-swr-smith-chart-antenna-testing/), [2] (https://www.reddit.com/r/amateurradio/comments/lhmzoe/tinysa_or_nanovna/?tl=fr)
• Le SWR (ROS - Rapport d'Ondes Stationnaires) : Pour savoir si l'énergie est rayonnée ou si elle retourne vers l'émetteur (ce qui peut le griller). On cherche une valeur la plus proche possible de 1:1.
• L'Impédance (Abaque de Smith) : Pour voir si votre antenne fait bien 50 Ohms (la norme en radio).
• Le point de résonance exact : Repéré par le "creux" (dip) le plus bas sur la courbe SWR. [1] (https://www.youtube.com/watch?v=4KMBHha5y0I&t=2), [2] (https://hamanalyst.org/nanovna-guide-complet-pour-bien-demarrer-calibration-mesures-tdr/), [3] (https://www.youtube.com/watch?v=03gbJbTBORY), [4] (https://www.youtube.com/watch?v=Svyc0dAJEVY&vl=fr-FR&t=1), [5] (https://www.youtube.com/watch?v=CPBmGfs4J8U&t=41)

2. Guide méthodologique pour mesurer une antenne

Pour faire une mesure propre, voici la procédure standard partagée par la communauté : [1] (https://www.youtube.com/watch?v=cZ9BEub_OlI), [2] (https://ref85.r-e-f.org/wp-content/uploads/2024/02/NanoVNA_F5NDL.pdf)
1. Définir la plage (Stimulus) : Réglez votre fréquence de départ (Start) et d'arrêt (Stop) juste autour de la bande à tester (ex: 140 MHz à 150 MHz pour la bande VHF des 2 mètres). [1] (https://www.youtube.com/watch?v=Y3ZHIe-zFi4), [2] (https://www.youtube.com/watch?v=cZ9BEub_OlI)
2. L'étalonnage (Étape CRUCIALE) : Un VNA ment si on ne le calibre pas avec le câble qui servira à la mesure. Utilisez le kit de 3 bouchons fournis :
 • Open (ouvert).
 • Short (court-circuit).
 • Load (charge fictive de 50 Ohms). [1] (https://www.youtube.com/watch?v=CPBmGfs4J8U&t=41), [2] (https://www.youtube.com/watch?v=cZ9BEub_OlI)
3. La lecture : Connectez votre antenne sur le port CH0 (S11). Affichez la trace en format SWR. Le point le plus bas de la courbe correspond à la fréquence où l'antenne est la plus efficace. [1] (https://www.youtube.com/watch?v=CPBmGfs4J8U&t=41), [2] (https://hamanalyst.org/nanovna-guide-complet-pour-bien-demarrer-calibration-mesures-tdr/), [3] (https://www.youtube.com/watch?v=cZ9BEub_OlI)

3. Les meilleures documentations en français

Pour ne pas vous perdre dans les menus, voici d'excellents guides pratiques :
• Le Guide Complet HamAnalyst : Le Guide complet du NanoVNA par HamAnalyst détaille pas à pas la calibration et la mesure de SWR. [1] (https://hamanalyst.org/nanovna-guide-complet-pour-bien-demarrer-calibration-mesures-tdr/)
• Le PDF de référence (F5NDL) : Très épuré et parfait à imprimer, le Guide NanoVNA de F5NDL sur le Réseau des Émetteurs Français résume les configurations à appliquer. [1] (https://ref85.r-e-f.org/wp-content/uploads/2024/02/NanoVNA_F5NDL.pdf)
• Le manuel complet traduit : Disponible chez Passion Radio, le Manuel utilisateur NanoVNA en français vous servira de dictionnaire pour l'appareil. [1] (https://www.passion-radio.fr/index.php?controller=attachment&id_attachment=490)

4. Où trouver votre "nid" de Radioamateurs ? 🕊️

Les radioamateurs adorent transmettre leur savoir, fabriquer des antennes ("le homebrew") et prêter du matériel de labo. Pour les trouver :
• L'annuaire des Radioclubs du REF : L'association nationale (Réseau des Émetteurs Français) propose une carte interactive des radioclubs (cherchez l'onglet "Les Clubs" ou "Le REF dans votre département"). Il y en a forcément un près de chez vous qui se réunit le vendredi soir ou le samedi.
• Le forum de discussion Radioamateur.org : C'est le plus gros point de rassemblement en ligne francophone. Vous pouvez poster dans la section "Antennes" ou "Mesures", la communauté y est très réactive.
• Les salons radio (BroBro) : Si vous avez l'occasion, visitez un rassemblement local (comme Ond'Expo, Fisme, ou les puces radio régionales). C'est le paradis pour voir des démos de VNA en direct et récupérer des conseils.
Prochaine étape : Si vous avez un budget de ~50-60€, procurez-vous un NanoVNA-H ou H4 (écran 4 pouces, plus lisible). Avec votre tinySA à côté, vous aurez un labo RF portable digne des pros ! [1] (https://museeradio.fr/wp-content/uploads/2024/12/20231214-vna-pratique_1.pdf)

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
