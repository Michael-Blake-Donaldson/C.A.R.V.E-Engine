# CARTOGRAPHER
## Geospatial Procedural Game World Engine — Codex implementation specification

**Status:** Proposed engineering specification, not an implemented product.  
**Release target:** QGIS desktop plugin + Unity editor importer; Godot is a post-v1 extension.  
**Product promise:** From real geography to editable, asset-independent game environments.  
**Cost constraint:** No paid APIs, hosted AI, subscriptions, or proprietary asset purchases required to build or demonstrate the core product. Unity usage remains subject to its applicable license.  

---

## 1. Mandatory instructions for Codex

Act as a senior software engineer, geospatial engineer, technical artist, security reviewer, and product-minded UX engineer. Prioritize correctness, maintainability, reliability, and a cohesive user experience over speed or feature count. Do not treat this document as permission to claim untested functionality.

1. Read the entire specification and inspect the repository, existing worktree, installed runtimes, and applicable repository instructions before modifying anything. Preserve user changes. Record assumptions and conflicts in `docs/decisions/`.
2. Implement phases in order. Each phase consists of independently reviewable, tested increments. Commit each increment locally; never defer all commits to a phase boundary. Never push, publish, create remote repositories, purchase services, or change external accounts without explicit authorization.
3. At each checkpoint, inspect `git status`, inspect the diff, run relevant checks, fix failures, and stage only intended files. Use Conventional Commits (`feat:`, `fix:`, `test:`, `docs:`, `refactor:`, `build:`, `ci:`). Aim for one logical change per commit; split large changes when practical. Keep tests with behavior changes. Do not create empty commits, amend user commits, force-push, reset destructive changes, or bypass hooks.
4. Use actual implementation and tests. No fake dashboards, fabricated screenshots, TODO-only primary flows, swallowed exceptions, fake test results, or claims of visual verification without seeing the application. Temporary stubs must be explicitly labeled and replaced before their acceptance gate.
5. Maintain `docs/PROGRESS.md` with phase/checkpoint, commit IDs, commands, actual results, open defects, environment blockers, and next steps. Update it in a small commit at each phase exit. If a required tool is unavailable, finish independently testable work and record the missing validation; do not mark the phase complete or silently substitute a mock for a real integration.
6. Add concise comments explaining non-obvious reasoning, coordinate conventions, algorithm invariants, thread constraints, security decisions and tradeoffs. Prefer clear names, types, and small functions to comments restating code. Public APIs need docstrings/XML docs as appropriate.
7. Use supported APIs verified against the selected version. Do not invent SDK methods or blindly copy obsolete tutorials. Avoid dependency churn and unreviewed generated code. No global pip installs into QGIS, automatic downloads of executable code, or secret-bearing configuration committed to Git.
8. Before every phase exit: run applicable lint, type checks, unit tests, integration tests, security checks, and manually inspect affected UI when available. Report failures with reproduction instructions. A failing required gate blocks the next dependent phase.
9. If the specification conflicts with real SDK constraints, document the evidence and select the smallest compatible alternative. Keep the public contract stable or introduce a versioned migration. Escalate irreversible or material scope changes rather than hiding them.

### Commit protocol example

```bash
git status --short
git diff
# Run focused tests and static checks for this increment.
git add <explicit-intended-paths>
git diff --cached --check
git diff --cached
git commit -m "feat(terrain): normalize elevation tiles deterministically"
```

Do not literally run placeholder paths. Checkpoint commit titles below are suggested boundaries, not instructions to create empty or artificial commits. Keep unrelated formatting separate. On an existing branch, preserve its history and user work; create a feature branch only if appropriate and permitted by repository workflow.

## 2. Product scope and acceptance journey

A game developer opens QGIS, selects a region, loads elevation and optional water/land-cover data, chooses a seed and generation parameters, previews terrain suitability, generates settlements and territories, inspects local layouts, edits or locks features, generates roads and vegetation zones, exports a portable world bundle, opens Unity, maps semantic categories to their own prefabs, previews a placement plan, imports the world, and can explore it using a simple demonstration camera/controller. Reimporting must be safe and deterministic. Game mechanics, combat, NPC AI, custom art and detailed 3D models are not part of v1.

### Release slices

- **Alpha / vertical slice:** Offline synthetic fixture, terrain, settlement points, exported bundle, Unity terrain plus placeholder buildings; end-to-end before expensive expansion.
- **Beta:** Real geographic input, territories, roads, local layouts, vegetation, mapping UI, safe reimport, map styles, metadata and basic history.
- **1.0:** Validated regional workflows, performance budgets, installable artifacts, documentation, reproducible demo, no unresolved critical/high security issues or release-blocking defects.
- **Later:** Godot importer, large-world streaming, richer simulations, modular castle assembly, advanced biome/climate models, arbitrary non-square tiles, terrain editing. Do not promise these in v1.

### Explicit product boundaries

- Real geography is the foundation; political identities and generated infrastructure are fictional. Users can supply synthetic terrain instead.
- Procedural castle footprints, walls, towers, and placement records are not detailed architectural models. Use developer-supplied prefab modules or primitive placeholders.
- Do not promise physically accurate hydrology, socioeconomic prediction, historical accuracy, survey-grade geography, or automatic production-ready AAA game worlds.
- Initial target: regional rectangular worlds from 1–25 km per side, subject to resolution and resource caps. Default demo 4 km × 4 km; default 513 × 513 height samples on one square tile. Larger regions are tiled when supported and may require coarser sampling. Distinguish map size from runtime performance.
- Windows is the primary desktop verification target; Linux CI for core and QGIS integration where available. Do not claim macOS support without testing. Unity 6 supported LTS line and QGIS 3.44 LTR baseline are proposed compatibility targets; verify installed and supported patch versions before coding and record exact matrix. Pin versions, not moving `latest` tags. Verify licensing and runtime compatibility in Phase 0.

