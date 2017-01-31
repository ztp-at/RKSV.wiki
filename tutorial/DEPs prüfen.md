DEPs prüfen
===========

Wie bereits erwähnt, müssen zur Überprüfung eines DEPs zuerst die
verwendeten Zertifikate bzw. Public Keys in einem Key Store gesammelt
werden. Soll die Entwicklung des Umsatzzählers ebenfalls geprüft werden,
muss auch der AES Key bereitstehen.

Danach, kann die Überprüfung mit dem `verify.py` Skript erfolgen.

DEPs ohne Signaturzertifikat
----------------------------

Die Dateien [open_full.json](trainingdata/deps/open_full.json) und
[closed_full.json](trainingdata/deps/closed_full.json) enthalten jeweils
ein DEP für ein offenes bzw. geschlossenes System. Hierbei werden die
Felder `Signaturzertifikat` und `Zertifizierungsstellen` nicht verwendet
und alle Belege unabhängig vom verwendeten Zertifikat bzw. Public Key in
einer Belege-Gruppe zusammengefasst.

Der verwendete AES Schlüssel findet sich in
[base64AESKey.txt](trainingdata/keymat/base64AESKey.txt).

Das offene System verwendet folgende Zertifikate:
* [cert_1.crt](trainingdata/keymat/cert_1.crt)
* [cert_2.crt](trainingdata/keymat/cert_2.crt)
* [cert_3.crt](trainingdata/keymat/cert_3.crt)

Davon ausgehend, dass alle Dateien in den Unterordner `tdata` im
Hauptverzeichnis des Repositories gespeichert wurden, kann der Key Store
`open_store.ini` mit den folgenden Befehlen erzeugt und mit den
Zertifikaten befüllt werden:

	./key_store.py tdata/open_store.ini create
	./key_store.py tdata/open_store.ini add tdata/cert_1.crt
	./key_store.py tdata/open_store.ini add tdata/cert_2.crt
	./key_store.py tdata/open_store.ini add tdata/cert_3.crt

Die enthaltenen Zertifikate können mit

	./key_store.py tdata/open_store.ini list

angezeigt werden:

	8bfe81d1ea85a6e0
	990a83f31b9a79f9
	a0485a1fb22015e1

Nun kann das DEP in `open_full.json` mit dem Kommando

	./verify.py keyStore tdata/open_store_ini tdata/open_full.json tdata/base64AESKey.txt

geprüft werden. Da das DEP (hoffentlich) korrekt ist, gibt das `verify.py`
Skript `Verification successful.` aus. Wenn die Überprüfung aus irgendeinem
Grund scheitert, gibt das Skript eine Fehlermeldung aus, die anzeigt was
das Problem ist und bei welchem Beleg es auftritt.

Das geschlossene System verwendet folgende Public Keys:
* [cert_1.pub](trainingdata/keymat/cert_1.pub) mit ID `U:ATU12345678-K0`.
* [cert_2.pub](trainingdata/keymat/cert_2.pub) mit ID `U:ATU12345678-K1`.
* [cert_3.pub](trainingdata/keymat/cert_3.pub) mit ID `U:ATU12345678-K2`.

Analog zum offenen System, können diese wie folgt im Key Store
`closed_store.ini` abgelegt werden:

	./key_store.py tdata/closed_store.ini create
	./key_store.py tdata/closed_store.ini add tdata/cert_1.pub U:ATU12345678-K0
	./key_store.py tdata/closed_store.ini add tdata/cert_2.pub U:ATU12345678-K1
	./key_store.py tdata/closed_store.ini add tdata/cert_3.pub U:ATU12345678-K2

Da in einem geschlossenen System Public Keys verwendet werden, müssen diese
mit einer ID unter der sie gesucht werden können abgelegt werden. Bei
Zertifikaten wird hingegen automatisch die Seriennummer verwendet.

