# Planovi za budući razvoj

- Razvoj vlastitog kontrolera za poboljšano upravljanje.
- Za ESP32-CAM isprogramirati da sam pokušava obniviti vezu nakon što pukne signal.
- Koristiti kontrolni zbroj radi poboljšanja integriteta paketa za upravljanje robotom.
- Napuštanje Wi-Fi veze za prijenos slike radi korištenja kvalitetnije tehnologije.
- Korištenje boljih antena.
- Zamjena Arduino Nano s mikrokontrolerom s više pinova i perifernih opcija (trenutno su gotovo svi pinovi iskorišteni, a napredne periferne funkcije poput SPI-ja kolidiraju s PWM izlazom Timer-a 2 korištenim za upravljanje brzinom motora).
- Po potrebi zamijeniti HC-12 s NRF24L01+PA+LNA modulom (kad se oslobodi SPI) ili koristiti oba modula kombinirano.
- Upravljanje PWM frekvencijom radi smanjenja šuma iz DC motora.
- Ugradnja LCD ekrana na predajnik za ispis dijagnostičkih podataka i očitanje razine baterije.
- Implementacija sleep moda robota s periodičkim buđenjem.
