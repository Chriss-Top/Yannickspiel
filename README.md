# Weihnachtsflieger

Ein Snake-ähnliches Browserspiel fürs Smartphone (iPhone und Android). Mit einem Laserpointer lenkst du ein
kleines Flugzeug durch den Winterhimmel und sammelst Fußbälle mit Weihnachtsmützen.

| Ball | Punkte | Wirkung |
|---|---|---|
| Klein | 10 | längere Flügel |
| Mittel | 20 | längerer Rumpf und längere Flügel |
| Groß | 50 | stärkerer Antrieb (schneller) |

Weiße Bälle sind der Standard. Selten taucht ein farbiger Ball auf, dessen Wirkung zusätzlich gilt und bis zum
Ende der Runde bleibt: Rot macht schneller, Lila färbt den Laser, Grün das Flugzeug, Blau vergrößert das Flugzeug.

- Finger ziehen bewegt den Laserpunkt, das Flugzeug fliegt hinterher.
- Schnell hintereinander gesammelte Bälle multiplizieren die Punkte (bis ×5).
- Lange Flügel sammeln Bälle auch im Vorbeifliegen ein.
- Das Spiel endet, wenn du in dein eigenes Flugzeug fliegst. Der Bildschirmrand ist ungefährlich.

## Starten

Online spielen: https://chriss-top.github.io/Yannickspiel/

Das Spiel steckt in `index.html`, ohne Installation oder Build. `manifest.json` und die Symbole sorgen dafür, dass
es vom Startbildschirm aus im Vollbild läuft.

Geschwindigkeit, Wachstum, Punkte und Ballgrößen stehen im Script unter „Spielwerte“.
