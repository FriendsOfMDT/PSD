# Operations Guide

This guide covers common PSD operations. Check the [release-specific setup notes](./PowerShell%20Deployment%20-%20Latest%20Release%20Setup%20Guide.md) before applying version-specific changes.

## Introduction

PSD deployments follow the MDT Lite Touch workflow. Start them from PXE or boot media (ISO or USB). The sections below cover common operations.

### Import Operating Systems

In Deployment Workbench, open the PSD deployment share and import the operating-system images you plan to deploy. Follow the standard MDT import procedure.

> **Tip:** You can copy operating-system images from another MDT share in Deployment Workbench.

### Create PSD Task Sequence

Create a new task sequence from a PSD template in Deployment Workbench. PSD requires steps in its templates, so do not clone or import a standard MDT task sequence in place of a PSD template. Do not delete PSD task-sequence steps; disable a step only if you understand its effect.

> **Tip:** Review the release notes before upgrading. If a release changes the templates, you may need to update or recreate your task sequences.


### Create Applications

In Deployment Workbench, add the applications you plan to deploy. Record each application's GUID if you will select it through `CustomSettings.ini`.

> **Tip:** You can copy applications from another MDT share in Deployment Workbench.

> **Note:** Application selection behavior can depend on the PSD version and configuration. Check the release notes for known issues before adding workaround entries to `CustomSettings.ini`.

### Import and add drivers

PSD uses driver-package folders under `PSDResources\DriverPackages`. The folder structure is determined by the `DriverPath`, `GenericDriverPath`, and `FallBackDriverPath` properties.

#### Make and model driver packages

For example, configure `DriverPath` as `Windows 11\%ModelAlias%`. If the device's model alias is `Latitude_5320`, PSD looks for the package under `Windows_11-Latitude_5320`.

1. Create the folder that corresponds to the configured path and model alias. Add `x64` to the path if you want to distinguish 64-bit packages; for example, `Windows 11 x64\%ModelAlias%` maps to `Windows_11_x64-Latitude_5320`.

For make-and-model packages, PSD replaces backslashes with hyphens, and spaces and commas with underscores when constructing the folder name. See the examples below.

![OperationsGuide_DriverStructure](.images/OperationsGuide_DriverStructure_1.png)

2. Add a ZIP or WIM driver package for that model to the folder. Use a short filename without spaces, such as `DriverPackage.wim`.

> **Note:** We recommend one package per folder, although PSD can process multiple files in a folder.

#### Generic drivers

Generic driver packages apply regardless of the computer model, for example a printer or smart-card driver. For example, set `GenericDriverPath` to `Windows 11\Generic` to use the `Windows_11-Generic` folder.


#### Fallback drivers

Fallback drivers are used when no make-and-model package is available. For example, set `FallBackDriverPath` to `Windows 11\FallBack` to use the `Windows_11-FallBack` folder. Common network, storage, or display drivers can help bring the operating system to a usable state before additional drivers are installed.

#### Helper Scripts
If an existing MDT share contains Out-of-Box Drivers, use the helper script to package them as ZIP or WIM files.

Run `New-PSDDriverPackage.ps1` against the deployment share. It recreates the `PSDResources\DriverSources` folders from the imported Out-of-Box Drivers and creates one ZIP or WIM archive for each top-level source folder. Matching archives in `PSDResources\DriverPackages` are replaced, so back up any custom content in those locations before running the script.

Sample syntax:
```powershell
.\New-PSDDriverPackage.ps1 -psDeploymentFolder "E:\PSDProduction" -CompressionType WIM

.\New-PSDDriverPackage.ps1 -psDeploymentFolder "E:\PSDProduction" -CompressionType ZIP
```

### Check Deployment Share Permissions

By default, the PSD installer creates the folder structure used by MDT and adds PSD-specific files, scripts, and templates. It can also create an SMB share when requested. Ensure that the deployment accounts have the required access.

> **Tip:** Grant deployment accounts read access to the deployment share. Grant write access only where it is required, such as to a separate log-upload location.

### Update Windows PE settings

In Deployment Workbench, review the WinPE configuration settings, including:

- WinPE Custom Wallpaper (see notes below)
- WinPE Extra Directory (configured by default)
- ISO File name and generation
- WIM file name and generation

### Enable MDT monitoring

If you use MDT Event Monitoring, enable it and specify the server name and ports.

### Update CustomSettings.ini

Edit `CustomSettings.ini` to configure the automation and settings for the deployed operating system. Review the PSD properties and variables required by your workflow.

> **Tip:** Compare your file with the latest `CustomSettings.ini` in the repository. Merge required changes carefully, then test your migrated settings.

### Update BootStrap.ini

Edit `Bootstrap.ini` to configure the deployment environment, including any PSD properties required before the operating system is installed.

> **Tip:** Compare your file with the latest `Bootstrap.ini` in the repository. If you use `PSDDeployRoots`, remove all conflicting `DeployRoot` settings.

### Update the background wallpaper

The repository includes the PSD background image, `PSDBackground.bmp`. In Deployment Workbench, set it on the WinPE Customization tab if you want to use it; you can also use your own image.

### Configure Extra Files

Create and populate an `ExtraFiles` folder with files you want to add to WinPE or deployed images, such as CMTrace or custom wallpapers.

> **Tip:** Mirror the destination folder structure under `ExtraFiles`, for example `Windows\System32`.

### Readiness

PSD runs `Computer_Readiness.ps1` from `PSDResources\Readiness` by default. You can edit it or provide another readiness script, then update the corresponding property in `CustomSettings.ini`. If the Deployment Readiness page is enabled, configure a valid script path.

### Certificates

For HTTPS deployment shares, export the required certificate chain to `PSDResources\Certificates`.

### Configure WinPE Drivers

Use MDT selection profiles to choose the objects included in WinPE. Review the applications, drivers, packages, and task sequences included in each profile.

### Generate new boot media

Use Deployment Workbench to generate updated boot media. The installer configures new PSD shares to use `PSDLiteTouch_x64.iso` and `PSDLiteTouch_x86.iso` by default; change these names if needed.

### Content caching and peer-to-peer support

See the [BranchCache Installation Guide](./PowerShell%20Deployment%20-%20BranchCache%20Installation%20Guide.md) to enable peer-to-peer content delivery.