## 3. Architecture and repository

Use a modular monolith, not microservices. Keep domain algorithms independent from GUI and engine APIs. Prefer native QGIS/GDAL capabilities where needed, standard library + NumPy for portable math when supported, and optional dependencies only after a documented necessity. No server, database daemon or accounts needed.

```text
cartographer/
  AGENTS.md                      # condensed mandatory engineering rules
  README.md  LICENSE  SECURITY.md  CONTRIBUTING.md  CHANGELOG.md
  pyproject.toml
  core/cartographer_core/
    domain/                      # typed models, invariants, IDs
    application/                 # orchestrators, stage contracts, cancellation
    terrain/                     # grids, masks, suitability
    settlements/                 # candidate placement and naming
    territories/                 # contiguous assignment, vectorization adapter ports
    routes/                      # graph and least-cost path
    layouts/                     # lots, roads, buildings, castle modules
    ecology/                     # vegetation and land use
    history/                     # bounded fictional simulation
    interchange/                 # schemas, validation, serialization
  qgis_plugin/cartographer/
    __init__.py  metadata.txt    # QGIS classFactory entry point
    plugin.py  resources/  ui/  adapters/  processing/
  unity/com.cartographer.world-importer/
    package.json  Editor/  Runtime/  Tests/  Samples~/  Documentation~/
  schemas/                       # shared versioned interchange contracts
  fixtures/                      # small synthetic data and license manifests
  tools/                         # reproducible build/test/packaging scripts
  tests/unit/ tests/integration/ tests/contract/ tests/performance/
  docs/decisions/ docs/design/ docs/PROGRESS.md
  .github/workflows/
```

Adjust package layout to actual tooling; use one authoritative source for core and schema files, stage them reproducibly into distribution packages. No runtime sys.path hacks or duplicate maintained code copies. QGIS imports live only in adapters; UnityEditor imports only in editor assemblies. Domain code does not mutate UI or filesystem directly. Explicit ports for dataset loading, persistence, progress, cancellation, and output sinks. Prefer immutable typed records at boundaries, explicit units, dependency injection where it simplifies testing, composition over deep inheritance. Do not add a framework solely for theoretical extensibility.

### Data and execution pipeline

`Input validation → CRS/grid normalization → terrain analysis → settlement placement → territory assignment → route generation → local layouts → vegetation → optional history → presentation/export → engine import`.

Each stage declares input/output version, deterministic seed derivation, validation, diagnostics, progress and cancellation. Store cache keys based on canonical configuration, algorithm version and source content hash; invalidate dependent stages when inputs change. No hidden mutable globals. Keep user edits separate from generated output and apply locks/overrides through explicit merge policies. Expose stage-level regenerate only when dependency invalidation is implemented.

## 4. Shared world contract (mandatory before feature expansion)

Use a versioned directory bundle rather than zip by default. Optional zip later requires explicit extraction safeguards. Canonical project model uses projected metric coordinates, a documented horizontal CRS and vertical datum/units where known. Store source CRS and transformation provenance. Geographic latitude/longitude is not a distance unit. Use a suitable projected CRS for regional calculations; reject or split antimeridian/polar/oversized cases not supported. Always use explicit axis order through the selected adapter. Never silently assume WGS84 for unknown input.

Local coordinates: origin at southwest corner, east = +X, north = +Z in Unity, elevation = +Y. All distances in meters; yaw degrees clockwise from north for asset placement, document conversion and test it. Store absolute origin and CRS WKT or authority identifier; store local coordinates at export to avoid floating-point precision loss. Height samples row 0 = south, column 0 = west; explicit row-major, unsigned 16-bit little-endian encoding, shared global elevation offset and range, north-up source rasters explicitly flipped if needed. Quantization error bound = range / (2 × 65535) plus source interpolation error; flat terrain uses a positive encoded range and zero samples. Unity receives normalized heights indexed `[z,x]`; test asymmetric ramps. Neighboring tiles share exactly the same border samples. Never include nodata as terrain elevation; mask, fill using a documented method within limits, or reject. Define water masks separately.

```text
world.cartographer/
  manifest.json
  terrain/tile_0_0.r16
  features/settlements.json
  features/territories.json
  features/routes.json
  features/placements.json
  features/zones.json
  features/history.json              # optional
  licenses/sources.json
```

Manifest required fields: `schema_version`, `generator_version`, `world_id`, `seed` (string), `crs`, `origin`, `bounds_m`, `vertical_reference`, `height_encoding`, `tiles` (ID, bounds, resolution, file, sample count), `files` (relative path, bytes, SHA-256, media type), `config`, `provenance`, and feature counts. Exclude wall-clock timestamps from deterministic content or keep them as non-semantic metadata. Use canonical JSON serialization with sorted keys, stable numeric policy and no NaN/Infinity. Document schema major/minor policy; reject unknown major and unsupported required features. Optional fields may be ignored only when contract allows.

Placement record: stable ID, semantic category (`house`, `market`, `castle_wall`, `castle_tower`, `tree`, etc.), position `[east, elevation, north]`, yaw, dimensions/scale policy, settlement ID, terrain alignment policy and variant seed. Do not serialize executable scripts, prefab paths, remote URLs or arbitrary Unity components. Mapping occurs locally in Unity. Route record: stable ID, class, endpoints, polyline, width, crossing metadata and optional grade diagnostics. Settlement record: ID, category, fictional name, population, position, suitability, territory ID and layout bounds. Territories: non-overlapping land polygons or raster ownership plus derived vector boundaries, with holes and multipart handling documented. Zones: polygons/masks with category and density. Define referential integrity, unique IDs, allowed enums, limits, finite numbers, bounds, path constraints and geometry validity in schemas and semantic validators.

