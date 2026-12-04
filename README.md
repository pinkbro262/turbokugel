# Turbokugel

Browser-Arenaspiel: Autos mit Boost, Sprüngen und Flips gegen einen Riesenball. Prototyp 0.7.

**Spielen:** https://pinkbro262.github.io/turbokugel/

## Modi
- **Online: Spiel hosten / Mit Raumcode beitreten**: zu zweit über das Internet. Der Host bekommt einen fünfstelligen Code und schickt ihn dem Mitspieler.
- **2 Spieler am selben Rechner**: Splitscreen, zwei Controller oder Tastatur.
- **1 Spieler: Training**

## Steuerung
Standardbelegung (Controller): RT/LT Gas/Rückwärts · Linker Stick lenken und in der Luft neigen · A springen (halten = höher, 2× Doppelsprung, mit Richtung Flip) · B Boost · X Drift, in der Luft freie Luftrolle · LB/RB Luftrolle · Y Ball-Kamera · Rechter Stick umschauen · Steuerkreuz Schnellchat · Start Menü

Tastatur: WASD, Leertaste, Shift links, X, Q/E, C, Schnellchat 1–4. Zweiter lokaler Spieler: Pfeiltasten, Enter, Shift rechts, Strg rechts, Punkt, Schnellchat 7–0.

**Einstellungen** (Hauptmenü oder Pause), für jeden Spieler einzeln und im Browser gespeichert:
- Controller- und Tastaturbelegung frei änderbar
- Stick-Deadzone, Flip-Deadzone, Lenk- und Luft-Empfindlichkeit, Nickachse umkehren, Vibration, Ball-Kamera umschalten oder halten
- Kamera: Sichtfeld, Abstand, Höhe, Winkel, Steifigkeit, Schwenk- und Übergangs-Tempo, Kamera-Wackeln
- Lautstärke: Gesamt, Effekte, Motor, Publikum

**Schnellchat:** erst eine Richtung für die Kategorie (Info, Lob, Reaktion, Entschuldigung), dann eine Richtung für die Nachricht. Online sieht der Mitspieler die Nachricht.

## Technik
- Eine Datei `index.html`, Three.js 0.160 vom CDN, eigene Physik (Arena als Signed-Distance-Field, fester 120-Hz-Takt).
- Online: WebRTC über PeerJS (öffentlicher Vermittlungsserver 0.peerjs.com). Der Host berechnet das Spiel, der Gast schickt seine Eingaben, der Host sendet 60× pro Sekunde den Zustand über einen eigenen, unzuverlässigen Datenkanal (keine Staus durch verlorene Pakete). Der Gast rechnet nach jedem Zustand alle Schritte seit dem Stand des Hosts neu (Rollback), auch den Ball: eigene Ballberührungen wirken sofort.
- Der Gast sagt sein eigenes Auto lokal voraus und gleicht es weich mit dem Host ab.
- Alle Sounds werden live mit der WebAudio-API erzeugt (keine Audiodateien).
- Bekannte Grenze: In manchen Firmen- oder Heimnetzen kommt keine Direktverbindung zustande.

## Assets
- `assets/sunset-hdri.b64.txt` (EXR als Base64): HDRI „Sunset“ von [Poly Haven](https://polyhaven.com/hdris), CC0, verkleinert über [@pmndrs/assets](https://github.com/pmndrs/assets) (CC0).
- Himmel `the_sky_is_on_fire` und Foto-Texturen `metal_plate`, `blue_metal_plate`, `aerial_sand`, `concrete_panels`, `leather_white` von [Poly Haven](https://polyhaven.com) (CC0), zur Laufzeit von deren CDN geladen. Fällt das aus, nutzt das Spiel eigene Texturen.
- Alle anderen Texturen (Waben-Boden, Carbon, Reifenprofil, Leder, Sand, Netz, Beton, Publikum) werden im Browser prozedural erzeugt.
