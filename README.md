# Volleyball Online 3D

Volleyball in 3D mit Third-Person-Kamera, direkt im Browser – wahlweise **Beach (2 gegen 2)** am Strand oder **Halle (6 gegen 6)** in der Arena.
Bis zu zwölf Spieler spielen online mit einem Raumcode, lokal mit geteiltem Bildschirm oder gegen den Computer.
Gespielt wird nach den offiziellen Regeln der jeweiligen Spielform. Ein Tutorial bringt dir alles Schritt für Schritt bei.

**Jetzt spielen:** https://fastshiftj.github.io/volleyball-online-3d/

## Tutorial

Im Startmenü startet **Tutorial** ein geführtes Training am Strand mit einem Trainer:

1. Laufen
2. Springen
3. Annahme
4. Schlagen
5. Schmetterball
6. Zielen
7. Block
8. Aufschlag

Jede Übung zählt deine Treffer und sagt dir bei einem Fehlversuch, was du besser machen kannst. Danach erklären Regelkarten Punkte und Sätze, die drei Berührungen, Netz und Antennen, Aufschlag und Aus sowie die Unterschiede zwischen Halle und Beach. Du kannst jede Übung überspringen oder das Tutorial jederzeit beenden.

## Spielen

1. Seite öffnen und einen Namen eingeben.
2. **Raum erstellen**. Du bekommst einen Code mit 5 Zeichen, z. B. `K7QPA`.
3. Freunde öffnen dieselbe Seite, geben den Code ein und klicken auf **Beitreten**.
4. In der Lobby setzt sich jeder auf einen Platz in Team Rot oder Team Türkis. Freie Plätze spielt der Computer.
5. Der Host wählt die Spielform – **Beach · 2 gegen 2** oder **Halle · 6 gegen 6** – und die Satzzahl (1 Satz, Best of 3, in der Halle auch Best of 5) und startet das Spiel.

**Lokal spielen** geht ohne Internetverbindung zu anderen: allein gegen den Computer oder zu zweit an einer Tastatur mit geteiltem Bildschirm.

## Steuerung

| Aktion | Spieler 1 | Spieler 2 (lokal) |
| --- | --- | --- |
| Laufen | `W` `A` `S` `D` (`W` = Richtung Netz) | Pfeiltasten |
| Springen | `Leertaste` | `Shift rechts` oder `0` |
| Schlagen | `F` oder Mausklick | `Enter` |
| Auszeit | `T` | `P` |

- **Online** kannst du beide Tastenbelegungen nutzen.
- **Auf dem Handy** gibt es einen Joystick und Tasten für Sprung und Schlag.
- **Ohne Schlagtaste** spielst du den Ball automatisch: Annahme zum Mitspieler, Zuspiel ans Netz, dritter Ball übers Netz.
- **Mit Schlagtaste** schmetterst du in der Luft oder spielst am Boden einen harten Ball. Halte dabei `W`/`S` für lang oder kurz und `A`/`D` für links oder rechts.
- **Landepunkt:** Der weiße Ring auf dem Boden zeigt, wo der Ball landen wird.

## Regeln im Spiel

### Für beide Spielformen

- **Punkte:** Jeder Ballwechsel gibt einen Punkt (Rally-Point). Wer den Punkt gewinnt, schlägt auf.
- **Berührungen:** Höchstens drei pro Team. Niemand darf den Ball zweimal hintereinander spielen (Doppelberührung), außer nach einem Block.
- **Netz:**
  - Netzberührung ist ein Fehler.
  - Der Ball muss über dem Netz und zwischen den Antennen hinüber.
  - Niemand darf in die gegnerische Hälfte.
- **Aufschlag:**
  - Er muss aus der Aufschlagzone hinter der Grundlinie kommen, sonst ist es ein Fußfehler.
  - Er muss innerhalb von 8 Sekunden kommen.
  - Das eigene Team darf den Aufschlag nicht berühren, und blocken darf man ihn nicht.
- **Aus:** Die Linien gehören zum Feld. Bei einem Ball im Aus bekommt das Team den Punkt, das ihn nicht zuletzt berührt hat.
- **Aufschlagwechsel:** Gewinnt ein Team den Aufschlag zurück, schlägt der nächste Spieler auf.

### Halle · 6 gegen 6

| | |
| --- | --- |
| Feld | 18 × 9 m, Hallenboden |
| Satz | bis 25, Entscheidungssatz bis 15, je 2 Punkte Vorsprung |
| Rotation | Beim Aufschlagwechsel rücken alle eine Position im Uhrzeigersinn weiter |
| Vorderspieler | Nur die drei Vorderspieler dürfen blocken und vorn über Netzhöhe angreifen |
| Block | zählt nicht als Teamberührung |
| Auszeiten | 2 pro Team und Satz, je 30 Sekunden |
| Seitenwechsel | nach jedem Satz und im Entscheidungssatz bei 8 Punkten |

### Beach · 2 gegen 2

| | |
| --- | --- |
| Feld | 16 × 8 m, Sand, keine Mittellinie |
| Satz | bis 21, 3. Satz bis 15, je 2 Punkte Vorsprung; höchstens Best of 3 |
| Block | zählt als erste Teamberührung; der Blocker darf direkt noch einmal spielen |
| Auszeiten | 1 pro Team und Satz, je 30 Sekunden |
| Seitenwechsel | alle 7 Punkte, im 3. Satz alle 5 Punkte |

## So funktioniert der Online-Modus

- **Kein eigener Server:** Das Spiel braucht keinen eigenen Server. Die Browser verbinden sich mit [PeerJS](https://peerjs.com/) direkt miteinander (WebRTC).
- **Vermittlung:** Für den ersten Kontakt nutzt PeerJS seinen kostenlosen öffentlichen Vermittlungsserver.
- **Raumcode:** Er ist die Adresse des Hosts.
- **Host:** Der Browser des Hosts berechnet das Spiel und schickt den Spielstand etwa 30-mal pro Sekunde an alle Mitspieler. Die Mitspieler schicken nur ihre Tasten.

**Grenzen:**
- Der Tab des Hosts muss offen und sichtbar bleiben. Im Hintergrund drosselt der Browser das Spiel.
- In manchen Firmen-, Schul- oder Mobilfunknetzen blockiert eine Firewall direkte WebRTC-Verbindungen. Dann klappt das Beitreten nicht. Ein eigener TURN-Server würde helfen, ist aber nicht eingebaut.
- Fällt der öffentliche PeerJS-Server aus, funktioniert nur der lokale Modus.

## Lokal starten

Die Seite ist reines HTML ohne Build-Schritt. Die Bibliotheken liegen im Ordner `vendor/`. Starte einen beliebigen Webserver im Projektordner:

```bash
python3 -m http.server 8000
```

Danach öffnest du http://localhost:8000.

## GitHub Pages

Die Seite wird direkt aus dem Branch `main` veröffentlicht (Settings → Pages → „Deploy from a branch“, Ordner `/`).

## Dateien

| Datei | Inhalt |
| --- | --- |
| `index.html` | Das ganze Spiel: Regeln und Physik für Beach und Halle, Computergegner, Tutorial, 3D-Grafik (Arena und Strand), Lobby und Netzwerk |
| `vendor/three.min.js` | [three.js](https://threejs.org/) r128 für die 3D-Grafik |
| `vendor/peerjs.min.js` | [PeerJS](https://peerjs.com/) 1.5.4 für die Online-Räume |
| `vendor/LICENSES.txt` | MIT-Lizenzen der beiden Bibliotheken |
