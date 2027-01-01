# Release acceptance and version roadmap

The public portable download is [v0.9.0-beta.2](https://github.com/JP-Repository/AD-Unified-Console/releases/tag/v0.9.0-beta.2). It is unsigned. The checklist below tracks readiness for the next release.

## Beta 5 local.5 validation

The Windows x64 build `v0.9.0-beta.5-local.5` (Windows Installer version `0.9.9`) is an unsigned, private test build. Its installer, ZIP and native screenshot gallery are available only to testers. The public download and browser demo remain separate from this build.

### Changes under review

- Layout B keeps the Active Directory heading legible. The compact navigation pane scrolls to expose the OU tree and session controls.
- Property tabs have clearer selection and keyboard focus indicators. Members and Attribute Editor use separate Property and Value columns.
- Choose Columns shows available and selected counts. Move OU explains empty results and shows a read-only destination preview.
- Dialog headers follow the selected layout. Shared controls include checkboxes, drop-down items, tooltips and scrollbars.

### Windows test results

| Check | Result | Still to verify |
| --- | --- | --- |
| Automated application checks | 427 passed | Live AD and Entra responses and access restrictions |
| Clean installation and removal | MSI and EXE tests passed with 422 files verified, including shortcut and log checks | Managed VDI installation, repair and removal |
| Upgrade and removal | Test packages representing Beta 0.9.3 and VDI Preview 0.9.6 were detected together and replaced by one 0.9.9 registration. Removal passed. | Actual previous installations, user context and enterprise policies |
| WPF rendering | 348 synthetic-data captures across Layouts A and B, including 83 desktop and 83 compact pairs plus eight wide pairs | Interactive behavior, keyboard navigation, high DPI and long directory values |

### VDI validation checklist

Use an approved disposable Windows x64 environment. Record the file hash, Windows version, screen resolution, scaling, account type and outcome in the private test record.

- [ ] Extract the portable ZIP into a fresh folder and run `Console\ADUnifiedReadOnly.exe --manual` as a standard user.
- [ ] For an approved machine installation, close the console and run the local.5 Setup EXE with `/detect`. Confirm the expected registrations before accepting an upgrade. Resolve per-user entries in the owning profile. Stop if software policy blocks the operation.
- [ ] Confirm one 0.9.9 registration, both shortcuts and the expected in-app version. Test removal through Installed apps or the same Setup EXE with `/uninstall`. Check for leftover registrations and shortcuts.
- [ ] Check both layouts at 100%, 125% and 150% scaling. Inspect the OU tree, all visible property tabs, the attribute filter, membership grids, Entra views, Infrastructure and Remediation. Test keyboard focus, menus, errors and cancellation.
- [ ] Keep installer logs and live directory records private. Use only synthetic examples in public issues.

## Acceptance gates (record evidence, not just pass/fail)

- [ ] Clean Windows x64 portable extraction and launch; no RSAT or separate .NET install.
- [ ] Setup EXE and MSI clean install, repair, upgrade and uninstall in approved disposable Windows profiles; verify logs and shortcuts.
- [ ] Representative VDI display scaling, startup, navigation and performance; test restricted-user launch and policy restrictions without bypassing controls.
- [ ] Live AD with approved reader: correct domain/DC/scope, search, nested groups, OU/GPO links, inventory, assessments, exports, permission errors and cancellation.
- [ ] Read-only behavior, OU move preview only, partial/unknown evidence accurately distinguished; validate six coverage gaps or document them.
- [ ] Entra basic and extended profiles, group/device relationships, optional licenses, MFA/Conditional Access, wrong tenant, missing consent/403, sign-out and cancellation. Confirm no application or write permissions.
- [ ] Privacy mode, local history/masking, redacted logs, lock/disconnect and idle behavior.
- [ ] Run locked dependency restore, executable checks, Windows pipeline and installer tests; inspect build logs, SBOM and third-party notices.
- [ ] Verify Entra documentation, packaged guide, in-app help link and public download SHA-256; check public demo and all links.
- [ ] Review security findings, code signing or explicit unsigned-release approval, support process, license and known limitations.
- [ ] Capture maintainer approval and formal acceptance evidence before promoting.

## Promotion plan

1. Keep the existing v0.9.0-beta.2 assets and digests unchanged.
2. Build a candidate from the synchronized, reviewed source; record source commit and new artifact digests.
3. Resolve outstanding blockers and promote to v1.0.0-rc.1 only after feature freeze and candidate validation. Do not relabel old binaries.
4. Test the exact candidate binaries across the acceptance matrix. If changes are necessary, publish a new candidate and rerun affected checks.
5. Publish v1.0.0 stable only after maintainer approval; align project/installer version metadata, docs, public download links, checksums and release notes. Preserve previous releases for rollback.
