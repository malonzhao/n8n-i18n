# n8n i18n

[English](../README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [العربية](README.ar.md) | [Français](README.fr.md) | [Português](README.pt.md) | [Русский](README.ru.md) | **Deutsch** | [日本語](README.ja.md) | [Tiếng Việt](README.vi.md) | [한국어](README.ko.md) | [ไทย](README.th.md)

Container-Images von [n8n](https://github.com/n8n-io/n8n), deren Editor-Oberfläche in 12 weiteren Sprachen verfügbar ist. Jedes Image wird aus dem Quellcode eines offiziellen stabilen n8n-Releases gebaut und verhält sich deshalb genau wie das offizielle Image derselben Version.

> [!NOTE]
> Dies ist ein inoffizielles Community-Projekt. Es steht in keiner Verbindung zur n8n GmbH und wird von ihr nicht unterstützt. Alle Übersetzungen der Oberfläche entstehen durch maschinelle Übersetzung mit einem großen Sprachmodell und wurden nicht von Muttersprachlern geprüft, daher können einzelne Formulierungen ungenau sein. Auch die Übersetzungen dieser README sind maschinell erstellt; bei Abweichungen gilt die englische Fassung.

## Unterstützte Sprachen

| Sprache | Code |
| --- | --- |
| 简体中文 | `zh-CN` |
| 繁體中文 | `zh-TW` |
| Español | `es` |
| العربية | `ar` |
| Français | `fr` |
| Português | `pt` |
| Русский | `ru` |
| Deutsch | `de` |
| 日本語 | `ja` |
| Tiếng Việt | `vi` |
| 한국어 | `ko` |
| ไทย | `th` |

> [!NOTE]
> Die Sprachen sind laut [Ethnologue](https://www.ethnologue.com/) absteigend nach ihrer weltweiten Gesamtzahl an Sprechern (Mutter- und Zweitsprachler) sortiert. Die Sprachlinks oben auf dieser Seite folgen derselben Reihenfolge.

Englisch (`en`) ist in n8n eingebaut und bleibt die Standardsprache.

## Image verwenden

Starte n8n mit dem Sprachcode in `N8N_DEFAULT_LOCALE`:

```bash
docker volume create n8n_data

docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -e N8N_DEFAULT_LOCALE=de \
  -v n8n_data:/home/node/.n8n \
  ghcr.io/malonzhao/n8n-i18n:latest
```

Öffne anschließend <http://localhost:5678>. Mit Docker Compose setzt du dasselbe Image und dieselbe Variable:

```yaml
services:
  n8n:
    image: ghcr.io/malonzhao/n8n-i18n:latest
    environment:
      - N8N_DEFAULT_LOCALE=de
```

- Ohne `N8N_DEFAULT_LOCALE` oder mit einem Code, der nicht in der Tabelle oben steht, ist der Editor auf Englisch.
- Port, Benutzer, Entrypoint und Datenverzeichnis sind dieselben wie beim offiziellen Image. Um eine bestehende Installation umzustellen, ersetze den Namen des offiziellen Images durch `ghcr.io/malonzhao/n8n-i18n` und behalte alle anderen Einstellungen bei. Nicht jede Upstream-Version wird hier veröffentlicht; wähle daher ein Versions-Tag, das auf der Seite [Releases](https://github.com/malonzhao/n8n-i18n/releases) aufgeführt ist.
- Die Übersetzungen decken die Editor-Oberfläche ab. Texte aus den Node-Definitionen, etwa Beschreibungen von Nodes und Parametern, bleiben auf Englisch.

## Image-Tags

| Tag | Bedeutung |
| --- | --- |
| `X.Y.Z` | Das n8n-Release `n8n@X.Y.Z`. Das Tag ist die Upstream-Version ohne das Präfix `n8n@`. |
| `latest` | Das neueste stabile Upstream-Release, das dieses Repository veröffentlicht hat. |

- Jedes Tag enthält Images für `linux/amd64` und `linux/arm64`.
- Veröffentlicht werden nur stabile Upstream-Releases. Vorabversionen und ältere Versionslinien werden nicht automatisch gebaut.
- Die Seite [Releases](https://github.com/malonzhao/n8n-i18n/releases) listet die veröffentlichten Versionen auf. Lege in Produktion ein Versions-Tag fest, damit Upgrades nur dann stattfinden, wenn du es entscheidest.

## Funktionsweise

Eine GitHub-Actions-Pipeline läuft alle 6 Stunden und durchläuft vier Phasen:

1. **Synchronisieren**: Sie ermittelt das neueste stabile Release von n8n und setzt das Submodul `n8n` dieses Repositorys auf den Commit dieses Release-Tags. Das Submodul ist die Versionsreferenz für die folgenden Phasen.
2. **Übersetzen**: Sie extrahiert die englischen Oberflächentexte dieser Version und übersetzt nur neue oder geänderte Texte in jede Sprache. Texte, die upstream entfernt wurden, werden auch aus den Übersetzungen entfernt. Die Ergebnisse werden nach `locales/` committet.
3. **Veröffentlichen**: Sie erstellt ein Tag mit demselben Namen wie upstream, etwa `n8n@X.Y.Z`, und ein GitHub Release.
4. **Bauen**: Sie checkt den Upstream-Quellcode dieser Version aus und wendet das i18n-Overlay an. Das Overlay fügt dem Editor ein kleines Boot-Skript und einen Sprachlader hinzu und liefert die Übersetzungen als statische Dateien mit. Danach wird n8n vollständig kompiliert und mit dem Upstream-Docker-Build für beide Architekturen paketiert.

Ist das neueste Release bereits veröffentlicht, endet die Pipeline nach der ersten Phase. Zur Laufzeit liest der Editor die Standardsprache aus den Servereinstellungen und lädt die passende Übersetzung, bevor er startet.

Aufbau des Repositorys:

- `config.json`: die Sprachen, ihre Glossare und die Übersetzungseinstellungen.
- `scripts/`: die Skripte, die die Übersetzungsquelle erzeugen, übersetzen, Ergebnisse zusammenführen und das Overlay anwenden.
- `overlay/`: die Dateien, die das Overlay dem Editor hinzufügt.
- `locales/` und `state/`: die Übersetzungen und der Übersetzungsstand jeder Sprache.
- `n8n/`: das Upstream-Repository von n8n als Submodul.
- `.github/workflows/`: die Pipeline und ihre Phasen, die sich jeweils auch manuell ausführen lassen.

## Lizenz

n8n wird von der n8n GmbH entwickelt. Der Quellcode und damit auch die daraus gebauten Images unterliegen den Upstream-Lizenzen: der [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) und der [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md). Nutze die Images zu denselben Bedingungen wie die offiziellen n8n-Images. „n8n“ ist eine Marke der n8n GmbH; dieses Projekt verwendet den Namen nur, um auf die Upstream-Software zu verweisen.
