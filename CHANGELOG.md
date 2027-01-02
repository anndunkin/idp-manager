# Changelog

## [Unreleased]

### CI
- The Windows build now installs the previous release, saves test records in it, upgrades, and checks that the records are unchanged. It repeats the check after a repair and after an uninstall.
- Updated build and test tools: `@tailwindcss/postcss` 4.3.5, `@testing-library/user-event` 14.6.15, `@types/node` 26.6.12, `@types/react` 19.3.4, `@vitejs/plugin-react` 6.4.0, `autoprefixer` 10.7.1, `concurrently` 10.1.0, `eslint` 10.17.0, `globals` 17.15.1, `tailwindcss` 4.3.5 and `typescript-eslint` 8.79.0.
- Updated build and test tools to new major versions: `@testing-library/jest-dom` 8.0.0, `jsdom` 31.3.0, `typescript` 6.0.3 and `vitest` 5.1.2. No app code changed.
- TypeScript stays on 6 because `typescript-eslint` does not accept version 7 yet.

## [1.2.6] - 2027-01-01

### Security
- Updated Electron from 45.8.2 to 45.8.3.
- Patched packages used by the Excel library and the build tools: `minimatch` 11.0.31, `tar` 8.2.3 and `js-yaml` 4.3.3.
- The npm audit reports no known vulnerabilities.

### Changed
- The Windows workflow downloads Electron before running tests, so a slow download no longer fails a test.

## [1.2.5] - 2026-12-27

### Security
- Updated Electron from 43.x to 45.8.2. Support for Electron 43 is scheduled to end on January 4, 2027.
- Patched Electron Builder's packaging dependencies: `minimatch` 11.0.13, `tar` 8.1.8, `cross-spawn` 7.1.2 and `semver` 7.8.6. Updated `node-gyp` to 13.2.0, which `tar` 8 requires for native-module builds.
- Updated Vite, `dompurify` 3.5.1 and `unzipper` 0.12.5.
- Updated the pinned setup-node and release-publishing GitHub Actions.
- Updated `better-sqlite3` from 12.x to 13.2.0. It ships one Windows binary that works across Node.js and Electron versions, so builds no longer recompile it for each Electron release. Existing data files open unchanged.
- Installing or testing from source now requires Node.js 22 or later.

## [1.2.4] - 2026-11-30

### Maintenance
- Bumped the release version for a fresh Windows installer; no application behavior or runtime dependency changes.

### Validation
- Hardened the Windows installer repair test to wait for application shutdown and retry executable removal.
- Updated the lifecycle smoke test to follow the configured NSIS install directory beside the installer.

## [1.2.3] - 2026-11-29

### Security
- Added Electron Builder's `minimatch` 11.0.1 override and pinned ExcelJS's transitive `uuid` dependency to 11.1.1; preserved the existing `keyv` and `cacheable-request` pins.

### Changed
- Updated `docx` from 9.15.1 to 9.16.2, React Router from 7.18.5 to 7.18.7, and refreshed compatible ESLint/typescript-eslint patches.
- Rebuild and refresh the vendored Windows SQLite binding for Electron before packaging; embed the application icon in the executable.

### Documentation
- Updated the README release version and native-build runtime notes.

### Validation
- `npm audit` reports zero vulnerabilities; all 200 tests, ESLint, and the production build pass.

## [1.2.2] - 2026-11-02
### Security
- Electron 43.4.0 -> 43.8.6 (patch release on the same major; fixes advisories against 43.4.0).
- Cleared all 3 critical and 11 high audit findings: concurrently 10.0.6, vite 8.3.5, vitest 4.1.12, plus transitive fixes for dompurify, shell-quote, axios, joi, follow-redirects, source-map-js, @xmldom/xmldom, brace-expansion, fast-uri, js-yaml and undici.
- `keyv` 4.5.4 and `cacheable-request` 7.0.4 overrides verified intact.

### Changed
- docx 9.15.1, jspdf-autotable 5.0.9, React / React DOM 19.3.1, React Router 7.18.5, electron-builder 26.18.1, @electron/rebuild 4.2.1, Tailwind CSS / @tailwindcss/postcss 4.3.4, ESLint 10.14.0, typescript-eslint 8.72.1, and related type, test and build tooling.
- Verified: build, ESLint, and all 200 tests (including DOCX, XLSX and PDF export tests) pass.

