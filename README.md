# Liederjahr

Musikquiz für die Familie mit der **eigenen Spotify-Playlist**. Zwei Spielarten:

- **Buzzer** (Standard): Ein Lied läuft für alle. Wer es weiss, schnappt sich das Mikrofon und sagt
  die Lösung. Nach dem Aufdecken wird angetippt, wer richtig lag. Keine feste Reihenfolge.
- **Zeitleiste**: Reihum ordnet man das Lied zeitlich in die eigene Reihe ein. Richtig = Karte behalten.

Wer zuerst genug Punkte bzw. Karten hat, gewinnt.

Die ganze App ist eine einzige Datei (`index.html`) und braucht keinen Server.

## Einrichtung (einmalig)

1. **Seite online stellen:** GitHub → Repository → *Settings* → *Pages* → Branch wählen → *Save*.
   Die Adresse lautet danach `https://<benutzer>.github.io/Musik/`.
2. **Spotify-App anlegen:** <https://developer.spotify.com/dashboard> → *Create app*.
   - *Redirect URI*: genau die Adresse aus Schritt 1 (die App zeigt sie beim ersten Öffnen an).
   - *APIs used*: Web API.
3. **Client ID** aus dem Dashboard kopieren und in der App einfügen.
4. *Mit Spotify verbinden* → Playlist wählen → Spieler eintragen → *Spiel starten*.

## Mit der Familie teilen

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
