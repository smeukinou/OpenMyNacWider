<p align="center">
  <img src="docs/assets/wider-logo.png" alt="OpenMyNacWider" width="160">
</p>

<h1 align="center">OpenMyNacWider</h1>

Application desktop (Windows / macOS, Tauri 2 + Rust) pour installer, configurer,
mettre à jour et désinstaller les améliorations
[AugmentedNacWave4](https://github.com/smeukinou/AugmentedNacWave4) sur un PSA
NAC Wave 4 déjà rooté avec `open-my-nac`.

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