Das Anzeigen der Inhalte des neuen Key Stores funktioniert wie schon beim
offenen System mit

	./key_store.py tdata/closed_store.ini list

	U:ATU12345678-K0
	U:ATU12345678-K1
	U:ATU12345678-K2

Das DEP in `closed_full.json` kann nun mit

	./verify.py keyStore tdata/closed_store.ini tdata/closed_full.json

geprüft werden. Wie schon zuvor sollten keine Fehler auftreten. Bei obigem
Befehl wurde das AES Key nicht übergeben. Das `verify.py` Skript überprüft
daher nicht den Umsatzzähler.

DEPs mit Signaturzertifikat
---------------------------

Auch die Dateien
[open_full_with_certs.json](trainingdata/deps/open_full_with_certs.json)
und
[closed_full_with_certs.json](trainingdata/deps/closed_full_with_certs.json)
enthalten jeweils ein DEP für ein offenes bzw. geschlossenes System.
Allerdings werden in `open_full_with_certs.json` die Felder
`Signaturzertifikat` und `Zertifizierungsstellen` verwendet. Das DEP in
`closed_full_with_certs.json` verwendet nur das Feld `Signaturzertifikat`.
Belege werden nach dem verwendeten Zertifikat zusammengefasst, wobei die
Reihenfolge der Belege trotzdem erhalten bleibt.

Es wird der gleiche AES Key wie im vorherigen Abschnitt verwendet.

Im offenen System ist immer das jeweils letzte Zertifikat in
`Zertifizierungsstellen` das selbe Zertifikat das schon in `open_full.json`
verwendet wurde. Das `verify.py` Skript erwartet, dass zumindest eines der
Zertifikate aus dieser Kette im Key Store vorhanden ist. Daher kann auch
für dieses DEP der vorhin erstellte Key Store `open_store.ini` verwendet
werden.

Um sowohl Zertifikate als auch den AES Key in einer Datei zu speichern,
kann das JSON Key Store Format verwendet werden. Der vorhandene
`open_store.ini` Key Store kann mit

	./key_store.py tdata/open_store.ini toJson tdata/base64AESKey.txt > tdata/open_store.json

mit `base64AESKey.txt` kombiniert und in `open_store.json` abgelegt werden.

Jetzt kann das `open_full_with_certs.json` einfach mit

	./verify.py json tdata/open_store.json tdata/open_full_with_certs.json

geprüft werden. Da beim JSON Key Store auch der AES Key enthalten ist, wird
auch der Umsatzzähler geprüft.

Bei geschlossenen Systemen wird, falls `Signaturzertifikat` verwendet wird,
ein Zertifikat, das mit dem, dem gegebenen Public Key zugehörigen, Private
Key signiert wurde, verwendet. Das Feld `Zertifizierungsstellen` bleibt
leer. Die Zertifikate in `closed_full_with_certs.json` stimmen nicht mit
jenen aus `open_store.ini` überein.

Um die verwendeten Zertifikate in einem Key Store zu speichern, müssen sie
zuerst mit

	./cert_extract.py tdata/crts < tdata/closed_full_with_certs.json

aus dem DEP extrahiert werden. Die Zertifikate werden in `tdata/crts` unter
`<Seriennummer>.crt` abgespeichert.

Jetzt können die Zertifikate wie folgt zu einem neuen Key Store hinzugefügt
werden:

	./key_store.py tdata/closed_store_certs.ini create
	./key_store.py tdata/closed_store_certs.ini add tdata/crts/9c9dbd904f1940fda8fa6dffe4dd73b6.crt
	./key_store.py tdata/closed_store_certs.ini add tdata/crts/9d90dc681a8148c28c33ff2dc156bd47.crt
	./key_store.py tdata/closed_store_certs.ini add tdata/crts/fbde1d4f9de4b409a4132236dac3f5a.crt

Mit

	./verify.py keyStore tdata/closed_store_certs.ini tdata/closed_full_with_certs.json tdata/base64AESKey.txt

kann nun auch das DEP in `closed_full_with_certs.json` geprüft werden.
