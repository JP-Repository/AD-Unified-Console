<p align="center"><img src="logo.png" width="74" alt=""></p>
<h1 align="center">AD Unified Console</h1>
<p align="center">Windows x64 · Prerelease · v0.9.0-beta.5-local.5</p>
<p align="center"><strong>C# · .NET 10 · WPF</strong> &nbsp;|&nbsp; Python build and test tooling</p>
<p align="center">
<a href="https://github.com/JP-Repository/AD-Unified-Console/releases/download/v0.9.0-beta.5-local.5/AD-Unified-Console-v0.9.0-beta.5-local.5-win-x64.zip"><img alt="Download Portable Application" height="34" src="https://img.shields.io/badge/Download_Portable_Application-61.4_MiB-08795B?style=for-the-badge&amp;labelColor=09654F"></a>
<a href="https://jp-repository.github.io/AD-Unified-Console/"><img alt="Launch Interactive Demo" height="34" src="https://img.shields.io/badge/Launch_Interactive_Demo-155AB6?style=for-the-badge"></a>
</p>

Investigate a user, follow nested group memberships and review the policies linked to an OU in one read-only Windows console. Microsoft Entra ID access is optional.

The Windows desktop application is built in C# using .NET 10 and WPF. Python supports the build, packaging and demo testing workflow. This public repository distributes the compiled application and hosts a separate HTML/JavaScript demonstration with synthetic data; the desktop application source remains private.

