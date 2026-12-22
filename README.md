# Photos Connector – Downloads

Photos Connector überträgt Fotos, Videos und Alben aus Apple Fotos in deine Nextcloud. Dieses Repository enthält nur die fertigen, von Apple notarisierten Programme. Die Nextcloud-Server-App liegt in [photos-connector-server](https://github.com/frake65/photos-connector-server).

## macOS

**Aktuelle Version:** siehe [neuestes Release](https://github.com/frake65/photos-connector-releases/releases/latest)

Voraussetzungen:
- macOS 14 oder neuer, Apple Silicon oder Intel
- Nextcloud mit installierter und aktivierter Server-App `apple_photos_connector` (Inventar-Protokoll v2, ab Server-App 0.8.8)

### Installation

1. Unter [Releases](https://github.com/frake65/photos-connector-releases/releases/latest) die Datei `Photos-Connector-<Version>-macos-universal.zip` herunterladen.
2. Entpacken und **Photos Connector.app** in den Ordner **Programme** ziehen.
3. Starten, Nextcloud-Adresse eingeben und anmelden. Beim ersten Start fragt macOS nach dem Zugriff auf Fotos.

Oder mit [Homebrew](https://brew.sh):

```sh
brew trust frake65/tap
brew install --cask frake65/tap/photos-connector
```

### Echtheit prüfen

Jedes Release nennt die SHA-256-Prüfsumme der ZIP-Datei:

```sh
shasum -a 256 Photos-Connector-<Version>-macos-universal.zip
```

Die App ist mit einer Developer ID signiert und von Apple notarisiert. Prüfen mit:

```sh
spctl --assess --type execute --verbose "/Applications/Photos Connector.app"
```

## iOS

Die iPhone-App ist in Vorbereitung für den App Store.

## English

Photos Connector transfers photos, videos and albums from Apple Photos to your Nextcloud. This repository only holds the notarized builds. Download the latest `Photos-Connector-<version>-macos-universal.zip` from [Releases](https://github.com/frake65/photos-connector-releases/releases/latest), unzip it and move **Photos Connector.app** to **Applications** (macOS 14 or later), or run `brew trust frake65/tap` and `brew install --cask frake65/tap/photos-connector`. The Nextcloud server app is in [photos-connector-server](https://github.com/frake65/photos-connector-server).

## Fehler melden / Report issues

Bitte im [Server-Repository](https://github.com/frake65/photos-connector-server/issues) melden.
