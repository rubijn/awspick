# Handoff : migration des profils AWS vers `~/.aws/config` et script `aws-profiles`

Date : 2026-11-18. Contexte : préparation des dry runs du collecteur AWS de di-atlas (profils `atlas-collect-org` / `atlas-read-<compte>`). Constat en cours de route : `~/.aws/credentials` contenait 32 profils SSO, alors que ce fichier doit être réservé aux clés statiques.

Ce document ne contient aucun ID de compte, aucune URL de portail SSO et aucune clé. Ces valeurs restent dans `~/.aws/`.

## État de départ

| Fichier | Contenu |
|---|---|
| `~/.aws/config` | 40 profils SSO aux noms générés par `aws configure sso` (`<Compte>-<Rôle>`, `<Rôle>-<id>`) et 3 `[sso-session]` : `Display_SSO`, `rubijn-training`, `rubijn` |
| `~/.aws/credentials` | 32 profils SSO avec des noms choisis à la main (`skywaves-sva-admin`, `noc-dev-ops`, `di-core-admin`…), 1 profil `role_arn` + `source_profile` (`airline-ops-read`) et 1 clé statique (`jb-presign`) |

Les problèmes :

- **Doublons de noms** : `atlas-collect-org` et `rubijn` étaient définis dans les deux fichiers.
- **Doublons compte/rôle** : 33 couples existaient en double, une fois sous un nom automatique dans `config` et une fois sous un nom manuel dans `credentials`.
- **Deux profils mal nommés** : `UGOCoreAWS-devops_root_account_permissions` et `display-logging-devops_logging_permissions` utilisaient en réalité `AdministratorAccess`.
- **SSO dans `credentials`** : des profils SSO dans ce fichier ne sont pas résolus de la même façon par tous les SDK et outils.

## Ce qui a été fait

1. **Script écrit : `~/.local/bin/aws-profiles`** (Python 3, stdlib seule, appelle la CLI `aws`). Il est décrit plus bas.
2. **Export de l'existant** vers `~/.aws/profiles.json` avec `aws-profiles export`. Les règles appliquées :
   - **Fusion des doublons de nom** : quand un profil est dans les deux fichiers, les clés de `credentials` écrasent celles de `config`, et le groupe de `credentials` est gardé.
   - **Regroupement par couple** (session SSO, compte, rôle) :
     - un nom manuel existe : il est gardé et les noms automatiques passent dans `former_names` ;
     - il n'y a que des noms automatiques : le script propose `<slug du nom de compte>-<rôle court>` (`AdministratorAccess` devient `admin`). Le nom du compte vient de l'API SSO (`sso list-accounts` avec le jeton en cache) ou, à défaut, du nom automatique.
   - **Groupes** : chaque profil reçoit le dernier titre de commentaire lu avant lui (`SKYWAVES`, `OBSERVABILITY`, `Display`, `UGO`…).
   - **Clé statique** : elle reste dans `credentials`.
3. **Correction à la main** des deux profils `*-devops_*_permissions`. Ils sont fusionnés dans `di-core-admin` et `tfstate`, et leurs anciens noms sont gardés dans `former_names`.
4. **Application** avec `aws-profiles apply`, après une sauvegarde automatique dans `~/.aws/backup/20261118-085214/` (`config`, `credentials` et `zshrc`).
5. **Correction des alias de `~/.zshrc`** qui utilisaient les anciens noms :

   | Alias | Ancien profil | Nouveau profil |
   |---|---|---|
   | `aws-ssm`, `aws-start-builder`, `aws-stop-builder` | `display-si-dev-AdministratorAccess` | `di-si-dev-admin` |
   | `aws-account-core` | `UGOCoreAWS-AdministratorAccess` | `di-core-admin` |
   | `aws-account-law` | `skywaves-lawful-AdministratorAccess` | `skywaves-lawfull-admin` |
   | `aws-account-sva` | `skywaves-sva-AdministratorAccess` | `skywaves-sva-admin` |

## État final

| Fichier | Contenu |
|---|---|
| `~/.aws/profiles.json` (0600) | La source : 3 sessions SSO, des valeurs par défaut et 48 profils |
| `~/.aws/config` (0600) | Généré par le script : 3 `[sso-session]` et 48 `[profile …]` rangés par groupe. Un commentaire d'en-tête rappelle de modifier le JSON et non ce fichier |
| `~/.aws/credentials` (0600) | `[jb-presign]` uniquement |

Vérifications faites :

- `aws configure list-profiles` renvoie 49 profils (48 + `jb-presign`) et aucun nom en `*-AdministratorAccess`.
- `aws sts get-caller-identity` répond correctement sur trois profils :
  - `skywaves-sva-admin` (SSO, rôle AdministratorAccess) ;
  - `atlas-collect-org` (SSO, rôle `AtlasCollectOrg`) ;
  - `airline-ops-read` (`role_arn` + `source_profile`).

## Le script `aws-profiles`

