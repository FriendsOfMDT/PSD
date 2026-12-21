# Legacy Upgrade Guide: PSD 2.30

> **Version warning:** This page describes an upgrade to PSD 2.30. It is not a general guide for the latest PSD release. The repository changelog records later releases; check the version-specific release notes before using these steps.

## Table of Contents

1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Upgrade Process](#upgrade-process)
    - [Backup Existing Configuration](#backup-existing-configuration)
    - [Download PSD 2.30](#download-psd-230)
    - [Install PSD 2.30](#install-psd-230)
4. [Editing Configuration Files](#editing-configuration-files)
    - [CustomSettings.ini](#customsettingsini)
    - [Bootstrap.ini](#bootstrapini)
    - [PSDUpdateExit.ps1](#psdupdateexitps1)
5. [Final Steps](#final-steps)
6. [Troubleshooting](#troubleshooting)

## Introduction

This guide covers the PSD 2.30 upgrade process and the configuration changes documented for that release. Do not apply these version-specific instructions to another release without checking its notes.

## Prerequisites

- Run the installation from an elevated PowerShell session on the MDT server.

## Upgrade Process

### Backup Existing Configuration

1. Navigate to the directory containing your current PSD installation.
2. Open the `Control` folder.
3. Back up these configuration files:
    - CustomSettings.ini
    - Bootstrap.ini

> **Note:** Running `Install-PSD.ps1` with `-Upgrade` backs up these files and others to a folder under `Backup` (for example, `PSD_0001`).

### Download PSD 2.30

1. Visit the [FriendsOfMDT/PSD repository](https://github.com/FriendsOfMDT/PSD).
2. Download the source archive for the PSD 2.30 version that matches this guide. Do not substitute a newer release without following its upgrade notes.

### Install PSD 2.30

1. Extract the downloaded files to a working directory.
2. Open an elevated PowerShell session and follow the [Installation Guide](./PowerShell%20Deployment%20-%20Installation%20Guide.md).


## Review PSD Install

Review `Install-PSD.log` after the upgrade. It can identify files that were not updated.

For this release, check that the following files and folders exist and match the version you installed:

1. Check these files to ensure they have been updated:

   - Scripts\ZTIGather.xml
   - Tools\Modules\PSDGather\ZTIGather.xml
   - Tools\Modules\PSDWizardNew\PSDWizardNew.psm1

2. Check that these folders exist:

   - Scripts\PSDWizardNew\Themes\Classic
   - Scripts\PSDWizardNew\Themes\Dark

   > Do not delete other theme folders unless you have confirmed that they are unused.

3. Check to make sure these files exist:

   - PSDResources\Readiness\Computer_Readiness.ps1

   > **Note:** This file provides the default readiness checks. If you disable readiness checks with `SkipReadinessCheck=YES`, verify that this matches your intended deployment policy.

## Editing Configuration Files

For a new installation, the installer creates the default configuration. When upgrading, compare your existing configuration with the version-specific templates and merge the settings you need. Preserve your site-specific values.

### CustomSettings.ini

1. Back up `Control\CustomSettings.ini`.

2. Open `Control\CustomSettings.ini` in a text editor.

3. Compare the `[Settings]` and `[Default]` sections with the [PSD template](https://github.com/FriendsOfMDT/PSD/blob/master/INIFiles/CustomSettings.ini). Merge new PSD settings without replacing site-specific properties.

4. Review settings related to your deployment share, including:
    - Priority
    - YOUR custom properties (not related to PSD)
    - Additional Sections

5. This release's notes included a workaround for application selection. Before adding any dummy application entries, check whether the issue applies to the PSD version you are running.

6. Review any `Skip*` settings and update them for your deployment.

7. Save and close the file.

### Bootstrap.ini

1. Back up `Control\Bootstrap.ini`.

2. Open `Control\Bootstrap.ini` in a text editor.

3. Compare the `[Settings]` and `[Default]` sections with the [PSD template](https://github.com/FriendsOfMDT/PSD/blob/master/INIFiles/Bootstrap.ini). Merge new PSD settings without replacing site-specific properties.

4. Ensure `PSDDeployRoots` points to the correct deployment share.

5. Review any `Skip*` settings and update them for your deployment.

6. Save and close the file.

### PSDUpdateExit.ps1

If you customized `PSDUpdateExit.ps1`, restore and review your changes after the upgrade.

## Final Steps

Update the deployment share and regenerate the boot image or ISO required by your environment.

## Troubleshooting

If you encounter issues, review the installation log and the current PSD documentation. Confirm first that this legacy guide applies to your installed version.
