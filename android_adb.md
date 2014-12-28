### ADB
Dieses Interface ermoeglich es nahezu alle Einstellungen am Android OS vorzunehemen.

### ADB installieren
```bash
apt-get install android-tools-adb
```

Das Geraet/Handy sollte dann mittels `adb devices` angezeigt werden. Wenn nicht ist eine Rechteanpassung des Device-Files notwendig.

_USB debugging_ muss auf dem Handy aktiviert sein: `System settings->Developer options->USB debugging`

### ADB Shell
Die ADB-Shell ermoeglich ein bequemes Terminal auf dem Handy. Die BusyBox-Umgebung bietet nahezu alle Moeglichkeiten eines normalen Terminals.
Shell starten: `adb shell`

Wenn **root**-Zugriff bei der Shell notwenig ist, muss zusaetzlich die Option `System settings->Developer options->Root access->ADB only/Apps and ADB` aktiviert sein. Desweiteren muss `adb root` vor _adb shell_ ausgefuehrt werden, damit die Bridge mit root-Rechten gestartet wird.

#### Daten vom Rechner zum Handy kopieren
`adb pull /data/data/com.rubicon.dev.gbwg ./`
#### Daten vom Handy zum Rechner kopieren
`adb push items /data/data/com.rubicon.dev.gbwg/files`