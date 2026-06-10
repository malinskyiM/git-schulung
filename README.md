# Git Schulung — Branching & Merge Workflow

## Vorbereitung
Repo klonen und in VS Code öffnen:
```bash
git clone https://github.com/isist94/git-schulung.git
```
Dann in VS Code: File → Open Folder → Ordner `git-schulung` auswählen.  
Terminal öffnen mit `Strg + ö`, dann prüfen:
```bash
git status
```
Ihr solltet jetzt auf Branch `main` sein.

---

## Phase 1 — Eigene Datei anlegen *(10 Min.)*

**1. Branch erstellen**
```bash
git checkout -b feature/gruppeX-euer-name
```

**2. Neue Datei anlegen**  
In VS Code: Rechtsklick auf euren Gruppenordner (`gruppen/gruppe-X/`) → "New File" → `euer-name.md`  
Inhalt an der Beispieldatei `gruppen/beispiel/beispiel.md` orientieren.

**3. Committen und pushen**
```bash
git add .
git commit -m "feat: euer-name hinzugefügt"
git push origin feature/gruppeX-euer-name
```

**4. Pull Request erstellen**  
Auf GitHub den gelben Banner "Compare & pull request" klicken → Titel eintragen → "Create pull request"

---

## Phase 2 — Merge Conflict erzeugen & lösen *(10 Min.)*

**1. Einigt euch** auf eine Datei in eurem Gruppenordner — alle bearbeiten dieselbe Zeile, jeder schreibt etwas anderes hinein.

**2. Jeder committet und pushed auf seinen Branch**
```bash
git add .
git commit -m "feat: zeile geändert"
git push origin feature/gruppeX-euer-name
```

**3. Eine Person merged zuerst in main**
```bash
git checkout main
git merge feature/gruppeX-euer-name
git push origin main
```

**4. Alle anderen holen den neuen Stand**
```bash
git fetch origin
git merge origin/main
```
→ Jetzt erscheint der Conflict.

**5. Conflict lösen**  
VS Code markiert die Konflikt-Stellen farblich. Ihr könnt direkt auf "Accept Current Change" oder "Accept Incoming Change" klicken — oder manuell bearbeiten.  
Danach:
```bash
git add .
git commit -m "fix: merge conflict behoben"
git push origin feature/gruppeX-euer-name
```

---

## Wichtige Befehle auf einen Blick

| Was | Befehl |
|-----|--------|
| Branch erstellen & wechseln | `git checkout -b feature/...` |
| Status prüfen | `git status` |
| Änderungen stagen | `git add .` |
| Commit erstellen | `git commit -m "..."` |
| Branch pushen | `git push origin feature/...` |
| Neuesten Stand holen | `git fetch origin` |
| Main in Branch mergen | `git merge origin/main` |
| Log anzeigen | `git log --oneline --graph` |
| Alle Branches anzeigen | `git branch -a` |

---

## Nicht weiterkommen?
- `git status` zeigt immer wo du gerade stehst
- Branch vergessen? → `git branch`
- Conflict unklar? → Schulungsleiter fragen
