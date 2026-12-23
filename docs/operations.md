# Operations

Public deployment to https://cla.subcult.tv/ was authorized by the owner on
November 6, 2026. This deployment is independent of the shared Arkhiv platform
on the production server: it has its own database, credentials, media, core and frontend.

## Layout on the production server

| What | Where |
| --- | --- |
| Compose project | `chicago-labor-archive`, root `$DATA_ROOT/chicago-labor-archive` (mode 0700) |
| Configuration | `.env` beside `compose.yml` (image pins, media root, subnet `10.254.40.0/24`) |
| Credentials | `runtime/database-password`, `runtime/database-url` (owner), `runtime/public-database-url` (`cla_public`, read only) |
| Database | `runtime/database` (PostgreSQL 17) |
| Originals | `$BULK_STORAGE/chicago-labor-archive/media`, same relative paths as the MIA acquisition |
| Covers | `runtime/derivatives` (written by the operator, read only to the core) |
| Import inputs and markers | `inputs/` and `runtime/import-state/` |
| Edge | `$SERVER_ROOT/management/config/caddy/sites/cla.Caddyfile`, imported by the management Caddyfile; the tunnel already sends `*.subcult.tv` to Caddy |

The public core runs with `ARKHIV_PUBLIC=1`, `VHNESS_COLLECTIONS=chicago-labor-archive`
and the `cla_public` role (`default_transaction_read_only=on`). Migrations and
imports use the `operator` profile with the owner role.

## Commands

Run from the deployment root as `onnwee`:

```sh
c="docker compose -p chicago-labor-archive -f compose.yml"
$c run --rm operator migrate
$c up -d db core web
$c run --rm --entrypoint sh operator /inputs/import.sh /inputs /state [LIST]
```

`import.sh` is resumable: every step leaves a marker in `runtime/import-state`.
A failed text index leaves `<item>.index-error` and is retried on the next run;
the document stays readable.

## Import inputs

`scripts/build_import.py --mia $BULK_STORAGE/Archives/Marxists-Internet-Archive
--retained-host HOST --output DIR --verify-hashes` (on the development host) writes the snapshot, catalog item and
public review for each selected PDF and `files.txt` for the media copy:

```sh
rsync -a --files-from=DIR/files.txt $BULK_STORAGE/Archives/Marxists-Internet-Archive/ \
  production-server:$BULK_STORAGE/chicago-labor-archive/media/
```

Each review binds the exact snapshot, file hash and size, and
`independent_recovery_sha256`, the SHA-256 of `recovery.json`. That receipt lists
every original and its path in the acquisition on the development host, which remains the
independent copy. Do not delete or rewrite either copy.

## Updating

- Frontend: merging to `main` deploys automatically. CI builds
  `chicago-labor-archive-web:<sha>`, publishes it, and sends it to the production server's
  fleet-deploy receiver (profile `~/.config/fleet-deploy/chicago-labor-archive.json`,
  restricted key `chicago-labor-archive-deploy` in `authorized_keys`). The
  receiver checks the revision is current `main`, the image labels and the
  unchanged runtime shape. It swaps only `web`, compares the live HTML with the
  image and rolls back on failure. CI first asks for `artifact REVISION web`.
  If the receiver already holds an image for that commit (a rerun), CI skips
  the build, publish and `receive` steps and deploys that image: builds are not
  reproducible, and the receiver refuses a second image for the same commit.
  Receipts and rollback overlays are under `~/.local/state/fleet-deploy/chicago-labor-archive/releases/`. `.env`'s
  `CHICAGO_WEB_IMAGE` keeps the bootstrap image: set it to the current image
  before running `$c up -d web` by hand.
- Core: upgrade `deploy/core-release.json` and `deploy/archive-core.env` in a
  reviewed change (the arkhiv release tooling opens these PRs). Once the
  repository variable `CORE_DEPLOY_ENABLED` is `true`, merging it deploys the
  core automatically; until then, deploy it by hand as described below.