**[Download Setup EXE](https://github.com/JP-Repository/AD-Unified-Console/releases/download/v0.9.0-beta.5-local.5/AD-Unified-Console-v0.9.0-beta.5-local.5-Setup-x64.exe)** · [EXE SHA-256](https://github.com/JP-Repository/AD-Unified-Console/releases/download/v0.9.0-beta.5-local.5/AD-Unified-Console-v0.9.0-beta.5-local.5-Setup-x64.exe.sha256) · **[Download the Windows ZIP](https://github.com/JP-Repository/AD-Unified-Console/releases/download/v0.9.0-beta.5-local.5/AD-Unified-Console-v0.9.0-beta.5-local.5-win-x64.zip)** · [SHA-256](https://github.com/JP-Repository/AD-Unified-Console/releases/download/v0.9.0-beta.5-local.5/AD-Unified-Console-v0.9.0-beta.5-local.5-win-x64.zip.sha256) · [Release notes](https://github.com/JP-Repository/AD-Unified-Console/releases/tag/v0.9.0-beta.5-local.5) · [Watch the 54-second tour](https://jp-repository.github.io/AD-Unified-Console/AD-Unified-Console-Walkthrough.mp4) · [Try the browser lab](https://jp-repository.github.io/AD-Unified-Console/)

> Use Setup or the portable ZIP above. GitHub’s **Code → Download ZIP** and **Source code** archives contain the browser demo, documentation and verification workflow.

![Directory search and object inspector in the synthetic browser demo](screenshots/directory.png)

## Windows build status

**Beta 5 local.5 is an unsigned prerelease for evaluation.** It updates both layouts, property tabs, the OU browser and installer upgrade handling. Live VDI and high-DPI validation are pending. [Beta 2 remains available](https://github.com/JP-Repository/AD-Unified-Console/releases/tag/v0.9.0-beta.2).

[See the interface changes, Windows test results and VDI checklist](RELEASE-ROADMAP.md#beta-5-local5-validation)

## Microsoft Entra ID setup (optional)

To connect to a live Entra tenant, register an approved desktop public-client application and configure Microsoft Graph delegated read permissions. **[Follow the illustrated Entra ID setup guide](ENTRA-SETUP.md)** for authentication, the permission matrix, consent and troubleshooting. No Entra registration is required for on-premises AD or the synthetic demo.

[Release acceptance and version roadmap](RELEASE-ROADMAP.md) · The current release is an unsigned beta; see the validation gates before using it in production.

## Choose how to run the console

**Setup EXE (all users)** installs MSI version 0.9.9 in Program Files. Use an approved administrator account for installation. Close the console and run the downloaded EXE with `/detect` to review previous registrations. Resolve incompatible per-user installations with their owner before upgrading. Remove this version through Installed apps or run the same installer with `/uninstall`. See `guides\VDI-UPGRADE.txt` for details.

**Portable ZIP (no installation)**

1. On a Windows x64 desktop or VDI, download the portable ZIP. This beta is unsigned. Follow your organization's software approval process and verify the checksum below.
2. Extract **all** files into a new approved folder. Keep the runtime and resources together. No installer, RSAT or separate .NET download is required.
3. Open `Console\ADUnifiedReadOnly.exe` using an approved account with directory read access. A reachable domain controller is required for live AD results. Launch with `--manual` to defer discovery.

<details>
<summary>Verify the download with PowerShell</summary>

Run the line for the file you downloaded. Stop if the result is False.

```powershell
(Get-FileHash .\AD-Unified-Console-v0.9.0-beta.5-local.5-Setup-x64.exe -Algorithm SHA256).Hash -eq '97e067d5691ef1b635a5b56fbeb6d64e5ca08f62fd8a3d2d00664a4f2e752460'
(Get-FileHash .\AD-Unified-Console-v0.9.0-beta.5-local.5-win-x64.zip -Algorithm SHA256).Hash -eq '3fe8fe33a089e0c75863c628ba017a24e6a25660680b54bbd32f7a2cd5bdea88'
```

The checksum checks file integrity. It does not authenticate the publisher.

</details>

## Investigate a directory

| Infrastructure | Assessment |
| --- | --- |
| [![Domain controllers by operating system and region](screenshots/infrastructure.png)](screenshots/infrastructure.png) | [![Empty groups and supporting membership evidence](screenshots/remediation.png)](screenshots/remediation.png) |
| Compare sites and controllers, then inspect a selected server. | Review empty groups, including visible primary group memberships, before considering cleanup. |

All screenshots show the synthetic browser demo. [Open the guided scenarios](https://jp-repository.github.io/AD-Unified-Console/) or [read the demo guide](DEMO.md). Try **Finance users**, **Empty groups** and **Reverse GPO lookup** there before connecting the Windows app to a directory.

## Understand the results

- Inventory totals count visible objects. A single object may match multiple checks. Compare counts on the same DC, scope, account and snapshot time.
- The demo covers 66 assessment topics. Six require additional evidence in the desktop beta — group naming, empty GPOs, version mismatch, GPO permissions, OU deletion protection and OU delegation. See `guides\Coverage.txt` inside the ZIP.
- Unknown results require follow-up. GPO links alone cannot establish which settings applied. Move OU previews the destination without writing changes.

## Troubleshooting and privacy

| Symptom | Next step |
| --- | --- |
| No application in the folder | Download the 61.4 MiB portable asset and extract it completely. |
| Launch blocked or missing files | Check **Help & Support → Security & Diagnostics** if accessible. Ask IT to review application control events and the checksum. Keep protections enabled. |
| Missing records | Check connectivity, identity, scope and access coverage. See `guides\VDI-CHECKS.txt`. |
| Entra sign-in unavailable | Follow [Entra ID setup](ENTRA-SETUP.md) and review the bundled `guides\Entra-Setup.txt` with your tenant administrator. |

Read-only applies to directory operations. Local history, preferences, exports and screenshots may contain sensitive data. Read `guides\PRIVACY.md` before sharing anything. Use this public page for downloads and support.

[Report a problem or suggest an improvement](https://github.com/JP-Repository/AD-Unified-Console/issues/new) with your Windows version, console version and synthetic reproduction steps. Issues are public. Omit real directory details, logs, credentials and security vulnerabilities.

[MIT license](LICENSE) · Jonathan Preetham · Third-party notices and a software bill of materials are included in the archive.
