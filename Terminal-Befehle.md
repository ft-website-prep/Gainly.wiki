<html><head></head><body><h1>Terminal-Befehle – Nachschlagewerk</h1>
<p>Alle Befehle die ihr für die Gainly-Entwicklung braucht. Zum Nachschlagen, nicht zum Auswendiglernen.</p>
<hr>
<h2>Inhaltsverzeichnis</h2>
<ol>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#1-was-ist-das-terminal">Was ist das Terminal?</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#2-was-ist-git">Was ist Git?</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#3-git-befehle">Git Befehle</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#4-was-ist-npm">Was ist npm?</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#5-npm-befehle">npm Befehle</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#6-was-ist-vite">Was ist Vite?</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#7-vite--dev-server">Vite / Dev-Server</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#8-dateien--ordner-im-terminal">Dateien &amp; Ordner im Terminal</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#9-h%C3%A4ufige-gefahren--risiken">Häufige Gefahren &amp; Risiken</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#10-tastenkombinationen">Tastenkombinationen</a></li>
</ol>
<hr>
<h2>1. Was ist das Terminal?</h2>
<p>Das Terminal (auch "Kommandozeile" oder "Console") ist ein Textfenster in dem ihr Befehle eintippen könnt, statt mit der Maus zu klicken. In VSCode öffnet ihr es mit <strong>Strg + ö</strong> (oder oben Menü → Terminal → New Terminal).</p>
<p>Alles was ihr im Finder/Explorer mit Klicken macht (Ordner erstellen, Dateien verschieben, Programme starten) geht auch im Terminal – oft schneller. Für die Entwicklung ist es unverzichtbar, weil viele Tools nur über das Terminal funktionieren.</p>
<p>Das Terminal ist immer in einem bestimmten <strong>Ordner</strong> (Verzeichnis). Wenn ihr es in VSCode öffnet, ist es automatisch im Projektordner. Ihr könnt den aktuellen Ordner mit <code>pwd</code> anzeigen und mit <code>cd</code> wechseln.</p>
<hr>
<h2>2. Was ist Git?</h2>
<p>Git ist ein <strong>Versionskontrollsystem</strong> – es speichert die komplette Historie eures Codes. Stellt es euch vor wie "Speicherpunkte" in einem Videospiel:</p>
<ul>
<li>Ihr arbeitet am Code</li>
<li>Wenn etwas funktioniert, erstellt ihr einen <strong>Commit</strong> (= Speicherpunkt)</li>
<li>Wenn ihr etwas kaputt macht, könnt ihr zu einem alten Commit zurückkehren</li>
<li>Euer Code liegt auf <strong>GitHub</strong> (eine Website), damit beide Partner darauf zugreifen können</li>
</ul>
<p><strong>Wichtige Begriffe:</strong></p>

Begriff | Was ist das
-- | --
Repository (Repo) | Euer Projekt-Ordner, der von Git überwacht wird
Commit | Ein Speicherpunkt mit Beschreibung ("Login-Seite hinzugefügt")
Push | Commits von eurem Computer auf GitHub hochladen
Pull | Commits von GitHub auf euren Computer runterladen
Branch | Eine Kopie des Codes wo man unabhängig arbeiten kann
Merge | Zwei Branches zusammenführen
Staging | Dateien die für den nächsten Commit vorgemerkt sind
Clone | Ein Repo von GitHub auf den eigenen Computer kopieren

</body></html># Terminal-Befehle – Nachschlagewerk

Alle Befehle die ihr für die Gainly-Entwicklung braucht. Zum Nachschlagen, nicht zum Auswendiglernen.

---

## Inhaltsverzeichnis

