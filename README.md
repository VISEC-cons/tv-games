# 📺 TV Games Hub

Interactieve apps en games voor op de TV (via laptop + HDMI) waarbij gasten op hun telefoon (iPhone & Android) meedoen via een QR-code — zonder eigen server of installatie.

## Apps & Games
- **🪩 Beat Bingo** (`beat-bingo/`): Speel met je eigen muziekkaarten of de ingebouwde TV Muziekbox solo tegen elkaar! Draai het kleurenrad op de TV, luister naar het nummer, geef als snelste op je telefoon antwoord (**⚡ Snelste wint!**) en streep strategisch jouw unieke 5×5 bingokaart vol.
- **🎆 WoordVuurwerk 2027** (`oud-en-nieuw/`): Interactief Oudjaarsavond-feestbord met grote aftelklok naar middernacht, live vuurwerkvisuals (inclusief vuurpijlen & proost-berichten vanaf telefoons) en elk half uur automatisch een pittig woord uit de Dikke Van Dale als meerkeuzequiz op je telefoon!
- **🎵 Jukebox Live** (`jukebox-live/`): Live verzoeknummers- & stembord voor feesten. Gasten droppen tot 3 verzoeknummers (met iTunes-zoekfunctie of vrije invoer) en hebben **1 actieve stem in totaal** om in te zetten op een nummer van iemand anders (intrekken of verplaatsen mag). Inclusief een **🏆 Gewonnen nummers**-lijst (met 1-klik kopiëren & afvinken en optionele automatische rondetimer) zodat de DJ periodiek alle winnaars in één keer aan de eigen afspeellijst kan toevoegen. Werkt direct cross-platform (iPhone ↔ Android ↔ Windows ↔ Mac) via Secure WebSockets (MQTT over `wss://`).

## Live zetten op GitHub Pages
1. Open **Settings → Pages** in deze repository.
2. Kies onder **Build and deployment** voor **Deploy from a branch** → Branch `main` → folder `/ (root)` → **Save**.
3. Open je live URL op je laptop via HDMI, zet op **Fullscreen** (`F`) en laat gasten de QR-code scannen!