Example manifest excerpt (illustrative, intentionally incomplete):

```json
{
  "schema_version": "1.0.0",
  "generator_version": "0.1.0",
  "world_id": "demo-river-valley",
  "seed": "18465",
  "crs": "EPSG:32617",
  "origin": {"easting_m": 500000, "northing_m": 3100000},
  "bounds_m": [0, 0, 4000, 4000],
  "height_encoding": {"format": "uint16-le", "row_order": "south_to_north", "offset_m": 20, "range_m": 500}
}
```

Implement shared golden fixtures consumed by both Python and C# validators. Hashes detect corruption, not authenticity; never trust a bundle just because its checksums match.

## 5. Security, privacy and licensing baseline

Threat model: untrusted raster/vector files and exported bundles, oversized or malformed geometry/JSON, path traversal/symlinks, malicious archives, dependency compromise, unsafe downloads, Unity editor-side arbitrary asset references, accidental overwrite, UI denial of service, and location disclosure. Document trust boundaries and mitigations in `docs/design/threat-model.md`.

- Offline-first; no telemetry, credentials, analytics, network calls or uploads by default. Explicit user consent for optional data fetching; show provider, extent, estimated size, license and destination. HTTPS, timeouts, bounded retries, streaming byte caps, cancellation, trusted provider allowlist and redirects validation. No arbitrary URL ingestion in v1. Never log secrets or unnecessary absolute paths/geographic details.
- Validate files before expensive processing: allowed formats/drivers, local regular files, bounded dimensions/counts, compressed and decoded sizes, finite values, CRS, geometry complexity. Do not use pickle, eval, exec, unsafe YAML loading, shell interpolation, or execute embedded scripts. Prefer GDAL local allowlisted drivers; reject virtual/network filesystem prefixes and VRT or external references unless explicitly secured and tested. Keep native GIS dependencies patched; acknowledge parser vulnerabilities cannot be eliminated by extension checks.
- For interchange: reject absolute paths, drive letters, UNC, traversal segments, symlinks/reparse-point escapes, duplicate normalized/casefold paths and invalid names. Canonicalize under chosen root and verify containment; account for TOCTOU where practical. Reject extra unexpected files where contract requires. Parse bounded JSON with strict types/depth/count limits; reject duplicate keys and non-finite numbers; validate hash, bytes, exact raster size, dimensions and semantics before scene changes. Do not deserialize arbitrary object types. No automatic code execution, package installs, prefab fetching or shell commands from bundles.
- Use least privilege; never require admin. Export to a staging directory on same volume, verify, then commit via safe rename; refuse existing targets by default or use explicitly confirmed backup/versioned output. Handle partial failures, disk-full and cancellation. Unity generated assets confined to a dedicated sanitized root; never overwrite user-authored content without consent. Track ownership IDs and import receipts. Undo where supported; explicit rollback for created files because Unity Undo alone is not transactional.
- Initial caps (tunable downward): 16 tiles, 2049 samples per tile, 256 MiB raw height data, 1 GiB total bundle, 32 MiB per feature JSON, 100k placements, 1m total route/geometry vertices, depth 32; validate cumulative budget before allocation. Default interactive preview much smaller. Profile real memory and lower limits if needed. No arbitrary user override above hard safety limits without design review.
- Pin and audit dependencies; document host-provided QGIS/GDAL/Qt versions separately. Use dependency review, secret scanning, Python static security checks (e.g., Bandit), dependency audit where supported, and C# analyzers. Pin GitHub Actions to reviewed commit SHA, grant minimal token permissions, avoid executing untrusted PR code with secrets, never expose signing credentials. Generate dependency/license inventory and release checksums. Triage findings with rationale; no blanket suppression.
- Verify QGIS distribution licensing and plugin repository requirements; proposed GPL-3.0-or-later for QGIS/core subject to compatibility review. Keep Unity importer separately licensed (proposed MIT) only if cleanly separated via data contract and legal compatibility reviewed; do not copy GPL code into importer without review. Record SPDX identifiers, third-party notices and dataset attribution. Natural Earth, OSM, elevation providers and art assets have distinct terms; do not redistribute restricted samples. Synthetic fixtures avoid license ambiguity. Do not assume generated datasets erase upstream obligations.

## 6. UI/UX and art direction standards

Design for game developers unfamiliar with GIS. Native QGIS dock panel/wizard and Unity EditorWindow; respect host theme, scaling and platform conventions. No web dashboard merely for aesthetics. Visual hierarchy: muted neutral surfaces, clear section titles, one primary action, semantic status colors plus text/icons, meaningful map legends. Prefer consistent spacing (4/8/16 logical pixels), accessible font sizes, concise labels, aligned controls and responsive resizing. Avoid ornamental gradients, dense panels, and tiny custom controls. Use original simple vector icon and legally usable symbols/fonts; no paid asset packs.

### QGIS workflow

