# Frequently Asked Questions

This page answers common questions about installing and operating PSD. Check the [Installation Guide](./PowerShell%20Deployment%20-%20Installation%20Guide.md) and [Operations Guide](./PowerShell%20Deployment%20-%20Operations%20Guide.md) for the full procedures.

## Installation and compatibility

### Does the installer copy my existing MDT content to a new PSD share?

No. For a new share, you must copy or re-import the operating-system images, applications, drivers, and other content you need.

If you extend an existing MDT share, its content remains in place, but the installer replaces scripts used by standard MDT task sequences. Those task sequences will no longer work from that share. A separate PSD share is recommended.

### Does the installer copy my `Bootstrap.ini` and `CustomSettings.ini` files?

Do not assume that your existing configuration will be copied to a new share. Back up your files and manually merge the settings you need into the new share's configuration. During an upgrade, the installer backs up supported configuration files; review the installation log and backup folder.

### Can I run the installer remotely?

The documented procedure is to run `Install-PSD.ps1` locally on the MDT server from an elevated PowerShell session. Remote installation is not documented as a supported scenario.

### Which versions of Windows, MDT, and the ADK are supported?

The Installation Guide lists the configurations documented as tested in this repository. Those are historical test results, not a guarantee that newer versions are compatible. Validate your exact Windows, MDT, and ADK combination in a lab before using it in production.

### Do I need Windows Deployment Services (WDS)?

No. WDS is optional and is only needed if you plan to boot deployment clients using PXE through WDS.

## Deployment

### Do I need to add PowerShell to the WinPE image manually?

The PSD installation and boot-image process configures the components PSD needs. Use the PSD templates and regenerate the boot image after changing its configuration. Do not remove WinPE components unless you have tested the result.

### Can I use a standard MDT task sequence in a PSD share?

No. Create task sequences using the PSD templates. Extending an existing MDT share replaces scripts used by standard MDT task sequences; see the warning in the Installation Guide.

### How do I enable BranchCache?

BranchCache is optional and requires an HTTP/HTTPS deployment share and the 2Pint OSD Toolkit. Follow the [BranchCache Installation Guide](./PowerShell%20Deployment%20-%20BranchCache%20Installation%20Guide.md).

### What should I do before deleting files from a PSD share?

Do not delete PSD scripts, modules, configuration files, or WinPE components unless you have confirmed they are unused and tested the deployment. See the [Toolkit Reference](./PowerShell%20Deployment%20-%20Toolkit%20Reference.md) and test changes in a non-production share first.

## Logging and security

### What is transcript logging?

PSD log files contain messages written by PSD scripts. PowerShell transcripts capture a broader record of commands and output in a PowerShell session. Transcripts can include sensitive information, so protect them like other deployment logs.

### How should I protect deployment credentials?

Use dedicated accounts with the minimum permissions required. Protect `Bootstrap.ini`, `CustomSettings.ini`, boot media, and logs, and do not commit real credentials to source control. See the [Security Guide](./PowerShell%20Deployment%20-%20Security%20Guide.md).
