# Changelog

All notable changes to **FieldScribe** are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/);
versioning follows [SemVer](https://semver.org/) (see `VERSIONING.md`).

## [2.10.2] - 2026-12-08

### Changed
- Soil horizon help text: if you sampled the C horizon (weathered parent
  material), which ENA's list lacks, leave the field blank and write
  "C horizon" in the sample description.

## [2.10.1] - 2026-12-08

### Fixed
- **Soil fields checked against the live ENA checklist ERC000022.** All new
  labels match; three details did not and would have failed ENA validation:
  - Soil horizon: removed "C horizon" (ENA allows O, A, E, B, R layer, Permafrost).
  - Slope aspect: no unit (ENA defines none); help text says degrees 0-360.
  - Total nitrogen content: unit is now µg/L (ENA allows µmol/L or µg/L, not mg/kg).

## [2.10.0] - 2026-12-08

### Added
- **FAIRe (FAIR eDNA) terms on every eDNA sample**, following the FAIRe metadata
  checklist v1.0.2 (Takahashi et al. 2025, doi:10.1002/edn3.70100). A new
  "Sample type & controls" section captures sample type (sample / negative
  control / positive control), negative-control type (site, field, process,
  extraction, PCR), related control IDs, replicate group, collection time,
  collector (remembered on the device), storage solution and storage
  temperature; storage time before extraction sits with the desk/lab fields.
  Terms the active MIxS checklist already has (e.g. sample storage temperature,
  collected_by) are not asked twice.
- **Field blanks as first-class samples.** A negative control saves without an
  environment of its own: empty ENVO fields are filled with the INSDC missing
  value `missing: control sample`. Controls get a 🧪 tag in the saved list.
- **FAIRe sample sheet (Excel) export**: the official `projectMetadata` and
  `sampleMetadata` sheets, header rows copied verbatim from the FAIRe FULL
  template (`schema/faire-1.0.2.json`). MIxS values map to FAIRe / Darwin Core
  terms (samp_name, eventDate with time zone, geo_loc_name, ENVO as
  `label [ENVO:id]`, decimalLatitude/Longitude, samp_size, depth, elev, ph...);
  other MIxS fields are appended as extra columns named by their MIxS slot.
  Project sheet pre-fills recordedBy, project name, assay type, control flags,
  target gene and primers. CSV fallback offline. The ENA TSV is unchanged.
- **Soil: optional MIxS soil-package terms** - current land use (MIxS list),
  current vegetation, slope gradient, slope aspect, drainage classification, and
  at the bench total organic carbon and total nitrogen content. Soil horizon is
  now a controlled list. Labels follow MIxS titles; verify against ENA ERC000022
  on first submission.

### Fixed
- **Start-up crash once an eDNA sample was saved.** On reload, initialisation
  ran before the eDNA constants were defined ("Cannot access 'EDNA_ENV_ICONS'
  before initialization"), which halted the script: the eDNA path stopped
  working and the scanner buttons lost their handlers. Saved data was never
  affected. Initialisation now runs after all declarations.

### Changed
- eDNA path card and credits now name FAIRe alongside ENA / GSC MIxS.
- Soil collection-method hint points to ISO 18400-205.

## [2.9.0] - 2026-11-24

### Added
- **Three optional BCDM fields now captured in the field**, on Ben Price's
  (NHMUK) recommendation: **Subspecies** and **Identified by** (taxonomy section)
  and **Site code** (collection section). All optional; they flow straight into
  the BOLD5 / BCDM export's `SUBSPECIES`, `IDENTIFIED_BY` and `SITE_CODE` columns,
  which were previously exported blank.

## [2.8.0] - 2026-11-23

### Changed
- **BOLD export now follows the BOLD5 / BCDM single-sheet template**, replacing
  the retired four-sheet v3.0 template (BOLD retired v3.0 in 2026). The export is
  now one `Submissions` sheet with the 50 BCDM columns in BOLD's order. Column
  names and controlled vocabularies were verified against the official
  `boldsystems-central/BCDM` repository (`field_definitions.tsv`).
  - **Sex** maps to BCDM's `Male` / `female` / `hermaphrodite`; unknowns stay blank.
  - **Life stage** maps to `Adult` / `Immature` / `Juvenile` / `Pupa`
    (larva, egg, embryo and zygote fold into `Immature`, BOLD's catch-all).
  - **Dates** are ISO `YYYY-MM-DD` (BCDM's format), not the old `DD-MMM-YYYY`.
  - **Tissue type** is free text (BCDM has no controlled vocabulary for it).
  - BOLD fuzzy-matches recommended-vocabulary values and keeps your verbatim
    entry, so near-misses are tolerated.
  - The button is relabelled **BOLD5 / BCDM (Excel)**; files are named
    `fieldscribe-BOLD-BCDM-<date>.xlsx` (offline CSV fallback unchanged).
- Added `schema/bold-template-bcdm.json` as the authoritative field reference;
  retired `schema/bold-template-3.0.json`.

## [2.7.0] - 2026-10-16

### Added
- **Remembered collector identity.** Your name, affiliation, ORCID and
  voucher institution are now saved on the device and pre-filled into every new
  specimen session, so you enter them once rather than every time. First step of
  the field-entry redesign (minimise what needs typing); specimen path for now.

## [2.6.1] - 2026-10-16

### Removed
- **Free-text dictation (v2.6.0) removed.** In testing it underwhelmed: browser
  recognition of open-ended speech was inaccurate, and a mic per field was too
  much tapping for hands-busy field use. Voice is being redesigned around
  closed-vocabulary, structured entry with a single trigger - see the roadmap.
  (No more audio is sent to the browser's cloud.)

## [2.6.0] - 2026-10-16

### Added
- **Dictation on free-text fields** (specimen path: Collected by, Collection
  location, Habitat, Collection method). A microphone button lets you speak
  instead of type, using the browser's built-in speech recognition. It is
  disclosed on first use that this **sends the audio to the browser maker to
  transcribe and needs a connection**, and the button is simply absent where the
  browser doesn't support it (e.g. iOS Safari). For fully on-device, offline
  dictation, the separate Vosk voice extension remains the route.

## [2.5.1] - 2026-10-16

### Changed
- The downloadable import template now uses neutral placeholder rows
  (SPECIMEN-01, Genus species, Collector name) instead of a specific tester's
  example, since the app is shared across users.

## [2.5.0] - 2026-10-16

Field-usability improvements from tester feedback (Pawel Olszewski, Leif
Andersson's herring/Clupea group), all aimed at less typing and scrolling.

### Added
- **Type-to-filter tissue picker.** Each tube's Organism part checklist now has a
  search box - type "liver", "gill", etc. to filter the 73-term list instead of
  scrolling. Only the controlled ERGA terms stay selectable (validation-safe);
  already-ticked items always stay visible.
- **GPS fills the location.** Capturing GPS now prefills the Collection location
  (country / region / place) via reverse-geocoding, so collectors don't retype
  what GPS already knows. Online-only, best-effort, silent offline; never
  overwrites a value you typed.
- **Import / preload samples.** A new panel on the first page imports a sample
  list from **CSV or Excel** (and offers a blank template). Rows become specimen
  records - same Specimen ID across rows gives one specimen several tubes - ready
  to complete and export. Perfect for repeat sampling templates. Organism part
  and purpose are auto-uppercased/underscored to match the controlled terms.

### Changed
- **Wider-screen tube layout.** On laptop and tablet (>= 720px) the tube fields
  lay out in two columns, cutting the scrolling when a specimen has many tubes.

## [2.4.2] - 2026-09-24

### Added
- **In-app camera help.** When the barcode scanner can't start, it now shows a
  step-by-step "how to allow the camera" panel (iPhone/Safari and Android/Chrome)
  with a **Try again** button, instead of a fleeting toast. The scanner also
  prompts to tap **Allow** every time it opens.
- **"About & help" panel on the first page** - what the app is, how it works,
  offline use, the on-device data caveat, camera scanning, and a **feedback link**
  (email + GitHub Issues). Surfaces the README essentials for Serve users who
  never see the repo.

## [2.4.1] - 2026-09-23

### Added
- **Citation / DOI** shown in the app footer, and a `CITATION.cff` so GitHub
  offers a "Cite this repository" button. Concept DOI (all versions):
  `10.82595/scilifelab.jn54y-gez42`; the app is now deposited on SciLifeLab Serve.

## [2.4.0] - 2026-08-28

Data safety, on colleague feedback (Arnold Kochari): browser storage alone is not
a safe home for field data, so records can now be backed up to a file and the app
asks the browser to keep its storage. See `releases/v2.4.0.md`.

### Added
- **Back up all data / Restore** on the home screen. One tap downloads a single
  JSON of every record - a durable file you control (keep it, email it to
  yourself, or move data to another device). Restore merges a backup back in,
  de-duplicated by a per-record id, so re-importing never doubles anything.
- **Persistent storage request** (`navigator.storage.persist()`) so the browser
  resists automatically evicting FieldScribe's data (notably iOS's roughly 7-day
  clear-out of unused sites).
- **"Not backed up" nudge**: the home screen shows how many records still live
  only on this device and prompts you to back up or export. Exporting any manifest
  also clears the nudge.

### Changed
- Honest wording throughout: data is stored on this device until you export or
  back up; the app no longer implies a permanence it cannot guarantee.

### Fixed
- Serve `Dockerfile` now also ships the PWA files (`sw.js`,
  `manifest.webmanifest`, `assets/`), so install and offline work when the app is
  hosted on SciLifeLab Serve.

## [2.3.2] - 2026-08-28

### Changed
- Footer install tip and README now spell out the offline rule: open the app once
  with a connection to enable offline use, after which it works with no signal.
  (This is normal service-worker behaviour - the app can only cache itself on a
  load that has a connection.)

## [2.3.1] - 2026-08-28

### Fixed
- **eDNA save no longer requires the desk/lab fields.** Saving in the field was
  blocked until mandatory "later"-stage fields (Strain, Scientific name, tax_id,
  Project) were filled. Save now enforces only the on-site mandatory fields; the
  desk/lab fields are deferred and the save confirmation lists what is still
  needed before export. Export adds a matching safeguard: it warns (without
  blocking) if any eDNA sample still misses required fields.

## [2.3.0] - 2026-08-28

Manifest export now produces Excel alongside CSV, on ERGA maintainer feedback
(Felix Shaw, COPO): COPO ingests `.xlsx`, so exporting both smooths brokering.
See `releases/v2.3.0.md`.

### Added
- **Excel (`.xlsx`) export** of the ERGA/DToL and PopGenomics manifests, produced
  alongside the existing CSV (one sheet, identical 91-column header, one row per
  tube). Uses the already-bundled SheetJS. Offline, CSV is still produced and a
  note explains the Excel needs a connection.

- **Footer install tip**: a short "add to your home screen" note with iPhone and
  Android steps, so field users discover the app-like install without the README.

### Changed
- Export button relabelled "ERGA manifest (CSV + Excel)"; export toast reports
  which formats were written.

## [2.2.0] - 2026-08-28

Turns FieldScribe into an installable Progressive Web App (PWA) that opens and
runs offline in the field. See `releases/v2.2.0.md`.

### Added
- **Web app manifest** (`manifest.webmanifest`): name, SciLifeLab-teal theme,
  standalone display and app icons, so "Add to Home Screen" gives a proper
  branded, full-screen app rather than a plain bookmark.
- **Service worker** (`sw.js`) with version-aware caching. It precaches the app
  shell so the app launches with no connection; the cache is named after the
  version, so each release cleanly replaces the previous cached copy. The app
  document is served network-first (online users always get the latest), static
  assets and whitelisted CDN/font hosts cache-first; data lookups (ENA, GBIF)
  stay online-only and are never cached.
- **App icons** in `assets/` (192, 512, maskable 512, and a 180 Apple touch
  icon): teal tile with a white location pin.
- **iOS/Android install metadata** in `index.html` (`theme-color`,
  `apple-touch-icon`, apple/mobile web-app tags).

### Changed
- README install section now promises true offline launch and explains the
  one-time online load that caches the app.

## [2.1.0] - 2026-08-28

Environmental sampling arrives, the specimen flow is unified, and the app is
branded and packaged for hosting. See `releases/v2.1.0.md`.

### Added
- **eDNA / environmental path with 10 ENA checklists.** A new
  environmental-sample path that exports an ENA-ready TSV per checklist. Each of
  the ten environments maps to its live ENA checklist with exact labels, units,
  mandatory flags and controlled vocabularies: Water (ERC000024), Soil
  (ERC000022), Sediment (ERC000021), Air (ERC000012), Microbial biofilm
  (ERC000019), Plant associated (ERC000020), Wastewater sludge (ERC000023),
  Miscellaneous environment (ERC000025), Marine microalgae (ERC000043), and
  Ancient DNA / sedaDNA (ERC000059). Configs live in `schema/mixs-*.json`.
- **On-site vs desk/lab staging** on every eDNA field, so the field form shows
  only what must be recorded on site (GPS, date, depth or elevation, the ENVO
  context triple, and the field essentials) and defers the metagenome ID,
  project, and sequencing fields. ENVO fields offer suggestion lists; the
  metagenome `tax_id` has a lookup.
- **SciLifeLab Serve packaging**: `Dockerfile` (nginx-unprivileged, runs as uid
  1000 on port 8080), `nginx.conf`, `start-script.sh`, `.dockerignore`, and
  `SERVE_DEPLOY.md`. The app is fully client-side (LocalStorage) with no backend,
  so Serve storage is None.
- **SciLifeLab visual identity**: teal / lime / grape palette, a branded header
  logo, a partner footer (SciLifeLab, Uppsala University, ERGA, BGE+, EU
  "Co-funded by"), and Lato / Lora fonts. The footer credits the app as an
  original contribution of the Planetary Biology Strategic Area at SciLifeLab.
- **Camera barcode scanning on the Sample ID** across all paths (specimen base
  ID and eDNA sample alias; the tube barcode already scanned).
- **Taxonomy auto-lookup** in the specimen flow: typing a scientific name
  fetches the NCBI TAXON_ID and common name from ENA and the ranked lineage
  from GBIF, filling only empty fields.

### Changed
- **Unified specimen flow.** The separate single-specimen and population paths
  are collapsed into one *Specimen sampling* flow built on a two-level
  individuals-to-tubes model; "pooled" is removed. Export is purpose-routed, one
  row per tube: reference-genome rows go to the ERGA / DToL manifest and all
  other purposes go to the PopGenomics manifest, sharing an identical 91-column
  header.
- **Field-friendly locations**: slash-separated levels ("Sweden / Uppsala /
  Fyrisån") are converted to the manifest's required pipes on export; added a
  collection / institution field for zoo, garden, or culture specimens.
- Renamed the specimen **"Save session" button to "Save specimen"**, with a note
  that data is stored in the browser on the device (Save is not the same as
  export).
- Header tagline is now **"Field sample metadata, made easy"**.
- Made the eDNA **optional on-site measurements** section clearly tappable: a
  bordered banner with a field count and an always-visible preview of what is
  inside, so fields like Depth are not missed.

### Fixed
- Reconciled the earlier water and soil "curated guesses" to the exact ENA
  fields, so the ENA TSV now validates per checklist with the `#units` row
  aligned 1:1.
- Reliable CSS hover tooltips on info icons (replacing the flaky native
  `title`); ENVO tips are field-specific with an example term.

## [2.0.0] - 2026

First modular rebuild. See `releases/v2.0.0.md`.

### Added
- Opening **path picker** (single-specimen active; eDNA and pooled flagged as
  coming next).
- **Specimen-to-tube data model**: enter specimen-level metadata once, then add
  1..N tubes, each with its own tube ID, auto collector sample ID, organism
  part, and purpose.
- **91-column ERGA-aligned CSV export** (canonical manifest schema, held as a
  swappable config in `schema/manifest-2.5.1.json`).
- **BOLD / iBOL export** (Specimen Template v3.0): a four-sheet `.xlsx` with
  vocabulary, date, and location mapping, plus a sectioned-CSV fallback offline.
  Schema in `schema/bold-template-3.0.json`.
- **Camera barcode scanner** on the tube ID field (html5-qrcode), with manual
  entry as an offline fallback.

## [1.0.0] - 2025
Initial public release. See `releases/v1.0.0.md`.

### Added
- Mobile-first, offline-capable field data collection (LocalStorage).
- Two sample categories: **organism/specimen** and **environmental sample**.
- Organism fields: kingdom-based life stages and tissue types, scientific and
  common name, NCBI TaxID, sex.
- Environmental fields: water, soil, sediment, air filters, Malaise traps,
  method, volume, salinity, dissolved oxygen, turbidity.
- GPS capture with accuracy, altitude/depth, habitat, temperature, pH, notes.
- Auto-fill collector and "use last location"; required-versus-optional fields.
- CSV export for analysis and database import.

[2.7.0]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.7.0
[2.6.1]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.6.1
[2.6.0]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.6.0
[2.5.1]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.5.1
[2.5.0]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.5.0
[2.4.2]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.4.2
[2.4.1]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.4.1
[2.4.0]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.4.0
[2.3.2]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.3.2
[2.3.1]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.3.1
[2.3.0]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.3.0
[2.2.0]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.2.0
[2.1.0]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.1.0
[2.0.0]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v2.0.0
[1.0.0]: https://github.com/OlgaVP-PB/FieldScribe/releases/tag/v1.0.0