1. **Source:** choose existing layer/local file or synthetic demo; map extent selection; preview coverage, CRS and estimated size. Explain unsupported inputs and how to resolve them.
2. **World:** seed, era preset, world dimensions, settlement counts, density, optional modules. Basic/advanced separation; tooltips state units and effects. Show estimated workload before generation. Presets are editable, resettable and versioned.
3. **Preview:** suitability layer with legend, land/water and exclusion overlays; sample candidate diagnostics. Do not imply preview is exact final geometry unless it is.
4. **Generate:** real stage progress, cancellation, elapsed time, nonblocking UI; disable conflicting actions. Use QGIS task API and main-thread handoff for QGIS objects; do not touch GUI/project layers from workers. Clean up on unload/project switch. No fake progress bars.
5. **Inspect/edit:** select features, inspect suitability and attributes, rename, lock and adjust supported features; mark stale dependencies and offer explicit regeneration. Undo/redo for supported edits using host mechanisms or domain commands.
6. **Style/export:** preview themes, validate export, show file location and license notices, export portable bundle and map image; clear completion and actionable error details.

### Unity workflow

`Select bundle → Validate → Map asset categories → Preview/dry run → Import → Inspect report → Reimport/rollback`. Show manifest summary, tile size, feature counts, missing mappings, warnings, target folder and ownership consequences before write. Mapping uses local prefab object fields, category-specific variants, pivot/scale/orientation controls and placeholder fallback toggle. Preview may show bounding boxes/gizmos with counts and sampled positions; do not instantiate thousands of assets just to preview. Import button disabled on invalid input; cancellation cleans staging. Offer focus/select generated objects and locate report. Persist mappings in a local ScriptableObject, not bundle content.

### Accessibility and verification

Keyboard navigation, logical tab order, visible focus, accessible names, text alternatives, no color-only distinctions, support dark/light and 100–200% scaling, clear field-level validation with recovery guidance. Test minimum 1280×720, larger desktop and high DPI, empty/loading/error/canceled/success states, long labels and missing assets. Use host-native widgets to support assistive tech. Target WCAG-style contrast (4.5:1 body text, 3:1 meaningful UI graphics where feasible); do not claim formal compliance without audit. Capture actual screenshots and review them, not synthetic mockups alone. Establish visual regression fixtures for maps, tolerance-aware by platform/font. No artistic perfection claims; document known limitations.

## 7. Testing and performance policy

Core unit tests: deterministic seeds, bounds, coordinate transformations, masks, slope, stable IDs, scoring, path constraints, geometry invariants, validation and error paths. Property tests for seed reproducibility, no settlements in water, no overlapping lots, route connectivity and path safety; use bounded deterministic property seeds. Integration: real QGIS plugin load/unload, processing and export; Unity EditMode importer and real editor smoke test; PlayMode demo checks if controller included. Shared contract golden fixtures and malformed cases consumed on both sides. End-to-end: generate synthetic valley, export, import into clean Unity project, verify heights, objects and report, rerun and verify no duplicates. Test real dataset with documented license. CI must distinguish skipped/unavailable checks from passes.

Core line coverage target ≥85% (report branch coverage too), critical validation/security paths explicitly tested; coverage does not replace behavioral tests. Use Ruff formatting/lint, mypy or equivalent for portable core, pytest, C# compiler/analyzers, Unity Test Framework. Integrations may use host-specific runners. Test dependency locks and packaging from clean environments. No fake QGIS/Unity integration passing through mocks alone.

Performance initial engineering targets on documented reference hardware (measure, adjust via ADR if unrealistic): 4 km / 513² demo, 20 settlements, 2k placements, under 60s generation and under 60s import, peak additional memory under 1 GiB per host, UI stays responsive and cancellation acknowledged within 2s between bounded work units. Benchmark 1025² and tiled workload separately. Avoid all-pairs computation on raster cells, per-pixel Python loops, excessive geometry operations, per-object terrain sync and unnecessary copies. Use spatial index, vectorized arrays, bounded graph search and batched editor operations; profile before optimizing. Do not fabricate benchmark values.

## 8. Detailed implementation phases

Every phase below inherits Sections 1–7. Each numbered checkpoint is a small commit boundary. Record actual commands and evidence. Complete gates before declaring a phase done.

### Phase 0 — Discovery, compatibility and engineering charter

**Objective:** eliminate major environment and licensing risks before building.

- Inspect repository and local machine. Verify Python executable used by QGIS, QGIS/Qt/GDAL versions, Unity editor version/license availability, C# compatibility, available disk/RAM and Git. Document install commands for Windows and Linux; never silently install privileged software.
- Spike a minimal plugin load/unload and a minimal Unity editor terrain creation in isolated samples. Validate how QGIS packages core dependencies and how Unity package is imported. Evaluate QGIS processing provider vs plugin dock; retain dock for guided workflow and expose processing algorithms where useful.
- Select CRS policy, height encoding, licensing boundaries, version matrix, dependency strategy and distribution plan. Review official docs listed below. Record alternatives rejected and why.
- Define product backlog with release priorities and measurable acceptance, threat model and initial UX flow. Identify existing competing plugins and avoid falsely claiming novelty.

**Commit checkpoints:** `docs: define product scope and acceptance criteria`; `docs: record runtime and licensing decisions`; `test: add isolated host compatibility probes`; `docs: establish threat model and phase tracking`.

**Gate:** exact verified runtime matrix or documented blockers; probes actually run where installed; no undisclosed paid requirements. Do not assume compatibility based on docs alone.

### Phase 1 — Repository foundation and build quality

- Scaffold portable core package, QGIS entrypoint skeleton with lifecycle hooks and Unity UPM package/assembly definitions. Add explicit dependency groups and lock/reproducible install instructions; avoid bundling incompatible Qt/GDAL wheels.
- Configure formatter, lint, type checking, pytest and coverage, pre-commit optional hooks, EditorConfig, gitignore (Unity Library/Temp/Logs, QGIS profiles, generated maps, caches, secrets). Provide reproducible local check commands and CI jobs with least privilege.
- Add README, CONTRIBUTING, SECURITY, CHANGELOG, AGENTS and progress file. Add structured logging and typed domain errors; user messages distinct from developer diagnostics.
- Add a smoke test for portable core import, package metadata, QGIS lifecycle and Unity assembly compilation where supported. Build artifact staging scripts that fail on missing dependencies.

