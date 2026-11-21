> **Diese Seite ist eine Kopie.** Sie wird automatisch aus [`docs/user/de/09-rueckgaengig.md`](https://github.com/Vondor/KassenSturz/blob/main/docs/user/de/09-rueckgaengig.md) im Repository erzeugt. Änderungen hier im Wiki werden beim nächsten Abgleich überschrieben. Um die Seite zu verbessern, ändern Sie bitte die Datei im Repository und öffnen Sie einen Pull Request; wie das geht, steht in [CONTRIBUTING.md](https://github.com/Vondor/KassenSturz/blob/main/CONTRIBUTING.md).

# 9. Rückgängig, Wiederholen und der Verlauf

*Sie können nichts so ändern, dass es nicht mehr zurückgeht. Diese Seite erklärt, wie.*

## Rückgängig und Wiederholen

- **Rückgängig** und **Wiederholen** stehen im Menü und auf **Strg+Z** und **Strg+Umschalt+Z**. Das heißt: Halten Sie die Taste mit der Aufschrift Strg gedrückt (unten links auf der Tastatur) und drücken Sie Z; für Wiederholen halten Sie Strg und die Umschalttaste (die für Großbuchstaben) gedrückt und drücken Z.
- Sie sagen, was sie tun, zum Beispiel „Rückgängig: Eine Buchung entfernt“. Bei einer Änderung an einer einzelnen Buchung nennen sie auch diese Buchung und ihren Betrag, zum Beispiel „Rückgängig gemacht: Eine Buchung hinzugefügt (Beispiel-Laden, -23,80 €)“.
- Nachdem Sie eine Buchung hinzugefügt, geändert, rückgängig gemacht oder wiederholt haben, leuchtet ihre Zeile kurz auf, in der Liste des Kontos und in den Buchungslisten Ihrer Übersichten, damit Sie sehen, welche es war.
- Rückgängig nimmt **immer die neueste Änderung** zurück, auch nachdem Sie das Buch geschlossen und wieder geöffnet haben.

![Eine Änderung rückgängig gemacht](https://github.com/Vondor/KassenSturz/raw/main/docs/testing/screenshots/windows/23-card3-undone.png)

## Der Verlauf

Unter **Einstellungen › Sicherungen und Rückgängig** zeigt **Verlauf anzeigen** die letzten 100 Änderungen mit Tag und Uhrzeit. KassenSturz hebt den Verlauf 30 Tage auf, wenn Sie nichts anderes wählen. Wie lange, stellen Sie gleich dort ein.

## Verlauf bereinigen

**Verlauf bereinigen** löscht die ganze Geschichte endgültig, auch aus der Datei. **Danach lässt sich nichts, was bisher getan wurde, mehr rückgängig machen.** KassenSturz sagt das vorher und fragt nach.

## Sicherungen

Vor dem Anpassen eines Buches an eine neue Version legt KassenSturz selbst eine **Sicherung** des ganzen Buches an (**Einstellungen › Sicherungen und Rückgängig**) und behält die letzten zehn.

**Wenn etwas anders aussieht:** Nach einer Meldung wie „Rückgängig kann die Buchung nur zurückbringen, bis Sie dieses Buch schließen“ ist in Ihren Einstellungen kein Verlauf vorgesehen. Dort stellen Sie ihn ein.
