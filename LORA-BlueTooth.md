8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki)  [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/) 

monter une radio [LORA](https://github.com/arnaudrco/exemples/wiki/LORA), [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros) ou [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages pour des applications frugales pour faire des répéteurs ou des postes autonomes à [faible consommation](https://github.com/arnaudrco/exemples/wiki/LORA-frugal) énergétique. 

# Outils 

dans les applications nrf52840, j'utilise nrf connect qui trace le signal

<img width="288" height="315" alt="image" src="https://github.com/user-attachments/assets/6a27a5e9-c080-48e3-abd0-a6cd27525d7f" />

il existe une version PC

<img width="213" height="219" alt="image" src="https://github.com/user-attachments/assets/75def00f-044b-4222-aec0-3c2574f389b5" />

https://www.nordicsemi.com/Products/Development-tools/nRF-Connect-for-Desktop

# Partage de messages

Partage de messages via Bluetooth sans internet : comment créer un reseau sans carte SIM ni internet ? Bitchat a permis aux manifestants indiens de contourner la coupure internet du 20 juillet en relayant les messages par Bluetooth

<img width="804" height="462" alt="image" src="https://github.com/user-attachments/assets/bbec6cdb-8d4c-4f67-833f-0d15181fe012" />

https://korben.info/inde-ordonne-github-supprimer-bitchat.html

# Reseau Blue Tooth

Reseau sans carte SIM ; il m'a suffit de charger l'application sur 2 téléphones

<img width="720" height="1440" alt="WhatsApp Image 2026-07-25 at 18 44 06" src="https://github.com/user-attachments/assets/aa4c2283-5458-446c-9334-fd9c4b21d548" />
# Passerelles LORA et BT

( à tester )

# Réseau PC

C'est plus compliqué. Il existe des utilitaires pour faire dialoguer BitChat 

     bitchat-tui

[BitChat](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-BitChat)

Il reste à creer l'accès à l'adaptateur BT ; Meta propose une solution pour bitChat-tui

Parfait, sur *Linux Mint* ça passe direct 👌

Mint = base Ubuntu/Debian donc on utilise `apt`

*Installation bitchat-tui sur Linux Mint + Bluetooth*

*1. Installe les dépendances BT*
Ouvre un terminal :
sudo apt update
sudo apt install git python3-pip python3-venv bluez bluez-tools libbluetooth-dev
sudo systemctl enable --now bluetooth
Vérifie que ton dongle est vu :
bluetoothctl
[bluetooth]# show
[bluetooth]# power on
[bluetooth]# exit
Tu dois voir `Powered: yes`

*2. Récupère bitchat-tui*
git clone https://github.com/dexterous-tech/bitchat-tui
cd bitchat-tui
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
*3. Lancer*
Problème classique sur Mint : accès au BT. 2 solutions :

*Solution A : avec sudo, le plus simple*
sudo python bitchat_tui.py
*Solution B : sans sudo*
sudo usermod -aG bluetooth $USER
sudo setcap cap_net_raw,cap_net_admin+eip $(which python3)
Déconnecte/reconnecte ta session puis :
python bitchat_tui.py
*4. Utilisation rapide TUI*

Quand c'est lancé :
**Action**	**Commande**
Changer pseudo	`/nick MintUser`
Voir les gens à portée	`/peers`
Salon public	`/j #general`
MP chiffré	`@Pseudo salut`
Quitter	`q`
Portée : ∼10-30m en BLE. Les messages sautent de nœud en nœud.

*5. Si ça ne marche pas*
**Erreur Mint**	**Fix**
`No Bluetooth adapter found`	`sudo rfkill unblock bluetooth` puis `sudo hciconfig hci0 up`
`ModuleNotFoundError: bluetooth`	`pip install pybluez` dans le venv
Le TUI est buggé	Lance la version CLI : `python bitchat.py`
---

Il faut que les 2 aient bitchat lancé et le BT activé pour se voir.


[CODE](https://github.com/arnaudrco/CROUS-micro-python/blob/main/LORA)

* [LORA pur](https://github.com/arnaudrco/exemples/wiki/LORA)
* [MESHSTATIC](https://github.com/arnaudrco/exemples/wiki/LORA-pour-les-pros)  
* [RETICULUM](https://github.com/arnaudrco/exemples/wiki/LORA-reticulum) demandent des niveaux croissants de calcul ; j'ai testé des montages 
* [frugal](https://github.com/arnaudrco/exemples/wiki/LORA-frugal)  

Aller plus loin sur le site CROUS

* [programmation](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-programmable) 
* [sideband](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-Sideband)
* [stm32](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-STM32)
* [NRF52840](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-NRF52840)
* [SX1262](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-SX1262)
* [LCD12864](https://github.com/arnaudrco/CROUS-micro-python/wiki/Affichage-LCD12864)
* [LLCC68](https://github.com/arnaudrco/CROUS-micro-python/wiki/LORA-LLCC68)

