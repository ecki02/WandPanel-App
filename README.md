# WandPanel

Bedienoberfläche für KNX-Wandpanels mit Android, entwickelt für das GVS Smart Touch S10. Die App spricht direkt mit einer KNX-IP-Schnittstelle, ein Server ist nicht nötig.

**[Neueste Version herunterladen (WandPanel.apk)](https://github.com/ecki02/WandPanel-App/releases/latest/download/WandPanel.apk)** · [App fürs Android-Handy](https://github.com/ecki02/WandPanel-App/releases/download/handy/WandPanel-Handy.apk) · [Anleitung (PDF)](https://github.com/ecki02/WandPanel-App/releases/latest/download/Anleitung-WandPanel-und-Home-Assistant.pdf) · [Was ist neu?](https://github.com/ecki02/WandPanel-App/releases/latest)

Hier liegen die fertige App und die Anleitung, nicht der Quellcode.

## Was sie kann

- Licht, Rollos, Heizung und Temperaturen als Kacheln, frei anzulegen am Panel
- Zeitschaltung nach Uhrzeit oder Sonnenauf- und -untergang, auch einige Minuten davor oder danach
- Kachel „Sonne“ mit Auf- und Untergang; Antippen legt Schaltungen nach der Sonne an, die Zeiten stehen auch in der PV-Kurve
- Störungen von KNX-Geräten (230 V fehlt, Überlast) stehen rot oben am Panel; Heizleistung in Prozent auf der Kachel
- Unwetterwarnung vom Deutschen Wetterdienst, PV-Tipp für Waschmaschine und Spülmaschine und Sonnenschutz für Rollos bei Hitze, jeweils mit eigenem Schalter
- Küchen-Timer (mehrere gleichzeitig) und Einkaufsliste, beides auch vom Handy
- Betriebsart der Heizung je Raum: Komfort, Standby, Nacht, Frostschutz, auch nach Uhrzeit
- „Wer war da?“: jedes Klingeln mit Uhrzeit und Foto der Türkamera, nur auf dem Panel gespeichert (Foto bisher nur mit nachgestellter Kamera getestet)
- Roter Knopf „Alles aus“, der nur ausschaltet, und hervorgehobene Kacheln für das, was man täglich braucht
- Tür oder Tor per Kachel öffnen, mit einstellbarem Impuls, Rückfrage oder PIN und Anzeige offen/geschlossen, direkt am Panel oder nach Freigabe über Apple Home (noch nicht an einem echten Tor getestet)
- Für eine Kachel genügt eine Auswahl: Art, Name und alle passenden Gruppenadressen kommen aus dem ETS-Projekt
- Kacheln eines GVS-Displays (S10, S3 …) aus dem ETS-Projekt übernehmen und weitere Funktionen gleich dazu auswählen (geprüft mit einem Projekt mit S10 und S3)
- Mehrere Geräte mit einer Kachel schalten, Bewegungsmelder sperren (wenn der Melder ein Sperrobjekt hat)
- Grundrisse je Etage, selbst gezeichnet oder als Bild, auf Wunsch in 3D
- Eigene Startseite, Farben und Hintergrundbild, Kachelgröße je Kachel frei wählbar, wichtige Räume oben anheften
- Türruf über SIP, zum Beispiel über eine FRITZ!Box, mit Sprechen, Tür öffnen und eigenem Klingelton; Klingelton, Lautsprecher und Mikrofon sind in der Lautstärke einstellbar, auch während des Gesprächs
- Bildschirmschoner mit Uhr, Wetter, Abfall, Terminen, PV-Leistung, Diashow oder Kamerabild
- Wetter-, Kalender-, Abfall- und Kamera-Kacheln (RTSP)
- Antippen von Wetter, Kalender, Abfall und PV zeigt Details: Stundenverlauf, Monatsblatt, alle Abholtermine, Tageserträge
- Verlauf für Licht, Steckdosen, Rollos und Heizung: wann etwas an war, Temperaturkurve, Heizzeit und Hinweis, wenn ein Raum nicht warm wird
- Alarmmodus: Meldung am Panel und auf Wunsch aufs Handy, wenn etwas eingeschaltet, ein Rollo bewegt oder eine Bewegung erkannt wird (kein Ersatz für eine Alarmanlage)
- Urlaubsmodus: Lichter und Rollos schalten ungefähr so wie in den letzten zwei Wochen
- Meldungen aufs Handy über den Dienst ntfy.sh, ohne Konto: Klingel, Alarm, kalter Raum, Störung, KNX getrennt, Abfuhr am nächsten Tag, Unwetter, viel Sonnenstrom, Küchen-Timer
- Sicherung aller Einstellungen in eine verschlüsselte Datei und zurück, auch auf ein anderes Panel
- Großes Kamerabild beim Klingeln, auf Wunsch zwei Kameras gleichzeitig (zwei bisher nur mit nachgebauten Kameras getestet)
- Kameraton im großen Bild und auf Wunsch beim Klingeln, bei Kameras mit Mikrofon; bei YesIHome-Kameras mit Lautsprecher auch „Zum Sprechen halten“ (bisher nur mit nachgebauten Kameras getestet)
- Blink-Kameras über die Blink-Cloud, inoffiziell und noch nicht mit einer echten Kamera getestet
- Tapo-Akku-Kameras im eigenen WLAN, inoffiziell und noch nicht mit einer echten Kamera getestet
- Ansicht „Nach Art“: alle Lichter, Rollos, Heizungen oder Türen auf einer Seite
- Akku-Kameras der App YesIHome: letztes Bild auf der Kachel, Antippen weckt die Kamera (bisher mit einem Modell getestet)
- PV-Kachel mit Leistung, Ertrag und Tageskurve: Sungrow direkt im Netzwerk oder über iSolarCloud, andere Wechselrichter über SunSpec Modbus TCP (noch nicht an Geräten anderer Hersteller getestet)
- Hausverbrauch, Einspeisung und Netzbezug mit einem Shelly-Stromzähler (Pro 3EM, 3EM; noch nicht mit echtem Gerät getestet)
- Apple Home: Licht, Rollos, Heizung, Temperaturen und „Alles aus“ mit iPhone, iPad und Siri, ohne extra Server; Türöffner und Tore nur, wenn man sie am Panel einzeln freigibt (noch nicht an einer echten Tür getestet)
- [Eigene App fürs Android-Handy](https://github.com/ecki02/WandPanel-App/releases/download/handy/WandPanel-Handy.apk), findet das Panel im WLAN selbst (auf einem Handy noch nicht getestet, nur auf dem S10)
- Klingeln am Android-Handy: Ton, Vollbild und Kamerabild, auch bei gesperrtem Handy, nur im Heimnetz und ohne Internetdienst (braucht die Handy-App ab 1.1)
- Neustart von WandPanel oder dem ganzen Panel über die Einstellungen und vom Handy aus
- Web-App fürs Handy im Heimnetz: Favoriten, Räume, Wetter, Termine, Einkaufsliste, Anmeldung per QR-Code, Startseite und Menü je Handy frei anpassbar; auf Wunsch mit dem ganzen Bildschirm des Panels samt 3D-Ansicht und Einstellungen (eigene PIN, die Haustür bleibt gesperrt)
- Updates direkt am Panel, ohne Anmeldung, auf Wunsch automatisch geladen
- Auf Wunsch PIN für Haustür, Kameras und Einstellungen

Getestet ist die App bisher nur auf dem S10 (Android 11, 1280 × 800). Ab Version 0.8.2 läuft sie auf Geräten mit 64 Bit (arm64) und mit 32 Bit (ARM32, armeabi-v7a), zum Beispiel dem S7. Nötig ist Android 8 oder neuer. Auf einem echten S7 ist sie noch nicht getestet. Die Oberfläche passt sich an andere Größen an, quer und hochkant.

## Installieren

Nötig sind ein PC im selben Netz und die [Android Platform-Tools](https://developer.android.com/tools/releases/platform-tools). `PANEL-IP` durch die Adresse des Panels ersetzen:

```
adb connect PANEL-IP:5555
adb install -r WandPanel.apk
adb shell pm grant de.wandpanel android.permission.RECORD_AUDIO
adb shell appops set de.wandpanel SYSTEM_ALERT_WINDOW allow
adb shell cmd package set-home-activity de.wandpanel/.MainActivity
adb shell am start -n de.wandpanel/.MainActivity
```

Beim ersten Start die KNX-Schnittstelle suchen lassen. Danach am PC oder Handy `http://PANEL-IP:8080` öffnen und das ETS-Projekt (.knxproj, auch mit Passwort) hochladen.

## Verwendete Software

Apple Home nutzt [HAP-Java](https://github.com/hap-java/HAP-Java) (MIT) mit Netty, JmDNS und Bouncy Castle, die QR-Codes zeichnet [ZXing](https://github.com/zxing/zxing) (Apache 2.0). Für YesIHome-Kameras enthält die App Teile von [Ha-CloudEdge-Meari](https://github.com/ajeanney/Ha-CloudEdge-Meari) und dessen [Weiterentwicklung mit Sprechfunktion](https://github.com/DennisAppelman/Ha-CloudEdge-Meari) (MIT) sowie Python über [Chaquopy](https://chaquo.com/chaquopy/) (MIT) mit `requests` (Apache 2.0) und `pycryptodome` (BSD / Public Domain). Für Blink-Kameras ist der Ablauf von [blinkpy](https://github.com/fronzbot/blinkpy) (MIT) übernommen. Die Lizenztexte liegen der App bei (`assets/lizenzen.txt`). WandPanel stammt nicht von YesIHome, Meari, Blink oder Apple und ist nicht von Apple zertifiziert.

## Sicherheit

Die Seite auf Port 8080 ist nur für das eigene Netz gedacht. Keine Portfreigabe im Router einrichten.

Die App kommt ohne Gewähr. Sie ist ein privates Projekt und stammt nicht von GVS oder der KNX Association.