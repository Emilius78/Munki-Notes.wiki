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