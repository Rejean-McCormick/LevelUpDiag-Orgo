# Configuration reference

Configuration is JSON. `levelupdiag.config.json` is committed. `levelupdiag.config.local.json`, when present, is recursively merged over it.

## Core keys

- `target_repo_root`: `"auto"` means parent of the LevelUpDiag source directory.
- `control_dir`: generated evidence directory relative to target root.
- `execution.max_parallel`: maximum simultaneous process-isolated levels.
- `execution.default_timeout_seconds`: default external command timeout.
- `execution.fail_fast`: stop scheduling new levels after a hard failure.
- `execution.capture_limit_kb`: bound stdout/stderr stored per external command.
- `execution.protect_tracked_files`: compare tracked Git state before and after a campaign.
- `execution.restore_generated_tracked_files`: tracked files that builds may rewrite; LevelUpDiag snapshots and restores their exact pre-campaign bytes before enforcing VCS protection. Default: `apps/web/next-env.d.ts`.
- `execution.allow_target_mutation`: allow validators explicitly marked mutating.
- `execution.allow_network`: allow validators explicitly marked networked.
- `database.target_env_file`: relative Orgo dotenv file read in memory (default `.env`). LevelUpDiag reads `DATABASE_URL`, `POSTGRES_PASSWORD`, `TEST_DATABASE_URL`, `ORGO_ADMIN_PASSWORD`, `ORGO_ADMIN_EMAIL`, and `ORGO_ORGANIZATION`; these values are never copied into LevelUpDiag configuration or effective reports. Browser settings use the `ORGO_ADMIN_*` account values as in-memory defaults.
- `database.test_database_url`: dedicated disposable PostgreSQL URL used by native `database`, `deep`, and `acceptance` campaigns when `TEST_DATABASE_URL` is not already set in the process environment. It must identify a test/validation database; `DATABASE_URL` is never a fallback.
- `scan.*`: bounded scanner limits and excluded directories.
- `toolchain.required`: tools whose absence blocks Tooling Discovery.
- `toolchain.optional`: informational tools reserved for local extensions.
- `validators`: explicit target validator declarations.
- `security.additional_patterns`: additional regular expressions for hygiene review; never put real secrets here.

## Validator object

```json
{
  "id": "stable-id",
  "name": "Human name",
  "command": ["executable", "arg"],
  "cwd": ".",
  "required": true,
  "timeout_seconds": 300,
  "mutates_target": false,
  "network": false,
  "enabled": true
}
```

Strings are accepted for `command` for convenience, but argument arrays are preferred. Commands are always executed with `shell=False`.

## Managed Orgo test database

The desktop **Reset / Prepare PostgreSQL test** action validates the fixed `orgo-test-postgres` container and recreates only the disposable `orgo_test` database. It does not use Orgo `DATABASE_URL` as a reset target.


## N14 acceptance

N14 n’ajoute aucun secret persistant. Les credentials browser et la détection des endpoints
fournisseurs proviennent du `.env` cible en mémoire. Les endpoints externes détectés ne sont
jamais appelés implicitement ; ils produisent un WARN de couverture fournisseur.

## Observation de clôture Docker — 2026-12-03

Périmètre : znapshot `znapshot_LevelUpDiag-Orgo_12031105.zip` et revue de `levelupdiag_core/test_runtime.py`, `levels/orgo_acceptance.py` et `tests/test_test_runtime.py`. Exécution locale non destructive : `python -m unittest discover -s tests -p test_test_runtime.py -v` — 11 tests réussis (environnement Linux de revue, Docker simulé).

`TestRuntime.ensure_database()` contrôle le conteneur nommé `orgo-test-postgres`, sa configuration et sa publication, le démarre puis attend `pg_isready` avant le lancement API/web local. `api_is_ready()` accepte le contrat enveloppé `{ok: true, data: {status: "ready"}}` ainsi que la réponse simple. N14 utilise un projet Compose isolé distinct. Aucun générateur du projet `orgo-ik-test` ou de son override temporaire n'a été retrouvé dans cette capture. Ne pas lui attribuer la panne sur la seule base du nom du conteneur PostgreSQL partagé.

Limites : `pg_isready` n'est pas une vérification SQL authentifiée; le générateur réel de l'environnement IK Test reste non identifié. La commande de reset/prepare est destructive pour la base de test dédiée et ne doit pas être utilisée pour un simple diagnostic ou pour rétablir un service déjà sain. Aucun changement fonctionnel ni reset justifié par les preuves de cet incident. Les tests ci-dessus ne constituent pas une qualification de release Orgo.
