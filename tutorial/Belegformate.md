Belegformate
============

Wie bereits erwähnt, werden fünf Belegformate von den RKSV-Tools
unterstützt. Diese werden unten genau beschrieben. Das Repository enthält
ein Skript mit dem Belege in verschiedene Formate konviertiert werden
können.

JSON Web Signature Format
-------------------------
Dieses Format wird im DEP verwendet. Der genaue Aufbau ist im [Detailfragen
Dokument][1] in den Prozessen 2.3, 3.1 und 3.2 beschrieben. Die Skripte
benutzen das Schlüsselwort `jws` für dieses Format.

Maschinenlesbarer Code
----------------------
Der maschinenlesbare Code wird in typischerweise als QR-Code auf Belegen
abgebildet. Der Aufbau wird in den [Detailfragen][1] in Prozess 4.1
erläuteret. Die Skripte verwenden das Schlüsselwort `qr` für dieses Format.

OCR Zeichenkette
----------------
Alternativ zu einem QR-Code kann auch eine OCR Zeichenkette auf einen Beleg
aufgedruckt werden. Der genaue Aufbau ist wiederum in den [Detailfragen][1]
in Prozess 4.3 beschrieben. Die Skripte verwenden das Schlüsselwort `ocr`
für dieses Format.

URL
---
Ist ein QR-Code oder eine OCR Zeichenkette zu lang um auf einer Rechnung
aufgedruckt zu werden, kann auch eine URL an der der Beleg als
"Maschinenlesbarer Code" verfügbar ist angegeben werden. Die URL muss einen
Hash von dem maschinenlesbaren Code enthalten, damit beim Abruf geprüft
werden kann, ob der hinterlegte Beleg und der Beleg, der an der Kassa
erstellt wurde, übereinstimmen. Der genaue Aufbau der Daten, die der Server
beim Aufruf einer URL liefern soll, sowie das Verfahren zur Erzeugung des
Hash-Werts, sind in den [Detailfragen][1] in Prozess 4.4. beschrieben. Die
Skripte verwenden das Schlüsselwort `url` für dieses Format.

Wird `url` als Eingabeformat verwendet, so muss eine gültige URL angegeben
werden, von der der passende Beleg heruntergeladen werden kann. Die Skripts
werden die URL nach einer Zeichenkette durchsuchen, die das richtige Format
für den Hash-Wert hat und die letzte passende Stelle gegen den berechneten
Hash, über den herundergeladenen Beleg, vergleichen. Alternativ kann der
Hash auch explizit über das Fragment-Element der URL angegeben werden.

Wird `url` als Ausgabeformat angegeben, wird lediglich der Hash-Wert für
die URL ausgegeben.

CSV
---
Das CSV Format wird zusätzlich zu den in der RKSV genannten Formaten
angeboten. Es ist identisch zum "Maschinenlesbaren Code", aber der erste
`_` wird entfernt und alle weiteren durch `;` ersetzt. Die Skripte
verwenden das Schlüsselwort `csv` für dieses Format.

QR-Codes lesen
--------------

Mit dem Skript `img_decode.py` können QR-Codes aus Bildern gelesen werden.
Die Datei [qr-receipt.png](trainingdata/receipts/qr-receipt.png) enthält
eine Rechnung im QR-Code Format.

Der Befehl

	./img_decode.py qr-receipt.png

findet und dekodiert den QR-Code und gibt den maschinenlesbaren Code aus:

	_R1-AT100_CASHBOX-DEMO-1_CASHBOX-DEMO-1-Receipt-ID-13_2016-03-17T13:33:14_19,30_34,21_140,19_137,13_43,93_rwOkdXOMDZ4=_f805565eae6c6028_SARdRhRYXRY=_rsz1dFNUwSw/mWg9Y2CwZlLxxR/skSaQSo5htLU3NtyNuHURVcCoXAW/5usiKFcCmYwhK9gqnPok/RDuW4Y4ew==

.

Webserver für URL-Belege
------------------------
Um den Umgang mit Belegen im URL Format zu erleichtern, beinhaltet das
Repository auch einen kleinen Webserver in `receipt_host.py`.

