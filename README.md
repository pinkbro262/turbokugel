# Turbokugel

Browser-Arenaspiel: Autos mit Boost, Sprüngen und Flips gegen einen Riesenball. Prototyp 0.6.

**Spielen:** https://pinkbro262.github.io/turbokugel/

## Modi
- **Online: Spiel hosten / Mit Raumcode beitreten**: zu zweit über das Internet. Der Host bekommt einen fünfstelligen Code und schickt ihn dem Mitspieler.
- **2 Spieler am selben Rechner**: Splitscreen, zwei Controller oder Tastatur.
- **1 Spieler: Training**

## Steuerung (Controller)
RT/LT Gas/Bremse · Linker Stick lenken und in der Luft neigen · A springen (halten = höher, 2× Doppelsprung, mit Richtung Flip) · B Boost · X Drift · LB/RB Luftrolle · Y Ball-Kamera · Start Menü

Tastatur: WASD, Leertaste, Shift links, C. Zweiter lokaler Spieler: Pfeiltasten, Enter, Shift rechts, Punkt.

## Technik
- Eine Datei `index.html`, Three.js 0.160 vom CDN, eigene Physik (Arena als Signed-Distance-Field, fester 120-Hz-Takt).
- Online: WebRTC über PeerJS (öffentlicher Vermittlungsserver 0.peerjs.com). Der Host berechnet das Spiel, der Gast schickt seine Eingaben, der Host sendet 30× pro Sekunde den Zustand.
- Der Gast sagt sein eigenes Auto lokal voraus und gleicht es weich mit dem Host ab.
- Bekannte Grenze: In manchen Firmen- oder Heimnetzen kommt keine Direktverbindung zustande.

## Assets
- `assets/sunset-hdri.b64.txt` (EXR als Base64): HDRI „Sunset“ von [Poly Haven](https://polyhaven.com/hdris), CC0, verkleinert über [@pmndrs/assets](https://github.com/pmndrs/assets) (CC0).
- Himmel `belfast_sunset_puresky` und Foto-Texturen `metal_plate`, `blue_metal_plate`, `aerial_sand`, `concrete_panels`, `leather_white` von [Poly Haven](https://polyhaven.com) (CC0), zur Laufzeit von deren CDN geladen. Fällt das aus, nutzt das Spiel eigene Texturen.
- Alle anderen Texturen (Waben-Boden, Carbon, Reifenprofil, Leder, Sand, Netz, Beton, Publikum) werden im Browser prozedural erzeugt.
