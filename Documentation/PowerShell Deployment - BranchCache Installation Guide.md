# BranchCache Installation Guide

## BranchCache Installation Overview

The 2Pint Software OSD Toolkit can add BranchCache peer-to-peer (P2P) content delivery to PSD deployments. This can reduce repeated downloads at remote sites and may also improve deployment speeds on local networks.

> **Note:** BranchCache requires the deployment share to be configured for HTTP or HTTPS. See the [IIS Configuration Guide](./PowerShell%20Deployment%20-%20IIS%20Configuration%20Guide.md) first.

## Enable BranchCache on your deployment server

On a supported Windows Server, run this command from an elevated PowerShell session:

Install-WindowsFeature BranchCache

## Enable BITS and BranchCache on your PSD Boot Image

For BranchCache to work during deployment, add the BITS and BranchCache components to the PSD boot image.

1. Download the [2Pint OSD Toolkit](https://2pintsoftware.com/products/osd-toolkit) and extract it to `PSDResources\Plugins\OSDToolkit` in your deployment share.
2. Import an operating-system image that matches the Windows PE version used for your boot image. The Windows 10 2004 example below applies only to environments using that ADK/WinPE version.
3. Add these settings to `CustomSettings.ini`:

```ini
BranchCacheEnabled=YES
SMSTSDownloadProgram=BITSACP.EXE
OSDToolkitImageName=Name (label) of imported operating system
```

4. In `Scripts\PSDUpdateExit.ps1`, ensure the lines in the “Added for the OSD Toolkit Plugin” section are enabled.
5. Update the deployment share and select **Completely regenerate the boot images**.
6. Check `PSDResources\Plugins\OSDToolkit\Set-PSDBootImage2PintEnabled.log` for errors.
7. If you use PXE, import the updated `LiteTouchPE_x64.wim` into your PXE environment.

## Modify your Task Sequence

Finally, update the task sequence to enable BITS and BranchCache and move the BranchCache cache to the installed Windows environment at the end of the WinPE phase.

1. Edit the task sequence. After **Format and Partition Disk (UEFI)**, create a group named **2Pint Software**.
2. In that group, add a **Run Command Line** action with these settings:
    - Name: Enable BranchCache to %_SMSTSMDataPath%
    - Command Line: BCEnabler.exe Enable %_SMSTSMDataPath%\BCCache 2 1337
3. After the **Configure** action, create a second **2Pint Software** group.
4. In that group, add a **Run Command Line** action with these settings:
    - Name: Move BranchCache Cache
    - Command Line: BCEnabler.exe Move %OSVolume%: