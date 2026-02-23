<html><head></head><body><h1>Terminal-Befehle – Nachschlagewerk</h1>
<p>Alle Befehle die ihr für die Gainly-Entwicklung braucht. Zum Nachschlagen, nicht zum Auswendiglernen.</p>
<hr>
<h2>📋 Inhaltsverzeichnis</h2>
<ul>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#git-befehle">Git Befehle</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#npm-befehle">npm Befehle</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#vite--dev-server">Vite / Dev-Server</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#dateien--ordner">Dateien &amp; Ordner</a></li>
</ul>
<hr>
<h2>Git Befehle</h2>
<h3>Täglicher Workflow</h3>
<pre><code class="language-bash"># Status prüfen – zeigt was geändert/neu/gelöscht wurde
git status

#### Alle Änderungen zum Commit vormerken
git add .

#### Nur bestimmte Datei vormerken
git add src/App.jsx

#### Nur bestimmten Ordner vormerken
git add docs/database/

#### Commit erstellen (Snapshot mit Beschreibung)
git commit -m "feat: Login-Seite hinzugefügt"

#### Auf GitHub hochladen
git push
</code></pre>
<p><strong>Zusammengefasst (der Standard-Flow):</strong></p>
<pre><code class="language-bash">git add .
git commit -m "Beschreibung"
git push
</code></pre>
<h3>Commit-Message Konventionen</h3>

Prefix | Wann benutzen | Beispiel
-- | -- | --
feat: | Neues Feature | git commit -m "feat: Login-Seite"
fix: | Bug behoben | git commit -m "fix: Streak-Counter"
docs: | Dokumentation | git commit -m "docs: README aktualisiert"
style: | Design/CSS | git commit -m "style: Button-Farben"
refactor: | Code umstrukturiert | git commit -m "refactor: Auth ausgelagert"

</body></html># Terminal-Befehle – Nachschlagewerk

Alle Befehle die ihr für die Gainly-Entwicklung braucht. Zum Nachschlagen, nicht zum Auswendiglernen.

---

## 📋 Inhaltsverzeichnis

