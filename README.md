<p align="center">
  <img src="docs/assets/wider-logo.png" alt="OpenMyNacWider" width="160">
</p>

<h1 align="center">OpenMyNacWider</h1>

<p align="center">
  <strong><a href="#english">🇬🇧 English</a></strong> · <a href="#francais">🇫🇷 Français</a>
</p>

---

<a id="english"></a>

> ☕ **Support the project:** [Buy me a coffee on Ko-fi](https://ko-fi.com/smeukinou)

Desktop app (Windows / macOS, Tauri 2 + Rust) to install, configure, update, and uninstall [AugmentedNacWave4](https://github.com/smeukinou/AugmentedNacWave4) mods on a PSA NAC Wave 4 already rooted with `open-my-nac`.

- Bilingual EN / FR UI and manifests (follows system language, switchable from the header flags).
- Declarative manifests in `pack/manifests/` (icons, descriptions, dates, prerequisites, detection, operations).
- Local externalized pack: reads `augmented-nac-wave4.nacpack` from the working directory, next to the executable, or via the file picker (online updates are currently disabled).
- Persistent data on the NAC stored in `/Data/mnt-wt/open-my-nac-wider`; temporary files, locks, and logs stay in RAM under `/tmp/open-my-nac-wider` to avoid flash wear.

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

1. Open **[Releases](https://github.com/smeukinou/OpenMyNacWider/releases)** on GitHub.
2. Download `OpenMyNacWider-Windows-v<version>.zip` from the latest release (and optionally `SHA256SUMS.txt` to verify with `Get-FileHash`).
3. Extract the archive keeping `OpenMyNacWider.exe` and `augmented-nac-wave4.nacpack` in the same folder.
4. Connect your PC to the NAC network (`192.168.4.2` on the `open-my-nac` Wi-Fi, or the NAC IP on your local network) and run `OpenMyNacWider.exe`.

> Updating only the pack: `augmented-nac-wave4.nacpack` is also attached to each release. Replace the `.nacpack` next to `OpenMyNacWider.exe` or pick it in **Settings → Choose a `.nacpack` file…**.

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

- **Node.js ≥ 18** (no `npm` dependencies) to build `.nacpack` and release ZIPs.
- **Stable Rust** + Tauri 2 prerequisites (only if compiling the desktop app).
- **OpenSSH** (`ssh`, `ssh-keygen`, included on Windows 10/11 and macOS) to run the app.

---

## 1. Rebuild or Update the `.nacpack` Pack

> Recompiling the desktop app is not required when updating AugmentedNacWave4.

```powershell
# Rebuild from the commit pinned in pack/manifests/pack.json
node pack/build_pack.mjs

# Fetch the latest commit from smeukinou/AugmentedNacWave4 and rebuild
node pack/build_pack.mjs --latest

# Rebuild from a specific GitHub commit
node pack/build_pack.mjs --commit <sha>

# Rebuild from a local clone of AugmentedNacWave4 (offline)
node pack/build_pack.mjs --local C:\path\to\AugmentedNacWave4

# Optional: copy .nacpack next to the release executable
node pack/build_pack.mjs --sync-dir desktop/src-tauri/target/release
```

Output: `pack/dist/augmented-nac-wave4.nacpack`.

---

## 2. Run, Test, and Rebuild the Desktop Application

```powershell
# Development mode (loads pack/dist/augmented-nac-wave4.nacpack)
cd desktop/src-tauri
cargo run

# Rust unit tests
cd desktop/src-tauri
cargo test

# Release build (desktop/src-tauri/target/release/OpenMyNacWider.exe)
cd desktop/src-tauri
cargo build --release
```

---

## 3. Generate the Release ZIP

From the repository root:

```powershell
# Zip existing .nacpack and exe (builds anything missing)
node tools/build_release_zip.mjs

# Rebuild everything (pack + release exe + ZIP)
node tools/build_release_zip.mjs --all

# Pull latest AugmentedNacWave4, rebuild pack, and regenerate ZIP
node tools/build_release_zip.mjs --latest

# Rebuild only the pack or only the exe before zipping
node tools/build_release_zip.mjs --build-pack
node tools/build_release_zip.mjs --build-exe
```

Generated in `release/`:
- `release/OpenMyNacWider-Windows-v<version>.zip` (`OpenMyNacWider.exe`, `augmented-nac-wave4.nacpack`, `README.txt`)
- `release/augmented-nac-wave4.nacpack`
- `release/SHA256SUMS.txt`

---

## 4. Local Distribution & Icons

- Place `augmented-nac-wave4.nacpack` in the working directory or next to `OpenMyNacWider.exe`, or load it via **Settings → Choose a `.nacpack` file…**.
- Regenerate icons from `wider.png`:
  ```powershell
  node tools/generate_icons.mjs
  ```

---

## 5. Add or Modify a Module in `pack/manifests/`

- Main manifest: `pack/manifests/pack.json` (`languages: ["fr", "en"]`, `modules`, global `prerequisites`).
- Module manifests: `pack/manifests/modules/<id>/manifest.json` (plus any custom scripts in `files/`).
- Text fields use `{ "fr": "...", "en": "..." }`; `node pack/build_pack.mjs` checks that no translation is missing before building `.nacpack`.

Technical docs:
- [docs/manifests.md](docs/manifests.md) — manifest schema, `LocalizedText`, prerequisites, detection, `verify` auto-adoption, `.nacpack` layout
- [docs/nac-architecture.md](docs/nac-architecture.md) — `job.sh` behaviour, RAM (`/tmp`) vs. Flash (`/Data/mnt-wt/open-my-nac-wider/`) separation, persisted files
- [desktop/README.md](desktop/README.md) — Tauri desktop app details

---

## Support

If this tool is useful to you, you can support the project on Ko-fi: **[ko-fi.com/smeukinou](https://ko-fi.com/smeukinou)**.

---

<a id="francais"></a>

<p align="center">
  <a href="#english">🇬🇧 English</a> · <strong>🇫🇷 Français</strong>
</p>

> ☕ **Soutenir le projet :** [M'offrir un café sur Ko-fi](https://ko-fi.com/smeukinou)

Application desktop (Windows / macOS, Tauri 2 + Rust) pour installer, configurer, mettre à jour et désinstaller les mods [AugmentedNacWave4](https://github.com/smeukinou/AugmentedNacWave4) sur un PSA NAC Wave 4 déjà rooté avec `open-my-nac`.

- Interface et manifests bilingues FR / EN (détection selon la langue système, bascule via les drapeaux dans l'en-tête).
- Manifests déclaratifs dans `pack/manifests/` (icônes, descriptions, dates, prérequis, détection, opérations).
- Pack externalisé local : lit `augmented-nac-wave4.nacpack` dans le dossier courant, à côté de l'exécutable ou via le sélecteur de fichier (mises à jour en ligne désactivées pour le moment).
- Données persistantes sur le NAC stockées dans `/Data/mnt-wt/open-my-nac-wider` ; fichiers temporaires, verrous et journaux conservés en RAM dans `/tmp/open-my-nac-wider` pour préserver la flash.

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

1. Ouvrez **[Releases](https://github.com/smeukinou/OpenMyNacWider/releases)** sur GitHub.
2. Téléchargez `OpenMyNacWider-Windows-v<version>.zip` dans la dernière version (et éventuellement `SHA256SUMS.txt` pour vérifier l'empreinte avec `Get-FileHash`).
3. Décompressez l'archive en gardant `OpenMyNacWider.exe` et `augmented-nac-wave4.nacpack` dans le même dossier.
4. Connectez votre PC au réseau du NAC (`192.168.4.2` sur le Wi-Fi de `open-my-nac`, ou l'IP du NAC sur votre réseau local) puis lancez `OpenMyNacWider.exe`.

> Mettre à jour uniquement le pack : `augmented-nac-wave4.nacpack` est aussi joint à chaque release. Remplacez le `.nacpack` à côté de `OpenMyNacWider.exe` ou sélectionnez-le dans **Réglages → Choisir un fichier `.nacpack`…**.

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

- **Node.js ≥ 18** (aucune dépendance `npm`) pour construire `.nacpack` et le ZIP de release.
- **Rust stable** + prérequis Tauri 2 (uniquement pour compiler l'application desktop).
- **OpenSSH** (`ssh`, `ssh-keygen`, inclus sur Windows 10/11 et macOS) pour exécuter l'application.

---

## 1. Reconstruire ou mettre à jour le pack `.nacpack`

> Aucune recompilation de l'application desktop n'est nécessaire pour mettre à jour AugmentedNacWave4.

```powershell
# Reconstruire depuis le commit épinglé dans pack/manifests/pack.json
node pack/build_pack.mjs

# Récupérer le dernier commit de smeukinou/AugmentedNacWave4 et reconstruire
node pack/build_pack.mjs --latest

# Reconstruire depuis un commit GitHub précis
node pack/build_pack.mjs --commit <sha>

# Reconstruire depuis un clone local d'AugmentedNacWave4 (hors ligne)
node pack/build_pack.mjs --local C:\chemin\vers\AugmentedNacWave4

# Optionnel : copier .nacpack à côté de l'exe release
node pack/build_pack.mjs --sync-dir desktop/src-tauri/target/release
```

Fichier généré : `pack/dist/augmented-nac-wave4.nacpack`.

---

## 2. Lancer, tester et recompiler l'application desktop

```powershell
# Mode développement (charge pack/dist/augmented-nac-wave4.nacpack)
cd desktop/src-tauri
cargo run

# Tests unitaires Rust
cd desktop/src-tauri
cargo test

# Build release (desktop/src-tauri/target/release/OpenMyNacWider.exe)
cd desktop/src-tauri
cargo build --release
```

---

## 3. Générer le ZIP de release

Depuis la racine du dépôt :

```powershell
# Zipper le .nacpack et l'exe existants (construit ce qui manque)
node tools/build_release_zip.mjs

# Tout reconstruire (pack + exe release + ZIP)
node tools/build_release_zip.mjs --all

# Récupérer le dernier AugmentedNacWave4, reconstruire le pack et régénérer le ZIP
node tools/build_release_zip.mjs --latest

# Reconstruire uniquement le pack ou l'exe avant de zipper
node tools/build_release_zip.mjs --build-pack
node tools/build_release_zip.mjs --build-exe
```

Fichiers générés dans `release/` :
- `release/OpenMyNacWider-Windows-v<version>.zip` (`OpenMyNacWider.exe`, `augmented-nac-wave4.nacpack`, `README.txt`)
- `release/augmented-nac-wave4.nacpack`
- `release/SHA256SUMS.txt`

---

## 4. Distribution locale & icônes

- Placez `augmented-nac-wave4.nacpack` dans le répertoire courant ou à côté de `OpenMyNacWider.exe`, ou chargez-le via **Réglages → Choisir un fichier `.nacpack`…**.
- Régénérer les icônes depuis `wider.png` :
  ```powershell
  node tools/generate_icons.mjs
  ```

---

## 5. Ajouter ou modifier un module dans `pack/manifests/`

- Manifest principal : `pack/manifests/pack.json` (`languages: ["fr", "en"]`, `modules`, `prerequisites` globaux).
- Manifests de sous-modules : `pack/manifests/modules/<id>/manifest.json` (et scripts éventuels dans `files/`).
- Tous les textes utilisent `{ "fr": "...", "en": "..." }` ; `node pack/build_pack.mjs` vérifie qu'aucune traduction ne manque avant de générer `.nacpack`.

Documentation technique :
- [docs/manifests.md](docs/manifests.md) — format des manifests, `LocalizedText`, prérequis, détection, auto-adoption `verify`, structure `.nacpack`
- [docs/nac-architecture.md](docs/nac-architecture.md) — fonctionnement de `job.sh`, séparation RAM (`/tmp`) vs Flash (`/Data/mnt-wt/open-my-nac-wider/`), fichiers persistés
- [desktop/README.md](desktop/README.md) — détails de l'application desktop Tauri

---

## Soutien

Si cet outil vous est utile, vous pouvez soutenir le projet sur Ko-fi : **[ko-fi.com/smeukinou](https://ko-fi.com/smeukinou)**.
