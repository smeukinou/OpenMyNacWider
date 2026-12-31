<p align="center">
  <img src="docs/assets/wider-logo.png" alt="OpenMyNacWider" width="160">
</p>

<h1 align="center">OpenMyNacWider</h1>

<p align="center">
  <strong><a href="#english">🇬🇧 English</a></strong> · <a href="#francais">🇫🇷 Français</a> · <a href="https://ko-fi.com/smeukinou">☕ Support on Ko-fi</a>
</p>

---

<a id="english"></a>

Desktop application (Windows / macOS, Tauri 2 + Rust) to install, configure,
update, and uninstall
[AugmentedNacWave4](https://github.com/smeukinou/AugmentedNacWave4) enhancements
on a PSA NAC Wave 4 already rooted with [`open-my-nac`](https://github.com/ludwig-v/open-my-nac) by **vlud**.

- **Multilingual EN / FR** (application + manifests, automatic detection based on system language, instant switching via the flags in the header)
- **Declarative manifests** in `pack/manifests/` (icons, descriptions, dates, system and inter-module prerequisites, detection, operations)
- **100% local externalized pack**: distributed in a single `augmented-nac-wave4.nacpack` file automatically loaded from the current directory or next to the executable, or manually selected via the file picker (remote updates are currently disabled)
- **Persistent data on the NAC** stored in `/Data/mnt-wt/open-my-nac-wider` (temporary files, locks, and operation logs kept in RAM in `/tmp/open-my-nac-wider` to preserve flash memory)

---

## Preview

<p align="center">
  <img src="screenshots/shot2.png" alt="OpenMyNacWider main modules view" width="760">
</p>

<p align="center">
  <img src="screenshots/shot1.png" alt="Module settings in OpenMyNacWider" width="760">
</p>

---

## Download Ready-to-Use Release (GitHub Releases)

If you simply want to use the application without building it from source:

1. Open the **[Releases](https://github.com/smeukinou/OpenMyNacWider/releases)** page of the GitHub repository (also accessible from the **Releases** section in the right sidebar on GitHub).
2. Under the latest release (*Latest*), download the `OpenMyNacWider-Windows-v<version>.zip` archive (and optionally `SHA256SUMS.txt` to verify the checksum with `Get-FileHash`).
3. Extract the entire archive on your PC, keeping `OpenMyNacWider.exe` and `augmented-nac-wave4.nacpack` in the same folder.
4. Connect your PC to the NAC network (`192.168.4.2` on the `open-my-nac` board Wi-Fi, or the NAC's IP address on your home network), then launch `OpenMyNacWider.exe`.

> **Updating only the pack**: the `augmented-nac-wave4.nacpack` file is also published separately in the **Assets** of each release. Simply replace the `.nacpack` file next to `OpenMyNacWider.exe` (or select it in **Settings → Choose a `.nacpack` file…**).

---

## Repository Structure

```text
open-my-nac-wider/
├── pack/          # AugmentedNacWave4 manifests + .nacpack builder (no Rust required)
├── desktop/       # Tauri desktop application (src-tauri/, ui/, runner/job.sh)
└── tools/         # Release ZIP + SHA256SUMS.txt generator
```

---

## Prerequisites

- **Rooted NAC Wave 4**: your NAC must already be rooted with SSH access enabled using **[open-my-nac](https://github.com/ludwig-v/open-my-nac)** by **vlud**.
- **Node.js ≥ 18** (no `npm` dependencies to install) — to build the `.nacpack` and the release ZIP
- **Stable Rust** + Tauri 2 prerequisites — only required to compile the desktop application
- **OpenSSH** (`ssh`, `ssh-keygen`, included by default on Windows 10/11 and macOS) — to run the application

---

## 1. Rebuild or Update the `.nacpack` Pack

> No recompilation of the desktop application is required to update AugmentedNacWave4.

```powershell
# Rebuild from the commit pinned in pack/manifests/pack.json
node pack/build_pack.mjs

# Automatically fetch the latest commit from smeukinou/AugmentedNacWave4 and rebuild
node pack/build_pack.mjs --latest

# Rebuild from a specific GitHub commit
node pack/build_pack.mjs --commit <sha>

# Rebuild from a local clone of AugmentedNacWave4 (offline)
node pack/build_pack.mjs --local C:\path\to\AugmentedNacWave4

# Optional: copy the .nacpack directly next to the release executable
node pack/build_pack.mjs --sync-dir desktop/src-tauri/target/release
```

Generated file: `pack/dist/augmented-nac-wave4.nacpack`.

---

## 2. Run, Test, and Rebuild the Desktop Application

```powershell
# Run in development mode (automatically loads pack/dist/augmented-nac-wave4.nacpack)
cd desktop/src-tauri
cargo run

# Run Rust unit tests
cd desktop/src-tauri
cargo test

# Build the release executable (desktop/src-tauri/target/release/OpenMyNacWider.exe)
cd desktop/src-tauri
cargo build --release
```

---

## 3. Generate the Release ZIP

From the repository root:

```powershell
# Assemble the ZIP from the already-built .nacpack and exe (builds whatever is missing)
node tools/build_release_zip.mjs

# Rebuild everything at once (pack + release exe + ZIP)
node tools/build_release_zip.mjs --all

# Fetch the latest AugmentedNacWave4, rebuild the pack, and regenerate the ZIP
node tools/build_release_zip.mjs --latest

# Rebuild only the pack or only the exe before zipping
node tools/build_release_zip.mjs --build-pack
node tools/build_release_zip.mjs --build-exe
```

Files generated in `release/` (ready to distribute or publish on GitHub Releases):
- `release/OpenMyNacWider-Windows-v<version>.zip` — contains `OpenMyNacWider.exe`, `augmented-nac-wave4.nacpack`, and `README.txt` (FR/EN)
- `release/augmented-nac-wave4.nacpack` — standalone copy for direct updates from the application
- `release/SHA256SUMS.txt` — SHA-256 checksums

---

## 4. Local Distribution & Icons

- **Loading the pack**: place `augmented-nac-wave4.nacpack` in the current directory or next to `OpenMyNacWider.exe` (automatically loaded on startup), or click **Choose a `.nacpack` file…** in **Settings** to import a file from another location. *(Online updates via GitHub Releases are currently disabled.)*
- **Regenerate icons from `wider.png`**:
  ```powershell
  node tools/generate_icons.mjs
  ```

---

## 5. Add or Modify a Module in `pack/manifests/`

- Main manifest: `pack/manifests/pack.json` (`languages: ["fr", "en"]`, `modules` list, global `prerequisites`).
- Sub-module manifests: `pack/manifests/modules/<id>/manifest.json` (and any specific scripts in `files/`).
- All text fields use the symmetric `{ "fr": "...", "en": "..." }` format. `node pack/build_pack.mjs` automatically validates that no translation is missing before generating the `.nacpack`.

Detailed technical documentation:
- [docs/manifests.md](docs/manifests.md) — full manifest format, `LocalizedText`, prerequisites, detection, `verify` auto-adoption, and `.nacpack` structure
- [docs/nac-architecture.md](docs/nac-architecture.md) — how `job.sh` works, RAM (`/tmp`) vs. Flash (`/Data/mnt-wt/open-my-nac-wider/`) separation, and persisted files
- [desktop/README.md](desktop/README.md) — Tauri desktop application details

> **Support:** [Buy me a coffee on Ko-fi](https://ko-fi.com/smeukinou)

---

<a id="francais"></a>

<p align="center">
  <a href="#english">🇬🇧 English</a> · <strong>🇫🇷 Français</strong> · <a href="https://ko-fi.com/smeukinou">☕ Soutenir sur Ko-fi</a>
</p>

Application desktop (Windows / macOS, Tauri 2 + Rust) pour installer, configurer,
mettre à jour et désinstaller les améliorations
[AugmentedNacWave4](https://github.com/smeukinou/AugmentedNacWave4) sur un PSA
NAC Wave 4 déjà rooté avec [`open-my-nac`](https://github.com/ludwig-v/open-my-nac) de **vlud**.

- **Multilingue FR / EN** (application + manifests, détection automatique selon la langue du système, changement instantané via les drapeaux dans l'en-tête)
- **Manifests déclaratifs** dans `pack/manifests/` (icônes, descriptions, dates, prérequis système et inter-modules, détection, opérations)
- **Pack externalisé 100 % local** : distribué dans un fichier unique `augmented-nac-wave4.nacpack` lu automatiquement dans le répertoire courant ou à côté de l'exécutable, ou sélectionné manuellement via le sélecteur de fichier (mises à jour à distance désactivées pour le moment)
- **Données persistantes sur le NAC** stockées dans `/Data/mnt-wt/open-my-nac-wider` (fichiers temporaires, verrous et journaux d'opérations en RAM dans `/tmp/open-my-nac-wider` pour préserver la flash)

---

## Aperçu

<p align="center">
  <img src="screenshots/shot2.png" alt="Vue principale des modules OpenMyNacWider" width="760">
</p>

<p align="center">
  <img src="screenshots/shot1.png" alt="Réglages d'un module dans OpenMyNacWider" width="760">
</p>

---

## Télécharger la version prête à l'emploi (GitHub Releases)

Si vous souhaitez simplement utiliser l'application sans la compiler :

1. Ouvrez la page **[Releases](https://github.com/smeukinou/OpenMyNacWider/releases)** du dépôt GitHub (accessible aussi depuis la section **Releases** dans la colonne de droite sur GitHub).
2. Dans la dernière version (*Latest*), téléchargez l'archive `OpenMyNacWider-Windows-v<version>.zip` (et éventuellement `SHA256SUMS.txt` pour vérifier l'empreinte avec `Get-FileHash`).
3. Décompressez tout le contenu de l'archive sur votre PC en conservant `OpenMyNacWider.exe` et `augmented-nac-wave4.nacpack` dans le même dossier.
4. Connectez votre PC au réseau du NAC (`192.168.4.2` sur le Wi-Fi de la carte `open-my-nac`, ou l'adresse IP du NAC sur votre réseau domestique), puis lancez `OpenMyNacWider.exe`.

> **Mettre à jour uniquement le pack** : le fichier `augmented-nac-wave4.nacpack` est aussi publié séparément dans les fichiers (*Assets*) de chaque release. Il suffit de remplacer le `.nacpack` à côté de `OpenMyNacWider.exe` (ou de le sélectionner dans **Réglages → Choisir un fichier `.nacpack`…**).

---

## Arborescence du dépôt

```text
open-my-nac-wider/
├── pack/          # Manifests AugmentedNacWave4 + builder .nacpack (sans Rust)
├── desktop/       # Application desktop Tauri (src-tauri/, ui/, runner/job.sh)
└── tools/         # Générateur de release ZIP + SHA256SUMS.txt
```

---

## Prérequis

- **NAC Wave 4 rooté** : votre NAC doit déjà avoir été rooté (avec accès SSH actif) à l'aide de **[open-my-nac](https://github.com/ludwig-v/open-my-nac)** de **vlud**.
- **Node.js ≥ 18** (aucune dépendance `npm` à installer) — pour construire le `.nacpack` et le ZIP de release
- **Rust stable** + prérequis Tauri 2 — uniquement pour compiler l'application desktop
- **OpenSSH** (`ssh`, `ssh-keygen`, inclus par défaut sur Windows 10/11 et macOS) — pour exécuter l'application

---

## 1. Reconstruire ou mettre à jour le pack `.nacpack`

> Aucune recompilation de l'application desktop n'est nécessaire pour mettre à jour AugmentedNacWave4.

```powershell
# Reconstruire depuis le commit épinglé dans pack/manifests/pack.json
node pack/build_pack.mjs

# Récupérer automatiquement le dernier commit de smeukinou/AugmentedNacWave4 et reconstruire
node pack/build_pack.mjs --latest

# Reconstruire depuis un commit GitHub précis
node pack/build_pack.mjs --commit <sha>

# Reconstruire depuis un clone local d'AugmentedNacWave4 (sans réseau)
node pack/build_pack.mjs --local C:\chemin\vers\AugmentedNacWave4

# Optionnel : copier directement le .nacpack à côté de l'exe release
node pack/build_pack.mjs --sync-dir desktop/src-tauri/target/release
```

Fichier généré : `pack/dist/augmented-nac-wave4.nacpack`.

---

## 2. Lancer, tester et recompiler l'application desktop

```powershell
# Lancer en mode développement (charge automatiquement pack/dist/augmented-nac-wave4.nacpack)
cd desktop/src-tauri
cargo run

# Lancer les tests unitaires Rust
cd desktop/src-tauri
cargo test

# Compiler l'exécutable release (desktop/src-tauri/target/release/OpenMyNacWider.exe)
cd desktop/src-tauri
cargo build --release
```

---

## 3. Générer le ZIP de release

Depuis la racine du dépôt :

```powershell
# Assembler le ZIP à partir du .nacpack et de l'exe déjà construits (construit ce qui manque)
node tools/build_release_zip.mjs

# Tout reconstruire d'un coup (pack + exe release + ZIP)
node tools/build_release_zip.mjs --all

# Récupérer le dernier AugmentedNacWave4, reconstruire le pack et régénérer le ZIP
node tools/build_release_zip.mjs --latest

# Reconstruire uniquement le pack ou uniquement l'exe avant de zipper
node tools/build_release_zip.mjs --build-pack
node tools/build_release_zip.mjs --build-exe
```

Fichiers générés dans `release/` (prêts à distribuer ou publier sur GitHub Releases) :
- `release/OpenMyNacWider-Windows-v<version>.zip` — contient `OpenMyNacWider.exe`, `augmented-nac-wave4.nacpack` et `README.txt` (FR/EN)
- `release/augmented-nac-wave4.nacpack` — copie autonome pour les mises à jour directes depuis l'application
- `release/SHA256SUMS.txt` — empreintes SHA-256

---

## 4. Distribution locale & icônes

- **Chargement du pack** : placez `augmented-nac-wave4.nacpack` dans le répertoire courant ou à côté de `OpenMyNacWider.exe` (chargement automatique au démarrage), ou cliquez sur **Choisir un fichier `.nacpack`…** dans **Réglages** pour importer un fichier situé ailleurs. *(Les mises à jour en ligne via GitHub Releases sont désactivées pour le moment.)*
- **Régénérer les icônes depuis `wider.png`** :
  ```powershell
  node tools/generate_icons.mjs
  ```

---

## 5. Ajouter ou modifier un module dans `pack/manifests/`

- Manifest principal : `pack/manifests/pack.json` (`languages: ["fr", "en"]`, liste `modules`, `prerequisites` globaux).
- Manifests de sous-modules : `pack/manifests/modules/<id>/manifest.json` (et scripts spécifiques éventuels dans `files/`).
- Tous les champs textuels utilisent le format symétrique `{ "fr": "...", "en": "..." }`. `node pack/build_pack.mjs` valide automatiquement qu'aucune traduction ne manque avant de générer le `.nacpack`.

Documentation technique détaillée :
- [docs/manifests.md](docs/manifests.md) — format complet des manifests, `LocalizedText`, prérequis, détection, auto-adoption `verify` et structure `.nacpack`
- [docs/nac-architecture.md](docs/nac-architecture.md) — fonctionnement de `job.sh`, séparation RAM (`/tmp`) vs Flash (`/Data/mnt-wt/open-my-nac-wider/`) et fichiers persistés
- [desktop/README.md](desktop/README.md) — détails de l'application desktop Tauri

> **Soutien :** [M'offrir un café sur Ko-fi](https://ko-fi.com/smeukinou)