### Notes
- Remaining 31 moderate findings: the ExcelJS `archiver` / `uuid` chain (ExcelJS 4.4.0 is the latest release, and npm's only offered "fix" is a downgrade to 3.4.0; the `uuid` advisory affects v3/v5/v6 calls with a caller-supplied buffer, which ExcelJS does not use), plus development-only ESLint, Vitest and electron-builder tooling.
- TypeScript stays at 5.9.3 (typescript-eslint does not yet support 7.x).

## [1.2.1] - 2026-08-13
### Changed
- Full dependency modernization: Electron 43.4.0, React 19.2.8, React Router 7.18.2, Vite 8.2.1, Vitest 4.1.10, Tailwind CSS 4.3.3, ESLint 10.8.1, current testing/export tooling, and updated type packages.
- Replaced React Router DOM imports with React Router 7 imports; migrated Tailwind's PostCSS integration and ESLint to flat configuration.
- Rebuilt the Windows packaging workflow around `electron-rebuild` / Electron ABI 148 instead of injecting the obsolete Electron 41 native binary.
- Updated `better-sqlite3` to 12.11.1 and retained its deliberate 12.x pin; 13.x segfaults in the Node 20 sandbox.
- Retained jsdom at 29.1.1 because latest jsdom 30 requires Node 22.22.2+, and retained TypeScript at 5.9.3 because the current stable TypeScript ESLint parser supports TypeScript below 6.1.

### Validation
- `npm run lint` passes.
- `npm test` passes: 200 tests across 7 files.
- `npm run build` and `npx tsc --noEmit` pass.
- keyv@4.5.4 and cacheable-request@7.0.4 security overrides verified after reinstall.

## [1.2.0] - 2026-05-13
### Changed
- **Form** — Removed "Paul Selby's IDP Tool" branding from form title
- **Form** — Removed "for import into the IDP system" from sub-banner text
- **Form** — Removed step 4 from "How to Submit" section (now 3 steps only)
- **Form** — Expanded to 9-column layout (A–I) to accommodate new Cost and Milestone sections
- **USER_GUIDE.md** and **TECHNICAL.md** updated to v1.2.0; added Employee Input Form section with full cell address map

### Added
- **Section 3 — Est. Cost column** (`D14`–`D18`) in the Employee Input Form — free-text cost estimate per development item
- **Section 4 — Quarterly Milestone Check-Ins** (rows 20–26) in the Employee Input Form — per-item Q1–Q4 Status + Notes grid
- `cost_estimate TEXT NOT NULL DEFAULT ''` column added to `development_items` database table; backward-compatible `ALTER TABLE` migration runs on startup
- `cost_estimate` field added to `DevelopmentItem` type (both `electron/types.ts` and `src/types/index.ts`), `ItemCreate`, `ItemUpdate`, and `IdpFilePayload`
- `cost_estimate` persisted through `itemCreate`, `itemUpdate`, `buildFilePayload`, and `importFilePayload`
- `importExcel.ts` updated: new NAMED_CELL_MAP matching v1.2.0 cell addresses, `cost_estimate` parsing from `D14`–`D18`, milestone grid parsing from rows 22–26
- Milestone import skips rows where status = "Not Started" **and** notes = '' (no spurious empty records)

### Tests
- Updated `excelImport.test.ts` to v1.2.0 cell addresses; added Cost estimate tests, Section 4 milestone grid tests — 46 tests total
- Updated `security.test.ts` to v1.2.0 cell addresses
- Updated `database.test.ts` for `cost_estimate` field — 30 tests total
- **Total: 200 tests (all passing)** across 7 test files

## [1.1.0] - 2026-05-13
### Added
- **Employee Input Form (Excel)** — branded `.xlsx` template employees fill out and return to their manager
  - Sections: Employee Information, Development Plan Details (with Status + Milestone Period dropdowns), Development Items (5 rows)
  - Sheet protection locks non-input cells; second sheet provides a field reference guide
  - Generated by `scripts/generateFormTemplate.js` using ExcelJS
- **Import Employee Form** button in NavBar sidebar — opens native file dialog, parses the returned `.xlsx`, and imports the plan into the database in one click
- **Get Form Template** button in NavBar sidebar — generates and saves the blank template to the user's Downloads folder
- `electron/importExcel.ts` — Excel parser (`parseEmployeeFormExcel()`) with support for ISO date strings, JS Date objects, Excel date serials, milestone count dropdown labels, status normalization, partial item rows, and field validation
- `import:fromExcel` IPC channel — orchestrates the open dialog + parse + import flow
- `import:downloadTemplate` IPC channel — generates and saves the blank form template
- `window.api.import.fromExcel()` and `window.api.import.downloadTemplate()` exposed via contextBridge
- `ExcelImportFileResult` type in `electron/types.ts`

### Tests
- Added `tests/excelImport.test.ts` — 37 tests: happy path, partial items, date format variants, milestone count parsing (all presets + keyword fallback), status parsing, whitespace trimming, validation errors, round-trip against generated template
- Extended `tests/security.test.ts` — 12 new Excel import security tests: SQL injection in Excel fields (stored as plain text, never executed), XSS payloads, oversized fields (50 000 chars), null bytes, empty workbook, non-xlsx file disguised as xlsx, path traversal, invalid status/milestone_count normalization, out-of-range plan_year
- Total: **193 tests (all passing)** across 7 test files

### Changed
- NavBar version footer updated to `v1.1.0`
- `package.json` version bumped to `1.1.0`

## [1.0.8] - 2026-05-06
### Added
- **Configurable milestone periods** — plans can now be configured with 2 (semi-annual), 3 (thirds), 4 (quarterly, default), 6 (bi-monthly), or 12 (monthly) milestone tracking periods
- `milestone_count` field added to `development_plans` table with backward-compatible `ALTER TABLE` migration for existing databases
- `milestoneLabels.ts` utility — `milestoneLabel()`, `milestoneLabelFull()`, `milestoneColumnHeader()`, `milestonePeriods()`, `MILESTONE_PRESETS`
- Dynamic milestone columns in IDPDetail table and all export formats (Excel, Word, PDF) driven by `plan.milestone_count`
- Milestone period selector in plan creation form (IDPForm)
- **File management** — Save, Save As, and Open `.idp` file operations with native dialogs
- `.idp` file format — versioned JSON snapshot of employee + plan + items + milestones
- `FileMenuBar` component with Save / Save As / Open buttons and status flash feedback
- Open File button in NavBar sidebar (accessible from any screen)
- Ctrl+S / Cmd+S keyboard shortcut to save from IDPDetail
- Employee deduplication on file open (matched by name + manager_name)
- `milestone_count` preserved in `.idp` file payload (IdpFilePayload v1)

### Changed
- Renamed app to **Paul Selby's IDP Tool** in NavBar, window title, and all export headers
- Replaced all healthcare-specific terminology and examples with cybersecurity equivalents throughout UI descriptors and placeholder text
- Dashboard updated to reference cybersecurity team context

### Tests
- Added `milestoneLabels.test.ts` — 42 tests covering all 5 milestone presets, label functions, DB integration, and backward-compatible migration
- Added `security.test.ts` — 41 tests covering SQL injection resistance, XSS input handling, input validation (required fields + DB CHECK constraints), path traversal safety, cascade delete integrity, and Electron security configuration
- Total: **144 tests (all passing)** across 6 test files
- Added `milestoneLabels.test.ts` and `security.test.ts` to `environmentMatchGlobs` (node environment)

## [1.0.7] - 2026-05-06
### Added
- File management capabilities: Save, Save As, and Open `.idp` files
- `FileMenuBar` component
- Keyboard shortcut Ctrl+S in IDPDetail
- 12 new file management tests (61 total)

## [1.0.6] - 2026-05-06
### Changed
- Exports now save directly to Downloads folder and auto-open — no save dialog shown
- Unique timestamped filenames to avoid collisions

## [1.0.5] - 2026-05-06
### Fixed
- ZIP app launch failure caused by ABI mismatch between Electron version and prebuilt `better_sqlite3.node`
- Downgraded to Electron 41.5.0 (ABI 145) and upgraded better-sqlite3 to v12.9.0 with matching prebuilt binary

## [1.0.4] - 2026-05-06
### Fixed
- Installer execution issues on Windows

## [1.0.1] - 2026-05-06
### Changed
- Installer updated to one-click silent install (`oneClick: true`) — app installs automatically to the current user's AppData folder with no wizard dialogs, consistent with other IDP Manager companion apps
- Added `perMachine: false` so install does not require admin elevation
- Added `deleteAppDataOnUninstall: false` to preserve user data on uninstall
- Aligned win32 signing config with standard self-signed build pipeline (`forceCodeSigning: false`, `signAndEditExecutable: false`)

## [1.0.0] - 2026-05-06
### Added
- Initial release
- Employee management (create, read, update, delete)
- Individual Development Plan creation and editing
- Development items with due dates and support needed fields
- Quarterly milestone tracking (Q1-Q4) with status, percentage, and notes
- Dashboard with summary statistics and employee progress overview
- Report export to Excel (.xlsx), Word (.docx), and PDF formats
- Self-signed Windows installer (.exe) via electron-builder
- Full test suite (49 tests covering database, exports, and UI components)
- Security hardening: contextIsolation, CSP, parameterized SQL queries
