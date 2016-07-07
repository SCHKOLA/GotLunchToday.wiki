# Anpassung für ein anderes Gerät

## Was braucht man

* Die Software ES Datei Explorer auf dem Handy
* Die Software Android Studio auf einen Computer
* Ein USB-Kabel um den Computer mit dem Handy zu verbinden
* Eine Kopie des Git Repositorys (dieses hier) entweder als zip oder mit git geklont
* Die APK-Datei vom BarcodeScanner

## Einstellungen am Handy

* Aktivieren der Entwickleroptionen (7mal auf die Buildnummer klicken(Menü Info))
* Aktivieren von USB-Debugging (Im Menü Entwickleroptionen)
* Zulassen das Apps aus Unbekannten Quellen installiert werden können (Im Menü Sicherheit)

## Schritt für Schritt Anleitung

1. Installiere Android Studio sowie das Android SDK
2. Installiere den USB-Debugging Treiber des Herstellers, wenn das Handy in Android Studio nach allen Einstellungen (siehe oben (Einstellungen am Handy)) nicht erkannt wird.
3. Importiere das Projekt in Android Studio
4. Installiere die App BarcodeScanner (entweder als APK oder aus dem PlayStore)
5. Klicke auf Debug oder Run (Käfer- oder Play-Button)
6. Die App sollte sich nun auf den Handy geöffnet haben (Warte ab bis alle Aufgaben aufgeführt wurden (Unterer Bildschirmrand))
7. Öffne in der Dateiansicht an linken Rand die _app_ -> _java_ -> _de.schkola.kitchenscanner_ -> _task_ -> _CSVCopy_
8. Zeige mit einem Rechtsklick auf den linken Rand des Bearbeitungsfensters die Zeilennummern an.
9. Finde mit _ES Datei Explorer_ heraus wo USB-Sticks ein gehangen werden (gemountet) (Beispiel: /mnt/usb oder /storage/usbdisk)
10. Ändere den Mountpoint in **Zeile 36**
11. Starte die App anschließend über das Menü _Run_ -> _Clean and Rerun_
12. Fertig alles sollte jetzt funktionieren

## Software

Android Studio: [https://developer.android.com/studio/index.html](https://developer.android.com/studio/index.html)

ES Datei Explorer: [https://play.google.com/store/apps/details?id=com.estrongs.android.pop&hl=de](https://play.google.com/store/apps/details?id=com.estrongs.android.pop&hl=de)

Barcode Scanner APK: [https://github.com/zxing/zxing/releases](https://github.com/zxing/zxing/releases)

Barcode Scanner PlayStore: [https://play.google.com/store/apps/details?id=com.google.zxing.client.android](https://play.google.com/store/apps/details?id=com.google.zxing.client.android)


# Erstellung von Essenkarten

## Was man braucht

* OpenOffice Writer
* Internetanschluss
* Drucker
* Papierschneidemaschine 
* Laminiergerät
* Essenkarten Muster Datei(unten verlinkt)

## Schritt für Schritt Anleitung

1. Das Essenkarten Muster mit OpenOffice Writer öffnen
2. Die gewünschten Namen einfügen
3. Die dazugehörigen XBA Nummern von der Essensliste eintragen
4. Auf http://goqr.me/de/ gehen und für jede XBA nummer ein QR Code erstellen
5. QR Codes im Dokument einfügen --> Größe: 2,72cm x 2,72cm
6. Dokument Speichern und Drucken
7. Die einzelnen Karten ausschneiden
8. Laminieren und fertig zuschneiden
9. Fertig!

## Muster Datei:
https://drive.google.com/file/d/0B6KKqZrGDhAKN0Iwak53OURWRnc/view?usp=sharing