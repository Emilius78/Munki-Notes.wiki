# Munki Server Installation
## 1. Repository-Struktur erstellen

```bash
cd /Users/Shared/
mkdir munki_repo
mkdir munki_repo/catalogs
mkdir munki_repo/icons
mkdir munki_repo/manifests
mkdir munki_repo/pkgs
mkdir munki_repo/pkgsinfo
```
## 2. Berechtigungen setzen
```bash
chmod -R a+rX munki_repo
```
## 3. Apache Webserver konfigurieren
```bash
sudo ln -s /Users/Shared/munki_repo /Library/WebServer/Documents/
sudo apachectl start
```
## 4. Munki Tools herunterladen
https://github.com/munki/munki/releases/latest
## 5. Munki konfigurieren
```
/usr/local/munki/munkimport --configure
```
* Repository: File:///Users/Shared/munki_repo
* Default Catalog: testing
* Repo access plugin: Enter

1. Als nächstes entweder Enter oder den gewünschten Text Editor eingeben mit Pfad:
1. Dem «Default Catalog» einen Namen geben wie testing.
1. Beim «Repo access plugin» einfach wieder Enter drücken.


```bash
sudo defaults write /Library/Preferences/ManagedInstalls SoftwareRepoURL "http://localhost/munki_repo"
```


