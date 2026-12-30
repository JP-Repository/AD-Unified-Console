# Release acceptance and version roadmap

Current published release: v0.9.0-beta.2 (unsigned prerelease). Automated build and installer checks are not proof of live enterprise readiness. A successful installer test was reported by the maintainer; record the exact artifact, hash, Windows version and test date before treating it as formal evidence.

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
