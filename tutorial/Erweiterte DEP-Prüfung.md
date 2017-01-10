Erweiterte DEP-Prüfung
======================

Im vorherigen Abschnitt wurde die Überprüfung von DEPs vereinfacht gezeigt.
Es wurde stets nur ein komplettes DEP von einer Kassa geprüft. Die
Prüfskripte unterstützen jedoch zwei weitere Anwendungsfälle:
* Inkrementelle Prüfung eines, in mehreren Teilen verfügbaren, DEP's.
* Prüfung von DEPs aus einem Registrierkassenverbund.

Registrierkassenverbund
-----------------------

TODO: Verordnung, Verkettung, eine ID, Nummernkreise etc.

Zustandsspeicher
----------------

Da im Gegensatz zur Prüfung eines kompletten DEP's hier mehrere Dateien
(eventuell auch in großen zeitlichen Abständen) geprüft werden müssen, muss
der Zustand zwischen einzelnen Prüfvorgängen gesichert werden.

Der Zustandsspeicher enthält den aktuellen Status aller DEPs in einem
Registrierkassenverbund. Der Einfachheit halber sind einzelne Kassen, die
nicht Teil eines Verbunds sind, als Verbund mit einer einzigen Kassa
abgebildet.

Konkret beinhaltet der Speicher eine Liste aller bereits verwendeten
Rechnungsnummern und eine Liste mit den letzten bekannten Zuständen aller
Kassen im Verbund. Die verwendeten Rechnungsnummern müssen gepeichert
werden, da jede im gesamten Verbund nur einmal verwendet werden darf. Für
jede Kassa wird folgendes abgelegt:
* der Startbeleg der Kassa,
* der letzte bereits geprüfte Beleg der Kassa,
* der letzte bekannte Wert des Umsatzzählers, und
* ob der nächste Beleg ein Nullbeleg sein muss.

Mithilfe dieser Informationen, kann die Prüfung des DEPs einer der Kassen
im Verbund fortgesetzt werdeni, wenn neue Belege vorhanden sind und, weil die
Startbelege gespeichert werden, das DEP einer neuen Kassa im Verbund
geprüft werden.

Der Zustandsspeicher wird im JSON Format abgelegt und kann mit dem
`verification_state.py` Skript eingesehen und manipuliert werden.

Inkrementelle DEP Prüfung
-------------------------

In den Trainingsdaten steht ein DEP eines offenen Systems, welches in drei
Teile geteilt wurde, zur Verfügung:
* [dep-export0.json](trainingdata/deps/open_split/dep-export0.json)
* [dep-export1.json](trainingdata/deps/open_split/dep-export1.json)
* [dep-export2.json](trainingdata/deps/open_split/dep-export2.json)

Weiters steht auch das DEP eines geschlossenen Systems in dieser Form
bereit:
* [dep-export0.json](trainingdata/deps/closed_split/dep-export0.json)
* [dep-export1.json](trainingdata/deps/closed_split/dep-export1.json)
* [dep-export2.json](trainingdata/deps/closed_split/dep-export2.json)

Wie zuvor gehen wir davon aus, dass alle Dateien im Unterordner `tdata` im
Repository liegen. Der erste Teil des DEP's kann wie bei einfachen DEPs mit

	./verify.py json tdata/master_key_store.json tdata/dep-export0.json

geprüft werden.

Hierbei wird jedoch kein Zustandsspeicher angelegt und die Prüfung des
nächsten Abschnitts scheitert.

Wird der `state` Befehl an `verify.py` übergeben, so liest das Skript einen
Zustandsspeicher von der Standardeingabe und gibt nach der Prüfung den
aktualisierten Zustandsspeicher auf der Standardeingabe aus.

Mit

	./verify.py state

wird ein leerer Zustandsspeicher der Form

	{ 
	  "cashRegisters": [],
	  "usedReceiptIds": []
	}

ausgegeben. Wird das erste DEP mit

	./verify.py state | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export0.json