1. [[Was ist das Terminal?](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#1-was-ist-das-terminal)](#1-was-ist-das-terminal)
2. [[Was ist Git?](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#2-was-ist-git)](#2-was-ist-git)
3. [[Git Befehle](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#3-git-befehle)](#3-git-befehle)
4. [[Was ist npm?](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#4-was-ist-npm)](#4-was-ist-npm)
5. [[npm Befehle](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#5-npm-befehle)](#5-npm-befehle)
6. [[Was ist Vite?](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#6-was-ist-vite)](#6-was-ist-vite)
7. [[Vite / Dev-Server](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#7-vite--dev-server)](#7-vite--dev-server)
8. [[Dateien & Ordner im Terminal](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#8-dateien--ordner-im-terminal)](#8-dateien--ordner-im-terminal)
9. [[Häufige Gefahren & Risiken](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#9-h%C3%A4ufige-gefahren--risiken)](#9-häufige-gefahren--risiken)
10. [[Tastenkombinationen](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#10-tastenkombinationen)](#10-tastenkombinationen)

---

## 1. Was ist das Terminal?

Das Terminal (auch "Kommandozeile" oder "Console") ist ein Textfenster in dem ihr Befehle eintippen könnt, statt mit der Maus zu klicken. In VSCode öffnet ihr es mit **Strg + ö** (oder oben Menü → Terminal → New Terminal).

Alles was ihr im Finder/Explorer mit Klicken macht (Ordner erstellen, Dateien verschieben, Programme starten) geht auch im Terminal – oft schneller. Für die Entwicklung ist es unverzichtbar, weil viele Tools nur über das Terminal funktionieren.

Das Terminal ist immer in einem bestimmten **Ordner** (Verzeichnis). Wenn ihr es in VSCode öffnet, ist es automatisch im Projektordner. Ihr könnt den aktuellen Ordner mit `pwd` anzeigen und mit `cd` wechseln.

---

## 2. Was ist Git?

Git ist ein **Versionskontrollsystem** – es speichert die komplette Historie eures Codes. Stellt es euch vor wie "Speicherpunkte" in einem Videospiel:

- Ihr arbeitet am Code
- Wenn etwas funktioniert, erstellt ihr einen **Commit** (= Speicherpunkt)
- Wenn ihr etwas kaputt macht, könnt ihr zu einem alten Commit zurückkehren
- Euer Code liegt auf **GitHub** (eine Website), damit beide Partner darauf zugreifen können

**Wichtige Begriffe:**

| Begriff | Was ist das |
|---------|-------------|
| **Repository (Repo)** | Euer Projekt-Ordner, der von Git überwacht wird |
| **Commit** | Ein Speicherpunkt mit Beschreibung ("Login-Seite hinzugefügt") |
| **Push** | Commits von eurem Computer auf GitHub hochladen |
| **Pull** | Commits von GitHub auf euren Computer runterladen |
| **Branch** | Eine Kopie des Codes wo man unabhängig arbeiten kann |
| **Merge** | Zwei Branches zusammenführen |
| **Staging** | Dateien die für den nächsten Commit vorgemerkt sind |
| **Clone** | Ein Repo von GitHub auf den eigenen Computer kopieren |

---

## 3. Git Befehle

### Täglicher Workflow

Der Standard-Flow den ihr jeden Tag benutzt:

```bash
git add .
git commit -m "Beschreibung"
git push
```

**Was macht jeder Befehl?**

```bash
# 1. Status prüfen – zeigt was geändert/neu/gelöscht wurde
git status

# 2a. ALLE Änderungen zum Commit vormerken (Staging)
git add .

# 2b. Nur eine bestimmte Datei vormerken
git add src/App.jsx

# 2c. Nur einen bestimmten Ordner vormerken
git add docs/database/

# 3. Commit erstellen – ein Speicherpunkt mit einer Beschreibung
#    Das -m steht für "message" (Nachricht)
git commit -m "feat: Login-Seite hinzugefügt"

# 4. Auf GitHub hochladen, damit dein Partner es sehen kann
git push
```

---

### Commit-Message Konventionen

Konventionen sind **Namensregeln** für Commit-Beschreibungen. Sie sind keine technische Pflicht, aber helfen enorm wenn ihr später in der Historie sucht.

Statt `"update"` oder `"stuff changed"` schreibt ihr:

| Prefix | Wann benutzen | Beispiel |
|--------|--------------|---------|
| `feat:` | Neues Feature gebaut | `git commit -m "feat: Login-Seite"` |
| `fix:` | Einen Fehler behoben | `git commit -m "fix: Streak-Counter"` |
| `docs:` | Dokumentation geändert | `git commit -m "docs: README aktualisiert"` |
| `style:` | Nur Design/CSS angepasst | `git commit -m "style: Button-Farben"` |
| `refactor:` | Code umstrukturiert (keine neue Funktion) | `git commit -m "refactor: Auth ausgelagert"` |

---

### Änderungen ansehen

```bash
# Was genau wurde geändert? (zeigt jede geänderte Zeile)
git diff

# Welche Dateien wurden geändert? (nur die Dateinamen)
git diff --name-only

# Commit-Historie anzeigen (alle bisherigen Speicherpunkte)
git log

# Kompakte Ansicht (eine Zeile pro Commit – übersichtlicher)
git log --oneline
```

---

### Änderungen rückgängig machen

```bash
# Änderungen an einer Datei verwerfen (VOR git add)
# Setzt die Datei auf den Stand des letzten Commits zurück
git checkout -- src/App.jsx

# Datei aus dem Staging entfernen (NACH git add, VOR commit)
# Die Änderungen bleiben in der Datei, sie ist nur nicht mehr vorgemerkt
git reset src/App.jsx

# Letzten Commit rückgängig machen, Änderungen BLEIBEN erhalten
# Gut wenn man z.B. die falsche Message geschrieben hat
git reset --soft HEAD~1

# ⚠️ Letzten Commit UND alle Änderungen KOMPLETT LÖSCHEN
# VORSICHT: Alles seit dem letzten Commit ist unwiderruflich weg!
git reset --hard HEAD~1
```

`HEAD~1` bedeutet "einen Commit zurück". `HEAD~3` wäre drei Commits zurück.

---

### Branches (Verzweigungen)

Branches sind **parallele Versionen** eures Codes. Stellt euch vor, ihr kopiert euer ganzes Projekt, arbeitet an der Kopie, und wenn alles funktioniert, fügt ihr es wieder zusammen. Genau das macht ein Branch – nur ohne tatsächlich Dateien zu kopieren.

**Warum Branches?** Damit ihr an neuen Features arbeiten könnt, ohne den funktionierenden Hauptcode (`main`) zu riskieren. Wenn etwas schiefgeht, löscht ihr einfach den Branch.

```bash
# Alle Branches anzeigen (* = der aktive Branch)
git branch

# Neuen Branch erstellen und reinwechseln
git checkout -b feature/login

# Zwischen Branches wechseln
git checkout main              # Zurück zum Hauptcode
git checkout feature/login     # Zum Feature-Branch

# Branch auf GitHub pushen (beim ersten Mal -u hinzufügen)
git push -u origin feature/login

# Danach reicht einfach
git push

# Branch löschen (lokal, nachdem er gemerged wurde)
git branch -d feature/login
```

**Typischer Workflow mit Branches:**
```bash
git checkout -b feature/login    # 1. Neuen Branch erstellen
# ... arbeiten, coden, testen ...
git add .                        # 2. Änderungen vormerken
git commit -m "feat: Login-Seite"# 3. Commit erstellen
git push -u origin feature/login # 4. Branch auf GitHub pushen
# 5. Auf GitHub: "Pull Request" erstellen (Vorschlag zum Zusammenführen)
# 6. Partner schaut sich den Code an und genehmigt
# 7. "Merge" klicken auf GitHub
git checkout main                # 8. Zurück zum Hauptcode
git pull                         # 9. Neuesten Stand holen (inkl. der neuen Änderungen)
```

---

### Aktualisieren (Änderungen vom Partner holen)

```bash
# Neuesten Stand von GitHub holen
# IMMER als erstes machen bevor ihr anfangt zu arbeiten!
git pull
```

Wenn dabei ein **Merge-Konflikt** auftritt (siehe Abschnitt 9 "Gefahren"), weil beide die gleiche Datei geändert haben:

```bash
# 1. Git zeigt an welche Dateien Konflikte haben
# 2. Öffne die Dateien in VSCode – Konflikte sind farbig markiert
# 3. Wähle welche Version ihr behalten wollt (oder kombiniert beide)
# 4. Speichern, dann:
git add .
git commit -m "fix: Merge-Konflikt gelöst"
git push
```

---

### Repository verwalten

```bash
# Repository klonen – für ein neues Teammitglied das zum ersten Mal
# den Code auf seinen Computer holt
git clone https://github.com/USERNAME/gainly.git

# Danach in den Ordner wechseln
cd gainly

# Remote-URL anzeigen (wo pusht/pullt Git hin?)
git remote -v

# Remote-URL ändern (z.B. wenn ihr das Repo auf GitHub umbenennt)
git remote set-url origin https://github.com/USERNAME/neuer-name.git
```

---

## 4. Was ist npm?

npm (**N**ode **P**ackage **M**anager) ist ein Paketmanager für JavaScript. Stellt es euch vor wie ein App Store für Code-Bausteine:

- Andere Entwickler haben nützliche Pakete gebaut (z.B. Supabase SDK, React Router)
- Statt das alles selbst zu programmieren, installiert ihr diese Pakete mit `npm install`
- Alle installierten Pakete stehen in der Datei `package.json`
- Die tatsächlichen Paket-Dateien liegen im Ordner `node_modules` (der wird NICHT in Git gepusht)

**Wichtig:** Wenn dein Partner das Repo klont, hat er kein `node_modules`. Er muss einmal `npm install` ausführen – dann liest npm die `package.json` und installiert alle Pakete automatisch.

---

## 5. npm Befehle

### Pakete installieren

```bash
# Alle Pakete aus package.json installieren
# Muss nach git clone einmal ausgeführt werden
npm install

# Einzelnes Paket installieren (wird automatisch in package.json gespeichert)
npm install paketname

# Beispiele die wir benutzt haben:
npm install @supabase/supabase-js    # Supabase SDK
npm install react-router-dom          # Seitennavigation

# Paket wieder entfernen
npm uninstall paketname
```

### Installierte Pakete anzeigen

```bash
# Alle installierten Pakete auflisten
npm list

# Nur die Hauptpakete (ohne deren Unter-Abhängigkeiten)
npm list --depth=0

# Prüfen ob Pakete veraltet sind
npm outdated

# Alle Pakete auf neueste Version aktualisieren
npm update
```

---

## 6. Was ist Vite?

Vite (französisch für "schnell") ist euer **Entwicklungsserver und Build-Tool**. Es macht zwei Dinge:

1. **Während der Entwicklung:** Startet einen lokalen Server auf `localhost:5173` wo ihr eure App im Browser seht. Wenn ihr Code ändert und speichert, aktualisiert sich der Browser automatisch (Hot Reload) – ihr müsst nie manuell refreshen.

2. **Für den Launch:** Erstellt eine optimierte, komprimierte Version eurer App (Build), die ihr auf einen Server hochladen könnt.

---

## 7. Vite / Dev-Server

```bash
# Dev-Server starten
npm run dev
# → Öffnet auf http://localhost:5173/
# → Diese URL im Browser öffnen um die App zu sehen
# → Aktualisiert sich automatisch bei Code-Änderungen
# → Nur auf eurem Computer sichtbar, nicht im Internet
# → Beenden mit Strg + C

# Produktions-Build erstellen (für den Launch)
npm run build
# → Erstellt optimierte Dateien im dist/ Ordner

# Build lokal testen (um zu prüfen ob der Build funktioniert)
npm run preview
# → Zeigt den Build auf http://localhost:4173/
```

---

## 8. Dateien & Ordner im Terminal

Alles was ihr im Finder/Explorer mit der Maus macht, geht auch per Befehl:

### Navigation

```bash
# Wo bin ich gerade?
pwd

# Dateien im aktuellen Ordner anzeigen
ls

# Dateien mit Details anzeigen (Größe, Datum, versteckte Dateien)
ls -la

# In einen Ordner wechseln
cd ordnername

# Einen Ordner nach oben (zurück)
cd ..

# Zum Home-Verzeichnis
cd ~
```

### Erstellen & Löschen

```bash
# Neuen Ordner erstellen
mkdir ordnername

# Verschachtelten Ordner erstellen (z.B. docs/database)
# -p erstellt alle Ordner im Pfad die noch nicht existieren
mkdir -p docs/database

# Datei verschieben ODER umbenennen (gleicher Befehl)
mv alter-name.js neuer-name.js

# Datei kopieren
cp original.js kopie.js

# Datei löschen
rm dateiname.js

# ⚠️ Ordner mit Inhalt löschen (VORSICHT: ohne Nachfrage, ohne Papierkorb!)
rm -rf ordnername
```

---

## 9. Häufige Gefahren & Risiken

### 1. API-Keys auf GitHub pushen

**Das Problem:** Eure `.env`-Datei enthält Supabase-Keys (Passwörter für eure Datenbank). Wenn die auf GitHub landen, besonders in einem öffentlichen Repo, kann jeder eure Datenbank ansprechen.

**Vermeidung:** `.env` steht in `.gitignore` – das bedeutet Git ignoriert die Datei und pusht sie nicht. Prüft das mit:
```bash
git status
```
Die `.env`-Datei sollte dort NICHT auftauchen. Wenn sie im VSCode Explorer ausgegraut dargestellt wird → alles gut, Git ignoriert sie.

**Falls es doch passiert ist:**
```bash
git rm --cached .env
git commit -m "fix: .env aus Git entfernt"
git push
```
Danach sofort im Supabase Dashboard neue API-Keys generieren (Settings → API → Regenerate), weil die alten als kompromittiert gelten.

---

### 2. Auf den falschen Branch pushen

**Das Problem:** Ihr arbeitet versehentlich auf `main` statt auf einem Feature-Branch und pusht unfertigen oder fehlerhaften Code.

**Vermeidung:** Prüft immer auf welchem Branch ihr seid:
```bash
git branch
```
Der aktive Branch hat ein `*` davor.

**Falls es passiert ist:**
```bash
git reset --soft HEAD~1              # Commit rückgängig (Änderungen bleiben)
git checkout -b feature/mein-feature # Neuen Branch erstellen
git commit -m "feat: Beschreibung"   # Dort committen
git push -u origin feature/mein-feature
git checkout main                    # Zurück zu main
git push --force                     # Main wiederherstellen
```

---

### 3. Merge-Konflikte

**Das Problem:** Zwei Personen ändern die gleiche Stelle in der gleichen Datei. Git weiß nicht welche Version richtig ist und markiert die Stellen im Code.

**Beispiel:** Adrian ändert die Überschrift zu "Willkommen", Partner ändert sie zu "Hello Gainly". Beim `git pull` sieht das so aus:

```
<<<<<<< HEAD
<h1>Hello Gainly</h1>
=======
<h1>Willkommen</h1>
>>>>>>> main
```

Alles zwischen `<<<<<<< HEAD` und `=======` ist **deine Version**.
Alles zwischen `=======` und `>>>>>>> main` ist die **Version vom Partner**.

**Lösung:**
1. Öffne die Datei in VSCode – Konflikte sind farbig markiert
2. VSCode zeigt Buttons: "Accept Current", "Accept Incoming", "Accept Both"
3. Wähle welche Version bleibt, oder schreibe eine Kombination
4. Lösche die Marker (`<<<`, `===`, `>>>`) falls sie noch da sind
5. Speichere die Datei
6. Dann:
```bash
git add .
git commit -m "fix: Merge-Konflikt gelöst"
git push
```

**Vermeidung:** Jeden Tag als erstes `git pull`. Nicht gleichzeitig an der gleichen Datei arbeiten. Kommuniziert wer gerade woran arbeitet.

---

### 4. git reset --hard (Daten unwiderruflich löschen)

**Das Problem:** `git reset --hard` löscht den letzten Commit UND alle Änderungen. Wenn ihr Code geschrieben habt der noch nicht committet war, ist er weg – ohne Möglichkeit ihn wiederherzustellen.

**Vermeidung:** Benutzt stattdessen `--soft`:
```bash
# ✅ SICHER: Commit rückgängig, aber alle Änderungen bleiben in den Dateien
git reset --soft HEAD~1

# ⛔ GEFÄHRLICH: Commit UND alle Änderungen sind unwiderruflich WEG
git reset --hard HEAD~1
```

---

### 5. rm -rf (Dateien unwiderruflich löschen)

**Das Problem:** `rm -rf ordnername` löscht einen Ordner mit allem Inhalt. Ohne Nachfrage, ohne Papierkorb, ohne Möglichkeit es rückgängig zu machen.

**Vermeidung:** Immer erst schauen was im Ordner ist, bevor ihr ihn löscht:
```bash
ls ordnername/       # Erst anschauen was drin ist
rm -rf ordnername/   # Erst dann löschen wenn ihr sicher seid
```

---

### 6. node_modules auf GitHub pushen

**Das Problem:** Der `node_modules`-Ordner enthält tausende Dateien (alle installierten Pakete). Er kann hunderte MB groß sein und gehört NICHT auf GitHub. Jeder kann ihn mit `npm install` automatisch generieren.

**Vermeidung:** `node_modules` steht in `.gitignore`. Falls ihr ihn versehentlich gepusht habt:
```bash
git rm -r --cached node_modules
git commit -m "fix: node_modules aus Git entfernt"
git push
```

---

### 7. Ohne git pull arbeiten

**Das Problem:** Dein Partner hat gestern Änderungen gepusht. Du fängst morgens an zu arbeiten ohne `git pull` zu machen. Du arbeitest an einer alten Version. Wenn du dann pushst, gibt es Konflikte oder schlimmstenfalls Überschreibungen.

**Vermeidung:** Macht es zur Gewohnheit – jeden Tag als allererstes:
```bash
git pull
```
Dann erst anfangen zu arbeiten.

---

## 10. Tastenkombinationen

### VSCode Terminal

| Kombination | Aktion |
|-------------|--------|
| Strg + ö | Terminal öffnen / schließen |
| Strg + C | Laufenden Befehl abbrechen (z.B. Dev-Server stoppen) |
| Strg + L | Terminal-Inhalt leeren |
| ↑ (Pfeil hoch) | Letzten Befehl nochmal anzeigen (mehrmals drücken = weiter zurück) |
| Tab | Datei- oder Ordnernamen automatisch vervollständigen |

### VSCode allgemein

| Kombination | Aktion |
|-------------|--------|
| Strg + S | Datei speichern |
| Strg + Z | Rückgängig machen |
| Strg + Shift + Z | Wiederherstellen |
| Strg + P | Schnell eine Datei öffnen (Dateiname eintippen) |
| Strg + Shift + P | Befehlspalette öffnen |
| Strg + B | Seitenleiste (Explorer) ein-/ausblenden |
| Strg + / | Zeile auskommentieren |<html><head></head><body><h1>Terminal-Befehle – Nachschlagewerk</h1>
<p>Alle Befehle die ihr für die Gainly-Entwicklung braucht. Zum Nachschlagen, nicht zum Auswendiglernen.</p>
<hr>
<h2>Inhaltsverzeichnis</h2>
<ol>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#1-was-ist-das-terminal">Was ist das Terminal?</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#2-was-ist-git">Was ist Git?</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#3-git-befehle">Git Befehle</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#4-was-ist-npm">Was ist npm?</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#5-npm-befehle">npm Befehle</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#6-was-ist-vite">Was ist Vite?</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#7-vite--dev-server">Vite / Dev-Server</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#8-dateien--ordner-im-terminal">Dateien &amp; Ordner im Terminal</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#9-h%C3%A4ufige-gefahren--risiken">Häufige Gefahren &amp; Risiken</a></li>
<li><a href="https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#10-tastenkombinationen">Tastenkombinationen</a></li>
</ol>
<hr>
<h2>1. Was ist das Terminal?</h2>
<p>Das Terminal (auch "Kommandozeile" oder "Console") ist ein Textfenster in dem ihr Befehle eintippen könnt, statt mit der Maus zu klicken. In VSCode öffnet ihr es mit <strong>Strg + ö</strong> (oder oben Menü → Terminal → New Terminal).</p>
<p>Alles was ihr im Finder/Explorer mit Klicken macht (Ordner erstellen, Dateien verschieben, Programme starten) geht auch im Terminal – oft schneller. Für die Entwicklung ist es unverzichtbar, weil viele Tools nur über das Terminal funktionieren.</p>
<p>Das Terminal ist immer in einem bestimmten <strong>Ordner</strong> (Verzeichnis). Wenn ihr es in VSCode öffnet, ist es automatisch im Projektordner. Ihr könnt den aktuellen Ordner mit <code>pwd</code> anzeigen und mit <code>cd</code> wechseln.</p>
<hr>
<h2>2. Was ist Git?</h2>
<p>Git ist ein <strong>Versionskontrollsystem</strong> – es speichert die komplette Historie eures Codes. Stellt es euch vor wie "Speicherpunkte" in einem Videospiel:</p>
<ul>
<li>Ihr arbeitet am Code</li>
<li>Wenn etwas funktioniert, erstellt ihr einen <strong>Commit</strong> (= Speicherpunkt)</li>
<li>Wenn ihr etwas kaputt macht, könnt ihr zu einem alten Commit zurückkehren</li>
<li>Euer Code liegt auf <strong>GitHub</strong> (eine Website), damit beide Partner darauf zugreifen können</li>
</ul>
<p><strong>Wichtige Begriffe:</strong></p>

Begriff | Was ist das
-- | --
Repository (Repo) | Euer Projekt-Ordner, der von Git überwacht wird
Commit | Ein Speicherpunkt mit Beschreibung ("Login-Seite hinzugefügt")
Push | Commits von eurem Computer auf GitHub hochladen
Pull | Commits von GitHub auf euren Computer runterladen
Branch | Eine Kopie des Codes wo man unabhängig arbeiten kann
Merge | Zwei Branches zusammenführen
Staging | Dateien die für den nächsten Commit vorgemerkt sind
Clone | Ein Repo von GitHub auf den eigenen Computer kopieren

</body></html># Terminal-Befehle – Nachschlagewerk

Alle Befehle die ihr für die Gainly-Entwicklung braucht. Zum Nachschlagen, nicht zum Auswendiglernen.

---

## Inhaltsverzeichnis

1. [[Was ist das Terminal?](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#1-was-ist-das-terminal)](#1-was-ist-das-terminal)
2. [[Was ist Git?](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#2-was-ist-git)](#2-was-ist-git)
3. [[Git Befehle](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#3-git-befehle)](#3-git-befehle)
4. [[Was ist npm?](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#4-was-ist-npm)](#4-was-ist-npm)
5. [[npm Befehle](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#5-npm-befehle)](#5-npm-befehle)
6. [[Was ist Vite?](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#6-was-ist-vite)](#6-was-ist-vite)
7. [[Vite / Dev-Server](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#7-vite--dev-server)](#7-vite--dev-server)
8. [[Dateien & Ordner im Terminal](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#8-dateien--ordner-im-terminal)](#8-dateien--ordner-im-terminal)
9. [[Häufige Gefahren & Risiken](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#9-h%C3%A4ufige-gefahren--risiken)](#9-häufige-gefahren--risiken)
10. [[Tastenkombinationen](https://claude.ai/chat/3f33bd91-a76f-4dc0-8c08-b36326b377ae#10-tastenkombinationen)](#10-tastenkombinationen)

---

## 1. Was ist das Terminal?

Das Terminal (auch "Kommandozeile" oder "Console") ist ein Textfenster in dem ihr Befehle eintippen könnt, statt mit der Maus zu klicken. In VSCode öffnet ihr es mit **Strg + ö** (oder oben Menü → Terminal → New Terminal).

Alles was ihr im Finder/Explorer mit Klicken macht (Ordner erstellen, Dateien verschieben, Programme starten) geht auch im Terminal – oft schneller. Für die Entwicklung ist es unverzichtbar, weil viele Tools nur über das Terminal funktionieren.

Das Terminal ist immer in einem bestimmten **Ordner** (Verzeichnis). Wenn ihr es in VSCode öffnet, ist es automatisch im Projektordner. Ihr könnt den aktuellen Ordner mit `pwd` anzeigen und mit `cd` wechseln.

---

## 2. Was ist Git?

Git ist ein **Versionskontrollsystem** – es speichert die komplette Historie eures Codes. Stellt es euch vor wie "Speicherpunkte" in einem Videospiel:

- Ihr arbeitet am Code
- Wenn etwas funktioniert, erstellt ihr einen **Commit** (= Speicherpunkt)
- Wenn ihr etwas kaputt macht, könnt ihr zu einem alten Commit zurückkehren
- Euer Code liegt auf **GitHub** (eine Website), damit beide Partner darauf zugreifen können

**Wichtige Begriffe:**

| Begriff | Was ist das |
|---------|-------------|
| **Repository (Repo)** | Euer Projekt-Ordner, der von Git überwacht wird |
| **Commit** | Ein Speicherpunkt mit Beschreibung ("Login-Seite hinzugefügt") |
| **Push** | Commits von eurem Computer auf GitHub hochladen |
| **Pull** | Commits von GitHub auf euren Computer runterladen |
| **Branch** | Eine Kopie des Codes wo man unabhängig arbeiten kann |
| **Merge** | Zwei Branches zusammenführen |
| **Staging** | Dateien die für den nächsten Commit vorgemerkt sind |
| **Clone** | Ein Repo von GitHub auf den eigenen Computer kopieren |

---

## 3. Git Befehle

### Täglicher Workflow

Der Standard-Flow den ihr jeden Tag benutzt:

```bash
git add .
git commit -m "Beschreibung"
git push
```

**Was macht jeder Befehl?**

```bash
# 1. Status prüfen – zeigt was geändert/neu/gelöscht wurde
git status

# 2a. ALLE Änderungen zum Commit vormerken (Staging)
git add .

# 2b. Nur eine bestimmte Datei vormerken
git add src/App.jsx

# 2c. Nur einen bestimmten Ordner vormerken
git add docs/database/

# 3. Commit erstellen – ein Speicherpunkt mit einer Beschreibung
#    Das -m steht für "message" (Nachricht)
git commit -m "feat: Login-Seite hinzugefügt"

# 4. Auf GitHub hochladen, damit dein Partner es sehen kann
git push
```

---

### Commit-Message Konventionen

Konventionen sind **Namensregeln** für Commit-Beschreibungen. Sie sind keine technische Pflicht, aber helfen enorm wenn ihr später in der Historie sucht.

Statt `"update"` oder `"stuff changed"` schreibt ihr:

| Prefix | Wann benutzen | Beispiel |
|--------|--------------|---------|
| `feat:` | Neues Feature gebaut | `git commit -m "feat: Login-Seite"` |
| `fix:` | Einen Fehler behoben | `git commit -m "fix: Streak-Counter"` |
| `docs:` | Dokumentation geändert | `git commit -m "docs: README aktualisiert"` |
| `style:` | Nur Design/CSS angepasst | `git commit -m "style: Button-Farben"` |
| `refactor:` | Code umstrukturiert (keine neue Funktion) | `git commit -m "refactor: Auth ausgelagert"` |

---

### Änderungen ansehen

```bash
# Was genau wurde geändert? (zeigt jede geänderte Zeile)
git diff

# Welche Dateien wurden geändert? (nur die Dateinamen)
git diff --name-only

# Commit-Historie anzeigen (alle bisherigen Speicherpunkte)
git log

# Kompakte Ansicht (eine Zeile pro Commit – übersichtlicher)
git log --oneline
```

---

### Änderungen rückgängig machen

```bash
# Änderungen an einer Datei verwerfen (VOR git add)
# Setzt die Datei auf den Stand des letzten Commits zurück
git checkout -- src/App.jsx

# Datei aus dem Staging entfernen (NACH git add, VOR commit)
# Die Änderungen bleiben in der Datei, sie ist nur nicht mehr vorgemerkt
git reset src/App.jsx

# Letzten Commit rückgängig machen, Änderungen BLEIBEN erhalten
# Gut wenn man z.B. die falsche Message geschrieben hat
git reset --soft HEAD~1

# ⚠️ Letzten Commit UND alle Änderungen KOMPLETT LÖSCHEN
# VORSICHT: Alles seit dem letzten Commit ist unwiderruflich weg!
git reset --hard HEAD~1
```

`HEAD~1` bedeutet "einen Commit zurück". `HEAD~3` wäre drei Commits zurück.

---

### Branches (Verzweigungen)

Branches sind **parallele Versionen** eures Codes. Stellt euch vor, ihr kopiert euer ganzes Projekt, arbeitet an der Kopie, und wenn alles funktioniert, fügt ihr es wieder zusammen. Genau das macht ein Branch – nur ohne tatsächlich Dateien zu kopieren.

**Warum Branches?** Damit ihr an neuen Features arbeiten könnt, ohne den funktionierenden Hauptcode (`main`) zu riskieren. Wenn etwas schiefgeht, löscht ihr einfach den Branch.

```bash
# Alle Branches anzeigen (* = der aktive Branch)
git branch

# Neuen Branch erstellen und reinwechseln
git checkout -b feature/login

# Zwischen Branches wechseln
git checkout main              # Zurück zum Hauptcode
git checkout feature/login     # Zum Feature-Branch

# Branch auf GitHub pushen (beim ersten Mal -u hinzufügen)
git push -u origin feature/login

# Danach reicht einfach
git push

# Branch löschen (lokal, nachdem er gemerged wurde)
git branch -d feature/login
```

**Typischer Workflow mit Branches:**
```bash
git checkout -b feature/login    # 1. Neuen Branch erstellen
# ... arbeiten, coden, testen ...
git add .                        # 2. Änderungen vormerken
git commit -m "feat: Login-Seite"# 3. Commit erstellen
git push -u origin feature/login # 4. Branch auf GitHub pushen
# 5. Auf GitHub: "Pull Request" erstellen (Vorschlag zum Zusammenführen)
# 6. Partner schaut sich den Code an und genehmigt
# 7. "Merge" klicken auf GitHub
git checkout main                # 8. Zurück zum Hauptcode
git pull                         # 9. Neuesten Stand holen (inkl. der neuen Änderungen)
```

---

### Aktualisieren (Änderungen vom Partner holen)

```bash
# Neuesten Stand von GitHub holen
# IMMER als erstes machen bevor ihr anfangt zu arbeiten!
git pull
```

Wenn dabei ein **Merge-Konflikt** auftritt (siehe Abschnitt 9 "Gefahren"), weil beide die gleiche Datei geändert haben:

```bash
# 1. Git zeigt an welche Dateien Konflikte haben
# 2. Öffne die Dateien in VSCode – Konflikte sind farbig markiert
# 3. Wähle welche Version ihr behalten wollt (oder kombiniert beide)
# 4. Speichern, dann:
git add .
git commit -m "fix: Merge-Konflikt gelöst"
git push
```

---

### Repository verwalten

```bash
# Repository klonen – für ein neues Teammitglied das zum ersten Mal
# den Code auf seinen Computer holt
git clone https://github.com/USERNAME/gainly.git

# Danach in den Ordner wechseln
cd gainly

# Remote-URL anzeigen (wo pusht/pullt Git hin?)
git remote -v

# Remote-URL ändern (z.B. wenn ihr das Repo auf GitHub umbenennt)
git remote set-url origin https://github.com/USERNAME/neuer-name.git
```

---

## 4. Was ist npm?

npm (**N**ode **P**ackage **M**anager) ist ein Paketmanager für JavaScript. Stellt es euch vor wie ein App Store für Code-Bausteine:

- Andere Entwickler haben nützliche Pakete gebaut (z.B. Supabase SDK, React Router)
- Statt das alles selbst zu programmieren, installiert ihr diese Pakete mit `npm install`
- Alle installierten Pakete stehen in der Datei `package.json`
- Die tatsächlichen Paket-Dateien liegen im Ordner `node_modules` (der wird NICHT in Git gepusht)

**Wichtig:** Wenn dein Partner das Repo klont, hat er kein `node_modules`. Er muss einmal `npm install` ausführen – dann liest npm die `package.json` und installiert alle Pakete automatisch.

---

## 5. npm Befehle

### Pakete installieren

```bash
# Alle Pakete aus package.json installieren
# Muss nach git clone einmal ausgeführt werden
npm install

# Einzelnes Paket installieren (wird automatisch in package.json gespeichert)
npm install paketname

# Beispiele die wir benutzt haben:
npm install @supabase/supabase-js    # Supabase SDK
npm install react-router-dom          # Seitennavigation

# Paket wieder entfernen
npm uninstall paketname
```

### Installierte Pakete anzeigen

```bash
# Alle installierten Pakete auflisten
npm list

# Nur die Hauptpakete (ohne deren Unter-Abhängigkeiten)
npm list --depth=0

# Prüfen ob Pakete veraltet sind
npm outdated

# Alle Pakete auf neueste Version aktualisieren
npm update
```

---

## 6. Was ist Vite?

Vite (französisch für "schnell") ist euer **Entwicklungsserver und Build-Tool**. Es macht zwei Dinge:

1. **Während der Entwicklung:** Startet einen lokalen Server auf `localhost:5173` wo ihr eure App im Browser seht. Wenn ihr Code ändert und speichert, aktualisiert sich der Browser automatisch (Hot Reload) – ihr müsst nie manuell refreshen.

2. **Für den Launch:** Erstellt eine optimierte, komprimierte Version eurer App (Build), die ihr auf einen Server hochladen könnt.

---

## 7. Vite / Dev-Server

```bash
# Dev-Server starten
npm run dev
# → Öffnet auf http://localhost:5173/
# → Diese URL im Browser öffnen um die App zu sehen
# → Aktualisiert sich automatisch bei Code-Änderungen
# → Nur auf eurem Computer sichtbar, nicht im Internet
# → Beenden mit Strg + C

# Produktions-Build erstellen (für den Launch)
npm run build
# → Erstellt optimierte Dateien im dist/ Ordner

# Build lokal testen (um zu prüfen ob der Build funktioniert)
npm run preview
# → Zeigt den Build auf http://localhost:4173/
```

---

## 8. Dateien & Ordner im Terminal

Alles was ihr im Finder/Explorer mit der Maus macht, geht auch per Befehl:

### Navigation

```bash
# Wo bin ich gerade?
pwd

# Dateien im aktuellen Ordner anzeigen
ls

# Dateien mit Details anzeigen (Größe, Datum, versteckte Dateien)
ls -la

# In einen Ordner wechseln
cd ordnername

# Einen Ordner nach oben (zurück)
cd ..

# Zum Home-Verzeichnis
cd ~
```

### Erstellen & Löschen

```bash
# Neuen Ordner erstellen
mkdir ordnername

# Verschachtelten Ordner erstellen (z.B. docs/database)
# -p erstellt alle Ordner im Pfad die noch nicht existieren
mkdir -p docs/database

# Datei verschieben ODER umbenennen (gleicher Befehl)
mv alter-name.js neuer-name.js

# Datei kopieren
cp original.js kopie.js

# Datei löschen
rm dateiname.js

# ⚠️ Ordner mit Inhalt löschen (VORSICHT: ohne Nachfrage, ohne Papierkorb!)
rm -rf ordnername
```

---

## 9. Häufige Gefahren & Risiken

### 1. API-Keys auf GitHub pushen

**Das Problem:** Eure `.env`-Datei enthält Supabase-Keys (Passwörter für eure Datenbank). Wenn die auf GitHub landen, besonders in einem öffentlichen Repo, kann jeder eure Datenbank ansprechen.

**Vermeidung:** `.env` steht in `.gitignore` – das bedeutet Git ignoriert die Datei und pusht sie nicht. Prüft das mit:
```bash
git status
```
Die `.env`-Datei sollte dort NICHT auftauchen. Wenn sie im VSCode Explorer ausgegraut dargestellt wird → alles gut, Git ignoriert sie.

**Falls es doch passiert ist:**
```bash
git rm --cached .env
git commit -m "fix: .env aus Git entfernt"
git push
```
Danach sofort im Supabase Dashboard neue API-Keys generieren (Settings → API → Regenerate), weil die alten als kompromittiert gelten.

---

### 2. Auf den falschen Branch pushen

**Das Problem:** Ihr arbeitet versehentlich auf `main` statt auf einem Feature-Branch und pusht unfertigen oder fehlerhaften Code.

**Vermeidung:** Prüft immer auf welchem Branch ihr seid:
```bash
git branch
```
Der aktive Branch hat ein `*` davor.

**Falls es passiert ist:**
```bash
git reset --soft HEAD~1              # Commit rückgängig (Änderungen bleiben)
git checkout -b feature/mein-feature # Neuen Branch erstellen
git commit -m "feat: Beschreibung"   # Dort committen
git push -u origin feature/mein-feature
git checkout main                    # Zurück zu main
git push --force                     # Main wiederherstellen
```

---

### 3. Merge-Konflikte

**Das Problem:** Zwei Personen ändern die gleiche Stelle in der gleichen Datei. Git weiß nicht welche Version richtig ist und markiert die Stellen im Code.

**Beispiel:** Adrian ändert die Überschrift zu "Willkommen", Partner ändert sie zu "Hello Gainly". Beim `git pull` sieht das so aus:

```
<<<<<<< HEAD
<h1>Hello Gainly</h1>
=======
<h1>Willkommen</h1>
>>>>>>> main
```

Alles zwischen `<<<<<<< HEAD` und `=======` ist **deine Version**.
Alles zwischen `=======` und `>>>>>>> main` ist die **Version vom Partner**.

**Lösung:**
1. Öffne die Datei in VSCode – Konflikte sind farbig markiert
2. VSCode zeigt Buttons: "Accept Current", "Accept Incoming", "Accept Both"
3. Wähle welche Version bleibt, oder schreibe eine Kombination
4. Lösche die Marker (`<<<`, `===`, `>>>`) falls sie noch da sind
5. Speichere die Datei
6. Dann:
```bash
git add .
git commit -m "fix: Merge-Konflikt gelöst"
git push
```

**Vermeidung:** Jeden Tag als erstes `git pull`. Nicht gleichzeitig an der gleichen Datei arbeiten. Kommuniziert wer gerade woran arbeitet.

---

### 4. git reset --hard (Daten unwiderruflich löschen)

**Das Problem:** `git reset --hard` löscht den letzten Commit UND alle Änderungen. Wenn ihr Code geschrieben habt der noch nicht committet war, ist er weg – ohne Möglichkeit ihn wiederherzustellen.

**Vermeidung:** Benutzt stattdessen `--soft`:
```bash
# ✅ SICHER: Commit rückgängig, aber alle Änderungen bleiben in den Dateien
git reset --soft HEAD~1

# ⛔ GEFÄHRLICH: Commit UND alle Änderungen sind unwiderruflich WEG
git reset --hard HEAD~1
```

---

### 5. rm -rf (Dateien unwiderruflich löschen)

**Das Problem:** `rm -rf ordnername` löscht einen Ordner mit allem Inhalt. Ohne Nachfrage, ohne Papierkorb, ohne Möglichkeit es rückgängig zu machen.

**Vermeidung:** Immer erst schauen was im Ordner ist, bevor ihr ihn löscht:
```bash
ls ordnername/       # Erst anschauen was drin ist
rm -rf ordnername/   # Erst dann löschen wenn ihr sicher seid
```

---

### 6. node_modules auf GitHub pushen

**Das Problem:** Der `node_modules`-Ordner enthält tausende Dateien (alle installierten Pakete). Er kann hunderte MB groß sein und gehört NICHT auf GitHub. Jeder kann ihn mit `npm install` automatisch generieren.

**Vermeidung:** `node_modules` steht in `.gitignore`. Falls ihr ihn versehentlich gepusht habt:
```bash
git rm -r --cached node_modules
git commit -m "fix: node_modules aus Git entfernt"
git push
```

---

### 7. Ohne git pull arbeiten

**Das Problem:** Dein Partner hat gestern Änderungen gepusht. Du fängst morgens an zu arbeiten ohne `git pull` zu machen. Du arbeitest an einer alten Version. Wenn du dann pushst, gibt es Konflikte oder schlimmstenfalls Überschreibungen.

**Vermeidung:** Macht es zur Gewohnheit – jeden Tag als allererstes:
```bash
git pull
```
Dann erst anfangen zu arbeiten.

---

## 10. Tastenkombinationen

### VSCode Terminal

| Kombination | Aktion |
|-------------|--------|
| Strg + ö | Terminal öffnen / schließen |
| Strg + C | Laufenden Befehl abbrechen (z.B. Dev-Server stoppen) |
| Strg + L | Terminal-Inhalt leeren |
| ↑ (Pfeil hoch) | Letzten Befehl nochmal anzeigen (mehrmals drücken = weiter zurück) |
| Tab | Datei- oder Ordnernamen automatisch vervollständigen |

### VSCode allgemein

| Kombination | Aktion |
|-------------|--------|
| Strg + S | Datei speichern |
| Strg + Z | Rückgängig machen |
| Strg + Shift + Z | Wiederherstellen |
| Strg + P | Schnell eine Datei öffnen (Dateiname eintippen) |
| Strg + Shift + P | Befehlspalette öffnen |
| Strg + B | Seitenleiste (Explorer) ein-/ausblenden |
| Strg + / | Zeile auskommentieren |