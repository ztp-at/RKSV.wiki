Schlüsselverwaltung
===================

Um Belege oder DEPs zu prüfen ist Schlüsselmaterial erforderlich. Im
Gegensatz zu den Tools im FinanzOnline, haben die Skripts hier keinen Zugriff
auf die dort registrierten Signaturerstellungseinheiten und Kassendaten.

Konkret wird zur Verifikation eines einzelnen Belegs, je nachdem ob es sich
um ein offenes oder ein geschlossenes System handelt, entweder jenes
Zertifikat oder jener Public Key benötigt, mit dem der Beleg signiert
wurde. Die Seriennummer bzw. Key-ID muss mit jener im jeweiligen Beleg
übereinstimmen.

Bei der Prüfung eines kompletten DEPs gibt es zwei Fälle:
* Werden die Felder `Signaturzertifikat` und `Zertifizierungsstellen`
  verwendet, so müssen alle Belege in einer Beleg-Gruppe mit dem Zertifikat
  in `Signaturzertifikat` signiert sein und dieses Zertifikat, oder eines
  aus `Zertifizierungsstellen`, muss den Prüfskripts bekannt sein.
* Werden die Felder nicht verwendet, so müssen alle Zertifikate bzw. Public
  Keys, die zur Signierung von Belegen benutzt wurden, den Prüfskripts
  bekannt sein und die Seriennummern bzw. Key-IDs müssen mit jenen in den
  jeweiligen Belegen übereinstimmen.

Soll die Entwicklung des Umsatzzählers ebenfalls überprüft werden, so muss
auch der AES Key, den die Kassa zur Verschlüsselung verwendet, bekannt sein.

AES Keys
--------

Der AES Key muss Base64 encodiert in einer eigenen Datei bereitgestellt
werden.

Der in den Trainingsdaten für dieses Tutorial verwendete AES Key liegt in
[base64AESKey.txt](trainingdata/keymat/base64AESKey.txt). Sofern nicht
anders angegeben, wird in den folgenden Beispielen immer diese Datei
verwendet.

Key Stores
----------

Key Stores beinhalten die Zertifikate und Public Keys, die zur Prüfung von
Belegen und DEPs notwendig sind.

Key Stores können mit dem `key_store.py` Skript erzeugt und verwaltet
werden. In diesem Fall sind sie einfache Key-Value Stores. Für Zertifikate
wird die jeweilige Seriennummer als Key verwendet, für Public Keys die
Key-ID. Das `key_store.py` Skript speichert Key Stores als einfache INI
Dateien. Zur Kompatibilität mit dem [A-SIT Plus Prüfwerkzeug][1] können
diese aber auch von dem und in das dort verwendete JSON Format konvertiert
werden.

In den Trainingsdaten für dieses Tutorial werden Key Stores, die die
benutzten Zertifikate und Public Keys enthalten, bereitgestellt:
* [master_key_store.ini](trainingdata/keymat/master_key_store.ini): Dieser
  Store ist im INI Format abgelegt und enthält nur die Zertifikate und
  Public Keys.
* [master_key_store.json](trainingdata/keymat/master_key_store.json):
  Dieser Store ist im A-SIT Plus JSON Format abgelegt und enthält auch den
  AES Key aus [base64AESKey.txt](trainingdata/keymat/base64AESKey.txt).

Sofern nicht anders angegeben, wird in den folgenden Beispielen eine dieser
beiden Dateien als Key Store verwendet.

Referenzen
----------

* [A-SIT Plus GmbH Registrierkassen Demo und Verifikationstool][1]

[1]: https://github.com/a-sit-plus/at-registrierkassen-mustercode "A-SIT Plus GmbH Registrierkassen Demo und Verifikationstool"
