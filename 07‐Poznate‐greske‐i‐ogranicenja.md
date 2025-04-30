# Poznate greške i ograničenja

## 1. Problem s povezivanjem PS3 kontrolera
- Iako PlayStation 3 kontroler radi s računalom i mobilnim uređajem putem USB veze, može doći do problema s povezivanjem ako nije pravilno upisano MAC adresu u SixAxisPairTool.
- Ako kontroler nije uparen s računalo ili mobilno uređajem, potrebno je ponovno upariti kontroler pomoću SixAxisPairTool.

## 2. Ograničena funkcionalnost kamere
- Kamera na ESP32-CAM ima ograničenu kvalitetu slike, posebno u uvjetima slabog osvjetljenja.
- Nema mogućnosti za automatsko podešavanje svjetline i kontrasta, pa je potrebno ručno prilagoditi osvjetljenje okoline za optimalan prijenos slike.

## 3. Niska razina baterije
- Kada razina baterije padne ispod 20% (oko 7.4V), robot se signalizira LED diodom. To može uzrokovati smanjenje vremena rada, osobito ako robot koristi kameru i motore u isto vrijeme.
- Kako bi se produžilo vrijeme rada, preporučuje se korištenje kvalitetnijih baterija ili implementacija dodatnih sustava za napajanje.

## 4. Problem s vezom kamere
- Povremeno, kad se robot isključi i ponovo uključi, veza s kamerom može se izgubiti. U tom slučaju, potrebno je samo osvježiti web preglednik kako bi se ponovno povezali s kamerom putem IP adrese.
- Ovaj problem se javlja u slučajevima kada Wi-Fi signal nije stabilan ili ESP32-CAM izgubi vezu s mrežom.

## 5. Ograničenja u upravljanju gusjenicama i kamerom
- Ne može se istovremeno upravljati gusjenicama i usmjerenjem kamere. Ako je kontroler postavljen za upravljanje kamerom, gusjenice se neće moći pomaknuti, i obrnuto.
- Ovo ograničenje nastaje zbog raspodjele resursa i ograničenja u istovremenom upravljanju motorima i kamerom.

## 6. Niska preciznost servomotora
- Servomotori koji se koriste za pomicanje kamere mogu pokazivati manju preciznost u vrlo osjetljivim pozicijama.
- Ovaj problem može biti posljedica slabije kvalitete servomotora ili nesavršenosti u kodiranju za precizno upravljanje.

## 7. Ovisnost o stabilnom Wi-Fi signalu
- Za stabilan rad robota, Wi-Fi mreža mora biti stabilna i imati dobar signal u svim uvjetima. Ako dođe do prekida u Wi-Fi signalu, može doći do kašnjenja u prijenosu slike ili potpunog prekida veze.

## 8. Kompatibilnost s različitim uređajima
- I
