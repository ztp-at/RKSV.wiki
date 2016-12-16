Belegformate
============

Wie bereits erwähnt, werden fünf Belegformate von den RKSV-Tools
unterstützt. Diese werden unten genau beschrieben. Das Repository enthält
ein Skript mit dem Belege in verschiedene Formate konviertiert werden
können.

JSON Web Signature Format
-------------------------
Dieses Format wird im DEP verwendet.

Maschinenlesbarer Code
----------------------
TODO

OCR Zeichenkette
----------------
TODO

URL
---
TODO

CSV
---
TODO

Konvertierung
-------------
Das Skript `receipt.py` kann Belege von jedem der oben genannten Formate in
jedes andere konvertieren.

TODO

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
