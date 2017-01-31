Erweiterte DEP-Prüfung
======================

Die Überprüfung von DEPs wurde bereits vereinfacht gezeigt. Es wurde stets nur
ein komplettes DEP von einer einzelnen Kassa geprüft. Die Prüfskripts
unterstützen jedoch zwei weitere Anwendungsfälle:
* Inkrementelle Prüfung eines, in mehreren Teilen verfügbaren, DEPs.
* Prüfung von DEPs aus einem Registrierkassenverbund.

Registrierkassenverbund
-----------------------

Im [Erlass zur Einzelaufzeichnungs-, Registrierkassen- und
Belegerteilungspflicht][1] vom 4. August 2016 wird der
Registrierkassenverbund definiert. Hierbei handelt es sich um einen
Zusammenschluss von Registrierkassen in einem geschlossenen Gesamtsystem.
Alle Kassen in einem Verbund verwenden den selben AES Schlüssel und die
selbe Kassen-ID. Allerdings müssen die Belegnummern der Kassen aus getrennten
Nummernkreisen sein. Der Startbeleg der ersten Kassa im Verbund wird, wie bei
gewöhnlichen Systemen, mit der Kassen-ID verkettet. Die Startbelege jeder
weiteren Kassa im Verbund werden mit dem Startbeleg der jeweils vorherigen
Kassa verkettet.

Mit den Prüfskripts können auch DEPs aus solchen Registrierkassenverbünden
geprüft werden. Konkret werden die korrekte Verkettung der Startbelege und
die Eindeutigkeit der Belegnummern überprüft.

Zustandsspeicher
----------------

Da, im Gegensatz zur Prüfung eines kompletten DEPs, hier mehrere Dateien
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
im Verbund fortgesetzt werden wenn neue Belege vorhanden sind und, weil die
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
Repository liegen. Der erste Teil des DEPs kann wie bei einfachen DEPs mit

	./verify.py json tdata/master_key_store.json tdata/dep-export0.json

geprüft werden.

Hierbei wird jedoch kein Zustandsspeicher angelegt und die Prüfung des
nächsten Abschnitts scheitert.

Wird der `state` Befehl an `verify.py` übergeben, so liest das Skript einen
Zustandsspeicher von der Standardeingabe und gibt, nach der Prüfung, den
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
benutzten Belegnummern. Mit der Befehlszeile

	./verify.py state | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export0.json \
	> tdata/state.json

wird der Zustand in `state.json` abgelegt.

Jetzt kann `dep-export1.json` erfolgreich geprüft werden. Hierfür muss der
`state continue` Befehl benutzt werden:

	./verify.py state continue json tdata/master_key_store.json tdata/dep-export1.json \
	< tdata/state.json

Das `continue` Schlüsselwort weist das `verify.py` Skript an, die Prüfung
bei der letzten Kassa im Verbund (in diesem Fall hat der Verbund nur eine
Kassa) fortzusetzen, anstatt eine neue anzulegen. Auch hier wird wieder ein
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

Sind, so wie in diesem Fall, alle Teile des DEPs vorhanden, muss der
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
`continue` Schlüsselwort verwendet werden darf.

Wie auch schon bei der einfachen DEP Prüfung, kann auch das INI Format für
den Key Store verwendet werden.

DEP Prüfung im Registrierkassenverbund
--------------------------------------

In den Trainingsdaten stehen die DEPs eines Registrierkassenverbunds mit
drei Kassen bereit:
* [dep-export0.json](trainingdata/deps/cluster/dep-export0.json)
* [dep-export1.json](trainingdata/deps/cluster/dep-export1.json)
* [dep-export2.json](trainingdata/deps/cluster/dep-export2.json)

Wird mit `verify.py` ein DEP mit dem `state` Schlüsselwort (und ohne
`continue`) geprüft, so wird eine neue Kassa im ausgegebenen
Zustandsspeicher angelegt. Die erste Kassa muss mit der Kassen-ID verkettet
sein. Jede weitere wird mit dem Startbeleg der vorherigen verkettet. Für
die DEP-Prüfung bedeutet das, dass das DEP einer Kassa im Verbund erst
geprüft werden kann, wenn der Startbeleg der vorherigen erfasst wurde (z.B.
durch Prüfung des DEPs).

Wiederum davon ausgehend, dass alle relevanten Trainingsdaten in `tdata`
liegen, können die drei DEPs des Verbunds wie folgt geprüft werden:

	./verify.py state | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export0.json | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export1.json | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export2.json