- [[Git Befehle](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#git-befehle)](#git-befehle)
- [[npm Befehle](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#npm-befehle)](#npm-befehle)
- [[Vite / Dev-Server](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#vite--dev-server)](#vite--dev-server)
- [[Dateien & Ordner](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#dateien--ordner)](#dateien--ordner)

---

## Git Befehle

### Täglicher Workflow

```bash
#### Status prüfen – zeigt was geändert/neu/gelöscht wurde
git status

#### Alle Änderungen zum Commit vormerken
git add .

#### Nur bestimmte Datei vormerken
git add src/App.jsx

#### Nur bestimmten Ordner vormerken
git add docs/database/

#### Commit erstellen (Snapshot mit Beschreibung)
git commit -m "feat: Login-Seite hinzugefügt"

#### Auf GitHub hochladen
git push
```

**Zusammengefasst (der Standard-Flow):**
```bash
git add .
git commit -m "Beschreibung"
git push
```

### Commit-Message Konventionen

| Prefix | Wann benutzen | Beispiel |
|--------|--------------|---------|
| `feat:` | Neues Feature | `git commit -m "feat: Login-Seite"` |
| `fix:` | Bug behoben | `git commit -m "fix: Streak-Counter"` |
| `docs:` | Dokumentation | `git commit -m "docs: README aktualisiert"` |
| `style:` | Design/CSS | `git commit -m "style: Button-Farben"` |
| `refactor:` | Code umstrukturiert | `git commit -m "refactor: Auth ausgelagert"` |

---

### Änderungen ansehen

```bash
# Was wurde geändert (Details)?
git diff

# Was wurde geändert (nur Dateinamen)?
git diff --name-only

# Commit-Historie anzeigen
git log

# Kompakte Commit-Historie (eine Zeile pro Commit)
git log --oneline
```

---

### Änderungen rückgängig machen

```bash
# Änderungen an einer Datei verwerfen (VOR git add)
git checkout -- src/App.jsx

# Datei aus dem Staging entfernen (NACH git add, VOR commit)
git reset src/App.jsx

# Letzten Commit rückgängig machen (Änderungen bleiben erhalten)
git reset --soft HEAD~1

# Letzten Commit komplett löschen (Änderungen sind WEG)
git reset --hard HEAD~1
```

> ⚠️ `--hard` löscht unwiderruflich. Nur benutzen wenn ihr sicher seid.

---

### Branches (Verzweigungen)

Branches sind Kopien des Codes wo man unabhängig arbeiten kann, ohne den Hauptcode zu beeinflussen.

```bash
# Alle Branches anzeigen
git branch

# Neuen Branch erstellen und reinwechseln
git checkout -b feature/login

# Zwischen Branches wechseln
git checkout main
git checkout feature/login

# Branch auf GitHub pushen (beim ersten Mal)
git push -u origin feature/login

# Danach reicht
git push

# Branch löschen (lokal, nachdem er gemerged wurde)
git branch -d feature/login
```

**Workflow mit Branches:**
```bash
git checkout -b feature/login    # 1. Neuen Branch erstellen
# ... arbeiten, committen ...
git push -u origin feature/login # 2. Branch auf GitHub pushen
# 3. Auf GitHub: Pull Request erstellen
# 4. Partner reviewt und merged
git checkout main                # 5. Zurück zu main
git pull                         # 6. Neuesten Stand holen
```

---

### Aktualisieren (Änderungen vom Partner holen)

```bash
# Neuesten Stand von GitHub holen
git pull

# Wenn es Konflikte gibt (beide haben die gleiche Datei geändert):
# 1. Git zeigt an welche Dateien Konflikte haben
# 2. Öffne die Dateien in VSCode – Konflikte sind markiert
# 3. Wähle welche Version ihr behalten wollt
# 4. Dann:
git add .
git commit -m "fix: Merge-Konflikt gelöst"
git push
```

---

### Repository verwalten

```bash
# Repository klonen (für neues Teammitglied)
git clone https://github.com/USERNAME/gainly.git

# Remote-URL anzeigen
git remote -v

# Remote-URL ändern (z.B. nach Repo-Umbenennung)
git remote set-url origin https://github.com/USERNAME/neuer-name.git
```

---

## npm Befehle

### Pakete installieren

```bash
# Alle Pakete aus package.json installieren (nach git clone)
npm install

# Einzelnes Paket installieren und in package.json speichern
npm install paketname

# Beispiele die wir benutzt haben:
npm install @supabase/supabase-js
npm install react-router-dom

# Paket wieder entfernen
npm uninstall paketname
```

### Installierte Pakete anzeigen

```bash
# Alle installierten Pakete
npm list

# Nur Top-Level Pakete (übersichtlicher)
npm list --depth=0

# Prüfen ob Pakete veraltet sind
npm outdated

# Alle Pakete aktualisieren
npm update
```

---

## Vite / Dev-Server

```bash
# Dev-Server starten (mit Hot Reload)
npm run dev
# → Öffnet auf http://localhost:5173/
# → Aktualisiert sich automatisch bei Codeänderungen
# → Beenden mit Strg + C

# Produktions-Build erstellen
npm run build
# → Erstellt optimierte Dateien im dist/ Ordner

# Build lokal testen
npm run preview
# → Zeigt den Build auf http://localhost:4173/
```

---

## Dateien & Ordner

```bash
# Neuen Ordner erstellen
mkdir ordnername

# Verschachtelten Ordner erstellen (z.B. docs/database)
mkdir -p docs/database

# In einen Ordner wechseln
cd ordnername

# Einen Ordner hoch
cd ..

# Zum Home-Verzeichnis
cd ~

# Aktuellen Pfad anzeigen
pwd

# Dateien im Ordner auflisten
ls

# Dateien mit Details auflisten
ls -la

# Datei verschieben / umbenennen
mv alter-name.js neuer-name.js

# Datei kopieren
cp original.js kopie.js

# Datei löschen
rm dateiname.js

# Ordner löschen (mit Inhalt)
rm -rf ordnername
```

> ⚠️ `rm -rf` löscht ohne Nachfrage und unwiderruflich. Immer doppelt prüfen was ihr löscht.

---

## ⚠️ Häufige Gefahren & Risiken

### 1. API-Keys auf GitHub pushen

**Das Problem:** Eure `.env`-Datei enthält Supabase-Keys. Wenn die auf GitHub landen (besonders in einem öffentlichen Repo), kann jeder eure Datenbank ansprechen.

**Vermeidung:** `.env` steht in `.gitignore`. Prüft das mit:
```bash
git status
```
Die `.env`-Datei sollte dort NICHT auftauchen. Wenn sie ausgegraut ist im VSCode Explorer → alles gut.

**Falls es passiert ist:**
```bash
# .env aus Git-Historie entfernen
git rm --cached .env
git commit -m "fix: .env aus Git entfernt"
git push
```
Danach im Supabase Dashboard neue API-Keys generieren (Settings → API → Regenerate), weil die alten als kompromittiert gelten.

---

### 2. Auf den falschen Branch pushen

**Das Problem:** Ihr arbeitet versehentlich auf `main` statt auf einem Feature-Branch und pusht unfertigen Code.

**Vermeidung:** Prüft immer auf welchem Branch ihr seid:
```bash
git branch
```
Der aktive Branch hat ein `*` davor.

**Falls es passiert ist:**
```bash
# Letzten Commit von main rückgängig machen
git reset --soft HEAD~1
# Neuen Branch erstellen mit den Änderungen
git checkout -b feature/mein-feature
git commit -m "feat: Beschreibung"
git push -u origin feature/mein-feature
# Main wiederherstellen
git checkout main
git push --force
```

---

### 3. Merge-Konflikte

**Das Problem:** Zwei Personen ändern die gleiche Stelle in der gleichen Datei. Git weiß nicht welche Version richtig ist.

**So sieht ein Konflikt aus:**
```
<<<<<<< HEAD
<h1>Hello Gainly</h1>
=======
<h1>Willkommen</h1>
>>>>>>> main
```
Über `=======` = deine Version. Darunter = die Version vom Partner.

**Lösung:**
1. Öffne die Datei in VSCode – Konflikte sind farbig markiert
2. Entscheide welche Version bleibt (oder kombiniere beide)
3. Lösche die Marker (`<<<`, `===`, `>>>`)
4. Dann:
```bash
git add .
git commit -m "fix: Merge-Konflikt gelöst"
git push
```

**Vermeidung:** Immer `git pull` bevor ihr anfangt zu arbeiten. Nicht gleichzeitig an der gleichen Datei arbeiten.

---

### 4. git reset --hard (Daten unwiderruflich löschen)

**Das Problem:** `git reset --hard` löscht alle Änderungen ohne Nachfrage. Wenn ihr uncommittete Arbeit habt, ist sie weg.

**Vermeidung:** Benutzt stattdessen `--soft`:
```bash
# SICHER: Commit rückgängig, Änderungen bleiben erhalten
git reset --soft HEAD~1

# GEFÄHRLICH: Commit und alle Änderungen sind WEG
git reset --hard HEAD~1
```

---

### 5. rm -rf (Dateien unwiderruflich löschen)

**Das Problem:** `rm -rf ordnername` löscht einen Ordner mit allem Inhalt, ohne Nachfrage, ohne Papierkorb.

**Vermeidung:** Immer doppelt prüfen was ihr löscht. Im Zweifel erst mit `ls` schauen was im Ordner ist:
```bash
ls ordnername/       # Erst schauen
rm -rf ordnername/   # Dann löschen
```

---

### 6. node_modules pushen

**Das Problem:** Der `node_modules`-Ordner enthält tausende Dateien (alle installierten Pakete). Der gehört NICHT auf GitHub – er wird durch `npm install` automatisch generiert.

**Vermeidung:** `node_modules` steht in `.gitignore`. Falls ihr ihn versehentlich gepusht habt:
```bash
git rm -r --cached node_modules
git commit -m "fix: node_modules aus Git entfernt"
git push
```

---

### 7. Ohne git pull arbeiten

**Das Problem:** Dein Partner hat Änderungen gepusht. Du arbeitest ohne `git pull` an einer alten Version. Beim Pushen gibt es Konflikte oder Überschreibungen.

**Vermeidung:** Jeden Tag als erstes:
```bash
git pull
```
Dann erst arbeiten.

---

## Tastenkombinationen (VSCode Terminal)

| Kombination | Aktion |
|-------------|--------|
| Strg + ö | Terminal öffnen/schließen |
| Strg + C | Laufenden Befehl abbrechen (z.B. Dev-Server) |
| Strg + L | Terminal leeren |
| ↑ (Pfeil hoch) | Letzten Befehl wiederholen |
| Tab | Datei-/Ordnernamen auto-vervollständigen |