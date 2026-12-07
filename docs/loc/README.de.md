# Die Oberfläche von PromeRotation übersetzen

[简体中文](../../Loc/README.md#简体中文) · [English](../../Loc/README.md#english) · [日本語](README.ja.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [한국어](README.ko.md)

In diesem Ordner liegen die Sprachdateien für die Benutzeroberfläche von PromeRotation. Per Pull Request könnt ihr vorhandene Übersetzungen verbessern oder eine neue Sprache hinzufügen.

## Die richtige Datei wählen

| Datei | Zweck |
| --- | --- |
| `zh-CN.json` | Vorlage mit den vereinfachten chinesischen Originaltexten. Das Maintainer-Team gleicht sie bei neuen Versionen mit dem Quellcode ab. Lasst sie bei Übersetzungen unverändert. |
| `en.json` | Englische Übersetzung. Sie wird mit PromeRotation ausgeliefert und kann online aktualisiert werden. Korrekturen sind willkommen. |
| `<lang>.json` | Sprachdateien der Community. Ihr könnt sie ergänzen oder neu anlegen. |

Verwendet für den Dateinamen ein Sprachkürzel nach BCP 47, etwa `de.json`, `fr.json`, `ko.json`, `zh-TW.json` oder `ja.json` (nicht `jp.json`). Die Datei `custom.json` dient ausschließlich der lokalen Vorschau.

Nach der Übernahme in `main` wird die Übersetzung hier von der Community gepflegt. Solange die Sprache noch nicht in der integrierten Sprachauswahl erscheint, könnt ihr sie über die lokale Vorschau bereits im Spiel verwenden.

## Aufbau und fehlende Übersetzungen

- Übernehmt die zwei JSON-Ebenen der Vorlage: `{ "Seite": { "Schlüssel": "Übersetzung" } }`. Übersetzt nur die Werte. Seitennamen und Schlüssel müssen exakt mit `zh-CN.json` übereinstimmen.
- Speichert die Datei in UTF-8 ohne BOM mit LF-Zeilenenden und zwei Leerzeichen pro Einrückungsebene. In einem Objekt darf jeder Schlüssel nur einmal vorkommen.
- Fehlt ein Eintrag auf einer Seite, sucht PromeRotation auf der gemeinsamen Seite `通用`. Gibt es keine Übersetzung, erscheint der integrierte chinesische Originaltext. Teilübersetzungen sind willkommen. Lasst offene Einträge weg, statt eine leere Zeichenfolge einzutragen.

## Hinweise zum Übersetzen

1. Erhaltet die .NET-Platzhalter, etwa `{0}`, `{1}`, `{0:D2}`, `{0:F3}`, `{0:0.#}` und `{0:HH:mm:ss.fff}`. Ihre Position im Satz darf sich ändern, die Argumentnummern und Formatangaben müssen erhalten bleiben. Für sichtbare geschweifte Klammern verwendet ihr `{{` und `}}`.
2. Haltet Beschriftungen für Schaltflächen, Tabs, Seitenleisten und Auswahllisten in ImGui kurz. Besonders wenig Platz gibt es auf der Anmeldeseite, in den Einstellungen und in den Titelleisten der Overlays.
3. Verwendet die Begriffe des FFXIV-Clients in der Zielsprache. Kürzel, Produktnamen und technische Bezeichner wie `ACR`, `QT`, `PTL`, `Pr`, `Dalamud`, `ImGui`, `DirectX 11`, `C#`, `JobId` und `DataId` bleiben erhalten.
4. Fügt keine URLs, Werbelinks oder Kontaktdaten hinzu, die nicht im Original stehen. Offizielle Einladungslinks setzt PromeRotation zur Laufzeit für `{0}` ein.

## Vorschau im Spiel

1. Öffnet den Konfigurationsordner von PromeRotation. Übliche Pfade sind `%APPDATA%\XIVLauncher\pluginConfigs\PromeRotation\` für den internationalen und `%APPDATA%\XIVLauncherCN\pluginConfigs\PromeRotation\` für den chinesischen Client.
2. Öffnet den Unterordner `Loc` oder legt ihn an. Kopiert eure Übersetzung unter dem Namen `custom.json` hinein. Die Vorschau verwendet damit `Loc/custom.json`, ohne `en.json` zu überschreiben.
3. Wählt auf der Anmeldeseite oder unter „Einstellungen → Allgemein → Sprache“ den Eintrag `Custom (Local)`. Er erscheint nur, wenn die Vorschaudatei vorhanden ist.
4. Speichert Änderungen und klickt erneut auf `Custom (Local)`. Dadurch wird die Datei sofort neu geladen. Ein Neustart des Spiels oder des Plugins ist nicht nötig. Fehlende Texte erscheinen auf vereinfachtem Chinesisch.

## Einen Pull Request einreichen

1. Erstellt einen Fork und darin einen neuen Branch. Bearbeitet oder ergänzt `Loc/<lang>.json`, beispielsweise `Loc/de.json`. Reicht die Vorschaudatei `custom.json` nicht ein.
2. Mit Node.js ab Version 18 könnt ihr die Prüfung im Stammverzeichnis des Repositorys selbst ausführen: `node .github/scripts/validate-loc.mjs`.
3. Öffnet einen Pull Request für den Branch `main` dieses Repositorys.

Bei Änderungen unter `Loc/**` prüft die GitHub-Aktion **Validate Localization** Dateinamen, Kodierung, JSON-Syntax, doppelte Schlüssel, Dateigröße, die zweistufige Struktur und Änderungen an der chinesischen Vorlage. Sie gleicht Seiten und Schlüssel mit der Vorlage ab und prüft auf leere Werte, abweichende Platzhalter und Formatangaben, zusätzliche URLs sowie unzulässige Steuerzeichen. Die Zusammenfassung zeigt den Anteil der übersetzten Einträge je Sprache.

Die automatische Prüfung hat nur Lesezugriff. Sie schließt Pull Requests nicht und führt sie auch nicht zusammen. Das Maintainer-Team prüft jede Übersetzung vor der Übernahme.