Der vom letzten `verify.py` Aufruf ausgegebene Zustandsspeicher sieht
folgendermaßen aus:

	{
	  "cashRegisters": [
	    {
	      "needRestoreReceipt": false, 
	      "lastTurnoverCounter": 1324168, 
	      "lastReceiptJWS": "eyJhbGciOiJFUzI1NiJ9.X1IxLUFUMF9DQVNIQk9YLURFTU8tMV9DQVNIQk9YLVZJUlQtMS1SZWNlaXB0LUlELTgxXzIwMTYtMDYtMDJUMTM6MTg6MjhfMCwwMF8wLDAwXzAsMDBfMCwwMF8wLDAwX3JXN0hod0U4eFVFPV9VOkFUVTEyMzQ1Njc4LUsxX2JPMDBDVjkxQlBzPQ.ltxSkpXA1KBZvYqv8I1G5TtyA0LaZEHQP9Evan9_LkHu3dDjkNtwThJ343tQ1NXc2QpdOkoCKVhtoYp3mD3Gig", 
	      "startReceiptJWS": "eyJhbGciOiJFUzI1NiJ9.X1IxLUFUMF9DQVNIQk9YLURFTU8tMV9DQVNIQk9YLVZJUlQtMS1SZWNlaXB0LUlELTFfMjAxNi0wMy0xMVQwMzo1NzowOF8wLDAwXzAsMDBfMCwwMF8wLDAwXzAsMDBfYkYyelo5OFlVdHM9X1U6QVRVMTIzNDU2NzgtSzFfY2c4aE5VNWlodG89.DV7gGTqPWplISakjBPiMQXw4mON0tPulOB8z_k_IWWUVac1HeAdXcljGhc48dsPEBzch8rtbNCxiHchmVyph7Q"
	    }, 
	    {
	      "needRestoreReceipt": false, 
	      "lastTurnoverCounter": 1245862, 
	      "lastReceiptJWS": "eyJhbGciOiJFUzI1NiJ9.X1IxLUFUMF9DQVNIQk9YLURFTU8tMV9DQVNIQk9YLVZJUlQtMi1SZWNlaXB0LUlELTgwXzIwMTYtMDYtMDFUMTI6MTc6MjdfMCwwMF8wLDAwXzAsMDBfMCwwMF8wLDAwX0tmU3dIS204YlhvPV9VOkFUVTEyMzQ1Njc4LUswX0Z2TTkwRkdTUk9NPQ.qi3x2C4z4n0Qd-iii61DE3FpCmH0agHMeeiLajlVXwJ_ybJJVp7fFClw1w--YRf189cF8oYFXJWM0Fxq51W98A", 
	      "startReceiptJWS": "eyJhbGciOiJFUzI1NiJ9.X1IxLUFUMF9DQVNIQk9YLURFTU8tMV9DQVNIQk9YLVZJUlQtMi1SZWNlaXB0LUlELTFfMjAxNi0wMy0xMVQwMzo1NzowOF8wLDAwXzAsMDBfMCwwMF8wLDAwXzAsMDBfMlpNS3YwVFNJL1U9X1U6QVRVMTIzNDU2NzgtSzBfMmxoOE9acEtsU1U9.PFqJ0igkdpWQLVFMBN7mQv-1oY66XHYVk1sDVX2kWjzVgtTTcX844UNWmwnu9aO4Daz81DNB4gMzBJUPXwEHzQ"
	    }, 
	    {
	      "needRestoreReceipt": false, 
	      "lastReceiptJWS": "eyJhbGciOiJFUzI1NiJ9.X1IxLUFUMF9DQVNIQk9YLURFTU8tMV9DQVNIQk9YLVZJUlQtMy1SZWNlaXB0LUlELTg1XzIwMTYtMDYtMDZUMTc6MjI6MzJfMCwwMF8wLDAwXzAsMDBfMCwwMF8wLDAwX1dVK0dndEY2aVl3PV9VOkFUVTEyMzQ1Njc4LUsxX0ZqYzBqaVBoeXBVPQ.CpZm3FJjt5oW9uGxsan-lVenlejHdU6R2F7QLPDXK17kA2-6YBsXw6emZMg6wY_7kzapFV5vcS3YFbaRYOJJ6w", 
	      "lastTurnoverCounter": 1290613, 
	      "startReceiptJWS": "eyJhbGciOiJFUzI1NiJ9.X1IxLUFUMF9DQVNIQk9YLURFTU8tMV9DQVNIQk9YLVZJUlQtMy1SZWNlaXB0LUlELTFfMjAxNi0wMy0xMVQwMzo1NzowOF8wLDAwXzAsMDBfMCwwMF8wLDAwXzAsMDBfSER5VXNJdDlRYWM9X1U6QVRVMTIzNDU2NzgtSzBfdFh5WVhtdlJVUHc9.DrX3OMpAYJ39aBhf-czHAVNQezhMjhSe9fbHVL6QjMncupFbKWI17rxkiPVUHbWkIn95nLIEqbCqldErBV9iww"
	    }
	  ], 
	  "usedReceiptIds": [
	    ...
	  ]
	}

Er enthält den letzten bekannten Zustand aller drei Kassen. Ohne den
Zustand, und insbesondere den Startbeleg, der vorherigen Kassa, kann keine
zusätzliche Kassa im Verbund geprüft werden. Beispielsweise wird der
folgende Befehl scheitern, da der Startbeleg der ersten Kassa `verify.py`
nicht bekannt ist:

	./verify.py json tdata/master_key_store.json tdata/dep-export1.json