- Rollback: put the previous image in `.env` and `up -d` the service. Migrations
  are additive; a core rollback after a migration needs a compatible checkpoint.

### Automatic core deploys

The `changes` job compares the `version` in `deploy/core-release.json` with the
`core_version` that `https://cla.subcult.tv/api/version` reports. A response
without `core_version` (cores before 0.4.11) counts as a difference. When they
differ, when `deploy/core.Dockerfile` changed since the last successful core
deploy, or when a manual run sets `deploy_core`, the `core` job in `.github/workflows/deploy.yml` runs before the
web job. The job:

1. pulls the pinned digest from `git.subcult.tv` (anonymous) and refuses an
   image whose digest differs from the pin, or whose version and revision labels
   differ from `deploy/core-release.json`;
2. builds `deploy/core.Dockerfile` from that digest with an empty build context.
   The wrapper adds only labels: source, revision (this repository's commit),
   `org.opencontainers.image.version` (the core version) and
   `org.subcult.archive-core.revision` (the core's own commit). CI refuses it if
   its layers differ from the pin's;
3. asks the receiver for `artifact REVISION core`, sends the image with
   `receive REVISION core` unless the receiver already holds it, then runs
   `deploy REVISION`. On the production server the receiver runs the backup, `operator migrate`
   with the new image, swaps `core`, runs the checks and restores the previous
   image if they fail;
4. fails with an annotation when the receiver refuses or rolls back, and
   otherwise checks that `https://cla.subcult.tv/api/version` reports the pinned
   `core_version`;
5. records the deployed commit as a GitHub deployment with task `deploy:core`
   in the `production` environment. The next runs compare
   `deploy/core.Dockerfile` with that commit. A core run that was refused,
   cancelled or skipped while `CORE_DEPLOY_ENABLED` was off records nothing,
   so its wrapper change carries forward. Before the first record exists,
   the core deploys once to create it.

The web job then deploys as before. Runs that find the live core at the pinned
version skip the core job and deploy only the web image. If the live version
cannot be read, the run warns and also deploys only the web image. Because the
decision compares against the live core rather than the pushed commits, when the
receiver refuses a core run because a newer commit reached `main` first, that
newer run deploys the core.

The core uses its own receiver profile and key, because `deploy REVISION`
replaces every service in a profile and requires an image of each one for that
revision. If `core` joined the web profile, every web commit would also replace
the core container and run the migration again.

Before setting `CORE_DEPLOY_ENABLED` to `true` (operator work, tracked on
arkhiv#45):

- Install receiver `d535f347` or later on the production server.
- Register profile `chicago-labor-archive-core` (the name is part of the image
  tag CI sends): repository `subculture-collective/chicago-labor-archive`,
  service `core` with its live container name, a production-server-local database dump as
  `pre_deploy_command` (`scripts/backup_database.sh` runs from the development host and cannot
  serve; the receiver allows 120 seconds),
  `"migrate": {"service": "operator", "image_service": "core", "argv": ["migrate"]}`,
  and checks `https://cla.subcult.tv/api/ready` plus `/api/version` with
  `json_service: core` and
  `json_labels: {"core_version": "org.opencontainers.image.version"}`. Do not
  map `revision` to `org.opencontainers.image.revision`: that label holds this
  repository's commit, not the core's. Set `ARKHIV_READER_ROLE=cla_public` on
  the `operator` service in the live Compose file, as on the other sites, so
  `migrate` grants new tables to the public role. The default privileges in
  `deploy/public-role.sql` already cover tables the owner creates.
- Add a separate restricted key for that profile to `authorized_keys`, and store
  its private key as the `production` environment secret
  `HOMELAB_CORE_DEPLOY_KEY`. `HOMELAB_KNOWN_HOSTS` is shared with the web job.
- The receiver also runs the JSON check against the previous image during a
  rollback. Core 0.4.7, which runs now, has the version label, but its
  `/api/version` has no `core_version` (checked 2026-11-14), so a rollback to it
  would be reported as `rollback-failed`. For the first upgrade, either move to
  0.4.10 by hand first, or register the `/api/version` check only after that
  deploy.

To deploy the core by hand: back up the database, run `operator migrate` with
the new image and `$c up -d core`.

## Text recognition (OCR)

2,472 imported scans had no text layer. OCR containers run inside the system
slice `cla-ocr.slice` (`deploy/dev-host/cla-ocr.slice`, installed in
`/etc/systemd/system`): 12 GB memory high, 14 GB max, no swap, 600% CPU quota
and the lowest CPU and disk weight. The driver refuses to start without it. On
November 6, 2026 the first run used sixteen unbounded 3 GB containers; together
with the development host's own load they exhausted its 60 GB and forced a reboot. With the
slice, each container is capped at 2 GB (a broadsheet issue peaks around
400 MB) and six run at once. `cla-ocr.service` is a transient unit: after a
reboot, start it again with the `systemd-run` command below and it resumes. `scripts/ocr_scans.py` runs pinned
OCRmyPDF/Tesseract (`jbarlow83/ocrmypdf-alpine:v16.13.0`, English) on the development host as
the user unit `cla-ocr.service`, reading the originals read only and writing
`<sha256>.ocr.txt` plus a receipt to
`$BULK_STORAGE/Archives/chicago-labor-archive-derivatives/ocr/`. Pages are
separated by form feeds. The job resumes: finished receipts are skipped and
failed ones retried.

`cla-ocr-publish.timer` (the development host, every two hours) runs
`scripts/ocr_publish_cycle.sh`. It attaches every finished OCR text to the live
site with the steps below. After `cla-ocr.service` has finished, it exports all
indexed page text, runs the labeler, imports the proposals and disables itself.
The script needs `CLA_REMOTE_HOST` (SSH name of the production server), `CLA_DERIVATIVES_DIR`, `CLA_DEPLOY_DIR`, `CLA_MEDIA_DIR` and `CLA_RETAINED_HOST` (the host name recorded for the retained originals) in the timer's environment.

Start or resume OCR on the development host:

```sh
D=$BULK_STORAGE/Archives/chicago-labor-archive-derivatives
cp scripts/ocr_scans.py $D/ocr_scans.py
systemd-run --user --unit=cla-ocr --working-directory=$D \
  -p StandardOutput=append:$D/ocr.log -p StandardError=append:$D/ocr.log \
  python3 $D/ocr_scans.py --import $D/inputs/import --list $D/inputs/no-text.tsv \
  --mia $BULK_STORAGE/Archives/Marxists-Internet-Archive --output $D/ocr --parallel 6
```

Stop it with `systemctl --user stop cla-ocr` followed by
`docker rm -f $(docker ps -q --filter name=cla-ocr-)`, because stopping the unit
leaves running containers behind.

To publish finished OCR text by hand:

```sh
# on the development host
python3 scripts/build_ocr_attach.py --import <import dir> --ocr <derivatives>/ocr --output <new dir> --retained-host HOST --retained-root <derivatives>/ocr
rsync -a <new dir>/ocr/ production-server:$BULK_STORAGE/chicago-labor-archive/media/_derived/ocr/
rsync -a <new dir>/ production-server:$DATA_ROOT/chicago-labor-archive/inputs/ocr-<batch>/
# on the production server
$c run --rm --entrypoint sh operator /inputs/ocr-<batch>/attach_ocr.sh /inputs/ocr-<batch> /state
```

Each document gets a new snapshot of its marxists.org source with the OCR text as
a derived file (tool, recipe and input hash recorded). Core 0.4.6
`rebind-representation` binds it and re-applies the public review in one
transaction, then `index-print` maps the text to pages. The original scan stays
the reading edition. OCR quality on 1900s newsprint is uneven; search may miss
words the scan shows.

## Topics and tags

`labels/vocabulary.json` is the controlled vocabulary: topics, places,
organizations, people and events, with aliases. `scripts/label_documents.py`
(method `lexicon-v1`) proposes labels from indexed page text with page evidence.
People and organizations that appear in most of one publication's issues
(mastheads, publisher advertisements) are dropped for that publication and
reported. Export the page text and propose:

```sh
docker exec chicago-labor-archive-db-1 psql -U arkhiv -d arkhiv -c "\copy (SELECT t.item_id,i.creator,t.page,t.text FROM print_page_text t JOIN catalog_items i ON i.id=t.item_id WHERE t.representation_id='pdf' ORDER BY 1,3) TO STDOUT WITH CSV" > pages.csv
python3 scripts/label_documents.py --vocabulary labels/vocabulary.json --pages pages.csv --output proposals.json
$c run --rm operator import-labels --file /inputs/labels/vocabulary.json
$c run --rm operator propose-labels --file /inputs/labels/proposals.json --notes "lexicon-v1 …"
```

Proposals are private. An editor decides in `labels/review.json` (accept a
label at a minimum score, or reject it) through a reviewed commit, then:

```sh
python3 scripts/review_labels.py --policy labels/review.json --proposals proposals.json --output decisions.json
$c run --rm operator review-labels --file /inputs/labels/decisions.json --notes "labels/review.json at <commit>"
```

Only accepted labels appear on the site: the Topic or tag filter (hidden while
none are accepted) and the labels on an open document. A later proposal run never
overwrites an accepted or rejected label.

## Backups and monitoring

`cla-backup.timer` on the development host (06:40 UTC daily) runs
`~/.local/state/chicago-labor-archive/backup_database.sh`: dump on the production server into
`$DATA_ROOT/chicago-labor-archive/backups`, copy to
`~/.local/state/chicago-labor-archive/backups`, verify the SHA-256, keep 14 on
each side, write `last-success.json`. Its environment sets `CLA_REMOTE_HOST` and `CLA_REMOTE_DIR` (the backups directory on the production server). The development host's `homelab-job-metrics` exports its
freshness (36-hour limit) to the monitoring host. The monitoring host's `blackbox-http` job probes
`https://cla.subcult.tv/` and `/api/ready`; rule `ChicagoLaborArchiveDown`
(`alerts/chicago-labor-archive.yml`) fires after five minutes of failure.

The originals have independent copies in the acquisition and OCR derivatives on
the development host.

## Current deployment (2026-11-06)

| Item | Value |
| --- | --- |
| Core | 0.4.7, `archive-core@sha256:8673066ce786242d276911a3d1d64e897159efb698b6ce2960ae4a5d6b49e20d` (snippet fix; 0.4.6 added migration 0019 on 2026-11-06; previous pins in `.env.before-core-0.4.6` and `.env.before-core-0.4.7`) |
| Frontend | deployed automatically from `main` (receipts under `~/.local/state/fleet-deploy/chicago-labor-archive/releases/`) |
| Catalog | 2,848 public documents from 12 titles; 40,809,188,015 bytes of originals, each verified against the manifest hash on the development host and again by the importer on the production server |
| Text | 376 documents have page text (17,965 pages); 2,472 scans (13,756 pages) have none and show "Document search is unavailable" until OCR runs |
| Recovery receipt | `independent_recovery_sha256` `146f615589f19ed03b9d71a0a499db754e8b7830d973803e2fea3d450b9e4348` |
| Database dump | `cla-20261106T200540Z.dump`, SHA-256 `2a47a69d…5d69e`, on the production server and the development host; restored into a disposable PostgreSQL 17 on the development host with matching counts for items, public reviews, indexes, page text, snapshots, observations and review history |
| Edge | `cla.Caddyfile` imported after `arkhiv.Caddyfile`; previous main file at `Caddyfile.before-cla-20261106`. The running Caddy was reloaded from `sites/_main-Caddyfile.reload-20261106` because its single-file bind mount still points at the pre-edit inode; the next container restart reads the same content from the main path |

Rollback of the public site: remove the `import /etc/caddy/sites/cla.Caddyfile`
line (edit in place so the inode is kept, or reload from a copy as above), then
`docker compose -p chicago-labor-archive -f compose.yml stop web core`. The
database, originals and inputs stay in place.
