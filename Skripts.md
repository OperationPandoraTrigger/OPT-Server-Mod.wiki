Auf dieser Seite werden alle Skripts, die sich im Ordner`tools/scripts/` befinden kurz erklärt.

WIP

| Skript | Beschreibung | Aufruf |
| ------ | ------------ | ------ |
| buildModAll.bat | Baut alle Mods auf einmal.<br>Das erste Argument gibt dabei die Version an,<br>in der die Mods gebaut werden sollen. `ask` hat<br>dabei den selben Effekt, wie das Weglassen: Es wird<br>für jede Mod eine interaktive Nachfrage geben.<br>`noPause` führt dazu, dass die Shell nach Beenden des<br>Skripts sofort geschlossen wird. | `buildModAll.bat [dev\|release\|ask] [noPause]` |
| buildModOPT.bat | Baut die OPT Mod.<br>Die Parameter sind die selben, wie bei `buildModAll` | `buildModOPT.bat [dev\|release\|ask] [noPause]` |
| buildModCLib.bat | Baut die CLib Mod.<br>Die Parameter sind die selben, wie bei `buildModAll` | `buildModCLib.bat [dev\|release\|ask] [noPause]` |
| createBuildDirectories.bat | Erstellt die Ordner-Infrastruktur `PBOs` im root-Verzeichnis | `createBuildDirectories.bat` |
| createModDir.bat | Erstellt einen Mod-Ordner in der `PBOs` Infrastruktur. Das optionale Argument gibt an, ob der Mod-Ordner im `dev`, im `release` oder in beiden Unterordnern erstellt werden soll. | `createModDir.bat <ModName> [dev\|release\|both]` |