# Anpassung für ein anderes Gerät

Wenn die Software auf ein neues Gerät angespasst werden soll ist die Verwendung der Software Android Studio von Google unumgänglich.

Anschließend muss der Mount Point von USB-Sticks gefunden werden.

Beispiel: /mnt/usb oder /storage/usbdisk ...

Um den Mount Point zu finden eignet sich die Software "ES Datei Explorer".

Der Mount Point muss dann in der Datei [_CSVCopy.java_](https://github.com/LauncherGroup/GotLunchToday/blob/master/app/src/main/java/de/schkola/kitchenscanner/task/CSVCopy.java) in Zeile 33 geändert werden.

Anschließend kann über Run bzw. Debug die App auf das Smartphone gespeichert werden.

Bevor das Gerät beim Debugging erkannt wird muss USB-Debugging im Telefon aktiviert werden.
Anleitungen findet man viele im Internet.

Android Studio: [https://developer.android.com/studio/index.html](https://developer.android.com/studio/index.html)

ES Datei Explorer: [https://play.google.com/store/apps/details?id=com.estrongs.android.pop&hl=de](https://play.google.com/store/apps/details?id=com.estrongs.android.pop&hl=de)