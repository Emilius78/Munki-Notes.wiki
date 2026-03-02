1. Munki Server Installation
Repository-Struktur erstellen

Terminal öffnen und folgende Struktur erstellen:

cd /Users/Shared/
mkdir munki_repo
mkdir munki_repo/catalogs
mkdir munki_repo/icons
mkdir munki_repo/manifests
mkdir munki_repo/pkgs
mkdir munki_repo/pkgsinfo
Berechtigungen setzen
chmod -R a+rX munki_repo
Apache Webserver konfigurieren

Symbolischen Link erstellen:

sudo ln -s /Users/Shared/munki_repo /Library/WebServer/Documents/

Apache starten:

sudo apachectl start
Munki herunterladen

Download unter:
https://github.com/munki/munki/releases/latest

Munki konfigurieren
/usr/local/munki/munkimport --configure
Angaben während der Konfiguration

Repository-Pfad:

File:///Users/Shared/munki_repo

Default Catalog:

testing

Repo access plugin:

Enter drücken
Software ins Munki Repo importieren
/usr/local/munki/munkiimport Downloads/googlechrome.dmg
Eingaben
Item name: Chrome
Display name: Google Chrome
Description: Web browser from Google
Version: 145.0.7632.110
Category: Internet
Developer: Google
Unattended install: False
Unattended uninstall: False
Catalogs: testing

Mit Y bestätigen.

Unterverzeichnis:

apps/google

Weitere Fragen ebenfalls mit Y bestätigen.

Google Chrome ist nun im munki_repo vorhanden.

2. Client vorbereiten

Der Munki Client speichert seine Einstellungen unter:

/Library/Preferences/ManagedInstalls.plist

Falls die Datei nicht existiert:

sudo defaults write /Library/Preferences/ManagedInstalls SoftwareRepoURL "http://localhost/munki_repo"

Damit kennt der Client die Repository-URL:

http://localhost/munki_repo

Wichtig:
Die Applikation muss im Manifest hinzugefügt werden.

3. AutoPKG
AutoPKG herunterladen

https://github.com/autopkg/autopkg/releases/latest

Installation
sudo /usr/sbin/installer -pkg /Users/Sikiem/Downloads/autopkg-2.9.0.pkg -target /
Git prüfen
git
Munki Repository definieren
defaults write com.github.autopkg MUNKI_REPO /Users/Shared/munki_repo

Berechtigungen prüfen:

ls -ld /Users/Shared/munki_repo
sudo chown -R $(whoami) /Users/Shared/munki_repo
Wichtige AutoPKG Befehle

Community-Rezepte hinzufügen:

autopkg repo-add recipes

Verfügbare Rezepte anzeigen:

autopkg list-recipes

Infos zu einem Rezept:

autopkg info GoogleChrome.pkg
Recipe ausführen
autopkg run -v GoogleChrome.pkg

Munki-Rezept ausführen:

autopkg run -v GoogleChrome.munki
/usr/local/munki/makecatalogs

Mehrere Rezepte gleichzeitig:

autopkg run -v Firefox.munki Thunderbird.munki MakeCatalogs.munki
