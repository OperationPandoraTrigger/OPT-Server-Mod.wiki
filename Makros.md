# Assertions
Für eine detaillierte Beschreibung, was es mit dem Konzept der `Assertions` auf sich hat, siehe https://de.wikipedia.org/wiki/Assertion_(Informatik).
Kurz gesagt, lassen sich damit einige Checks in den Code einbauen, die einen Fehler loggen, wenn sie fehlschlagen. DIes kann dabei helfen die Ursache für irgendwelche Bugs zu finden oder überhaupt frühzeitig zu erkennen, dass etwas nicht so läuft, wie es sollte.

Aktuell existieren einige `ASSERT_IS_XYZ`-Makros, die überprüfen, ob eine übergebene Variable vom Datentyp XYZ ist. Wenn ja, dann passiert nichts weiter und wenn nein, dann wird ein entsprechender Fehler geloggt.

**Wichtig:** Alle Assertions werden nur dann ausgeführt, wenn das `ISDEV`-Makro definiert wurde. Das heißt, dass die Assertions nur in der Entwicklerversion (Dev-Version) der Mod ausgeführt werden.
Andernfalls können sie aber trotzdem im Code stehen. Sie werden durch den Preprocessor aber durch einen leeren String ersetzt.

| Makro-Name | Argumente | Beschreibung | Besonderheiten |
|----|----|----|----|
| ASSERT_IS_TYPE |  |  |  |
| ASSERT_IS_ARRAY |  |  |  |
| ASSERT_IS_BOOL |  |  |  |
| ASSERT_IS_CODE |  |  |  |
| ASSERT_IS_CONFIG |  |  |  |
| ASSERT_IS_CONTROL |  |  |  |
| ASSERT_IS_DISPLAY |  |  |  |
| ASSERT_IS_GROUP |  |  |  |
| ASSERT_IS_OBJECT |  |  |  |
| ASSERT_IS_SCALAR |  |  |  |
| ASSERT_IS_NUMBER |  |  |  |
| ASSERT_IS_SCRIPT |  |  |  |
| ASSERT_IS_SIDE |  |  |  |
| ASSERT_IS_STRING |  |  |  |
| ASSERT_IS_TEXT |  |  |  |
| ASSERT_IS_LOCATION |  |  |  |
| ASSERT_IS_NAMESPACE |  |  |  |
| ASSERT_IS_NULL |  |  |  |
| ASSERT_IS_NOT_NULL |  |  |  |
| ASSERT_IS_TYPE |  |  |  |
| ASSERT_IS_TYPE |  |  |  |
| ASSERT_IS_TYPE |  |  |  |
| ASSERT_IS_TYPE |  |  |  |

ASSERT Funktionen zur Überprüfung von params und _this Daten

* ASSERT_IS_ARRAY    = Array Block 
* ASSERT_IS_BOOL     = Bool Block
* ASSERT_IS_CODE     = Code Block
* ASSERT_IS_CONFIG   = CONFIG Block
* ASSERT_IS_CONTROL  = Display Control Block
* ASSERT_IS_DISPLAY  = Display Block
* ASSERT_IS_GROUP    = Gruppe Block
* ASSERT_IS_OBJECT   = Objekt Block
* ASSERT_IS_SCALAR   = 
* ASSERT_IS_NUMBER   = Zahlen Block
* ASSERT_IS_SCRIPT   = Script Block
* ASSERT_IS_SIDE     = Arma Seiten Block
* ASSERT_IS_STRING   = String Block
* ASSERT_IS_TEXT     = Text Block
* ASSERT_IS_LOCATION = Ort Block
* ASSERT_IS_NAMESPACE= NAMESPACE Block



