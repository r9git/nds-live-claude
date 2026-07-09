# NDS.Live exploration

A hands-on Package Builder scaffold, built while comparing NDS.Live against HERE RDF
(the format used in the main RDF project). Goal: understand NDS.Live's modular
data-layer/SmartLayer structure and confirm the toolchain actually works end-to-end.

## Environment

- **Container runtime**: Podman 5.8.3 (installed via winget, `podman-machine-default`
  running on WSL2). Docker was the alternative; Podman was chosen for no commercial
  licensing concerns.
- **Auth**: `ndslive-setup` configured against `artifactory.nds-association.org`.
  Account resolved to **Member** edition (broader access than the free Community tier
  — likely provisioned through HERE's NDS Association membership).
- **SDK**: `ndslive` (Python SDK) installed from the authenticated package index, which
  pulls in `ndslive-yaml` (the Package Builder CLI), `ndslive-server`, `ndslive-client`,
  `ndslive-qgis`, and `zserio` (NDS.Live's binary serialization framework).

## What's in this repo

This is a `ndslive-yaml init --with-examples --tile-ids 1` scaffold:

- `smartlayer/metadata/*.yaml` — SmartLayer-level metadata (capabilities, module
  definitions, legal info, registry metadata, service definition, spatial extent,
  system reference).
- `smartlayer/header/1.yaml`, `smartlayer/tile/1.yaml` — a demo tile (fake ID `1` —
  real NDS.Live tile IDs come from a global tiling scheme, e.g. `560493054`, see
  `datalayer/_README.yaml`).
- `datalayer/` — where actual road/lane/etc. data layers would live, one subdirectory
  per layer type + version. Empty here — populating it needs real schema-conformant
  content, not fabricated data.

Notably, `smartlayer/metadata/_layer_metadata.yaml`'s commented examples show NDS.Live
modeling the same domain we pulled out of RDF: `SPEED_LIMIT_METRIC` as a road-range
attribute, `WEATHER` as a condition type. Same concepts, different structure — RDF is
one big relational schema; NDS.Live splits it into independent modules combined at
the SmartLayer service level.

## Build status

`ndslive-yaml yaml-to-bin . --map-name demo` — **partially works**:

- All 8 metadata + header YAML files serialize successfully through the real zserio
  pipeline (YAML → transform → resolve externs → build zserio object → serialize to
  bytes). This confirms the toolchain itself is functional end-to-end.
- Final SmartLayerTile packaging fails: the scaffolded tile declares 1 expected data
  layer (schema-enforced — zserio rejects `layers: []` with
  `Wrong array length for field SmartLayerTile.layers: 0 != 1!`), but no real
  datalayer content exists yet to satisfy it.

**To complete a real build**: populate `datalayer/<layer_name>/<version>/1.yaml` with
schema-conformant content for one module (the road layer's `ROADS_INTERSECTIONS`
example in `_layer_metadata.yaml` is the natural starting point given the RDF
comparison), matching the `schema_module`/`schema_type` declared in that layer's
metadata.

## Known issues hit along the way

- `ndslive-setup doctor`/`status` throw a harmless `UnicodeEncodeError` on Windows
  consoles using non-UTF8 codepages (cp1250 here) — a stray `↳` character in a debug
  log line. Cosmetic only; set `PYTHONIOENCODING=utf-8` to silence it.
- `ndslive-setup auth`'s interactive token prompt hangs indefinitely when stdin is
  piped on Windows (Python's `getpass` reads the console handle directly, ignoring
  redirected stdin). Use the documented `NDS_ARTIFACTORY_USER` / `NDS_ARTIFACTORY_TOKEN`
  env vars instead — checked before the interactive prompt, works headlessly.
- Container image pulls (`nds-mapviewer`, guessed OpenDRIVE-converter image names)
  returned `unauthorized: The client does not have permission for manifest` despite
  a verified, active registry login (`podman login --get-login` confirmed). Login
  succeeding doesn't imply pull entitlement to every repo in the registry — this
  needs checking on the account/entitlement side, not a local config problem.
- Exact package/image name for the OpenDRIVE ↔ NDS.Live converter is still unconfirmed
  — not in `ndslive-setup`'s tool catalog, and several guessed pip/image names all
  404'd. Likely documented on the SSO-gated `developer.nds.live` portal.
