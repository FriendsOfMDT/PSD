# Changelog - PowerShell Deployment Extension Kit
## Unreleased
- Separated the project overview into README.md and linked the published documentation site.
- Clarified deployment protocols and the impact of extending an existing MDT share.
- Specified when HTTP/HTTPS transfers use WebClient.
- Reviewed all 14 documentation guides for accuracy, clearer language, and safer setup guidance; verified local links and image references.
- Updated the installation guides to reflect MDT 8456's removal from the Microsoft Download Center, and corrected outdated or missing guide references.
- Clarified PSD wizard configuration guidance for debug and readiness settings.

March 2026 (ver 0.2.3.6)
- Added support for application dependencies (issue 279).
- Fixed Set-PSDWebInstance.ps1 so it can be run multiple times, allowing multiple deployment shares on the same OS.
- Fixed application deployment during wizard selection (issues 179 and 119).

Feb 2026 (ver 0.2.3.5)
- Fixed issue 291: SystemAlias was blank on a Hyper-V Generation 1 (BIOS) VM; it now returns "Hyper-V BIOS".

Feb 2026 (ver 0.2.3.4)
- Fixed issue 288: OSSku was incorrect, so it was removed and replaced with OSName.

Jan 2026 (ver 0.2.3.3)
- Fixed the %ToolRoot% path to allow Run As user with the Run Command Line step (issue 252).
- Added support for a local WSUS server using the WSUSServer property in CustomSettings.ini or a task-sequence variable.
- Modified UserExistScript001.ps1 to do nothing by default; customize it as needed. use it

Jan 2026 (ver 0.2.3.2)
- Note: MDT was removed from the Microsoft Download Center on January 6, 2026. Use an organization-approved copy, verify its integrity, and avoid untrusted download mirrors; community reports have included malware and ransomware links.
- Changed Start-BitsTransfer authentication from NTLM to Negotiate. Credit: @theQ23 on GitHub.
- Updated the BranchCache Installation Guide.
- Added BitLocker information. Credit: BlackCatDeployment on GitHub (part of closed issue 237).
- Updated the Operations Guide.
- Reverted updates to PSDWizard.
- Updated PSDPrestartMenu.
- Added support for root and intermediate certificates. Credit: stefanweilguni-oss on GitHub (part of issue 265).
  - When upgrading from an earlier PSD version, move PSDRoot.cer to the Certificate\Root folder.
- Updated New-PSDRootCACert.ps1 to reflect certificate configuration changes.


Dec 2025 (ver 0.2.3.1)
- Added ZTIGather.xml, which had previously been missing.
- Updated INI files.
- Updated PSDStart to remove the legacy wizard and support UserExitScripts.
- Updated PSDUtility to support new functions in PSDStart.
- Added a UserExitScripts folder with a sample to PSDResources.

Sep 2024 (ver 0.2.3.0)
- Updated the deployment wizard with panes for Intune and device role.
- Improved task-sequence templates.
- Updated the installer.
- Customized ZTIGather.xml.
- Updated the prestart menu.

Feb 2024 (ver 0.2.2.9)
- Changed the VMware model alias so all VMware models are now reported as "VMware".

Sep 2022 (ver 0.2.2.8)

- New Wizard (enabled via PSDWizard and PSDWizardTheme variables)
- Better disk handling
- Extended logging
- Performance improvements
- Code cleanup
- Support for driver packages in WIM format
- Server Side logging support via BITS upload (enabled via SLShare variable)
- Many late nights and days has resulted in a much better solution
