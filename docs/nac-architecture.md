# Architecture NAC : `job.sh`, RAM vs Flash et persistance

OpenMyNacWider n'installe **aucun service réseau ni démon** sur le NAC. Toutes les
actions passent par SSH (clé `ed25519` dédiée ajoutée à `/root/.ssh/authorized_keys`
au premier appairage).

---

## 1. Séparation stricte RAM vs Flash

Pour préserver la mémoire flash (eMMC) du NAC, tous les fichiers temporaires,
verrous, logs d'opérations et scripts volatils vivent **exclusivement en RAM**
(`/tmp/open-my-nac-wider`). Seules les données réellement persistantes sont
stockées sur `/Data/mnt-wt/open-my-nac-wider`.

### En RAM : `/tmp/open-my-nac-wider/` (effacé au reboot, 0 écriture flash)

```text
/tmp/open-my-nac-wider/
├── job.sh                     # Moteur d'exécution distant (déposé à la connexion)
├── tmp/
│   ├── <id>.init.tar.gz       # Archive .nacmod en transit lors du sync (supprimée après extraction)
│   ├── <id>.<jid>.tar.gz      # Archive .nacmod en transit lors d'une action (AUCUN fallback flash)
│   └── config.<timestamp>     # Fichier de config temporaire avant config.sh apply
└── jobs/
    ├── lock/pid               # Verrou atomique global (1 opération à la fois)
    ├── <id>.job               # ID du dernier job lancé pour ce module durant ce boot
    └── <job_id>/              # Suivi temps réel d'une opération (ex: j1735123456789)
        ├── state              # queued | running | done | failed
        ├── step               # Libellé localisé de l'étape en cours
        ├── pct                # Pourcentage d'avancement (0..100)
        ├── result             # "ok" ou message d'erreur localisé
        └── log                # Journal stdout/stderr complet de l'opération
```

> **Sécurité espace RAM (`/tmp`)** : avant d'uploader un paquet `.nacmod`,
> l'application vérifie `df -Pk /tmp`. Si `/tmp` dispose de moins que
> `taille_paquet + 8 Mo`, l'opération est refusée avec un message explicite
> — **aucun fallback vers la flash n'est effectué**.

### Sur Flash : `/Data/mnt-wt/open-my-nac-wider/` (persistant après reboot)

```text
/Data/mnt-wt/open-my-nac-wider/
├── state/                     # Registre persistant d'OpenMyNacWider
│   ├── pack.meta              # Infos du dernier pack (écrit UNIQUEMENT si modifié)
│   ├── <id>.meta              # Métadonnées complètes d'un module installé/adopté
│   └── <id>.state             # État compact (compatibilité)
├── packages/                  # Paquets de modules décompressés (écrits uniquement si SHA différent)
│   ├── <id>.sha               # Empreinte SHA-256 du .nacmod actuellement extrait
│   ├── <id>/                  # Contenu décompressé du .nacmod
│   └── <id>.prev/             # Temporaire pendant un reinstall/update (supprimé à la fin du job)
└── config-backup/             # Sauvegarde avant modification via l'UI
    ├── better_camera.conf.previous
    └── better_icockpit_cp.conf.previous
```

---

## 2. Détail des fichiers persistés dans `state/`

### `state/<id>.meta` (format clé=valeur POSIX, écriture atomique `.tmp` + `mv`)

```ini
state=installed
version=2026.12.25
pack_id=augmented-nac-wave4
pack_revision=2026.12.25
pkg_sha256=c5e9afa1fe1d...
adopted=1
installed_at=2026-12-25T18:10:00Z
updated_at=2026-12-25T18:10:00Z
```

