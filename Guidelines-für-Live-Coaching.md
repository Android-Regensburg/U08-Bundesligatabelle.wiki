*Diese Karte dient als Vorlage für die Abläufpläne/Notizen/Guides für die Coaching-Sitzungen zu den einzelnen Übungsaufgaben*

# Material zur Aufgabe

- [Übungsaufgabe Handout](https://github.com/Android-Regensburg/U08-Bundesligatabelle)
- [Starterpaket](https://github.com/Android-Regensburg/U08-Bundesligatabelle/tree/starter)
- [Lösungsvorschlag](https://github.com/Android-Regensburg/U08-Bundesligatabelle/tree/solution)

**Geplante Dauer der einzelnen Sitzungen (pro Lerngruppe): `20-25 Minuten`**

# Ziele

- Verständnis für den grundlegenden Aufbau einer Http-Kommunikation
- Verständnis für Aufbau und Verwendung des Datenaustauschformat JSON

# Vorbereitung und Ablauf

## Vorbereitung

- Eigenen Rechner für Sitzung vorbereiten: *Android Studio* und ggf. auch Emulator starten, ILIAS-Kurs im Browser aufrufen, Foliensatz und Handout öffnen
- Projekt mit eigener Lösung oder Lösungsvorschlag öffnen
- Eigenen Rechner *anonymisieren*: *Notifications* abstellen, andere Browser-Tabs und Programme schließen, Skype, etc. abstellen, Desktop-Wallpaper ändern (?), Desktop aufräumen (?)
- Setup testen: Kamera und Mikrofon ausprobieren

## Ablauf

### Vor Beginn

- min. 10 Minuten vor Beginn der eigenen Übungen in allen Lerngruppen posten: *Hallo. Wir beginnen um 13:37 Uhr mit unserem Video-Chat. Den Anruf starte ich. Startet vorher schon mal Android-Studio und öffnet eure Lösung zur aktuellen Aufgabe. Bis gleich!*
- Video-Anruf (*Jitsi*) ca. 5 Minuten vor Beginn im RocketChat starten

### Intro (~ `5 Minuten`)

- Kurze Begrüßungsrunde (`1 Minute`)
- Ziele der Sitzung vorstellen (`1 Minute`)
- Hintergründe und Ziele der Aufgabe motivieren (ca. `2 Minuten`)

- Auf Lösungsvorschlag verweisen und fragen ob, jemand seine Lösung präsentierten möchte (Screen-Sharing verwenden)

### Eigene oder studentische Lösung besprechen (~ `20 Minuten`) 

**Eigene oder studentische Lösung besprechen und dabei eine klare Reihenfolge einhalten.** Auch wenn Studierende ihre Lösung vorstellen, moderieren wir dieses Vorgehen und bitten sie, der Gruppe bestimmte Bereiche der App vorzustellen. Sollten wir unsere eigene Lösung vorstellen müssen, gehen wir ähnlich vor und weisen stets auf den aktuellen Aufgabenteil hin, dessen Umsetzung aktuell vorgestellt wird. Stellen Studierende Ihren Code vor, passen wir uns anderen Modus an und kommentieren unbedingt die präsentierte Lösung.

- Aufbau der Anwendung (`2 Minuten`)
- Grundlegender Aufbau der Runnable-Klasse `TableDownloadTask` (Anfrage an den Server -> Verarbeitung der Serverantwort -> Kommunikation der Ergebnisse an Activity via Listener; Was findet nebenläufig und was im UIThread statt) (`2 Minuten`)
- Aufbau der Serveranfrage (`fetchOnlineData()`) (`5 Minuten`)
- Verarbeitung des JSONString in statischer Methode von `TableJSONDataParser` (inkl. kurzer Blick auf Aufbau von `TableItem`) (`5 Minuten`)
- Verwendung des Tasks in `TableActivity` (Ausführen des Tasks im Zuge von `onCreate`, Verarbeitung der Ergebnisse in Interfacemethode `onDownloadFinished`) (`2 Minuten`)
- Darstellung der Tabelle (Item-Layout, Einfügen der ListView-Kopfzeile in `TableActivity` und vervollständigte `getView(...)` in der Adapterklasse) (`4 Minuten`)

### Ende ( `soweit noch Zeit übrig`)

- Nach Problemen fragen und diese besprechen
- Am Ende: Auf nächste Vorlesung und Übung hinweisen, Termin für nächstes Coaching nennen und Anmerken, dass auch außerhalb der Videokonferenzen im Chat Fragen gestellt und über die Inhalte diskutiert werden kann. **Zusammenarbeit in der Lerngruppe anregen.**



