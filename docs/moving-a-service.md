# Moving a service to products and editions

This guide is for teams that run their own SDMX-REST endpoint over StatCat
data, on Kubernetes with the data in Azure Data Lake Storage (ADLS Gen2). It
covers the move from single bundles to products, editions and the Inventory:
what to rebuild, how to publish to ADLS, and how a serving pod finds, pulls
and opens the live edition of each product.

Install these releases, with these caps:

| Package | Version | Cap in your `pyproject.toml` |
| --- | --- | --- |
| sdmxlib | 0.106.0 | `sdmxlib>=0.106.0,<0.107` |
| statcatlib | 0.27.0 | `statcatlib[blob]>=0.27,<0.28` |
| sdmxlib-rest | 0.15.0 | `sdmxlib-rest>=0.15,<0.16` |

These three releases install together on Python 3.14, which sdmxlib
requires, with DuckDB 2.0.1.

Every step below ran end to end on 2026-11-13 against a real storage account,
with sdmxlib 0.88.0, statcatlib 0.19.0 and sdmxlib-rest 0.10.3 installed from
PyPI into a fresh environment. Of the releases since then, three change a
format version ([version checks](architecture.md#version-checks)):

- statcatlib 0.21 writes search index format 4, and search over a format 3
  edition raises until the product is re-indexed
  ([Re-indexing for statcatlib 0.21](#re-indexing-for-statcatlib-021)).
- sdmxlib 0.96 moves the store schema from 2.52 to 2.54 and opens 2.54 only,
  so every product is sealed again
  ([Sealing again for sdmxlib 0.96](#sealing-again-for-sdmxlib-096)).
- sdmxlib 0.100 moves the store schema from 2.54 to 2.55 and opens 2.55 only,
  and sdmxlib 0.100.1 records fingerprints at canonical form 2, so every
  product is sealed again
  ([Sealing again for sdmxlib 0.100](#sealing-again-for-sdmxlib-0100)).

Their changes that reach this guide:

- sdmxlib 0.89 adds `tiers=` to `check_on_open`
  ([Checking an edition on open](#checking-an-edition-on-open)) and
  `write_observations(mode="merge")`
  ([Applying a revision delta](#applying-a-revision-delta)).
- sdmxlib 0.89's availability builders and sdmxlib-rest 0.11's
  `/availability` give the time dimension as a `timeRange`, where they gave a
  list of periods
  ([sdmxlib's Upgrading](https://statcat-suite.github.io/sdmxlib/upgrading/)).
- statcatlib 0.20's seal keeps the search index that `build_index` built,
  with its options, when no row changed since
  ([statcatlib's Upgrading](https://statcat-suite.github.io/statcatlib/upgrading/)).
- statcatlib 0.21 requires `lang=` on every label, filter and search call,
  returns each label as an `sdmxlib.LocalisedString`, and writes search index
  format 4
  ([statcatlib's Upgrading, 0.21.0](https://statcat-suite.github.io/statcatlib/upgrading/#0210-labels-carry-their-language-and-search-index-format-4)).
- sdmxlib 0.90 to 0.95 add the migration package, `sl.diff`, `sl.rewrite`
  and FMR support, and keep the store schema at 2.52, so an edition sealed
  with sdmxlib 0.89 opens unchanged. statcatlib 0.22 and sdmxlib-rest 0.11.2
  adopt sdmxlib 0.95 and change no format.
- sdmxlib-rest 0.11.1 returns a MetadataStructure's, a Metadataflow's and a
  DSD's referenced structures for `references=children`, `descendants` and
  `all`, where it returned none.
- sdmxlib-rest 0.11.2 requires DuckDB 2.0.1, which fixes 2.0.0's hangs and
  crashes at interpreter exit.
- statcatlib 0.22 lets `statcat upload` and the release job sign with a
  container SAS when `STATCAT_UNSAFE_AZURE_SAS` is set. Leave it unset: the
  identities below use workload identity only.
- sdmxlib 0.96 stores `MetadataConstraint`, `ReportingTaxonomy` and
  `ReportingTaxonomyMap` (store schema 2.54), and labels a code with no name
  in the requested language in another language its name holds, where it used
  the code's id. sdmxlib-rest 0.12's SDMX-CSV `<dim>_label` columns change for
  such codes
  ([sdmxlib's Upgrading](https://statcat-suite.github.io/sdmxlib/upgrading/)).
- sdmxlib 0.96.1 upgrades a copy of a 2.52 store to 2.54 in place, and
  statcatlib 0.23 uses it to seal each product again from its live 2.52
  edition, with no sources. statcatlib 0.23 refuses a format 3 search index
  ([statcatlib's Upgrading, 0.23.0](https://statcat-suite.github.io/statcatlib/upgrading/#0230-sdmxlib-0961-every-edition-sealed-again-from-its-252-edition-and-search-index-format-3-refused)).
- sdmxlib 0.96.2 adds the Inventory rule that supersedes a product's live
  entries at an old store schema, and statcatlib 0.23.1 runs it as
  `statcat admin supersede-schema`
  ([Sealing again for sdmxlib 0.96](#sealing-again-for-sdmxlib-096), step 4).
- sdmxlib 0.100 names a component's own representation
  `local_representation`, and its `representation` property falls back to the
  concept's core representation. sdmxlib 0.99 removes the SDMX-JSON 1.0
  structure writer
  ([sdmxlib's Upgrading](https://statcat-suite.github.io/sdmxlib/upgrading/)).
- sdmxlib-rest 0.13 returns, for `references=` on a MetadataStructure, the
  codelist a metadata attribute takes from its concept's core
  representation, and requires Starlette 1.11.
- statcatlib 0.24 seals each product again from its live 2.54 edition, and
  recomputes a data product's `partial_of` against the structure editions at
  form 2
  ([statcatlib's Upgrading, 0.24.0](https://statcat-suite.github.io/statcatlib/upgrading/#0240-sdmxlib-01001-store-schema-255-and-canonical-form-2)).
- sdmxlib 0.100.3 adds `canonical_form` to each Inventory leaf entry, copied
  from the edition's manifest, and statcatlib 0.25 fills it and reads an
  entry's form from it. The Inventory format stays 1.2.
- statcatlib 0.25 uses httpx2 in place of httpx. On Linux, httpx2 verifies
  TLS against OpenSSL's default CA file or directory, where httpx used
  `certifi`'s bundle, so a pod image needs a CA bundle (Debian's
  `ca-certificates` package) or `SSL_CERT_FILE` naming one. A log handler or
  filter set on the `httpx` logger goes on the `httpx2` logger
  ([statcatlib's Upgrading, 0.25.0](https://statcat-suite.github.io/statcatlib/upgrading/#0250-httpx2-in-place-of-httpx-and-the-canonical-form-in-each-leaf-entry)).
- sdmxlib 0.101 to 0.106 change the migration package and
  `FmrRegistry.submit`, and keep the store schema at 2.55 and the canonical
  form at 2, so an edition sealed with sdmxlib 0.100.3 opens unchanged.
  statcatlib 0.27 and sdmxlib-rest 0.15 adopt sdmxlib 0.106 and change no
  format.

Every suite library is pre-1.0, so cap each one below its next minor
([conventions](conventions.md#dependencies)), and raise a cap in the pull
request that adopts the new minor. Install with `uv add` (or `pip install`).

## What changes

| Before | Now |
| --- | --- |
| One bundle directory per dataset, served as it is | A **product** is a directory of sealed **editions** over a shared `data/` directory. Each edition is immutable and named by its UUIDv7 `edition_id`. |
| The deployment decides which bundle to serve | The **Inventory** records which edition of each product is `live`, `embargoed`, `superseded` or `withdrawn`, in a chain of immutable versions. |
| Bundles copied to wherever they are served | Editions are uploaded once to ADLS. A pod pulls the catalog files of the live edition and reads the observations from ADLS. |
| A release is a copy at the right time | `statcat release` makes embargoed editions live in one Inventory version at their `release_at`, after an access check. |

The [architecture page](architecture.md) describes the formats. Read it once
before you start.

## 1. Rebuild every bundle

sdmxlib 0.80 and later read edition manifest format 3.0 only, and refuse every
directory sdmxlib 0.79 or earlier wrote with `ManifestError`. Rebuild each
dataset as a product.

Seal with statcatlib 0.17 or later. The release job's fold reads two keys from
the manifest's `statcat` section, `kind` and `lifecycle`, and refuses an
edition that lacks them:

- a section with no product `kind` is refused with the rule `kind`;
- a new product whose section names no `lifecycle` is refused with the rule
  `lifecycle`, so an edition sealed with statcatlib 0.16 or earlier cannot be
  released on a server.

A producer fills a product's working copy and seals it through statcatlib's
`Catalog` (`Catalog.create`, `catalog.product(id).working_copy()`, `seal()`).
A seal writes the edition directory with `manifest.json`, `metadata.duckdb`,
`tables.ducklake` and the Parquet files under the product's `data/`. A second
edition of a product is sealed from a working copy of the live one, and its
manifest names the live edition as `previous`.

Structure products hold one agency's full codelists, concept schemes,
category schemes and hierarchies, and data products cut their partial
codelists from them. A structure product is sealed from
`Product.working_copy(kind="structure")`. Seal the structure products a data
product depends on before it, and upload them with it. statcatlib's [catalog
format, §3.2](https://statcat-suite.github.io/statcatlib/catalog-format/#32-structure-products-and-the-publish-check)
describes them.

## 2. Publish to ADLS

### Create the catalog once

```bash
export AZURE_STORAGE_ACCOUNT_NAME=<account>
statcat admin create az://<container>/<prefix>
```

It writes `catalog.json` with a new `catalog_id` and prints the id on standard
output. It refuses a prefix that already holds a catalog, naming its id, and a
prefix that holds catalog objects with no `catalog.json`. A new catalog's
embargo is off. Run `statcat admin embargo <url> on` after it to hold every
automatic release from the start.

### Upload each edition

```bash
statcat upload <product>/<edition_id> az://<container>/<prefix> --release-at 2026-11-20T13:30:00Z
```

The command copies only the files the store lacks, checks every listed file
against the digest the store keeps, and registers the edition in `pending/`.
No reader sees it until the release job folds it. Omit `--release-at` for an
edition that only `statcat admin release` publishes.

The upload builds its credential with `DefaultAzureCredential`, which reads a
workload identity's `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` and
`AZURE_FEDERATED_TOKEN_FILE`. It refuses to run when an account key, SAS,
endpoint override or emulator variable is set, in any letter case after
`AZURE_`. Check that the `oid` it prints is the identity you meant.

### Run the release job

```bash
statcat release az://<container>/<prefix> --config /etc/statcat/jobs.toml
```

One run folds `pending/` into `embargoed` entries, releases every entry whose
`release_at` has come, and retires old superseded and withdrawn entries. A
rerun against an unchanged catalog writes nothing. Schedule it at least twice
for each release time: a pre-flight run before it, which folds, and a run just
after it, which releases. A missed run is made up by the next.

The [jobs configuration](https://statcat-suite.github.io/statcatlib/api/jobs/)
holds the retention windows and the `[access]` block the release job requires.
Keep it in one ConfigMap shared by the release and GC jobs.

### The access check

Before it releases anything, the job lists who holds a role that reads the
container's blobs and compares each principal with the configuration's
allowlist. A principal off the list stops every automatic release, logs
`access.mismatch`, and names the principal; the fold and the retirement still
run. The test run showed this with a temporary reader role: the release was
skipped until the role was removed, and the next run released.

The release identity needs one custom role at the storage account, with two
actions and nothing else:

```json
{"Name": "statcat access check", "IsCustom": true,
 "Actions": ["Microsoft.Authorization/roleAssignments/read",
             "Microsoft.Authorization/roleDefinitions/read"],
 "NotActions": [], "DataActions": [], "NotDataActions": [],
 "AssignableScopes": ["/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Storage/storageAccounts/<account>"]}
```

Put on the allowlist the object id of every identity that reads the
container: the publish job, the release job, the GC job, the serving pods and
any preview deployment. List one known role assignment above the account as
a sentinel, so a listing that misses inherited assignments fails closed.

### Identities

| Identity | Needs |
| --- | --- |
| Publish job (`statcat upload`) | Read and write under `products/` and `pending/` (Storage Blob Data Contributor) |
| Release job (`statcat release`, `statcat admin`) | Read and write on `catalog.json`, `inventory/` and `CURRENT`, read on `products/` and `pending/`, and the custom role above |
| GC job (`statcat gc`) | Read on `catalog.json`, `inventory/` and `CURRENT`; list, read and delete under `products/` and `pending/` (Storage Blob Data Contributor) |
| Serving pods | Read on the container (Storage Blob Data Reader) |

No identity holds an account key or a SAS.

### Operator commands

| Command | Does |
| --- | --- |
| `statcat admin editions <url> <product>` | Lists a product's editions in every state |
| `statcat admin cancel <url> <product> <edition> --reason …` | Withdraws an embargoed edition before its release |
| `statcat admin release <url> <product> <edition> --reason …` | Makes an embargoed edition live now |
| `statcat admin rollback <url> <product> --reason …` | Withdraws the live edition and makes the superseded one live again |
| `statcat admin embargo <url> on\|off --reason …` | Holds or resumes every automatic release |
| `statcat admin supersede-schema <url> <schema> --reason … [--dry-run]` | Supersedes every product's live entry at an old store schema, after a schema rollout |
| `statcat gc <url> --config … --dry-run` | Plans what GC would delete; drop `--dry-run` to delete |

Run them under the release identity and name yourself in `--reason`; the
Inventory version records it.

## 3. Serve from a pod

A pod serves the live edition of a product in four steps. sdmxlib-rest 0.12
serves one edition per process. Phase 6 of the sharded catalog builds
StatCat-Suite/statcat-serve, which routes many products across pods, so keep
the code below small and replace it when statcat-serve ships.

### Read the live view

```python
import obstore
from azure.identity import DefaultAzureCredential
from obstore.auth.azure import AzureCredentialProvider
from obstore.store import AzureStore
from sdmxlib.inventory import LiveInventory
from statcatlib import TokenIdentity

store = AzureStore(
    "<container>",
    prefix="<prefix>",
    account_name="<account>",
    credential_provider=TokenIdentity(AzureCredentialProvider(DefaultAzureCredential())),
)


def fetch(path: str) -> bytes | None:
    try:
        return bytes(obstore.get(store, path).bytes())
    except FileNotFoundError:
        return None


live = LiveInventory(fetch).refresh()
entry = live.head("<product>")  # edition_id, manifest_sha256, dataflows, pull_bytes, ...
```

`LiveInventory` holds only `live` entries, so nothing embargoed reaches a pod.
`head` raises `KeyError` for a product with no live edition, such as one whose
only edition was cancelled. A cold `refresh()` reads every leaf on 64 threads:
7,000 leaves took about 1 s from a machine in the account's region. Call
`refresh()` again to see a new Inventory version.

### Pull the required tier

```python
from pathlib import Path
from sdmxlib.edition import decode_manifest, edition_files

base = f"products/<product>/{entry.edition_id}"
raw = fetch(f"{base}/manifest.json")
manifest = decode_manifest(raw, f"az://<container>/<prefix>/{base}/manifest.json")
product_dir = Path("/var/cache/editions/<product>")
for name in edition_files(manifest, tiers=("required",)):
    target = product_dir / name
    target.parent.mkdir(parents=True, exist_ok=True)
    target.write_bytes(fetch(f"products/<product>/{name}"))
(product_dir / entry.edition_id / "manifest.json").write_bytes(raw)
```

`edition_files` returns paths under the **product** directory, such as
`<edition_id>/metadata.duckdb`, so join them to the product, never to the
edition. The required tier is `metadata.duckdb` and `tables.ducklake`, about
19 MB for a small table. Write `manifest.json` last, so a crash mid-pull
leaves a directory that does not open. The Parquet files stay in ADLS.

### Open the edition with its data in ADLS

```python
import sdmxlib as sl

engine = sl.EditionEngine(
    secrets=[sl.StoreSecret("azure", provider="credential_chain", options={"account_name": "<account>"})]
)
registry = sl.LocalRegistry.edition(
    product_dir / entry.edition_id,
    remote=f"az://<container>/<prefix>/{base}/",
    engine=engine,
    manifest_sha256=entry.manifest_sha256,
)
```

- `remote` names the edition directory in ADLS, and DuckDB reads the Parquet
  files from there through the engine's secret.
- `manifest_sha256` makes the open refuse a directory whose manifest is not
  the one the Inventory records, with `ManifestError`. The test opened a
  superseded edition with the new edition's hash, and it was refused.
- The test ran DuckDB's `credential_chain` under a virtual machine's managed
  identity. Check that the chain picks up your pod's workload identity before
  you rely on it.
- One `EditionEngine` can hold many editions, sharing one buffer pool and
  `memory_limit`.

### Serve it with sdmxlib-rest

```python
from sdmxlib_rest.app import RestSettings, create_app, library_routers
from sdmxlib_rest.provider import OpenedCatalog
from sdmxlib_rest.runtime import CatalogRuntime


class LiveEditionProvider:
    def open(self) -> OpenedCatalog:
        registry = open_live_edition()  # the three steps above
        return OpenedCatalog(registry=registry, meta_conn=registry.connection, on_close=registry.close)


app = create_app(
    CatalogRuntime(LiveEditionProvider()),
    RestSettings(title="my-sdmx-api", version="1.0.0"),
    routers=[*library_routers(), data_router],
)
```

`library_routers()` serves `/structure`, `/metadata` and `/availability`.
The `/data` route is yours to write, from the helpers in `sdmxlib_rest.data`
([Writing a data route](https://statcat-suite.github.io/sdmxlib-rest/data-plane/)).
In the test, a route that resolved the dataflow, filtered on the key and
streamed the rows served 200 rows from ADLS in 0.16 s. Two details:

- `key_dimension_ids` includes `TIME_PERIOD`. A dotted SDMX key covers the
  other dimensions, so drop the time dimension before you split the key.
- Every cache and the ETag key on the manifest's `edition_id`, so a new live
  edition invalidates them by itself.

### Move to a new live edition

When `refresh()` shows a new `manifest_sha256` for a product, pull its
required tier, open it, and serve from it before you close the old registry.
In the test, a revised edition stayed invisible to pods while it was
embargoed, `/data` returned its rows once it was released, and a rollback
brought the old edition back for the next pod that read the Inventory.

## Applying a revision delta

A revision is a new edition of the product, sealed from a working copy of the
live one. To apply a delta file that adds periods and revises earlier ones,
merge it into each observation table by the columns that identify an
observation, then seal:

```python
import sdmxlib as sl

wc = catalog.product("<product>").working_copy()
binding = wc.registry.binding_for(sl.SdmxUrn.parse("<dataflow urn>"))
schema, table = binding.table_location.split(".")
wc.registry.write_observations(
    schema=schema,
    table=table,
    source=delta,  # a Polars frame, an Arrow table or a DuckDB relation
    mode="merge",
    keys=("REF_AREA", "SEX", "TIME_PERIOD"),  # the dimension columns and the time column
)
wc.seal()
```

A source row whose keys match a table row replaces it, a row with no match is
inserted, and rows the delta does not name stay. The merge commits as one
DuckLake snapshot or not at all, and refuses a delta with a duplicate key
before it writes anything. The source must have the table's columns, by name.
The seal rewrites each data file that held a revised row, so the edition
ships no delete file. The merge deletes no observation: a delta that withdraws
rows needs its own `DELETE` on `wc.registry.connection` before the seal.

## Checking an edition on open

`sdmxlib.edition.check_on_open(path, stamps=, remote=)` checks a pulled
edition against its manifest once and stamps the result, so a restart runs a
quick check. Without `tiers=`, it reports each missing file outside `data/`,
so a pod that pulled the required tier alone gets a finding for each
lazy-tier file, such as the search index under `search/`. A pod that holds the
required tier alone calls `check_on_open(..., tiers=("required",))` before it
reports ready (sdmxlib 0.89, StatCat-Suite/sdmxlib#384).

## Sealing again for sdmxlib 0.100

sdmxlib 0.100 opens a store at schema 2.55 only, and raises `StoreSchemaError`
for an edition sealed at 2.54 by sdmxlib 0.99 or earlier. sdmxlib 0.100.1
records every fingerprint at canonical form 2, where earlier releases
recorded form 1, and compares fingerprints only between editions at one form.

statcatlib 0.24 seals each product again from its live 2.54 edition, with no
sources, by the path the 0.96 upgrade below uses. A data product's partials
record `partial_of`, the fingerprint of the codelist each was cut from, and
statcatlib 0.24 recomputes it against the structure editions at form 2. A
data product sealed before its structure products raises `SealCheckError`
naming the codelist; `Catalog.seal` seals a batch's structure products first.
Upgrade in this order:

1. Upgrade the release job and every producer that runs `statcat upload` to
   statcatlib 0.27. Its release job refuses an edition at form 1
   (`canonical-form`), and statcatlib 0.23's job refuses a 2.55 edition.
2. Seal every product again, structure products before data products, then
   upload the editions and run the release job. Upload the structure editions
   before the data editions, or release them in the same run. A product whose
   newest 2.54 edition is embargoed waits until that edition is released or
   cancelled.
3. Upgrade the readers: the pods, to sdmxlib 0.106.0, statcatlib 0.27 and
   sdmxlib-rest 0.15, and any `EmbargoReader` service. A pod upgraded before
   its product is sealed again gets `KeyError` from `head`.
4. Once every reader runs statcatlib 0.24 or later and the old pod image's rollback
   window has closed, supersede the 2.54 entries under the release identity:

   ```bash
   statcat admin supersede-schema az://<container>/<prefix> 2.54 --reason "end the 2.55 rollout" --dry-run
   statcat admin supersede-schema az://<container>/<prefix> 2.54 --reason "end the 2.55 rollout"
   ```

[statcatlib's Upgrading, 0.24.0](https://statcat-suite.github.io/statcatlib/upgrading/#0240-sdmxlib-01001-store-schema-255-and-canonical-form-2)
gives the batch that seals every product of a catalog again.

## Sealing again for sdmxlib 0.96

sdmxlib 0.96 opens a store at schema 2.54 only, and raises `StoreSchemaError`
for an edition sealed at 2.52 by sdmxlib 0.95 or earlier. The Inventory
records each edition's schema, and a reader sees only the editions at its own,
so a product sealed at 2.52 alone has no live edition for a statcatlib 0.23
reader.

statcatlib 0.23 seals each product again from its live 2.52 edition, with no
sources: a working copy copies the edition's `metadata.duckdb`, upgrades the
copy in place, and keeps every row and the product's search index options, so
the seal reuses every stored vector. The new edition names the 2.52 edition as
`previous`, and both stay live: statcatlib 0.22 readers see the 2.52 edition,
statcatlib 0.23 readers the 2.54 one. Upgrade in this order:

1. Upgrade the release job and every producer that runs `statcat upload` to
   statcatlib 0.23. Each release job checks references against the structure
   editions it can open: 0.23's refuses a 2.52 structure edition, and 0.22's a
   2.54 one.
2. Seal every product again, structure products before the data products that
   refer to them, then upload the editions and run the release job. A product
   whose newest 2.52 edition is embargoed waits until that edition is released
   or cancelled.
3. Upgrade the readers: the pods, to sdmxlib 0.96.2, statcatlib 0.23.1 and
   sdmxlib-rest 0.12, and any `EmbargoReader` service. A pod upgraded before
   its product is sealed again gets `KeyError` from `head`.
4. Once every reader runs statcatlib 0.23 and the old pod image's rollback
   window has closed, supersede the 2.52 entries
   ([§9.2 step 5](https://statcat-suite.github.io/sdmxlib/design/sharded-bundle-catalog/#92-rollout-procedure-for-a-schema-bump)),
   under the release identity:

   ```bash
   statcat admin supersede-schema az://<container>/<prefix> 2.52 --reason "end the 2.54 rollout" --dry-run
   statcat admin supersede-schema az://<container>/<prefix> 2.52 --reason "end the 2.54 rollout"
   ```

   The command writes one Inventory version and prints each entry it
   supersedes. It refuses a product whose only live entry is at 2.52, prints
   it as `REFUSED`, and exits 1; seal that product again and rerun. The
   release job retires the superseded entries after the retention window, and
   GC then deletes their files. `statcat admin rollback` cannot bring a 2.52
   entry back once it is superseded.
[statcatlib's Upgrading, 0.23.0](https://statcat-suite.github.io/statcatlib/upgrading/#0230-sdmxlib-0961-every-edition-sealed-again-from-its-252-edition-and-search-index-format-3-refused)
gives the loop that seals every product of a catalog again.

## Re-indexing for statcatlib 0.21

statcatlib 0.21 writes search index format 4 and opens formats 3 and 4. Over
a format 3 edition every label, facet and query call works, and every search
call raises `IncompatibleCatalogError` until the product seals a format 4
edition. statcatlib 0.20 refuses a format 4 index, so upgrade every reader and
producer (pods, the release job, `statcat upload`, `statcat verify-catalog`)
to 0.21 before the first re-index.

Re-index each product once: open a working copy, call `build_index` with the
`model_name` the product was built with so the stored vectors are reused,
seal, then upload and release the edition as in [Publish to ADLS](#2-publish-to-adls).
A product whose newest edition is embargoed waits until that edition is
released or cancelled, because a working copy starts from the live edition.
The `statcat` schema, the `statcat` section and the Inventory do not change,
so no product is re-ingested.
statcatlib 0.23 refuses a format 3 index, so a catalog that still holds one
re-indexes with statcatlib 0.21 or 0.22 before it seals again for sdmxlib
0.96.
[statcatlib's Upgrading, 0.21.0](https://statcat-suite.github.io/statcatlib/upgrading/#0210-labels-carry-their-language-and-search-index-format-4)
gives a loop over every product of a catalog directory and lists the API
changes: `lang=` is required on every label, filter and search call, labels
are `LocalisedString`s, and bulk results carry `gaps`.

## Pitfalls the test found

| Pitfall | Do this |
| --- | --- |
| `edition_files` paths are relative to the product directory | Join them to `products/<product>/`, never to the edition directory |
| `LiveInventory` takes a `Fetch`, a callable from a path to bytes or `None` | Wrap your store as shown above. statcatlib's `_ObjectOps` is private; do not import it |
| A missing blob raises `FileNotFoundError` from `obstore.get` | Return `None` for it in your `Fetch`, so the reader takes the absence as a fact |
| `head` raises `KeyError` for a product with nothing live | Answer 404 for that product's dataflows |
| An edition sealed with statcatlib 0.16 or earlier | The fold refuses it with `lifecycle`; seal it again with 0.17 or later |
| A pod on sdmxlib 0.96 finds no live edition for a product sealed at 2.52 | Seal the product again before you upgrade the pods |
| A pod on sdmxlib 0.100 finds no live edition for a product sealed at 2.54 | Seal the product again before you upgrade the pods |
| A data product's seal raises `SealCheckError` naming a codelist | Seal its structure product again first, then seal the data working copy |

## Checklist

1. Pin sdmxlib 0.106.0, statcatlib 0.27 and sdmxlib-rest 0.15 with the caps
   above. For a catalog sealed with earlier releases, upgrade the release job
   and producers first, seal each product again, upgrade the readers, then
   supersede the 2.54 entries
   ([Sealing again for sdmxlib 0.100](#sealing-again-for-sdmxlib-0100)).
2. Rebuild every dataset as a product with statcatlib 0.17 or later, with its
   structure products.
3. Create the custom access-check role and the four identities.
4. Write the jobs configuration with the allowlist and a sentinel.
5. `statcat admin create` the catalog.
6. Upload, then run `statcat release` before and after each release time.
7. In the pod, read the live view, pull the required tier, open with `remote=`
   and `manifest_sha256=`, and serve with your `/data` route.
8. Test a revision, a cancel and a rollback against a test prefix before you
   publish real data.

## What comes next

- **statcat-serve** (Phase 6) ships the router, pulls, pools, readiness and a
  result store keyed by fingerprint, over sdmxlib-rest. It replaces the pod
  code in section 3.
- **Inventory expiry** (statcatlib's history stage 2) is opt-in and is built
  after Phase 6 starts. A catalog that does not opt in keeps every Inventory
  version, and behaves as described here.
