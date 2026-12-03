# 🦆 ducklingRepo

Offizielles Arch Linux Paket-Repository für **ducklingOS**, gehostet über **GitHub Pages** und automatisiert per **GitHub Actions** (`x86_64`).

---

## 📁 Verzeichnisstruktur

```text
ducklingRepo/
├── .github/
│   └── workflows/
│       └── build-repo.yml        # Baut PKGBUILDs in archlinux:latest & deployt auf gh-pages
├── packages/
│   └── hello-duckling/
│       └── PKGBUILD              # Beispiel-Paket zum Testen des Workflows
├── .gitignore
└── README.md
```

---

## ⚙️ Einmalige GitHub-Einstellungen

Bevor der Workflow erfolgreich auf GitHub Pages deployen kann, müssen im Repository auf GitHub (**`The-duckling-Group/ducklingRepo`**) zwei Einstellungen aktiviert werden:

### 1. Workflow-Berechtigungen (Read and write)
1. Öffne das Repository auf GitHub → **Settings** → **Actions** → **General**.
2. Scrolle nach unten zu **Workflow permissions**.
3. Wähle **Read and write permissions** aus und klicke auf **Save**.

> Dadurch darf `GITHUB_TOKEN` (bzw. `peaceiris/actions-gh-pages`) den Branch `gh-pages` anlegen und aktualisieren.

### 2. GitHub Pages auf `gh-pages` Branch stellen
1. Öffne **Settings** → **Pages**.
2. Wähle unter **Build and deployment** → **Source**: **Deploy from a branch**.
3. Wähle als **Branch**: `gh-pages` und Ordner `/ (root)`, dann klicke auf **Save**.

> **Hinweis:** Der Branch `gh-pages` wird beim ersten erfolgreichen Lauf von `Build & Deploy ducklingRepo` automatisch erstellt. Danach kannst du ihn in den Pages-Einstellungen auswählen (falls er noch nicht existiert, starte zuerst den Workflow unter **Actions** → **Run workflow**).

---

## 📦 Repository in ducklingOS / Arch Linux einbinden

Füge folgenden Block am Ende deiner `/etc/pacman.conf` hinzu:

```ini
[ducklingRepo]
SigLevel = Optional TrustAll
Server = https://the-duckling-group.github.io/ducklingRepo/$arch
```

Anschließend die Paketdatenbank synchronisieren und das Beispiel-Paket testen:

```bash
sudo pacman -Syu
sudo pacman -S hello-duckling
hello-duckling
```

---

## 🛠️ Neue Pakete hinzufügen

1. Erstelle einen neuen Unterordner unter `packages/<paketname>/` mit deiner `PKGBUILD`-Datei (und ggf. zugehörigen Quelldateien/Patches).
2. Committe und pushe die Änderungen auf `main`.
3. GitHub Actions baut das Paket automatisch im `archlinux:latest` Container als Non-Root-User (`builder`), führt es mit bestehenden Paketen auf `gh-pages` zusammen, aktualisiert `ducklingRepo.db.tar.gz` via `repo-add` und veröffentlicht alles via Force-Push (`force_orphan: true`) ohne wachsende Git-Historie auf `gh-pages`.