| Commande | Effet |
|---|---|
| `aws-profiles export [--force] [--offline]` | Reconstruit le JSON à partir de `config` et `credentials`. `--offline` n'interroge pas l'API SSO pour les noms de compte |
| `aws-profiles list [--show-ids]` | Tableau nom / compte / ID (masqué `…1234` par défaut) / rôle / région / groupe |
| `aws-profiles apply [--dry-run]` | Valide le JSON (noms uniques, caractères autorisés, session SSO connue), sauvegarde dans `~/.aws/backup/<horodatage>/`, réécrit `config` et retire de `credentials` les profils non statiques présents dans le JSON |
| `aws-profiles discover [--session S] [--region R] [--dry-run]` | Liste les comptes et rôles accessibles par la session SSO (jeton en cache) et ajoute au JSON les couples absents, avec un nom proposé et `"new": true` |

Variables d'environnement prises en compte : `AWS_DIR`, `AWS_CONFIG_FILE` et `AWS_SHARED_CREDENTIALS_FILE`. Elles permettent de tester le script sur des fixtures.

Format d'une entrée de `profiles.json` :

```json
{
  "name": "skywaves-sva-admin",
  "group": "SKYWAVES",
  "account_name": "skywaves-sva",
  "account_id": "<12 chiffres>",
  "role": "AdministratorAccess",
  "region": "eu-west-3",
  "session": "Display_SSO",
  "extra": {"output": "json"},
  "former_names": ["skywaves-sva-AdministratorAccess"]
}
```

Signification des champs :

- `session` : facultatif, sinon `defaults.sso_session` est utilisé (`Display_SSO`).
- `defaults.cli_pager` : écrit dans chaque profil.
- `extra` : contient toutes les autres clés. Un profil sans `account_id` ni `role` (comme `role_arn` + `source_profile`) met tout dans `extra`.
- `former_names` : informatif seulement, ces noms ne sont pas écrits dans `config`.

Utilisation courante :

- **Renommer un profil** : changer `name` dans le JSON, lancer `aws-profiles apply`, puis mettre à jour les alias ou scripts qui utilisaient l'ancien nom.
- **Ajouter un compte** : `aws sso login --sso-session Display_SSO`, puis `aws-profiles discover`, renommer les entrées `"new": true`, retirer `new`, et lancer `aws-profiles apply`.

## Points d'attention

- **Ne plus utiliser `aws configure sso`** pour ajouter un profil. Il écrit un nom automatique directement dans `config`, et ce nom sera écrasé au prochain `apply`. Passer par `discover`.
- **Commentaires perdus.** Les commentaires de `credentials`, dont un bloc commenté `; [atlas-collect-read-d]`, ne sont pas dans le JSON. Ils restent dans la sauvegarde.
- **Région des profils qui étaient dans les deux fichiers : vérifiée, et elle contredit awspick.** `atlas-collect-org` avait `eu-west-1` dans `config` et `eu-west-3` dans `credentials`. `rubijn` avait l'inverse. Avec les fichiers d'avant la migration, `aws configure get region` (aws-cli 2.34.30) renvoyait la valeur de **`credentials`** pour les deux : `eu-west-3` et `eu-west-1`. Le JSON a gardé ces valeurs, donc le comportement ne change pas. awspick (`src/profiles.ts`, CLAUDE.md) affirme au contraire que « config wins for region ». Cette règle est fausse pour la CLI actuelle et doit être revue, avec un test différentiel. Le problème ne se pose plus pour la machine migrée, puisqu'aucun profil n'est plus dans les deux fichiers.
- **Faute de frappe conservée** : `skywaves-lawfull-admin` (avec `lawfull`). Pour la corriger : modifier le JSON, lancer `apply`, puis corriger l'alias `aws-account-law`.
- **Nom provisoire** : `di-skywaves-dev-observabilityengineers` a été généré, faute de nom manuel. À renommer si besoin (par exemple `skywaves-dev-obs`).
- **Profils sans groupe** : ceux qui étaient en tête de `config`, avant le premier commentaire (`ugo-*`, `aws-qqe-admin`…), n'ont pas de groupe. On peut leur en ajouter un dans le JSON.
- **Risque de commit.** Le JSON contient des IDs de compte et des URL de portail SSO. Il reste dans `~/.aws/` et ne doit jamais être commité dans un dépôt.

## Lien avec awspick

awspick lit `config` et `credentials` pour son sélecteur. Après la migration, tous les profils SSO sont dans `config` sous `[profile X]`, ce qui simplifie la fusion faite par `src/profiles.ts`. Lancer `awsx doctor`, qui compare son parseur à `aws configure list-profiles`, permet de confirmer que les 49 profils sont vus.

Pistes pour la suite :

- **Intégrer `aws-profiles` dans awspick.** Une commande `awsx profiles export|apply|discover` en TypeScript, avec des tests sur fixtures, remplacerait le script Python autonome.
- **Exploiter `group` dans le sélecteur.** Le champ `group` du JSON pourrait servir à regrouper les profils dans l'interface.

## Suite côté di-atlas

- **Profils `atlas-read-*`** : les créer avec `discover`, renommer, `apply`. Il faut le rôle `AtlasCollectRead` sur `di-skywaves-dev`, `di-skywaves-prod`, `skywaves-observability-dev`, `skywaves-observability-prod`, `sandvine-dev` et `sandvine-prod`.
- **Dry runs** : `make collect-aws-dry PROFILE=atlas-collect-org` et `make collect-aws-alarms-dry PLACES="…"`.
- **MR !22** : la mettre à jour, puis la merger (voir `di-atlas/.ai/handoff/2026-11-16-atlas-collect-permission-sets.md`).
