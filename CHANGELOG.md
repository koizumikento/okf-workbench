# Changelog

All notable changes to OKF Workbench are documented in this file.

The project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and intends to use
[Semantic Versioning](https://semver.org/spec/v2.0.0.html) after the first public release.

## 0.4.8 - 2026-12-30

### Changed

- Reduce workspace refresh latency by serializing typed OKF core responses
  directly, without rebuilding the entire inspection as an intermediate JSON tree, and skip
  YAML syntax scans when their required literal markers are absent.
- Update the local 3D graph renderer to 3d-force-graph 1.81.9 and regenerate
  the corresponding production third-party notices.
- Update development-only typescript-eslint to 8.77.0. Preserve the VS Code
  API floor of 1.123 and existing compatibility targets.

### Security

- Update the locked development-only parse5 to 8.1.1 (GHSA-wp8c-jm64-5g84),
  together with its required entities 9.0.0 dependency.

## 0.4.7 - 2026-12-21

### Fixed

- On Windows, concurrent bundle initialization no longer leaves a staging
  directory when another initializer completes just before reservation.

This release includes the changes in the unpublished 0.4.6 candidate below.

## 0.4.6 - Unpublished

### Changed

- Update the 3D graph renderer to 3d-force-graph 1.81.0 and include the selected
  Apache 2.0 license and attribution for DOMPurify 3.5.1 in the distributed VSIX.
- Refresh Playwright, Prettier, typescript-eslint, and VS Code test tooling.
- Stabilize camera tests by waiting for the browser module to initialize. Keep the
  VS Code 1.123 API floor unchanged.

### Security

- Update the locked development dependency semver to 7.8.6.

## 0.4.5 - 2026-12-07

### Changed

- Update the local 3D graph renderer to 3d-force-graph 1.80.3 and refresh the
  corresponding third-party notices.
- Refresh the development toolchain to Playwright 1.65.2 and Prettier 3.10.2,
  and pin setup-node 7.2.0 in GitHub Actions.
- Preserve the VS Code 1.123 API floor and existing compatibility targets.

### Security

- Update the development-only cross-spawn and minimatch overrides to 7.1.2
  and 11.0.10, respectively.

## 0.4.4 - 2026-12-01

### Changed

- Update development tooling: typescript-eslint 8.74.0, Vitest 5.1.2, and Node.js
  types 24.19.4. The Vitest update also refreshes Vite to 8.4.0 and Rolldown to
  1.3.4 in the development lockfile.
- Update the development-tooling overrides to cross-spawn 7.1.0, glob 14.0.6, and minimatch 11.0.5.
- Preserve the VS Code 1.123 API floor and existing VS Code and VSCodium
  qualification targets. There are no intended changes to extension or CLI behavior.

## 0.4.3 - 2026-11-25

### Changed

- Refresh development tooling to VSCE 4.1.1, Open VSX CLI 1.4.0, Vitest 5.1.1,
  Playwright 1.65.1, and Prettier 3.10.1. Keep strict install-script decisions and
  admit only the reviewed exact 2.1.1 version of the VSCE signing helper.
- Refresh current VS Code qualification to 1.148.0; preserve the VS Code 1.123
  API floor, compile-time types 1.120, and VSCodium 1.143.17232 qualification.

### Fixed

- Prepare production Wasm before the parallel unit suite and isolate resource-heavy
  fixtures without changing their budgets.

## 0.4.2 - 2026-11-09

### Changed

- Update the local graph renderer to 3d-force-graph 1.80.2 and refresh the reviewed
  production dependency notices.
- Update packaging and test tooling to VSCE 4.1.0, typescript-eslint 8.72.1,
  Vitest 5.1.0, and Playwright 1.65.0.
- Preserve the VS Code API floor 1.123, compile-time types 1.120, and minimum
  editor lane. Refresh current qualification to VS Code 1.145.2 and VSCodium
  1.143.17232. Fresh 0.4.2 qualification is pending.

### Fixed

- Patch development-only qs serialization, glob traversal, and minimatch
  amplification advisories through reviewed lockfile updates and overrides.

## 0.4.1 - 2026-10-26

### Fixed

- Restore the VS Code API 1.123 minimum and 1.120 compile-time types after the
  incompatible 1.140 minimum change. Keep current VSCodium stable installable.
- Check packaged installation, activation, upgrade, and uninstall on official stable
  VS Code 1.143.1 and VSCodium 1.140.06880 in PR CI.

### Changed

- Update development tooling to typescript-eslint 8.72.0 and Open VSX CLI 1.3.0;
  verify retained-package publication arguments after the Commander major update.
- Pin patched development-only MSAL Node 7.1.0 and serialize-javascript 7.1.3.

## 0.4.0 - 2026-09-05

### Changed

- Target Node 24 in the Extension Host and update `@types/node` to 24.13.3.
  New packages require VS Code 1.123 or newer; the VSCodium test pin is 1.126.04524.
- Update development dependencies undici, fast-uri, js-yaml, and postcss, including
  their security fixes, and the transitive nanoid package.
- Optimize release binaries for execution speed and process provider reads in bounded
  batches of sixteen, retaining the document and aggregate byte limits.

### Fixed

- Reduce document transfer overhead at the Wasm boundary while preserving UTF-8 errors,
  source offsets, and oversized byte-document diagnostics.
- Keep Windows file-watcher refreshes working when the bundle root and event URI
  use different drive-letter casing.

## 0.3.0 - 2026-08-03

### Added

- OKF v0.2 provenance, verification, trust-tier, lifecycle, freshness, source, and Attested
  Computation metadata are normalized by the shared Rust/Wasm core and surfaced in graph details.
- Attested Computation is available as an eighth built-in concept template.
- An explicit `OKF: Migrate Bundle to v0.2` workflow and preview-only `okf migrate --check` CLI
  command plan deterministic v0.1 upgrades, require an explicit producer actor, and retain
  ambiguous Citations for manual follow-up. Guarded application remains in the extension.

### Changed

- New bundles and synthesized root indexes now declare `okf_version: "0.2"`. Existing v0.1 bundles
  remain readable and eligible for guarded authoring without an implicit version rewrite.
- Injected concept generation times now render as `generated.by` and `generated.at`; legacy
  `timestamp` is consulted only when `generated` is absent.
- Malformed optional v0.2 metadata remains a curation concern rather than a conformance error.

## 0.2.1 - 2026-07-28

### Fixed

- Orphan-only concepts no longer appear as actionable curation warnings in the Workbench sidebar;
  the separate orphan count and resource indicator remain visible.
- Creating or editing concepts while the 3D graph is hidden no longer sends refresh data to a
  destroyed Webview context or shows a misleading interaction error. The latest graph revision is
  delivered when the panel is shown again.

## 0.2.0 - 2026-07-28

### Added

- A dedicated OKF Workbench Activity Bar entry now exposes persistent Bundle, Resources, and
  Actions views for selecting a bundle, reviewing its status, opening source Markdown, and
  launching the existing 3D graph.
- The Resources view presents deterministic folder and concept trees, preserves arbitrary
  non-empty concept types, distinguishes conformance errors from curation findings, and can start
  the existing guarded New Concept workflow in a selected folder.

### Changed

- Orphan concepts remain visible in validation summaries and the 3D graph, but no longer produce
  editor warning decorations or Problems entries for otherwise valid Markdown.

## 0.1.2 - 2026-07-27

### Changed

- Authoring proposals containing only collision-guarded new files now apply after the final input
  without opening a redundant preview or Apply prompt. Any proposal containing an existing-file
  update or replacement still previews the complete change set and requires explicit approval.

### Fixed

- Generated concept files now keep the frontmatter title as the single document title and retain
  descriptions as metadata instead of duplicating either value as body Markdown, avoiding
  markdownlint MD025 warnings.
- Successful Initialize Bundle and New Concept commands no longer retain the write-command lease
  while VS Code selects or opens their generated documents.

## 0.1.1 - 2026-07-27

### Fixed

- Successful authoring commands no longer remain locked while Cursor keeps their informational
  completion notification open.

## 0.1.0 - 2026-07-27

Initial release.

### Added

- Three bundle presets and seven concept templates with previewed, contained workspace writes.
- OKF v0.1 parsing with strict UTF-8 handling, unknown-frontmatter preservation, reserved-document
  handling, and deterministic internal-link resolution.
- Conformance diagnostics and separate curation findings for broken links, orphans, incomplete
  metadata, timestamps, and duplicate resources.
- Safe managed-region generation for directory indexes and `AGENTS.md`, plus a portable Agent
  Skill template with optional CLI-assisted validation and planned-write guidance.
- A Rust `okf-core` shared by the extension through a capability-free Wasm ABI and by an offline
  native `okf` CLI with init, create, validate, index, graph, and agent commands.
- Target-platform VSIX packages expose the validated bundled CLI to new integrated terminals on
  macOS arm64/x64, Linux x64, and Windows x64; matching standalone CLI archives remain available.
- Read-only `3d-force-graph` Webview with search, filters, details, backlinks, source navigation,
  stable type colors, an accessible non-spatial node list, mouse/trackpad camera navigation, visible
  camera controls, keyboard shortcuts, and interaction help.
- Folder-tree exploration with recursive counts, composable subtree filtering, detail breadcrumbs,
  and an optional presentation-only 3D folder grouping force.
- URI-first workspace access, session-scoped bundle selection, debounced refresh, diagnostics,
  and stale-revision rejection.
- Reproducible unit, acceptance-component, Webview, security, benchmark, package, and compatibility
  harnesses, including fixed VSIX entry ordering, timestamps, cross-platform file attributes, and
  isolated hosted-Linux WebGL launch controls.
- Local-only Webview assets, restrictive CSP, strict message decoding, dependency inventory, and
  third-party notices.

### Fixed

- Root-level `AGENTS.md` and `.agents/` agent-integration metadata are excluded from OKF concept
  discovery, preventing generated instructions from creating conformance errors in root-level
  bundles.
- Modeless authoring decisions remain recoverable through a pending-review status item, command,
  and busy-workflow Review/Cancel actions when the original notification is hidden.

### Security and privacy

- No built-in AI provider, account, authentication flow, telemetry, content upload, or runtime
  network client.
- Fixed development-only transitive packages are pinned so the complete dependency graph passes the
  npm advisory gate.
- Workspace bodies and source URIs remain on the extension-host side of the privileged boundary.
- Authoring operations require workspace trust and refuse unsafe paths or silent overwrites.

### Distribution

- OKF Workbench is licensed under the MIT License.
- Bundled third-party license texts and notices are included with the extension.
- Rust/Wasm dependency notices are generated from the locked Cargo graph and packaged separately.
- The extension identifier is `straydog.okf-workbench`.
- Every platform release derives its VSIX and standalone CLI archive from identical native binary
  bytes; a universal CLI-free VSIX remains the unsupported-target fallback.