Als ersten Parameter benötigt dieses Skript das Format der Eingabedaten.
Unterstützt werden einzelne Belege im JWS Format, einer pro Zeile, was mit
dem `jws` Schlüssewort angegeben wird und das Einlesen eines ganzen DEP's,
welches mit `dep` gewählt wird.

Das Skript liest die Daten von der Standardeingabe, konvertiert die Belege
in das QR-Code Format, welches der Webserver auf Anfrage bereitstellen
soll und berechnet den jeweils dazugehörigen URL-Hash.

Nachdem `receipt_host.py` gestartet wurde, kann ein Beleg unter
`http://127.0.0.1:5000/<URL-Hash>` abgerufen werden.

Beispielsweise, kann der Webserver mit

	./receipt_host.py dep < dep.json

mit den Belegen in `dep.json` gestartet werden.

Konvertierung
-------------
Das Skript `receipt.py` kann Belege von jedem der oben genannten Formate in
jedes andere konvertieren. Der erste Parameter für das Skript ist das
Schlüsselwort (siehe oben) für das Eingabeformat, der zweite das für das
Ausgabeformat. Das Skript liest Belege, jeweils einen pro Zeile, von der
Standardeingabe ein und gibt die konvertierten Belege auf der
Standardausgabe aus.

Die Trainingsdaten enthalten Belege in verschiedenen Formaten. Für jedes
Format sind sowohl Belege aus offenen und aus geschlossenen Systemen
verfügbar. Falls später nicht anders erwähnt, werden diese Dateien im
gesamten Tutorial verwendet:

* [open.jws](trainingdata/receipts/open.jws),
  [closed.jws](trainingdata/receipts/closed.jws): Belege im JWS Format.
* [open.qr](trainingdata/receipts/open.qr),
  [closed.qr](trainingdata/receipts/closed.qr): Belege als
  "Maschinenlesbarer Code" bzw. im QR-Code Format.
* [open.ocr](trainingdata/receipts/open.ocr),
  [closed.ocr](trainingdata/receipts/closed.ocr): Belege im OCR Format.
* [open.url](trainingdata/receipts/open.url),
  [closed.url](trainingdata/receipts/closed.url): Belege im URL Format.
  Diese Dateien enthalten nicht nur die URL-Hashes, sondern eine
  vollständige URL, die mit dem oben beschriebenen `receipt_host.py` Skript
  kompatibel ist. Die dazugehörigen Belege für `receipt_host.py` können aus
  `open.jws` bzw. aus `closed.jws` gelesen werden.
* [open.csv](trainingdata/receipts/open.csv),
  [closed.csv](trainingdata/receipts/closed.csv): Belege im CSV Format.

Um beispielsweise Belege im QR-Code Format ins OCR Format zu konvertieren,
kann folgender Befehl benutzt werden:

	./receipt.py qr ocr < open.qr > open.ocr

Um Belege aus einem DEP zu konvertieren, kann `receipt.py` mit `convert.py`
kombiniert werden:

	./convert.py json2csv < dep.json | tail -n +2 | ./receipt.py csv qr

Dieser Befehl konvertiert zunächst das DEP ins CSV Format, entfernt danach
die Kopfzeile des CSV's und konvertiert zuletzt die einzelnen CSV Belege
ins QR-Code Format.

Kann ein Beleg nicht konvertiert werden (z.B. weil er in einem ungültigen
Format abgelegt wurde) terminiert `convert.py` mit einer Fehlermeldung. Die
restlichen Belege werden nicht mehr konvertiert.

Referenzen
----------

* [Festlegungen des BMF zu Detailfragen der
  Registrierkassensicherheitsverordnung (RKSV)][1]

[1]: https://github.com/a-sit-plus/at-registrierkassen-mustercode/releases/download/1.2-DOK/2016-09-05-Detailfragen-RKSV-V1.2.pdf "Festlegungen des BMF zu Detailfragen der Registrierkassensicherheitsverordnung (RKSV)"
