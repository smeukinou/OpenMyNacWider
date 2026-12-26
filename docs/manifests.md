# Format des manifests & du conteneur `.nacpack`

Les manifests décrivent le pack principal (`pack/manifests/pack.json`) et chaque
sous-module (`pack/manifests/modules/<id>/manifest.json`). Ils sont validés et
compilés par `node pack/build_pack.mjs` dans un fichier unique auto-porteur
`augmented-nac-wave4.nacpack`.

---

## 1. Type `LocalizedText` (internationalisation obligatoire)

Tous les champs textuels visibles par l'utilisateur utilisent un objet localisé
symétrique contenant chaque langue déclarée dans `pack.json` (`"languages": ["fr", "en"]`) :

```json
{
  "fr": "Caméra de stationnement améliorée",
  "en": "Enhanced Parking Camera"
}
```

Lors du build, `pack/build_pack.mjs` vérifie automatiquement que **chaque** champ
localisé possède une chaîne non vide pour toutes les langues requises. Le build
échoue immédiatement en cas d'oubli.

---

## 2. Manifest principal : `pack/manifests/pack.json`

| Champ | Type | Description |
|---|---|---|
| `schema_version` | `number` | Version du schéma (actuellement `1`). |
| `id` | `string` | Identifiant du pack (ex. `"augmented-nac-wave4"`). Détermine le nom `<id>.nacpack`. |
| `languages` | `string[]` | Langues obligatoires dans tous les manifests (ex. `["fr", "en"]`). |
| `name` | `LocalizedText` | Nom affiché du pack. |
| `description` | `LocalizedText` | Description du pack. |
| `icon` | `string` | Emoji ou `data:image/...` représentant le pack. |
| `updated_at` | `string` | Date ISO de mise à jour (`YYYY-MM-DD`). |
| `revision` | `string` | Révision du pack (`YYYY.MM.DD`), utilisée pour comparer deux `.nacpack`. |
| `min_app_version` | `string` | Version minimale recommandée d'OpenMyNacWider. |
| `upstream` | `object` | Source GitHub amont : `repo`, `url`, `branch`, `commit` (et `commit_short` généré). |
| `distribution` | `object` | Configuration de téléchargement en ligne : `github_repo` (`owner/repo`), `asset_name`, `direct_url`. |
| `prerequisites` | `Prerequisite[]` | Prérequis système globaux vérifiés sur le NAC pour tous les modules. |
| `modules` | `string[]` | Liste ordonnée des identifiants de sous-modules à inclure. |

---

## 3. Manifest d'un sous-module : `pack/manifests/modules/<id>/manifest.json`

### Métadonnées générales

| Champ | Type | Description |
|---|---|---|
| `schema_version` | `number` | `1`. |
| `id` | `string` | Identifiant unique (`[a-z0-9_]+`), identique au nom du dossier. |
| `name` | `LocalizedText` | Nom du module. |
| `tagline` | `LocalizedText` | Phrase courte affichée sur la carte. |
| `description` | `LocalizedText` | Description détaillée sur la fiche module. |
| `icon` | `string` | Emoji ou `data:image/...`. |
| `category` | `LocalizedText` | Catégorie (`Affichage`/`Display`, `CarPlay`, `Audio`, `Navigation`, `Radio`). |
| `version` | `string` | Version du module (`YYYY.MM.DD`). |
| `updated_at` | `string` | Date de dernière mise à jour (`YYYY-MM-DD`). |
| `firmware` | `string[]` | Firmwares NAC compatibles (ex. `["44.07.33.32_NAC-r0"]`). |
| `reboot` | `boolean` | Indique si un redémarrage du NAC est requis après installation. |
| `reversible` | `boolean` | Indique si le module est réversible. |

### Extraction amont (`upstream`)

Décrit quels fichiers copier depuis le dépôt `AugmentedNacWave4` dans le `.nacmod` :

```json
"upstream": {
  "source_dir": "better_icockpit_cp",
  "assets": [
    { "from": "scripts/*.sh", "to": "payload/scripts/", "mode": "0755", "min_files": 4 },
    { "from": "better_icockpit_cp_payload.tar.gz.prod", "to": "payload/", "mode": "0644", "min_files": 1 }
  ]
}
```

Les fichiers spécifiques propres à OpenMyNacWider (ex. `config.sh`, `logs.sh`,
`default.conf`, `reinstall.sh`) sont placés dans `pack/manifests/modules/<id>/files/`
et empaquetés sous `files/` dans le `.nacmod`.

### Prérequis (`prerequisites`)