**Commits:** `build: scaffold portable Python core`; `build: scaffold QGIS plugin and lifecycle`; `build: scaffold Unity editor package`; `ci: add lint type and unit checks`; `docs: document developer workflow`.

**Gate:** clean clone can run documented core checks; host shells load/unload without leaked actions where verified; CI reports real statuses.

### Phase 2 — Interchange contract and synthetic fixture

- Implement typed domain records and validators, deterministic stable ID and seed derivation (cryptographic digest of canonical seed + stage + stable ID; never Python randomized hash). Define PRNG algorithm/version; use cross-language fixture for coordinate conventions, not cross-language PRNG unless required.
- Publish schema files and semantic rules; canonical serialization; relative path policy and file inventory validation; corruption and limits tests.
- Build synthetic asymmetric valley DEM, water mask, land cover and known anchor points using mathematical functions. Include ridge, river, flat region, missing data test and corner landmarks. Track synthetic license/provenance.
- Create minimal valid bundle and deliberately invalid examples (bad hash, traversal, wrong dimensions, NaN, duplicate IDs, unsupported schema, tile seam mismatch). Add Python and C# fixture checks.

**Commits:** `feat(core): define typed world models`; `feat(contract): version world bundle schema`; `feat(security): validate paths and manifest limits`; `test: add deterministic synthetic terrain fixtures`; `test(unity): validate shared contract fixtures`.

**Gate:** identical semantic inputs produce identical canonical files in supported environment; both languages accept valid fixtures and reject malformed cases; no filesystem writes outside test root.

### Phase 3 — End-to-end vertical slice (alpha)

- Implement simple terrain grid adapter for synthetic data and land mask; pick a small set of valid settlement points with deterministic spacing. Export minimal bundle via staging/validation.
- QGIS dock: select demo, seed, generate, preview point layer and export. Register/unregister actions properly; preserve user layers; use dedicated layer group and ownership metadata.
- Unity importer: validate bundle, create TerrainData and terrain object, set normalized heights and position, map one house category to a user-supplied prefab or generated primitive placeholder. Validate dimensions, orientation and elevation against corner markers. Use local dedicated generated root and import receipt.
- Add end-to-end script/checklist and simple demo scene/camera. Real import should work without any paid art or services. No gameplay promises.

**Commits:** `feat(core): generate minimal demo world`; `feat(qgis): generate and preview demo layers`; `feat(export): write validated portable bundle`; `feat(unity): create terrain from height samples`; `feat(unity): place mapped demo prefabs`; `test: verify vertical slice end to end`.

**Gate:** actual QGIS export and actual Unity import validated in host applications; terrain ramp not flipped/transposed; object position correct; invalid bundle makes no scene changes. If hosts unavailable, label alpha integration unverified and do not declare complete.

### Phase 4 — Geographic ingestion and terrain normalization

- Support local GeoTIFF elevation and selected local vector formats (GeoPackage/GeoJSON) via explicit GDAL/QGIS adapter. Inspect CRS, bounds, resolution, nodata, units and driver; reject ambiguous vertical units or ask user to supply explicit metadata.
- AOI selection and projected metric grid; resample elevation using documented interpolation, categorical masks nearest-neighbor; clip to AOI, enforce size caps before allocation. Handle invalid geometries with limited repair plus diagnostics; reject unsafe complexity. Document antimeridian/polar limitations.
- Derive water/land/exclusion masks from supplied layers; synthetic fallback clearly labeled. Do not infer actual water from elevation alone unless labeled heuristic. Compute slope using metric cell spacing, roughness and distance to water; normalize finite values and preserve exclusions.
- Define tiled height export with shared borders, global vertical scale and reproducible grid origin; validate seams and quantization. Keep raster provenance and source license.

**Commits:** `feat(gis): inspect and validate local raster inputs`; `feat(gis): reproject and resample metric grids`; `feat(terrain): normalize masks and nodata`; `feat(terrain): compute slope and roughness`; `feat(export): encode seamless height tiles`; `test: cover CRS orientation and edge cases`.

**Gate:** synthetic ramp, real licensed dataset and multiple CRS cases verified; known distances within documented tolerance; no nodata spikes or tile cracks; unsupported inputs produce actionable messages.

### Phase 5 — Terrain suitability and settlement engine

- Compute configurable weighted suitability from slope, water access, buildable area and optional land cover. Hard exclusion for water, excessive slope and invalid cells; normalize weights and explain scoring. Do not label proxies as proven agricultural productivity.
- Candidate generation via stratified sampling or local maxima, stable ranking and spatial spacing using grid/spatial index. Categories have distinct constraints (port near coast, castle near defensible terrain, village near buildable land); use bounded search. Report requested vs achieved counts and unmet constraints rather than placing invalid features.
- Generate stable IDs and fictional names from original deterministic syllable lists with collision handling. Population ranges based on category/era and land capacity heuristic; no real-world demographic claims.
- Add locked settlement support and user inspection of score components. Validate edits before downstream regeneration.

**Commits:** `feat(terrain): calculate configurable suitability`; `feat(settlements): rank spaced candidates`; `feat(settlements): apply category placement constraints`; `feat(settlements): generate stable names and attributes`; `feat(qgis): inspect and lock settlement features`; `test: exercise settlement invariants`.

