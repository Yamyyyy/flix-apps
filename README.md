# flix-apps

Öffentliche APK-Sammlung zum Aktualisieren per [Obtainium](https://github.com/ImranR98/Obtainium).
Hier liegen **nur fertige APKs** (als Release-Dateien), kein Quellcode, keine Schlüssel, keine Zugangsdaten.

## Apps

| App | Paket | Release-Tag |
|---|---|---|
| DropFlix (LabDrop) | `de.labdrop.app` | `dropflix-<version>` |
| Quiz Helfer | `de.quizhelfer` | `quizhelfer-<version>` |
| Infoflix (Wetterflix) | `app.wetterflix` | `infoflix-<version>` |
| Normensuche | `de.teleflix.normen` | `normensuche-<version>` |
| TeleFlix Fernbedienung | `de.teleflix.fernbedienung` | `teleflix-<version>` |
| Kennzeichen-Handy | `de.kennzeichen.handy` | `kennzeichen-handy-<version>` |
| DokuScan | `de.privat.dokuscan` | `dokuscan-<version>` |
| DockerFlix | `de.dockerflix.app` | `dockerflix-<version>` |

Die Version im Tag ist immer der `versionName` der App (z. B. `1.0.28`), damit Obtainium sie mit der installierten Version vergleichen kann.

## Schnellstart (alle Apps auf einmal)

1. [Obtainium](https://github.com/ImranR98/Obtainium/releases/latest) auf dem Handy installieren.
2. [`obtainium-import.json`](obtainium-import.json) aufs Handy laden (Rohdatei speichern).
3. In Obtainium: **Importieren/Exportieren → Obtainium-Import** und die Datei wählen. Alle Apps erscheinen mit den richtigen Filtern.
4. Einmal **Aktualisierungen prüfen**. Bereits installierte Apps werden erkannt, weil die Signatur gleich bleibt.

## Einzelne App von Hand hinzufügen

In Obtainium **App hinzufügen** mit der URL `https://github.com/Yamyyyy/flix-apps`, dann unter *Zusätzliche Optionen*:

- **Nach Release-Titel filtern (RegEx):** z. B. `^DropFlix `
- **APK nach RegEx filtern:** z. B. `^dropflix-.*\.apk$`
- **Versions-Extraktion (RegEx):** `\d+(\.\d+)+$` (schneidet das App-Präfix vom Tag ab)
- **Auf ältere Releases zurückgreifen:** an (nötig, weil alle Apps im selben Repo liegen)

## Hinweise

- Die APKs sind mit den bisherigen Schlüsseln der Apps signiert, ein Update über bestehende Installationen funktioniert also direkt.
- Die Apps enthalten keine persönlichen Daten. Verbindungsdaten (z. B. Tailscale-Adressen, Kopplung) trägst du in der jeweiligen App selbst ein.
