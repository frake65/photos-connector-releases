# Changelog

## macOS 1.1.13 (25) – 2027-01-02

- Längere Wartezeit für den Dateiabgleich mit dem Server: Große Bibliotheken brechen nicht mehr mit „Zeitüberschreitung“ ab, während der Server noch prüft.
- Neue Einstellung „Nur im Zielverzeichnis vergleichen“: Dateien gelten nur als vorhanden, wenn sie im gewählten Zielordner liegen. Liegen sie woanders in der Nextcloud, kopiert der Server sie dorthin, ohne sie erneut hochzuladen (Server-App ab 0.9.2).
- Die Zusammenfassung zeigt auf dem Server kopierte Dateien getrennt von hochgeladenen (Server-App ab 0.9.5), und gleiche, bereits vorhandene Dateien heißen jetzt „Gleiche Datei in der Nextcloud gefunden“.

## macOS 1.1.11 (23) – 2026-12-22

- Mac- und iOS-Client verwenden ausschließlich das Inventar-Protokoll v2 (`api/v2/inventory`); `api/v1/inventory` ist am Server abgekündigt.
- Seit 1.1: Tabs für Fotos, Videos und Alben, Sortierung nach Datum und Name, überlappende Upload-Batches mit gemeinsamem Slot-Pool, ruhigeres Upload-Fenster mit Status pro Upload, Übersicht verfügbarer und ausgewählter Fotos, Videos und Alben, schnellere Auswahl beim Start und beim Wechsel von Alben, Album-Abgleich für Alben mit hochgeladenen Dateien.

## macOS 1.1 – 2026-12-19

- Erste öffentliche, notarisierte Version.
