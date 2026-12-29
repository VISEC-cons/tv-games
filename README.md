# 📺 TV Games Hub

Interactieve apps en games voor op de TV (via laptop + HDMI) waarbij gasten op hun telefoon (iPhone & Android) meedoen via een QR-code — zonder eigen server of installatie.

## Apps & Games
- **🪩 Beat Bingo** (`beat-bingo/`): Speel met je eigen muziekkaarten of de ingebouwde TV Muziekbox solo tegen elkaar! Draai het kleurenrad op de TV, luister naar het nummer, geef als snelste op je telefoon antwoord (**⚡ Snelste wint!**) en streep strategisch jouw unieke 5×5 bingokaart vol.
- **🎆 WoordVuurwerk 2027** (`oud-en-nieuw/`): Interactief Oudjaarsavond-feestbord met grote aftelklok naar middernacht, live vuurwerkvisuals (inclusief vuurpijlen & proost-berichten vanaf telefoons) en elk half uur automatisch een pittig woord uit de Dikke Van Dale als meerkeuzequiz op je telefoon! Werkt direct cross-platform (iPhone ↔ Android ↔ Windows ↔ Mac) via Secure WebSockets (MQTT over `wss://`).
- **🎵 Jukebox Live** (`jukebox-live/`): Live verzoeknummers- & stembord voor feesten. Gasten droppen tot 3 verzoeknummers (met iTunes-zoekfunctie of vrije invoer) en hebben **1 actieve stem in totaal** om in te zetten op een nummer van iemand anders (intrekken of verplaatsen mag). Inclusief een **🏆 Gewonnen nummers**-lijst (met 1-klik kopiëren & afvinken en optionele automatische rondetimer) zodat de DJ periodiek alle winnaars in één keer aan de eigen afspeellijst kan toevoegen. Werkt direct cross-platform (iPhone ↔ Android ↔ Windows ↔ Mac) via Secure WebSockets (MQTT over `wss://`).
- **🍷 De Gouden Slok** (`de-gouden-slok/`, tijdelijke proeverij-app): Interactieve blinde proeverij met **8 bekers tegelijk op de TV** — 4× hoog kwalitatief vs. 4× laag (🥂 Witte Wijn, 🍷 Rode Wijn, 🍺 Speciaalbier en 🍻 Bier). Deelnemers raden per beker op hun telefoon of het de goede of slechte is, geven een **indicatieve prijs (€)** mee én een smaakcijfer van **1,0 tot 5,0** (op tienden nauwkeurig). Met PIN-beveiligde mobiele Host Remote om de 8 bekers geheim in te stellen en één voor één te onthullen. Werkt direct cross-platform (iPhone ↔ Android ↔ Windows ↔ Mac) via Secure WebSockets (MQTT over `wss://`).
- **🔄 Feest-Carrousel** (`carrousel/`): TV-wisselmodus via laptop + HDMI die automatisch om de X minuten (instelbaar van 30 sec t/m 120 min, of aparte duur per scherm) wisselt tussen **🎵 Jukebox Live** en **🎆 WoordVuurwerk 2027**. Beide apps blijven op de achtergrond live draaien zodat mobiele QR-sessies niet verbreken. Met slimme voorrang voor nieuwe quizvragen en de 00:00 middernacht-finale, én een 1-klik knop naar **🪩 Beat Bingo** waarbij het automatisch wisselen pauzeert zodat het scherm rustig op Beat Bingo blijft staan.

## Live zetten op GitHub Pages
1. Open **Settings → Pages** in deze repository.
2. Kies onder **Build and deployment** voor **Deploy from a branch** → Branch `main` → folder `/ (root)` → **Save**.
3. Open je live URL op je laptop via HDMI, zet op **Fullscreen** (`F`) en laat gasten de QR-code scannen!