**Gate:** no generated settlements on excluded cells; minimum spacing and counts or explicit shortfall; repeatable seed and locked edits; bounded impossible cases.

### Phase 6 — Territories and civilization structure

- Use seeded multi-source weighted grid flood fill / Dijkstra to assign traversable land to capital seeds; terrain barriers influence cost; deterministic tie breaks. Ensure contiguous ownership from seed where possible. Assign isolated islands to explicit separate policy or unclaimed territory; never bridge sea implicitly.
- Convert ownership raster to valid vector polygons via GIS adapter; simplify with topology-preserving method where appropriate and retain authoritative raster. Validate overlaps, gaps, holes and area conservation within tolerance. Avoid independent smoothing that creates cracks.
- Assign stable fictional nation names, colors with sufficient distinction, capitals and simple culture/government tags from configurable neutral presets. Avoid mapping fictional identity to real ethnic/religious stereotypes.
- Support territory inspection, legend, capital locks, and regenerate downstream routes/metadata when ownership changes.

**Commits:** `feat(territories): implement weighted ownership flood`; `feat(territories): handle islands and unclaimed land`; `feat(gis): vectorize validated boundaries`; `feat(civilizations): create fictional nation metadata`; `feat(qgis): render and inspect territories`; `test: verify ownership topology`.

**Gate:** no overlapping ownership; every eligible cell assigned or explicitly unclaimed; capitals in own territory; repeatable ties; invalid geometry blocked.

### Phase 7 — Infrastructure and trade routes

- Build graph of settlement candidates using nearest-neighbor or spatial triangulation where dependencies permit; create connectivity backbone (minimum spanning forest) and bounded optional links. Avoid all-pairs routing.
- Route on cost grid using A* or Dijkstra; grade, land cover and water exclusions; admissible heuristic if A* used. Limit visited nodes and return diagnostics on unreachable pairs. Explicit bridge crossing rule: only short permitted water crossings with endpoints on valid land; otherwise reroute or report disconnected. Maritime routes optional and distinct from roads.
- Simplify route geometry with validation against barriers; classify roads by demand/category; derive fictional trade flow from population/resource proxy and route cost. No real economic claims.
- Export centerlines, width, crossing metadata and elevation samples; inspect route diagnostics and display graph on map.

**Commits:** `feat(routes): build sparse settlement connectivity graph`; `feat(routes): implement bounded least-cost routing`; `feat(routes): validate bridges and unreachable paths`; `feat(economy): derive fictional trade flow`; `feat(qgis): visualize route classes`; `test: verify graph and path constraints`.

**Gate:** roads remain traversable except explicit crossings; disconnected regions reported; deterministic routing; route endpoints match settlements; bounded runtime.

### Phase 8 — Local settlement layouts and castles

- Generate local buildable polygons around settlement anchors constrained by terrain and exclusions. Build street hierarchy from incoming routes, main spine and secondary branches; ensure intersections and access. Start with configurable grid/organic variation rather than complex city simulation.
- Subdivide blocks into lots using bounded polygon splitting; setbacks and minimum dimensions, collision checks via spatial index, road access. Reject unsuitable lots rather than overlap. Assign building categories by era, district and population proxy.
- Castle generator: valid enclosure polygon, courtyard, gate aligned to approach, tower anchors, wall segments with lengths/orientations, keep footprint. Use modular semantic records; support primitive fallback or matching kit parts in Unity. Do not generate detailed 3D meshes or claim structural engineering realism.
- Preserve stable placement IDs, orientation and dimensions, terrain alignment and user locks. Add local zoom inspection and optional layout regeneration.

**Commits:** `feat(layouts): define buildable settlement envelopes`; `feat(layouts): generate street networks`; `feat(layouts): subdivide blocks into accessible lots`; `feat(layouts): assign semantic building placements`; `feat(castles): generate modular enclosure plans`; `feat(qgis): preview local layouts`; `test: verify access and collision constraints`.

**Gate:** valid non-overlapping lots and buildings with setbacks; roads connect to settlement approach; castles have gate and closed wall perimeter except gate; infeasible layouts report reduced output; no terrain-invalid placement.

### Phase 9 — Vegetation and environmental zones

- Define rule-based biome/land-use classes from user layers and terrain proxies; explicit unknown category. Generate forest, farmland and open land zones, with exclusions for water, roads, lots and structures.
- Deterministic stratified/Poisson-like placement with density, slope constraints and minimum spacing; avoid raster-wide unbounded object counts. Support tree/rock/shrub categories and variant seed, not custom meshes.
- Export zones and bounded placements; importer can use terrain tree instances or prefabs based on validated mapping and target performance. Distinguish decorative assets from collision-critical ones.
- Add preview density and count estimates; support regenerate ecology without disturbing locked buildings.

**Commits:** `feat(ecology): classify environmental zones`; `feat(ecology): subtract infrastructure exclusion buffers`; `feat(ecology): sample deterministic vegetation placements`; `feat(qgis): preview land use and density`; `test: validate ecology constraints`.

**Gate:** no vegetation in exclusion buffers; count caps enforced; seed stable; density changes behave predictably; unknown data clearly flagged.

### Phase 10 — Fictional history and economy (bounded beta module)

- Implement optional deterministic turn-based simulation over fixed year steps. State includes settlements, population proxy, fictional resources and trade graph. Start with growth/decline, founding, alliances and trade changes; no sophisticated warfare or real demographic modeling.
- Maintain event log with stable IDs and chronological ordering; bounded time/record counts and snapshot intervals. Clearly distinguish generated fiction from historical fact. Do not alter terrain or locked geometry; territorial history may be metadata-only in v1 and must be labeled.
- Implement timeline inspector and export lore JSON; if history disabled, no dependency on it for world import. Separate simulation RNG streams from placement RNG.

