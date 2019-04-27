Auf dieser Seite werden alle Skripts, die sich im Ordner`tools/scripts/` befinden kurz erklärt.

WIP

| Skript | Beschreibung | Aufruf |
| ------ | ------------ | ------ |
| buildModAll.bat | Baut alle Mods auf einmal | `buildModAll.bat [dev\|release\|ask] [noPause]` |

| Skript | Beschreibung | Parameter | Plattform | Beispielaufruf |
| ------ | ------------ | --------- | --------- | -------------- |
| buildModAll.bat | Baut alle Mods auf einmal | `0:` (optional) Die Version der Mods, die gebaut werden soll (`dev`, `release`, `both` oder `ask` - Bei Letzterem passiert das selbe, wie wenn das Argument weg gelassen wird: Es kommt eine interaktive Abfrage) `1:` (optional) `noPause` - Beendet die Shell nach Ausführung des Skripts sofort | Windows only | `buildModAll.bat dev noPause`
