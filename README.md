# Kachel light – Versionen

Hier liegen die fertigen Versionen von **Kachel light**, der Kachel-App für Android-Tablets mit gesperrtem Bootloader. Erprobt
ist das Samsung Galaxy Tab A11 (SM-X130). Der Quellcode liegt nicht in diesem Repo.

**Läuft Kachel light schon?** Dann erscheinen neue Versionen als Update in Home Assistant, du musst hier nichts herunterladen.

**Neu einrichten:** Unter [Releases](https://github.com/theoldphilip/kachel-light-releases/releases/latest) liegen die App
(`kachel-light-….apk`) und `kiosk.sh`. Das Tablet wird dafür auf Werkseinstellungen gesetzt, **ohne Google- oder
Samsung-Konto** eingerichtet und einmal per USB an einen PC angeschlossen. Dann:

```
sh kiosk.sh status
sh kiosk.sh einrichten kachel-light-….apk
```

`sh kiosk.sh zurueck` macht alles wieder rückgängig.

Seiten und Kacheln richtest du im [Kachel Manager](https://github.com/theoldphilip/kachel-manager) ein, dem Add-on für Home
Assistant.

Lizenz: MIT, abgeleitet von [TECHO5 Panel](https://github.com/HuskerMinion/techo5-panel). `LICENSE` und `NOTICE` liegen jeder
Version bei. Kachel gehört nicht zu Samsung oder Google.