Inkrementelle DEP Prüfung im Registrierkassenverbund
----------------------------------------------------

Die Trainingsdaten stellen folgende DEPs zur Verfügung:
* [dep-export0.json](trainingdata/deps/cluster_split/dep-export0.json)
* [dep-export1.json](trainingdata/deps/cluster_split/dep-export1.json)
* [dep-export2.json](trainingdata/deps/cluster_split/dep-export2.json)
* [dep-export3.json](trainingdata/deps/cluster_split/dep-export3.json)
* [dep-export4.json](trainingdata/deps/cluster_split/dep-export4.json)
* [dep-export5.json](trainingdata/deps/cluster_split/dep-export5.json)
* [dep-export6.json](trainingdata/deps/cluster_split/dep-export6.json)
* [dep-export7.json](trainingdata/deps/cluster_split/dep-export7.json)
* [dep-export8.json](trainingdata/deps/cluster_split/dep-export8.json)

Es handelt sich wiederum um einen Registrierkassenverbund mit drei Kassen.
Allerdings sind die DEPs der einzelnen Kassen in je drei Segmente
unterteilt. Die Dateien `dep-export0.json`, `dep-export1.json` und
`dep-export2.json` gehören zur ersten Kassa, `dep-export3.json`,
`dep-export4.json` und `dep-export5.json` zur zweiten und
`dep-export6.json`, `dep-export7.json` und `dep-export8.json` zur dritten.

Wie in den beiden vorherigen Abschnitten gelten folgende Einschränkungen
für die DEP Prüfung:
* Ein DEP Abschnitt einer Kassa kann erst geprüft werden, wenn alle
  vorherigen geprüft wurden.
* Eine neue Kassa im Verbund kann erst geprüft werden, wenn der Startbeleg
  der vorherigen bekannt ist.

Das Schlüsselwort `continue` setzt die Prüfung des DEPs der letzten
bekannten Kassa im Verbund fort. Damit können alle neun DEPs wie folgt
geprüft werden:

	./verify.py state | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export0.json | \
	./verify.py state continue json tdata/master_key_store.json tdata/dep-export1.json | \
	./verify.py state continue json tdata/master_key_store.json tdata/dep-export2.json | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export3.json | \
	./verify.py state continue json tdata/master_key_store.json tdata/dep-export4.json | \
	./verify.py state continue json tdata/master_key_store.json tdata/dep-export5.json | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export6.json | \
	./verify.py state continue json tdata/master_key_store.json tdata/dep-export7.json | \
	./verify.py state continue json tdata/master_key_store.json tdata/dep-export8.json

Hier wird allerdings davon ausgegangen, dass alle DEP Teile einer Kassa
vorhanden sind, bevor die nächste Kassa geprüft wird. Es ist aber auch
möglich, anstatt des `continue` Schlüsselworts den Index eines Kassenzustands
im Zustandsspeicher anzugeben, an dem die Prüfung fortgesetzt werden soll. So
kann man zuerst die ersten DEP Teile jeder Kassa prüfen, dann die zweiten und
zuletzt die dritten:

	./verify.py state | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export0.json | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export3.json | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export6.json | \
	./verify.py state 0 json tdata/master_key_store.json tdata/dep-export1.json | \
	./verify.py state 1 json tdata/master_key_store.json tdata/dep-export4.json | \
	./verify.py state 2 json tdata/master_key_store.json tdata/dep-export7.json | \
	./verify.py state 0 json tdata/master_key_store.json tdata/dep-export2.json | \
	./verify.py state 1 json tdata/master_key_store.json tdata/dep-export5.json | \
	./verify.py state 2 json tdata/master_key_store.json tdata/dep-export8.json

Es können auch zuerst die ersten zwei Kassen geprüft und später die dritte
hinzugefügt werden:

	./verify.py state | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export0.json | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export3.json | \
	./verify.py state 0 json tdata/master_key_store.json tdata/dep-export1.json | \
	./verify.py state 1 json tdata/master_key_store.json tdata/dep-export4.json | \
	./verify.py state 0 json tdata/master_key_store.json tdata/dep-export2.json | \
	./verify.py state 1 json tdata/master_key_store.json tdata/dep-export5.json | \
	./verify.py state json tdata/master_key_store.json tdata/dep-export6.json | \
	./verify.py state continue json tdata/master_key_store.json tdata/dep-export7.json | \
	./verify.py state continue json tdata/master_key_store.json tdata/dep-export8.json

Prinzipiell ist so jede beliebige Reihenfolge möglich, solange die oben
genannten Einschränkungen beachtet werden.

Referenzen
----------

* [Erlass zur Einzelaufzeichnungs-, Registrierkassen- und
  Belegerteilungspflicht][1]

[1]: https://findok.bmf.gv.at/findok?execution=e100000s1&dokumentId=4b9801d0-c0c1-4d0a-b3ef-60a20743732f "Erlass zur Einzelaufzeichnungs-, Registrierkassen- und Belegerteilungspflicht"
