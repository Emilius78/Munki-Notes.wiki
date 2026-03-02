# Munki Server und AutoPKG Installationsanleitung

Willkommen zur Dokumentation meiner Munki-Umgebung.
In dieser Anleitung wird Schritt für Schritt erklärt, wie eine zentrale Softwareverwaltung mit Munki und AutoPKG auf macOS eingerichtet wird.

## Projektziel

Ziel dieses Projekts ist es, eine strukturierte und zentrale Softwareverwaltung aufzubauen. Dabei sollen Programme nicht mehr manuell installiert werden, sondern automatisiert über ein zentrales Repository verteilt werden.

## Die wichtigsten Ziele sind:
- Zentrale Bereitstellung von Software
- Automatisierte Installation und Updates
- Strukturierte Verwaltung von Programmen
- Saubere Repository-Struktur
- Wiederholbare und dokumentierte Einrichtung
- Verwendete Technologien

## In diesem Projekt werden folgende Technologien eingesetzt:

* Munki Server
* Munki Client
* AutoPKG
* Apache Webserver
* Git
* macOS Terminal

## Aufbau des Munki Repository
Das Munki-Repository basiert auf folgender Ordnerstruktur:

* munki_repo/
* ├── catalogs/
* ├── icons/
* ├── manifests/
* ├── pkgs/
* └── pkgsinfo/

Diese Struktur ermöglicht eine klare Trennung von Katalogen, Paketen, Manifesten und Metadaten.

## Inhalt dieser Anleitung
Diese Dokumentation umfasst folgende Bereiche:

* Installation und Konfiguration des Munki Servers
* Vorbereitung und Konfiguration des Munki Clients
* Einrichtung und Verwendung von AutoPKG
* Import von Software in das Repository
* Automatische Aktualisierung von Programmen

## Ergebnis
Nach Abschluss dieser Anleitung steht eine vollständig funktionierende Munki-Umgebung zur Verfügung.
Software kann zentral verwaltet, automatisch aktualisiert und strukturiert bereitgestellt werden.