geprüft, so wird folgender Zustandsspeicher ausgegeben:

	{ 
	  "cashRegisters": [
	    { 
	      "needRestoreReceipt": false,
	      "lastReceiptJWS": "eyJhbGciOiJFUzI1NiJ9.X1IxLUFUNzdfQ0FTSEJPWC1ERU1PLTFfQ0FTSEJPWC1ERU1PLTEtUmVjZWlwdC1JRC0xOV8yMDE2LTAzLTI5VDIyOjE1OjI2Xy0zMSwxNl83NywzNF8xODIsODBfMzgsMjFfNTEsMzNfVTFSUF85OTBhODNmMzFiOWE3OWY5X0ZpcnRaR2YyRDNzPQ.U2ljaGVyaGVpdHNlaW5yaWNodHVuZyBhdXNnZWZhbGxlbg",
	      "lastTurnoverCounter": 273484,
	      "startReceiptJWS": "eyJhbGciOiJFUzI1NiJ9.X1IxLUFUNzdfQ0FTSEJPWC1ERU1PLTFfQ0FTSEJPWC1ERU1PLTEtUmVjZWlwdC1JRC0xXzIwMTYtMDMtMTFUMDM6NTc6MDhfMCwwMF8wLDAwXzAsMDBfMCwwMF8wLDAwXzRyMWlJZFpHZUFRPV84YmZlODFkMWVhODVhNmUwX2NnOGhOVTVpaHRvPQ.zTA9EXoZz3X9UP61E-ChiehIQCmM09CJQUDDzXDbrdvVm7ASSvG-wwQESrAOTdL7oYrBhk4ZwkRCfpdXGW7Kng"
	    }
	  ],
	  "usedReceiptIds": [
	    "CASHBOX-DEMO-1-Receipt-ID-11",
	    "CASHBOX-DEMO-1-Receipt-ID-10",
	    "CASHBOX-DEMO-1-Receipt-ID-13",
	    "CASHBOX-DEMO-1-Receipt-ID-12",
	    "CASHBOX-DEMO-1-Receipt-ID-15",
	    "CASHBOX-DEMO-1-Receipt-ID-14",
	    "CASHBOX-DEMO-1-Receipt-ID-17",
	    "CASHBOX-DEMO-1-Receipt-ID-16",
	    "CASHBOX-DEMO-1-Receipt-ID-19",
	    "CASHBOX-DEMO-1-Receipt-ID-18",
	    "CASHBOX-DEMO-1-Receipt-ID-5",
	    "CASHBOX-DEMO-1-Receipt-ID-4",
	    "CASHBOX-DEMO-1-Receipt-ID-7",
	    "CASHBOX-DEMO-1-Receipt-ID-6",
	    "CASHBOX-DEMO-1-Receipt-ID-1",
	    "CASHBOX-DEMO-1-Receipt-ID-3",
	    "CASHBOX-DEMO-1-Receipt-ID-2",
	    "CASHBOX-DEMO-1-Receipt-ID-9",
	    "CASHBOX-DEMO-1-Receipt-ID-8"
	  ]
	}

Er enthält der letzten bekannten Zustand der geprüften Kassa und alle
benutzen Belegnummern. Mit der Befehlszeile

	./verify.py state | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export0.json \
	> tdata/state.json

wird der Zustand in `state.json` abgelegt.

Jetzt kann `dep-export1.json` erfolgreich geprüft werden. Hierfür muss der
`state continue` Befehl benutzt werden:

	./verify.py state continue json tdata/master_key_store.json tdata/dep-export1.json \
	< tdata/state.json

Das `continue` Keyword weist das `verify.py` Skript an die Prüfung bei der
letzten Kassa im Verbund (in diesem Fall hat der Verbund nur eine Kassa)
fortzusetzen, anstatt eine neue anzulegen. Auch hier wird wieder ein
Zustandsspeicher ausgegeben:

	{
	  "cashRegisters": [
	    {
	      "needRestoreReceipt": false, 
	      "lastTurnoverCounter": 970560, 
	      "lastReceiptJWS": "eyJhbGciOiJFUzI1NiJ9.X1IxLUFUNzdfQ0FTSEJPWC1ERU1PLTFfQ0FTSEJPWC1ERU1PLTEtUmVjZWlwdC1JRC02OV8yMDE2LTA1LTIxVDAxOjA2OjE2XzAsMDBfMCwwMF8wLDAwXzAsMDBfMCwwMF9zcGlGZk5zaU5mYz1fYTA0ODVhMWZiMjIwMTVlMV9rQVdPWWE5cHFXcz0.R_mHvOGEq-oqbp2iZgKXCCfOqVuOdNtpaZLqTohGHoYC_9lBBXnuGkgza_B8_gb4DIrYDr_i7Yefukg3UFHk-Q", 
	      "startReceiptJWS": "eyJhbGciOiJFUzI1NiJ9.X1IxLUFUNzdfQ0FTSEJPWC1ERU1PLTFfQ0FTSEJPWC1ERU1PLTEtUmVjZWlwdC1JRC0xXzIwMTYtMDMtMTFUMDM6NTc6MDhfMCwwMF8wLDAwXzAsMDBfMCwwMF8wLDAwXzRyMWlJZFpHZUFRPV84YmZlODFkMWVhODVhNmUwX2NnOGhOVTVpaHRvPQ.zTA9EXoZz3X9UP61E-ChiehIQCmM09CJQUDDzXDbrdvVm7ASSvG-wwQESrAOTdL7oYrBhk4ZwkRCfpdXGW7Kng"
	    }
	  ], 
	  "usedReceiptIds": [
	    ...
	  ]
	}

Sind, so wie in diesem Fall, alle Teile des DEP's vorhanden, muss der
Zustand nicht, wie oben, in einer Datei zwischengelagert werden, sondern
kann mittels Pipes zwischen den Aufrufen von `verify.py` durchgereicht
werden:

	./verify.py state | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export0.json | \
	./verify.py state continue json tdata/master_key_store.json tdata/dep-export1.json | \
	./verify.py state continue json tdata/master_key_store.json tdata/dep-export2.json \
	> tdata/state.json

Der finale Zustand in `state.json` kann bei der Prüfung des nächsten DEP
Abschnitts (sobald vorhanden) verwendet werden. Zu beachten ist, dass bei
der Prüfung des ersten DEP Teils, der den Startbeleg enthält, nicht das
`continue` Keyword verwendet werden darf.

Wie auch schon bei der einfachen DEP Prüfung, kann auch das INI Format für
den Key Store verwendet werden.

DEP Prüfung im Registrierkassenverbund
--------------------------------------

TODO

Inkrementelle DEP Prüfung im Registrierkassenverbund
----------------------------------------------------

TODO
