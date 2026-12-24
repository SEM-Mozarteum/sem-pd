[https://forum.pdpatchrepo.info/topic/15940/pd-0-57-0-released](https://forum.pdpatchrepo.info/topic/15940/pd-0-57-0-released)

Pd 0.57-0 ist am 5. Oktober 2026 erschienen. Das sind die wichtigsten Neuerungen, sortiert danach, wie relevant sie für deine Arbeit sein dürften:

**Mehrkanal und Signale**
- Für die Arbeit mit Mehrkanal-Signalen, etwa bei oktophonen Setups, kommen drei neue Objekte hinzu: [snake~ sum], [snake~ pick] und [snake~ split]. Damit summierst du Kanäle zu Mono, wählst einzelne Kanäle aus oder teilst ein Mehrkanal-Signal in Mono-Ausgänge auf.<br>
[/Users/bornhoeft/Documents/code/github/sem-pd/14-Audio/11-multichannel.pd](/Users/bornhoeft/Documents/code/github/sem-pd/14-Audio/11-multichannel.pd)
- Das neue Objekt [siginfo~] gibt Abtastrate, Kanalzahl und ähnliche Werte aus.<br>
[/Users/bornhoeft/Documents/code/github/sem-pd/14-Audio/01-digital-audio.pd](/Users/bornhoeft/Documents/code/github/sem-pd/14-Audio/01-digital-audio.pd)<br>
[/Users/bornhoeft/Documents/code/github/sem-pd/15-Generators/01-waveforms.pd](/Users/bornhoeft/Documents/code/github/sem-pd/15-Generators/01-waveforms.pd)

- Endlich gibt es logische Operatoren auch für Signale, z. B. [==~] und [||~].

**Patchen und Nachrichten**
- Ein [receive] lässt sich jetzt auf ein variables Symbol setzen. Darauf haben viele lange gewartet.
- Neu sind auch die Listen-Objekte [list foreach], [list join] und [list unjoin].<br>
[/Users/bornhoeft/Documents/code/github/sem-pd/21-Sequencing/02-pathnames.pd]()
- Mit [clone] kannst du Kopien während der Laufzeit dynamisch anlegen.
- [float] kann Ganzzahlen aus Symbolen wie „preset45.txt“ herauslesen. Das ist praktisch für nummerierte Presets oder Dateien.
- Geschweifte Klammern `{` und `}` gehen nicht mehr verloren. Damit werden JSON-artige Daten in Nachrichtenboxen möglich.
- [oscparse] versteht jetzt auch den verbreiteten, aber nicht standardisierten Typ „double“.
- [pointer], [struct], [drawnumber] und verwandte Objekte haben zusätzliche Funktionen bekommen.

**Bedienung**
- Antoine Rousseau hat die Zoom-Funktion komplett neu gebaut.
- Du kannst Tastenkürzel jetzt selbst festlegen.
- Patch-Ausschnitte lassen sich auch zwischen verschiedenen Programmen ausschneiden, kopieren und einfügen.
- Neu ist eine Schaltfläche, die die MIDI-Geräteliste neu einliest. Das ist nützlich, wenn du z. B. deinen MIDImix erst nach dem Start einsteckst.

**Wichtig für den Umstieg auf dem Mac**
Pd speichert seine Einstellungen jetzt an einem neuen Ort: App-Kennung und Einstellungen liegen jetzt unter info.puredata. Die Release Notes sagen nicht, ob alte Einstellungen übernommen werden. Prüfe deshalb nach dem ersten Start von 0.57, ob deine Suchpfade, Startbibliotheken, Audio- und MIDI-Einstellungen und die Spracheinstellung noch stimmen. Trag sie notfalls neu ein.