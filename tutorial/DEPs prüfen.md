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
ein DEP für ein offenes bzw. geschlossenes System.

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

	./verify.py keyStore tdata/closed_store_ini tdata/closed_full.json

geprüft werden. Wie schon zuvor sollten keine Fehler auftreten. Bei obigem
Befehl wurde das AES Key nicht übergeben. Das `verify.py` Skript überprüft
daher nicht den Umsatzzähler.

DEPs mit Signaturzertifikat
---------------------------

TODO: assemble ks for open/closed full DEP with certs
TODO: verify

TODO: use JSON and INI
