# Upute za korištenje

1. Spojiti predajnik i robota prema [shemi](https://github.com/mglagolic-tvz/RUS-remote_controlled_rover/blob/main/sheme/Shema.pdf) u direktoriju (`/sheme`) u ovom repozitoriju.
2. Pomoću Arduino IDE-a snimiti kod iz repozitorija na razvojne pločice (Arduino UNO, Arduino Nano, ESP32-CAM).
3. Priključiti USB Bluetooth dongle na računalo i zabilježiti njegovu MAC adresu.
4. Povezati PlayStation 3 kontroler na računalo USB kablom te pomoću [SixAxisPairTool](https://sixaxispairtool.en.lo4d.com/windows) alata usnimiti mu ranije zabilježenu MAC adresu.
5. Na računalu ili mobilnom uređaju otvoriti web preglednik i pristupiti IP adresi ESP32-CAM-a za pregled slike (detaljnije o ovom koraku kasnije u tekstu).
6. Uključiti PlayStation 3 kontroler pritiskom na tipku PS.

**Napomene:**  
- Potrebne knjižnice i firmware opisani su u sekciji [Programska podrška](#programska-podrška).
- Za uspješan upload koda na ESP32-CAM potrebno je instalirati "esp32" (by Espressif Systems) iz Board Managera u Arduino IDE-u.

## Povezivanje računala/mobitela s ESP32-CAM modulom
U kodu za kameru koji se nalazi u repozitoriju (`kodovi/kamera/kamera.ino`) potrebno je izmijeniti varijable SSID i Password tako da odgovaraju Wi-Fi Access Point-u kojim raspolažemo. To može biti Wi-Fi kućna mreža ili HotSpot pametnog telefona. Nakon dodavanja SSID i Password parametara, potrebno je kod usnimiti u ESP32-CAM. Preporuča se ne mijenjati ništa osim SSID i Password parametara jer je kod dosta složen.
Nakon snimanja koda, dok je ESP32-CAM još povezan na računalo putem programatora, ESP32-CAM će u serijsku konzolu ispisati svoju IP adresu koju je dobio od DHCP servera. U praksi ta adresa se rijetko mijenja dokle god je ESP na istoj mreži, no treba imati na umu da se može promijeniti. Ako ne možemo dobiti ping od ESP-a, potrebno ga je isključiti iz robota, spojiti na programator i ponovno u serijskoj konzoli pročitati novu IP adresu.

**Napomena:** Da bi ESP ispisao svoju IP adresu i ispravno se pokrenuo, korištena Wi-Fi mreža **mora** biti dostupna.

Video prijenosu može se pristupiti na dva načina: 
- Navigiranjem na `<IP_adresa>` bez dodatnih parametara otvara se web sučelje ESP32-CAM modula u kojem se mogu mijenjati parametri kamere te gledati prijenos.
- Navigiranjem na `<IP_adresa>:81/stream` prikazuje se samo prijenos slike bez dodatnih opcija.

U slučaju prekida veze ili gašenja i paljenja robota, nije potrebno ponovo upisivati URL kamere; dovoljno je samo osvježiti web preglednik (stranicu).

## Kontrole PlayStation 3 kontrolera

| Gumb / Palica          | Funkcija                             |
|------------------------|--------------------------------------|
| Lijeva analogna palica | Upravljanje lijevom gusjenicom (naprijed/nazad) |
| Desna analogna palica  | Upravljanje desnom gusjenicom (naprijed/nazad) |
| Strelica gore          | Pojačavanje intenziteta svjetla kamere |
| Strelica dolje         | Smanjivanje intenziteta svjetla kamere |
| Gumb `R1`              | Mijenja funkciju desne palice da upravlja nosačem kamere    |
| Desna analogna palica + gumb `R1`          | Upravljanje nosačem kamere |

**NAPOMENA:** Nije moguće u isto vrijeme upravljati gusjenicama i usmjerenjem kamere.

## Razina napunjenosti baterije
Kada robot registrira da je razina baterije pala ispod 20% (<7.4V), signalizirat će to paljenjem LED-ice na predajniku.

## Ulazak u sleep mode
Ako se predajnik ili PlayStation kontroler isključe ili ako robot izgubi vezu s predajnikom, robot nakon isteka vremena od pola sekunde ulazi u sleep mode.  
Sleep mode je implementiran tako da robot gasi kameru (ESP32-CAM ulazi u deep sleep) te isključuje napajanje servo motorima i L293D motor driveru.  
Arduino i HC-12 ostaju budni radi osluškivanja novog signala i buđenja robota.  
Kako ESP32-CAM tijekom prijenosa slike i svaki servo motor samostalno troše više energije nego Arduino Nano i HC-12 zajedno, ovakav način štednje energije dovoljan je da robot ostane uključen nekoliko sati bez značajnog pada razine baterije.

Dugoročni plan je dodati još jedan sleep mode u kojem bi se ugasilo napajanje ESP-u i HC-12, a Arduino Nano bi ušao u sleep s Timer buđenjem nakon određenog vremena.  
Isključivanje regulatora napona za ESP i HC-12 hardverski je već omogućeno. Ovaj pristup teoretski bi omogućio robotu da "spava" danima, no smislen je samo ako robot mora dugo boraviti na nekoj lokaciji. Trenutno, za hobi model, ova funkcionalnost nije potrebna.
