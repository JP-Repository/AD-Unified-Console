# AD Unified Console · Beta 5 local.5 interactive demo

[Launch the guided demo](https://jp-repository.github.io/AD-Unified-Console/) · [Open full window](https://jp-repository.github.io/AD-Unified-Console/console.html?v=beta5-local5) · [Windows prerelease](https://github.com/JP-Repository/AD-Unified-Console/releases/tag/v0.9.0-beta.5-local.5)

Choose a scenario and click **Explore**. Use the **Layout A** or **Layout B** button to switch between light and navy. Use **Full window** on smaller desktops. The standalone console also works offline after downloading console.html.

| Workspace | Try it |
| --- | --- |
| Active Directory | Select a user, group or computer. Open **Properties**, try **Attribute Editor**, then use **View → Choose columns**. |
| Microsoft Entra ID | Explore **Entra guests**, groups and devices, then inspect a synced identity in **Hybrid identity**. |
| AD Infrastructure | Switch between Unified Explorer, Dashboard and Hybrid. Filter controllers by OS, compare Group Policy metadata or try reverse lookup. |
| AD Remediation | Start with **Remediation inventory**. Select a category, open a check and compare **Properties** with **Assessment**. Use **Verify 66 checks** to compare full-domain counts with the synthetic baseline. |

The browser simulates the Windows interface using fictional records. Counts, available attributes and platform-specific controls can differ. Use fictional inputs only. Preferences may be stored in the browser. Action History is in memory. CSV exports and screenshots are local downloads.

The demo never connects to AD or Microsoft Graph. Sign-in, directory permissions, encrypted audit storage and Windows event delivery require separate validation in the desktop app. Sample results cannot establish live security or coverage.

Created by Jonathan Preetham. The demo includes html2canvas 1.4.1 with its license in console.html.