**Commits:** `feat(history): define bounded simulation state`; `feat(history): simulate settlement and trade changes`; `feat(history): persist deterministic events`; `feat(qgis): inspect fictional timeline`; `test: validate simulation determinism and bounds`.

**Gate:** same inputs produce same events; no negative population or invalid references; bounded history sizes; disabling history leaves physical world unchanged.

### Phase 11 — Production QGIS experience and cartography

- Implement full wizard/dock workflow described in Section 6; source validation, presets, advanced settings, cost estimates, stage progress, cancellation, editable/locked features, stale-stage indicators. Persist project config locally with schema migration and safe defaults.
- Implement main-thread-safe layer updates, dedicated generated group, cleanup on unload and project close; prevent concurrent jobs from corrupting state. Use generation tokens to discard stale results. Avoid blocking UI with network or raster work.
- Implement two polished styles first: modern atlas and medieval parchment-inspired vector theme. Use native symbology, labels with collision priorities, hillshade, legends, scale bar, accessible palettes and original icons. Use text/line hierarchy and avoid obscuring data. Add monochrome/tactical theme only after two pass visual checks.
- Export map PNG and SVG/PDF only if native QGIS path is validated and license metadata retained; distinguish map artwork from engine bundle. Include page layout settings and attribution. Map export failure must not corrupt world data.

**Commits:** `feat(ui): add source and configuration wizard`; `feat(ui): add real progress cancellation and recovery`; `feat(ui): manage feature overrides and invalidation`; `feat(cartography): implement modern atlas theme`; `feat(cartography): implement parchment theme`; `feat(qgis): export attributed map layouts`; `test(ui): cover workflow states and lifecycle`.

**Gate:** actual screenshots reviewed at multiple scales/themes; keyboard flow works; UI remains responsive; cancellation/project close safe; two visually coherent map styles; no unverified artwork claims.

### Phase 12 — Production Unity importer and asset mapping

- Implement local bundle browser, strict validation and dry-run plan before any scene changes. Show counts, unmapped categories, resource estimate and target output. Create mapping ScriptableObject with category, local prefab variants, pivot offset, yaw correction, scale policy, terrain alignment and optional placeholder.
- Construct terrain tiles, neighbors and shared global elevation scale; support source resolution only when valid for chosen Unity API (typically power-of-two plus one; verify actual version limits). Use one terrain update per tile where possible. Map local metric coordinates correctly and sample ground height; test nonzero origin, asymmetric elevation and tile boundaries.
- Instantiate local prefabs through supported editor API; use stable semantic IDs and deterministic variant selection. Place via bounds-aware pivot/scale policy; avoid arbitrary nonuniform scaling by default. Castle modules require compatible dimensions; otherwise warn or use explicit placeholder segments.
- Build road mesh strips from centerlines with sampled elevation, width, UVs, normals and bounded tessellation. Handle intersections via documented simple overlap/mesh policy; avoid claiming perfect junctions. Bridges require explicit prefabs or primitive deck fallback. Water and terrain materials use user assignments/default simple materials; no paid assets.
- Implement vegetation batching or Terrain trees if compatible; avoid thousands of separate objects when possible. Add import report, selection/focus and sample camera/controller independent of optional input packages.
- Safe reimport: compare stable IDs and prior receipt, preview additions/changes/removals, preserve user-authored objects outside generated root, preserve declared overrides, require consent for deletions, stage generated files and roll back on failure. Never delete unrelated assets. Handle cancellation, domain reload, existing folder and corrupted receipt. Use Undo for scene operations and explicit file rollback for generated assets.

**Commits:** `feat(unity): implement validation and dry-run window`; `feat(unity): add local prefab mapping profiles`; `feat(unity): create and connect terrain tiles`; `feat(unity): place stable mapped building variants`; `feat(unity): construct road meshes and crossings`; `feat(unity): import vegetation and material mappings`; `feat(unity): add reports and demo exploration`; `feat(unity): implement safe reimport and rollback`; `test(unity): cover editor import and failure recovery`.

**Gate:** actual clean Unity project imports real and synthetic bundles; generated scene is explorable; terrain seams and orientation verified; missing assets actionable; rerun does not duplicate objects; interrupted import preserves prior scene/user work. Use no purchased assets in demo.

### Phase 13 — Quality hardening and adversarial tests

- Expand unit/property/contract/integration tests; run malformed bundle corpus and fuzz bounded parser inputs. Test bad hashes, path escapes including Windows UNC/reparse points where feasible, duplicate normalized paths, invalid numbers, huge dimensions, malformed geometry, unknown schema, resource limits, corrupted receipts and cancellation mid-write.
- Review threat model against actual code, dependencies and CI. Audit data handling, file permissions, logging and network defaults. Scan secrets, vulnerabilities and licenses. Fix or formally document residual risk; critical/high unmitigated findings block release.
- Profile real workloads, track timings and memory, optimize measured bottlenecks, improve cancellation checkpoints and disk usage. Add regression benchmarks with documented hardware and thresholds; avoid brittle CI wall-clock gates unless calibrated.
- Conduct usability walkthrough with first-time developer: install, select demo, generate, map assets, import, reimport. Test error recovery, dark/light, DPI, keyboard, labels, layout and readable legends. Record actual observations and fix blockers.

**Commits:** `test(security): add malformed bundle and path corpus`; `fix(security): harden identified trust boundaries`; `perf: optimize measured generation bottlenecks`; `perf(unity): optimize measured editor import bottlenecks`; `fix(ui): resolve usability and accessibility findings`; `docs: record benchmark and test evidence`.

