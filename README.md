<h1 align="center">Rustify Monostar</h1>

<p align="center"><b>Ein Musikplayer mit Sternenhimmel und einer Katze auf dem Fortschrittsbalken.</b></p>

<p align="center"><img src="bilder/start.jpg" alt="Playlist mit Songtext daneben, dunkle Karten vor einem Sternenhimmel"></p>

Ein Designprojekt: Ich habe die Oberfläche eines Musikplayers in Rust umgebaut und um eigene Funktionen erweitert.

Dieses Repository zeigt nur, wie das Projekt aussieht. Es enthält kein Programm, keinen Code und keinen Download. Alle Songs und Namen auf den Bildern sind erfunden.

## Look 1: Monostar

| Bibliothek | Songtext neben der Seite |
|:---:|:---:|
| <img src="bilder/bibliothek.jpg" width="420" alt="Bibliothek mit Kacheln für Alben, Künstler und Playlists"> | <img src="bilder/songtexte.jpg" width="420" alt="Playlist, daneben ein angehefteter Songtext"> |
| **Farbthemen und Wetter** | **Farben aus dem Cover** |
| <img src="bilder/themen.jpg" width="420" alt="Zwei Farbthemen, Regen und Nordlichter"> | <img src="bilder/farben.jpg" width="420" alt="Violette Akzente passend zum Cover"> |
| **Statistik** | **Eigenes Hintergrundbild** |
| <img src="bilder/statistik.jpg" width="420" alt="Meistgehörte Songs der letzten 7 Tage"> | <img src="bilder/hintergrund.jpg" width="420" alt="Einstellungen vor einem eigenen Hintergrundbild"> |

Mehrere Songs auf einmal bearbeiten:

<img src="bilder/markieren.jpg" alt="Zwei markierte Songs und eine Leiste mit Aktionen">

Hase, Hund und Fuchs können die Katze ablösen. Sie sitzen, laufen und schlafen:

<img src="bilder/tiere.jpg" alt="Hase, Hund und Fuchs auf dem Fortschrittsbalken">

## Look 2: im Stil von Apple Music

<img src="bilder/apple-start.jpg" alt="Startseite mit großen Karten, zuletzt gehörten Alben und schwebendem Player">

| Album in der Farbe des Covers | Hell, mit Songtext |
|:---:|:---:|
| <img src="bilder/apple-album.jpg" width="420" alt="Albumseite, ganz in Violett wie das Cover"> | <img src="bilder/apple-hell.jpg" width="420" alt="Alben auf hellem Grund, rechts der Songtext"> |
| **Künstlerseite** | **Großer Player** |
| <img src="bilder/apple-kuenstler.jpg" width="420" alt="Künstlerseite mit großem Bild und beliebten Songs"> | <img src="bilder/apple-player.jpg" width="420" alt="Player im ganzen Fenster mit Cover und Songtext"> |

Breiten, Höhen und Ecken lassen sich mit Reglern einstellen:

<img src="bilder/apple-layout.jpg" alt="Einstellungen mit Zoom und Reglern für Seitenleiste, Cover und Player">

## Was ich hinzugefügt habe

**Aussehen**
- Sternenhimmel mit funkelnden Sternen und Sternschnuppen, der auf die Musik reagiert
- Wetter am Himmel: Schnee, Regen, Nebel oder Nordlichter, mit Regler für die Stärke
- Akzente und Himmel in der Farbe des aktuellen Covers, Stärke einstellbar
- Sechs Farbthemen: Midnight, Forest, Sunset, Lavender, Cherry und Ocean
- Eigenes Farbthema aus vier Farben, als Datei speicherbar
- Eigenes Hintergrundbild mit Reglern für Unschärfe und Transparenz
- Flache dunkle Karten, kleinere Ecken und besser lesbare Schrift
- Eine Katze auf dem Fortschrittsbalken, die zum Takt hüpft und zum Klick läuft, oder Hase, Hund und Fuchs

**Look im Stil von Apple Music**
- Wetter und Tiere auch in diesem Look
- Regler für Seitenleiste, Player, Songs und Cover
- Eigene Reihenfolge in der Seitenleiste
- Cover, die oben unter der Leiste weich auslaufen

**Player und Wiedergabe**
- Weiche Übergänge zwischen Songs, 2 bis 12 Sekunden
- Gleiche Lautstärke für leise und laute Songs
- Einen Teil eines Songs wiederholen, mit der Taste `A`
- Plus-Knopf, der den Song in eine Playlist legt
- Anzeige von Album und Quelle, beide anklickbar
- Höhe des Players durch Ziehen änderbar
- Songtexte, die neben der Seite offen bleiben
- Einstellbare Verzögerung für „Listen Along“ in Discord

**Playlists und Bibliothek**
- Mehrere Songs markieren und zusammen einreihen, verschieben oder entfernen
- Suche in jeder Playlist nach Titel, Künstler und Album
- Doppelte Songs finden
- Hinweis, in welchen Playlists ein Song schon ist
- Sterne und eine kurze Notiz für jeden Song
- Mixe in verschiedenen Versionen, zum Beispiel nach Genre
- 30 eigene Vorschläge aus dem, was man am meisten hört

**Statistik**
- Meistgehörte Songs und Künstler der letzten 7 Tage, 30 Tage oder insgesamt
- Hörzeit und Favoriten im Profil
- Einlesen des eigenen Hörverlaufs aus einer Datei

**Bedienung**
- Overlay mit Song, Cover oder Songtext über anderen Fenstern, 75 bis 200 % groß
- Tastenkürzel für „Gefällt mir“ und das Overlay
- Seitenleiste zum Sortieren und Ausblenden
- Einstellungen in neun Reitern
- Spielmodus (Windows): Effekte ruhen, solange ein Spiel den Bildschirm füllt
- Das Fenster merkt sich seine Größe

## Technik

Rust, mit CSS für Farben und Formen.

## Dank

- **Rustify** von Davidonchik und Mitwirkenden: der Player, auf dem dieses Projekt aufbaut (MIT-Lizenz). Die Grundlage ist nicht meine Arbeit, auch der Look im Stil von Apple Music stammt von dort. Ich habe ihn erweitert.
- **Monostar** von Tobko: Vorbild für Design und Farben
- **[oneko.js](https://github.com/adryd325/oneko.js)** von adryd: die Katze (MIT-Lizenz)

Dies ist ein inoffizielles Hobbyprojekt. Es gehört nicht zu Apple, zu keinem Musikdienst und zu keinem der genannten Projekte.
