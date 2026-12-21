# ISSA BYG julequiz

Julequizzen er lukket efter julefrokosten 2026. Forsiden viser nu kun "Julequizzen er lukket".

## Hvor er quizzen?

Hele quizzen fra 2026 (spørgsmål, logo, live-svar og 3D-200-kronesedlen) ligger uændret på grenen
**`arkiv/julequiz-2026`** i dette repository.

## Sådan genaktiveres den til næste jul

1. Læg quizzen tilbage på `main`: åbn en pull request fra `arkiv/julequiz-2026` til `main` og flet den,
   eller kopiér `index.html` fra arkivgrenen over på `main`.
2. Tjek at GitHub Pages er slået til: Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. Åbn https://christianissa0-lgtm.github.io/issa-byg-julequiz/ på storskærmen og tryk "Start quiz som vært".

Spørgsmålene står i `QUESTIONS` øverst i scriptet i `index.html`. Præmien står i `PRIZE`.
Telefonerne forbindes gennem en gratis offentlig MQTT-server (HiveMQ, med test.mosquitto.org som reserve), så
test med et par telefoner, inden quizzen bruges igen.