| Clé | Valeurs / signification |
|---|---|
| `state` | `installed`, `not_installed` ou `incomplete` (si un script a échoué en cours de route). |
| `version` | Version du module issu du manifest (`""` si désinstallé). |
| `pack_id` | Identifiant du pack (`augmented-nac-wave4`). |
| `pack_revision` | Révision du pack au moment de l'installation ou de l'adoption. |
| `pkg_sha256` | SHA-256 du `.nacmod` installé (ou du paquet de référence lors d'une adoption). |
| `adopted` | Présent (`1`) lorsque le module a été automatiquement adopté depuis une installation manuelle vérifiée par SHA-256 + backups. |
| `installed_at` | Horodatage UTC ISO-8601 de première installation (conservé lors d'une mise à jour, vidé lors d'une désinstallation). |
| `updated_at` | Horodatage UTC ISO-8601 de la dernière opération. |

### `state/pack.meta`

Écrit uniquement si son contenu diffère de la version déjà sur disque (0 écriture
flash lors d'une reconnexion normale) :

```ini
pack_id=augmented-nac-wave4
revision=2026.12.25
updated_at=2026-12-25
upstream_commit=c787ec72863739097696a64b84b5c7e7f1e0055f
```

### Sauvegardes amont (en dehors d'OpenMyNacWider)

Les scripts d'`AugmentedNacWave4` conservent leurs propres dossiers de sauvegarde
d'origine sur `/Data/mnt-wt/` (jamais écrasés lors d'une réinstallation) :
- `/Data/mnt-wt/better_camera_backup/` (contient aussi son `99_rollback.sh`)
- `/Data/mnt-wt/extended_carplay_backup/`
- `/Data/mnt-wt/fix_carplay_sound_backup/`
- `/Data/mnt-wt/enable_tmc_backup/`
- `/Data/mnt-wt/radio_logos_backup/FRA/`

---

## 3. Fonctionnement de `desktop/runner/job.sh`

`job.sh` est exécuté en arrière-plan sur le NAC via `nohup` :

```sh
NAC_LANG='fr' NAC_PACK_ID='augmented-nac-wave4' NAC_PACK_REVISION='2026.12.25' \
  nohup sh /tmp/open-my-nac-wider/job.sh <module_id> <action> <job_id> \
  >> /tmp/open-my-nac-wider/jobs/<job_id>/log 2>&1 </dev/null &
```

### Cycle de vie
1. **Verrou atomique** : `mkdir /tmp/open-my-nac-wider/jobs/lock`. Si un verrou existe, vérifie `kill -0 <pid>` pour récupérer un éventuel verrou orphelin après crash. Un `trap cleanup EXIT INT TERM HUP` libère toujours le verrou et supprime `packages/<id>.prev` en fin d'exécution.
2. **Résilience** : le processus continue même si le Wi-Fi coupe ou si la fenêtre desktop est fermée. L'application desktop relit `state`, `step`, `pct`, `result` et le flux `log` par incréments d'octets (`tail -c +<offset>`).
3. **Variables d'environnement exportées aux scripts de module** :
   - `NAC_BASE` (`/Data/mnt-wt/open-my-nac-wider`)
   - `NAC_RUN` (`/tmp/open-my-nac-wider`)
   - `NAC_STATE_DIR` (`$NAC_BASE/state`)
   - `NAC_STEP_FILE` (`$NAC_RUN/jobs/<jid>/step`)
   - `NAC_PCT_FILE` (`$NAC_RUN/jobs/<jid>/pct`)
   - `NAC_PREV_STATE` (`installed`, `not_installed`, `incomplete`)
   - `NAC_PREV_PKG` (optionnel, défini sur `$NAC_BASE/packages/<id>.prev` lors d'un `reinstall` avec changement de paquet)
   - `NAC_LANG` (`fr` ou `en`)
   - `NAC_PACK_ID`, `NAC_PACK_REVISION`
4. **Priorité de rollback lors d'un `reinstall` / mise à jour / prise en charge** :
   1. `$NAC_PREV_PKG/uninstall.sh` (ancien paquet managé ayant installé la version précédente)
   2. Script de rollback stocké dans `/Data/mnt-wt/*_backup/` (ex. `/Data/mnt-wt/better_camera_backup/99_rollback.sh`) si présent
   3. `$D/uninstall.sh` (rollback du nouveau paquet)
5. **Gestion des échecs** : si le script retourne un code non nul, `job.sh` écrit `state=incomplete` (ne prétend jamais que le module est proprement installé ou désinstallé) afin que l'UI propose de consulter le journal puis de réparer/désinstaller.

---

## 4. Détection et auto-adoption des modules hors gestionnaire

À chaque interrogation (`states`), pour tout module sans `state/<id>.meta` (ou marqué `not_installed`) :
1. Exécution des règles `detect` du manifest → si positif (`det=1`), le module est présent sur le NAC.
2. Exécution des règles `verify` du manifest (`verify.files` **ET** `verify.backups`) :
   - **Tous les SHA-256 des fichiers déployés ET toutes les sauvegardes attendues correspondent (`verif=1`)** → le module est **automatiquement adopté** en tant que managé : `state/<id>.meta` est écrit atomiquement avec `adopted=1` et la version du pack.
   - **Au moins un fichier ou une sauvegarde diffère ou manque (`verif=0`)** → le module reste en statut **Installé hors gestionnaire** (`managed=0`, `version=detected`), permettant à l'utilisateur de le « Prendre en charge » ou de le « Désinstaller ».
