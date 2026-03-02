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