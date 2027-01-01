# Liederjahr

Musikquiz für die Familie mit der **eigenen Spotify-Playlist**. Zwei Spielarten:

- **Buzzer** (Standard): Ein Lied läuft für alle. Wer es weiss, schnappt sich das Mikrofon und sagt
  zuerst den Namen vom Lied. Der DJ tippt die Person an und prüft den Namen. Stimmt er, ordnet sie
  das Lied nach Jahr in ihre Reihe ein. Stimmt auch das, behält sie die Karte. Keine feste Reihenfolge.
- **Zeitleiste**: Reihum ordnet man das Lied zeitlich in die eigene Reihe ein. Richtig = Karte behalten.

Wer zuerst genug Karten hat (z. B. 8), gewinnt.

Die ganze App ist eine einzige Datei (`index.html`) und braucht keinen Server.

## Einrichtung (einmalig)

1. **Seite online stellen:** GitHub → Repository → *Settings* → *Pages* → Branch wählen → *Save*.
   Die Adresse lautet danach `https://<benutzer>.github.io/Musik/`.
2. **Spotify-App anlegen:** <https://developer.spotify.com/dashboard> → *Create app*.
   - *Redirect URI*: genau die Adresse aus Schritt 1 (die App zeigt sie beim ersten Öffnen an).
   - *APIs used*: Web API.
3. **Client ID** aus dem Dashboard kopieren und in der App einfügen.
4. *Mit Spotify verbinden* → Playlist wählen → Spieler eintragen → *Spiel starten*.

## Mit mehreren Handys spielen

- Ein Handy ist der **DJ**: Es ist mit Spotify verbunden, steuert die Musik und spielt selbst mit.
- Der DJ tippt auf **«Link für Mitspieler schicken»**. Mitspieler öffnen den Link (oder geben den
  Raum-Code ein), wählen ihren Namen und sehen nur ihre eigenen Karten. Wer das Mikrofon schnappt, wird
  am DJ-Handy angetippt und ordnet das Lied dann auf dem eigenen Handy ein (der DJ kann es auch übernehmen).
- Mitspieler brauchen **kein Spotify** und müssen nicht im Spotify-Dashboard eingetragen sein.
- Wer kein eigenes Handy hat, spielt über das DJ-Handy mit (der DJ tippt den Namen an).
- Die Handys verbinden sich direkt miteinander (WebRTC über die Bibliothek
  [PeerJS](https://peerjs.com), MIT-Lizenz, liegt als `peerjs.min.js` bei). Für den Verbindungsaufbau
  wird der öffentliche PeerJS-Vermittlungsserver genutzt. Das DJ-Handy muss Liederjahr geöffnet lassen.

## Selber ein Spiel leiten

- In der App auf **«Link an Familie schicken»** tippen – der Link enthält Client ID und Playlist.
- Jede Person, die selbst ein Spiel leitet, muss im Spotify-Dashboard unter *User Management*
  eingetragen sein (Spotify erlaubt dort nur wenige Personen) und braucht Spotify Premium.
- Die Playlist muss für diese Person sichtbar sein (öffentlich oder geteilt).

## Hinweise

- Die Musik läuft über die Spotify-App. Vor dem Spiel Spotify öffnen und das Handy umdrehen,
  damit niemand den Titel sieht.
- Spotify liefert manchmal das Jahr einer Neuauflage. Beim Aufdecken lässt sich das Jahr
  korrigieren; die Korrektur wird auf dem Gerät gespeichert.
- Spielstand und Anmeldung liegen nur im Browser des Geräts.
