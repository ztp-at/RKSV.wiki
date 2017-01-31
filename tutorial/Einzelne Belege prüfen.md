Einzelne Belege prüfen
======================

Wie schon bei der DEP-Prüfung, muss zur Prüfung einzelner Belege das
entsprechende Schlüsselmaterial in einem Key Store verfügbar sein. Hierbei
ist zu beachten, dass, im Gegensatz zur DEP-Prüfung, keine Zertifikatsketten
existieren. Ein Beleg enthält nur die Seriennummer bzw. Key-ID des
Zertifikats bzw. Public Keys, mit dem er signiert wurde. Der Key Store muss
folglich die entsprechenden Zertifikate bzw. Public Keys direkt enthalten.

Einzelne Belege können mit dem `verify_receipt.py` Skript überprüft werden.
Dieses übernimmt zwei Parameter. Der erste ist das Schlüsselwort für das
gewünschte Eingabeformat, so wie es in
[Belegformate](https://github.com/prentner/RKSV/wiki/Belegformate)
definiert wurde. Der zweite Parameter ist der Name der Datei, die den Key
Store enthält. Dieses Skript akzeptiert nur Key Stores im INI Format.

Der Einfachheit halber, wird in diesem Abschnitt der
[master_key_store.ini](trainingdata/keymat/master_key_store.ini) Key Store
verwendet. Wir gehen wiederum davon aus, dass die Dateien mit den Belegen
(jeweils einer pro Zeile) im Unterordner `tdata` des Repositories liegen.

Um beispielsweise eine Liste von QR-Code Belegen zu prüfen, kann folgender
Befehl verwendet werden:

	./verify_receipt.py qr tdata/master_key_store.ini < tdata/closed.qr

Mit den konkreten Trainingsdaten, gibt `verify_receipt.py` folgendes aus:

	Zeile   5: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-6": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile   7: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-8": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile   9: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-10": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  14: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-15": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  15: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-16": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  16: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-17": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  17: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-18": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  18: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-19": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  19: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-20": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  23: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-24": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  24: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-25": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  25: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-26": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  26: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-27": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  30: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-31": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  31: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-32": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  38: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-39": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  45: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-46": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  52: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-53": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  57: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-58": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  61: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-62": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  67: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-68": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  70: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-71": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  75: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-76": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	Zeile  79: Bei Rechnung "CASHBOX-DEMO-1-Receipt-ID-80": Sicherheitseinrichtung ausgefallen. Das ist wahrscheinlich in Ordnung.
	57 von 81 Rechnungen wurden erfolgreich überprüft.

Einige Belege konnten nicht erfolgreich geprüft werden, da sie keine
gültige Signatur haben. In diesem Fall ist die Sicherheitseinrichtung beim
Erstellen der Belege ausgefallen. Im Kontext eines DEPs ist ein solcher
Ausfall erlaubt. Da aber einzelne Belege und kein DEP geprüft werden, kann
nicht sichergestellt werden, ob diese Belege auch ohne gültige Signatur
erlaubt sind.

Werden URL Belege geprüft, so müssen vollständige URLs, die den
entsprechenden URL-Hash enthalten, angegeben werden. Das Skript prüft in
diesem Fall auch, ob der heruntergeladene Beleg zu dem URL-Hash passt. Wie
der URL-Hash in der URL eingebettet sein muss wird in
[Belegformate](https://github.com/prentner/RKSV/wiki/Belegformate)
beschrieben.