Chaque entrée possède `id`, `type`, `label` (`LocalizedText`) et `severity` (`"required"` bloque l'installation, `"warning"` informe uniquement) :

| `type` | Champs spécifiques | Évaluation |
|---|---|---|
| `module` | `module_id`, `min_version?` | Vérifie côté Rust qu'un autre module du pack est installé (géré ou détecté). Exemple : `better_icockpit_cp` exige `extended_carplay`. |
| `file_exists` | `path` | `[ -f path ]` sur le NAC. |
| `dir_exists` | `path` | `[ -d path ]` sur le NAC. |
| `mount_present` | `path` | Vérifie la présence du point de montage dans `/proc/mounts` / `mount`. |
| `command_exists` | `command` | Vérifie la présence du binaire dans `$PATH`, `/bin` ou `/usr/bin`. |
| `file_sha256` | `path`, `allowed: string[]` | Vérifie que le `sha256sum` du fichier correspond à l'une des empreintes. |
| `script` | `script`, `skip_if_installed?` | Exécute un script du paquet (ex. `payload/scripts/00_preflight_check.sh`). Si `skip_if_installed: true`, considéré OK lorsque le module est déjà installé. |

`pack/build_pack.mjs` vérifie l'existence de tous les `module_id` référencés et
détecte toute dépendance circulaire.

### Détection (`detect`)

Permet de détecter un module installé manuellement (hors OpenMyNacWider) :

```json
"detect": {
  "mode": "any | all",
  "checks": [
    { "type": "file_exists", "path": "/usr/bin/better_icockpit_cpd" },
    { "type": "file_differs_from_backup", "file": "/usr/bin/NavKitApp", "backup": "/Data/mnt-wt/enable_tmc_backup/NavKitApp" },
    { "type": "dir_files_differ_from_backup", "dir": "...", "backup_dir": "...", "sample_files": ["F201.png"] },
    { "type": "script", "script": "files/detect.sh" }
  ]
}
```

### Vérification & auto-adoption (`verify`)

Lorsqu'un module est détecté sans état géré (`state/<id>.meta` absent),
OpenMyNacWider évalue **toutes** les entrées de `verify.files` **et** `verify.backups` :

```json
"verify": {
  "files": [
    { "path": "/usr/bin/NavKitApp", "sha256": ["be3c8422..."] }
  ],
  "backups": [
    { "path": "/Data/mnt-wt/enable_tmc_backup/NavKitApp", "sha256": ["aed78b5b..."] },
    { "path": "/Data/mnt-wt/enable_tmc_backup/mctx_state_before.txt" }
  ]
}
```

- Chaque entrée sans `sha256` vérifie uniquement la présence du fichier (`[ -f path ]`).
- Chaque entrée avec `sha256` vérifie la présence **et** la correspondance avec l'une des empreintes autorisées (pratique pour les modules multi-firmwares comme `extended_carplay`).
- `verify.from_payload` permet de calculer automatiquement au build les empreintes SHA-256 de fichiers du `payload/` (utilisé par `new_radio_icons`).
- Si **100 %** de `verify.files` et `verify.backups` réussissent, le module est **automatiquement adopté comme managé** (`adopted=1` dans `state/<id>.meta`). Sinon, il reste « Installé hors gestionnaire ».

### Opérations (`operations`)

Trois actions : `install`, `reinstall`, `uninstall`. Chacune peut utiliser :
1. **Étapes déclaratives (`steps`)** : `build_pack.mjs` génère automatiquement le script `.sh` POSIX multilingue (`NAC_LANG`) avec `step`, `pct` et `done_message`.
2. **Stratégie `rollback_if_preflight_fails`** (pour `reinstall`) : lance le rollback si le preflight échoue (en priorisant `$NAC_PREV_PKG/uninstall.sh`, puis `backup_rollback_script` si présent, puis `$D/uninstall.sh`), puis relance `install.sh`.
3. **Script personnalisé (`script: "files/..."`)** : délègue à un script dans `files/`.

### Configuration (`config`) & Journaux (`logs`)

- `config` : `title` (`LocalizedText`), `script` (`"files/config.sh"`), `fields` (`key`, `label`, `type`: `select | range | text`, `options`, `min/max/step`, `help`).
- `logs` : `{ "enabled": true, "script": "files/logs.sh" }`.

---

## 4. Structure du conteneur `.nacpack` et des `.nacmod`

`augmented-nac-wave4.nacpack` est une archive **ZIP standard (méthode `STORE`,
déterministe)** permettant un accès aléatoire instantané (< 1 ms) :

```text
augmented-nac-wave4.nacpack (ZIP STORE)
├── manifest.json                   # Manifest principal compilé (inclut tous les modules + SHA-256)
├── modules/<id>/manifest.json      # Copie individuelle de chaque manifest de module
└── packages/<id>.nacmod            # Archive .tar.gz déterministe par module
    ├── manifest.json
    ├── version
    ├── install.sh / reinstall.sh / uninstall.sh
    ├── config.sh / logs.sh         # (optionnels)
    ├── files/...                   # (scripts locaux éventuels)
    └── payload/...                 # (fichiers extraits d'AugmentedNacWave4)
```