**Gate:** all required tests pass on claimed environments; measured budgets met or revised transparently with evidence; no unresolved release-blocking security, corruption or UX defects. Skipped tests listed.

### Phase 14 — Packaging, documentation and release candidate

- Build deterministic QGIS plugin ZIP with correct top-level module, metadata, icon, license, help and bundled portable core; verify clean QGIS profile install, enable/disable, uninstall and upgrade. Follow official plugin publication requirements. Do not submit without approval.
- Build Unity package from source with package.json, editor/runtime asmdefs, samples, tests and documentation; install from local package in clean project. No generated Library/Temp, caches, secret files or machine-specific paths in releases.
- Produce reproducible synthetic demo and licensed real-region demo instructions (redistribute only permitted data), sample mapping profile and free primitive placeholders. Provide screenshots captured from actual app and short workflow walkthrough. Document data sources, license notices, file schema, algorithms and limitations.
- README: product purpose, installation, first-world tutorial, feature matrix, architecture diagram, supported versions, troubleshooting, performance limits, security reporting and contribution guide. Add schema migration guide, changelog, release checklist, checksums and inventory.
- Verify release artifacts against Git source and inspect contents. Tag locally only if requested or repository policy permits; no external upload or push without authorization.

**Commits:** `build: package installable QGIS plugin`; `build: package Unity editor importer`; `docs: write end-to-end user tutorial`; `docs: publish architecture and interchange reference`; `docs: add release evidence and license notices`; `build: prepare verified release candidate`.

**Gate:** installation tested from packaged artifacts on supported hosts; full demo passes from clean environment; documentation matches behavior; license/security review complete; artifact hashes recorded. Report remaining manual publication steps and do not claim published status.

### Phase 15 — Optional post-v1 Godot importer and larger worlds

Do not start until v1 acceptance is met and scope explicitly approved. Reuse the same versioned bundle, not a second generator. Godot editor plugin consumes local validated bundles, converts coordinate conventions explicitly, builds terrain mesh/chunks using supported Godot APIs or a separately reviewed terrain dependency, maps PackedScene assets and provides dry-run/reimport/rollback. Evaluate streaming/LOD for larger Unity and Godot worlds separately; no guarantee of seamless huge worlds. Add cross-engine fixture checks and actual editor tests. Keep unsupported features explicit.

**Commits:** `docs: define Godot compatibility ADR`; `feat(godot): validate portable world bundles`; `feat(godot): build terrain and mapped scenes`; `feat(godot): implement safe reimport`; `test: verify cross-engine coordinate contract`; `docs: document supported Godot workflow`.

**Gate:** same bundle yields equivalent placement and terrain geometry within tolerances; independent real editor verification; release separately.

## 9. Final release checklist

- [ ] Complete alpha and beta journey on actual QGIS and Unity; no unsupported claims.
- [ ] Same seed, data and algorithm version produce identical canonical output in documented environment.
- [ ] CRS, axis orientation, elevation and tile seams verified using asymmetric test fixture.
- [ ] Settlements, territories, roads, lots and vegetation obey documented invariants.
- [ ] Asset mapping, placeholders, safe reimport and rollback work without destroying user content.
- [ ] Input validation, resource caps, offline defaults, license notices and dependency checks pass.
- [ ] Keyboard, layout, dark/light, high DPI, error and cancellation flows reviewed.
- [ ] Core coverage target and real host tests reported; known limitations and skipped tests explicit.
- [ ] Benchmarks recorded with machine/runtime versions; no invented timings.
- [ ] Packages install from clean environments; sample world and tutorial reproducible.
- [ ] Every phase has small logical commits, actual test results and progress record.
- [ ] No secrets, restricted data, proprietary art or generated caches in distribution.
- [ ] Release candidate ready for owner review; no unauthorized remote changes.

## 10. Official reference starting points

Verify version-specific APIs and licensing before implementing. These are starting references, not evidence that our proposed implementation already works.

- QGIS 3.44 PyQGIS cookbook: https://docs.qgis.org/3.44/en/docs/pyqgis_developer_cookbook/
- QGIS plugin structure: https://docs.qgis.org/3.44/lt/docs/pyqgis_developer_cookbook/plugins/plugins.html
- QGIS plugin release: https://docs.qgis.org/3.44/en/docs/pyqgis_developer_cookbook/plugins/releasing.html
- QGIS publication requirements: https://plugins.qgis.org/docs/publish
- QGIS approval: https://plugins.qgis.org/docs/approval
- Unity terrain API example (select exact supported editor version before coding): https://docs.unity.com/en-us/engine/6000.6/script-reference/unityengine/terraindata/setheights
- Unity documentation: https://docs.unity3d.com/
- GDAL documentation: https://gdal.org/
- Natural Earth: https://www.naturalearthdata.com/
- OpenStreetMap copyright and licensing: https://www.openstreetmap.org/copyright
- USGS EarthExplorer: https://earthexplorer.usgs.gov/
- Copernicus Data Space: https://dataspace.copernicus.eu/

## 11. First instruction to execute

Start with Phase 0 only. Inspect the repository and environment, establish the compatibility matrix and decisions, write the initial progress record, and make small logical commits as you finish each verified checkpoint. Then proceed through dependent phases in order, following the quality gates. Keep the product working at each increment. If blocked by unavailable host software, do not fake integration; identify the exact manual setup required and continue only work that can be truthfully verified independently. At completion, provide a concise summary of delivered features, actual test results, commit history, remaining risks, installation instructions and release artifacts.
