# flix-apps

Ã–ffentliche APK-Sammlung zum Aktualisieren per [Obtainium](https://github.com/ImranR98/Obtainium).
Hier liegen **nur fertige APKs** (als Release-Dateien), kein Quellcode, keine SchlÃ¼ssel, keine Zugangsdaten.

## Apps

| App | Paket | Release-Tag |
|---|---|---|
| DropFlix (LabDrop) | `de.labdrop.app` | `dropflix-<version>` |
| Quiz Helfer | `de.quizhelfer` | `quizhelfer-<build>` |
| Infoflix (Wetterflix) | `app.wetterflix` | `infoflix-<version>` |
| Normensuche | `de.teleflix.normen` | `normensuche-<version>` |
| TeleFlix Fernbedienung | `de.teleflix.fernbedienung` | `teleflix-<version>` |
| Kennzeichen-Handy | `de.kennzeichen.handy` | `kennzeichen-handy-<version>` |
| DokuScan | `de.privat.dokuscan` | `dokuscan-<version>` |

## Schnellstart (alle Apps auf einmal)

1. [Obtainium](https://github.com/ImranR98/Obtainium/releases/latest) auf dem Handy installieren.
2. [`obtainium-import.json`](obtainium-import.json) aufs Handy laden (Rohdatei speichern).
3. In Obtainium: **Importieren/Exportieren â†’ Obtainium-Import** und die Datei wÃ¤hlen. Alle Apps erscheinen mit den richtigen Filtern.
4. Einmal **Aktualisierungen prÃ¼fen**. Bereits installierte Apps werden erkannt, weil die Signatur gleich bleibt.

## Einzelne App von Hand hinzufÃ¼gen

In Obtainium **App hinzufÃ¼gen** mit der URL `https://github.com/Yamyyyy/flix-apps`, dann unter *ZusÃ¤tzliche Optionen*:

- **Nach Release-Titel filtern (RegEx):** z. B. `^DropFlix `
- **APK nach RegEx filtern:** z. B. `^dropflix-.*\.apk$`
- **Auf Ã¤ltere Releases zurÃ¼ckgreifen:** an (nÃ¶tig, weil alle Apps im selben Repo liegen)

## Hinweise

- Die APKs sind mit den bisherigen SchlÃ¼sseln der Apps signiert, ein Update Ã¼ber bestehende Installationen funktioniert also direkt.
- Die Apps enthalten keine persÃ¶nlichen Daten. Verbindungsdaten (z. B. Tailscale-Adressen, Kopplung) trÃ¤gst du in der jeweiligen App selbst ein.
