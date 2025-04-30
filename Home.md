# Rover na daljinsko upravljanje

Ovaj projekt izrađen je kao projektni zadatak kolegija **Razvoj ugrađenih sustava** na **Tehničkom veleučilištu u Zagrebu**.

Ideja je izraditi robota na daljinsko upravljanje s prijenosom slike kao hobi maketu, a s vremenom ga razviti u robota za istraživanje nepristupačnih prostora.

Za konstrukciju i pogon robota korištena je platforma s gusjenicama.

U trenutnoj fazi razvoja, robotom se upravlja PlayStation 3 kontrolerom, no protokol komunikacije nije ograničen isključivo na funkcije tog kontrolera. U ovom slučaju, PlayStation 3 kontroler šalje podatke predajniku koji ih prima, prevodi u protokol razumljiv robotu te ih zatim odašilje robotu. Predajnik tako služi kao posrednik u komunikaciji i omogućuje bežični prijenos podataka.

Kao "mozak" robota koristi se **Arduino Nano**. On prima podatke od predajnika, upravlja motorima, očitava stanje baterije te komunicira s kamerom radi uključivanja/isključivanja svjetla i ulaska u "sleep" način rada.

Za funkciju kamere koristi se **ESP32-CAM** s **OV2640** senzorom. ESP32-CAM putem Wi-Fi mreže prenosi video zapis koji se može pregledavati u web pregledniku ili putem media playera koji podržava video streamove (npr. VLC ili mpv).

Korištena varijanta OV2640 senzora opremljena je lećama sa **120° FOV (Field of View)**, što osigurava širu percepciju prostora. Prednji dio robota lagano je vidljiv u kadru, čime se postiže bolji osjećaj dimenzija robota i njegovog odnosa s okolinom.

---

## Fotografija robota
![Robot-slika](https://github.com/user-attachments/assets/5e5f7a7a-c142-4b9a-95c3-88bc530a2e6c)

