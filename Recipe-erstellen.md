# AutoPkg Recipe für Obsidian

## Übersicht

In dieser Anleitung wird gezeigt, wie man mit **AutoPkg** ein Recipe erstellt, das automatisch die neueste Version von **Obsidian** herunterlädt.  
Optional kann das Recipe auch mit **Munki** kombiniert werden, um die Software automatisch in ein Munki Repository zu importieren.

---

# Voraussetzungen

Folgende Programme müssen installiert sein:

- AutoPkg
- Git
- Munki

Installation prüfen:

```bash
autopkg version
git --version
```

***
## 1 Repository Struktur erstellen

Zuerst erstellen wir eine saubere Ordnerstruktur für unsere Recipes.

```
mkdir -p ~/autopkg_recipes/obsidian
cd ~/autopkg_recipes
```

### Initialisiere ein Git Repository:
```
git init
```
### Empfohlene Struktur:
```
autopkg_recipes/obsidian/Obsidian.download.recipe/Obsidian.munki.recipe/README.md
```
## 2 Repository zu AutoPkg hinzufügen

Damit AutoPkg unsere Recipes findet, muss das Repository hinzugefügt werden.
```
autopkg repo-add ~/autopkg_recipes
```
### Prüfen:
```
autopkg repo-list
```
## 3 Download Recipe erstellen

Erstelle die Datei:
```
nano ~/autopkg_recipes/obsidian/Obsidian.download.recipe
```