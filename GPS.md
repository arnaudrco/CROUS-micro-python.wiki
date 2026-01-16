8 dépôts github : [exemples-de-montages](https://github.com/arnaudrco/exemples/wiki) [festisol](https://github.com/arnaudUrco/festisol/wiki) [CROUS-micro-python](https://github.com/arnaudrco/CROUS-micro-python/wiki) [piano](https://github.com/arnaudrco/piano-pour-adulte-debutant/wiki) [visio](https://github.com/arnaudrco/visio/wiki) anumby [jouets](https://github.com/anumby-source/jouets/wiki) [developpement-voiture](https://github.com/anumby-source/developpement-voiture/wiki) [raspberry-pico](https://github.com/anumby-source/raspberry-pico/wiki) Blog ateliers numériques [Repair Café d'Orsay](https://www.repaircafe-orsay.org/category/blog/)

# [Flipper](https://github.com/arnaudrco/exemples/wiki/Banc-de-test-Flipper#antenne-gps)

un clone de Flipper peut être utilisé : Bruce est le plus pratique

<img width="733" height="713" alt="image" src="https://github.com/user-attachments/assets/b5f536f5-9a98-4ec4-9d7e-ab073f4cd17c" />

le GPS 6M est branché sur RX et TX ; lorsque plusieurs satellites sont accrochés la LED rouge clignotte

<img width="501" height="402" alt="image" src="https://github.com/user-attachments/assets/62bfc6c2-dadb-4c5e-9de3-5fda2dc72466" />


# [Banc-de-test](https://github.com/arnaudrco/exemples/wiki/Banc-de-test)

# [Capteurs](https://github.com/arnaudrco/exemples/wiki/Capteurs)

Les pannes sont souvent mystérieuses ; pour accéder à de multiples capteurs je propose des réalisations simples sans soudure pour les tester indépendamment 

<img width="763" height="342" alt="image" src="https://github.com/user-attachments/assets/433fa94b-a4fb-47fe-abe8-db30ac6871e6" />

void loop()
{
  while (gpsSerial.available() > 0)
  {
    if (gps.encode(gpsSerial.read()))
    {
      if (gps.location.isValid())
      {
        // Affichage des données de localisation
        Serial.print("Latitude : ");
        Serial.println(gps.location.lat(), 6);
        Serial.print("Longitude : ");
        Serial.println(gps.location.lng(), 6);
        Serial.print("Altitude : ");
        Serial.println(gps.altitude.meters());
        Serial.print("Date : ");
        Serial.print(gps.date.day());
        Serial.print("/");
        Serial.print(gps.date.month());
        Serial.print("/");
        Serial.println(gps.date.year());
        Serial.print("Heure : ");
        Serial.print(gps.time.hour());
        Serial.print(":");
        Serial.print(gps.time.minute());
        Serial.print(":");
        Serial.print(gps.time.second());
        Serial.println(" UTC");
      }
    }
  }
}

https://www.raspberryme.com/module-gps-esp32-neo-m8n-enregistreur-et-affichage-sur-google-earth/

## interface micropython

<img width="242" height="302" alt="image" src="https://github.com/user-attachments/assets/8a202a33-db73-4303-8feb-7d890190a952" />

https://randomnerdtutorials.com/raspberry-pi-pico-neo-m8n-gps-micropython/

import machine
from time import sleep

gps_serial = machine.UART(1, baudrate=9600, tx=4, rx=5)

while True:
    if gps_serial.any():
        line = gps_serial.readline()  # Read a complete line from the UART
        if line:
            line = line.decode('utf-8')
            print(line.strip())
    sleep(0.5)

<img width="731" height="430" alt="image" src="https://github.com/user-attachments/assets/4901193c-c576-4d39-9c36-bc81b65360f4" />

