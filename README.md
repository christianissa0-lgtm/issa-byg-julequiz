# ISSA BYG julequiz

En julequiz til julefrokosten. Værten åbner siden på storskærmen og trykker "Start quiz som vært".
Deltagerne scanner QR-koden, skriver deres navn og svarer fra telefonen. Der er intet login.

Telefonerne forbindes gennem en gratis offentlig MQTT-server (HiveMQ, med test.mosquitto.org som reserve).
Spørgsmålene står øverst i scriptet i `index.html` (`QUESTIONS`).
