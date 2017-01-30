DEPs ansehen
============

Um DEPs einfacher inspizieren zu können wird das `convert.py` Skript
bereitgestellt. Damit kann ein JSON DEP in eine einfache CSV Datei
konvertiert werden. Hierbei gehen allerdings sämtliche Informationen aus
den Feldern `Signaturzertifikat` und `Zertifizierungstellen` verloren. Auch
die Einteilung in Gruppen wird nicht übernommen, lediglich die einzelnen
Belege werden konvertiert.

Der Befehl

	./convert.py json2csv < dep.json > dep.csv

konvertiert das DEP in `dep.json` in eine CSV Datei. Mit

	./convert.py csv2json < dep.csv > dep.json

kann der Prozess rückgängig gemacht werden.

Das exakte Format der CSV Belege wird in
[Belegformate](https://github.com/prentner/RKSV/wiki/Belegformate)
beschrieben.
