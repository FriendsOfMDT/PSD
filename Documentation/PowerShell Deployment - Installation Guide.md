# PSD Installation Guide

## PSD Installation Overview

The PSD installer can create a new deployment share or extend an existing MDT share. You can also use the Hydration Kit to create a PSD lab environment; refer to the documentation included with the Hydration Kit.

> **Warning:** We strongly recommend creating a new deployment share for PSD and copying the resources you need (such as applications, drivers, and operating-system images) into it. Extending an existing MDT share replaces scripts used by standard MDT task sequences; those task sequences will no longer work from that share.

## Tested Installer Configurations

The following configurations are documented as tested with PSD. This is a historical test baseline, not a guarantee of compatibility with every current Windows, ADK, or MDT release. Test newer combinations in a lab before using them in production.

### Server operating systems

- Windows Server 2016
- Windows Server 2019
- Windows Server 2022

### Windows ADK 10

- Windows ADK 10 2004

### Windows ADK 11

- Windows ADK for Windows 11 22H2 build 22621
- WinPE Addon for Windows ADK for Windows 11 22H2

### Microsoft Deployment Toolkit (MDT)

- MDT 8456

## Operating Systems Tested for Deployment

The following operating systems are listed as tested for deployment with PSD. These entries do not imply that every newer release has been tested.

### Windows Server LTSC releases

- Windows Server 2016 Standard and Datacenter (English)
- Windows Server 2019 Standard and Datacenter (English)
- Windows Server 2022 Standard and Datacenter (English)


### Client operating systems

- Windows 10 1909 Pro, Education and Enterprise x64 (English)
- Windows 10 2004 Pro, Education and Enterprise x64 (English)
- Windows 10 20H2 Pro, Education and Enterprise x64 (English)
- Windows 10 21H1 Pro, Education and Enterprise x64 (English)
- Windows 10 21H2 Pro, Education and Enterprise x64 (English)
- Windows 10 22H2 Pro, Education and Enterprise x64 (English)
- Windows 11 21H2 Pro, Education and Enterprise x64 (English)
- Windows 11 22H2 Pro, Education and Enterprise x64 (English)

## PSD Installation Checklist

Review and obtain the following prerequisites before installing PSD:

* **Windows ADK** - Install an ADK version compatible with your MDT and target operating systems on the computer that will host Deployment Workbench.
  - Latest: https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install
  - Older: https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install#other-adk-downloads

* **MDT** - MDT 8456 has been removed from the Microsoft Download Center. Use an organization-approved copy, verify its integrity, and avoid untrusted download mirrors. Install the [MDT 8456 KB4564442 hotfix](https://support.microsoft.com/en-us/topic/windows-10-deployments-fail-with-microsoft-deployment-toolkit-on-computers-with-bios-type-firmware-70557b0b-6be3-81d2-556f-b313e29e2cb7).


* **Windows installation media** - Obtain source media for the Windows operating systems you plan to deploy.

* **Application installers** - Obtain the installers for applications you plan to deploy in task sequences.

* **Driver packages** - Obtain the required drivers for your target hardware.

* **Windows Deployment Services (WDS)** - Optional; install and configure it if you plan to use PXE boot.

* **Accounts** - Prepare accounts with the required permissions:
    - A deployment account to access the PSD/MDT share.
    - A domain-join account if computers will join Active Directory. Domain joining requires network connectivity to a domain controller.

## Installing PSD

PSD installation requires the following:

- Existing installation of MDT and Windows ADK
  - If you are new to the ADK and MDT, start with the [Beginner's Guide](./Powershell%20Deployment%20-%20Beginners%20Guide.md).
- Administrative rights on the MDT Server
- The PSD solution downloaded

> **Warning:** We strongly recommend creating a new deployment share for PSD and copying the resources you need into it. Extending an existing MDT share replaces scripts used by standard MDT task sequences, which will no longer work from that share.

> **Note:** The installer moves existing MDT scripts to a backup folder in the deployment share.

1. If it is open, close Deployment Workbench.

2. Download or clone PSD from the [FriendsOfMDT/PSD repository](https://github.com/FriendsOfMDT/PSD).

   > **Note:** If you download a ZIP archive, unblock it before extracting the files.

3. Open an elevated PowerShell prompt and run one of the following commands:
    - For a **new** PSD installation:

    ```powershell
    .\Install-PSD.ps1 -psDeploymentFolder "<your absolute folder path including drive letter>" -psDeploymentShare "<your share name>"

    <#
    .EXAMPLE
    .\Install-PSD.ps1 -psDeploymentFolder "D:\PSD" -psDeploymentShare "dep-psd$"
    #>
    ```
    - To **upgrade** an existing MDT/PSD installation:
    ```powershell
    .\Install-PSD.ps1 -psDeploymentFolder "<your absolute folder path including drive letter>" -psDeploymentShare "<your share name>" -upgrade

    <#
    .EXAMPLE
    .\Install-PSD.ps1 -psDeploymentFolder "D:\PSD" -psDeploymentShare "dep-psd$" -upgrade
    #>
    ```

4. Review the PSD installation log for errors.

5. Review the [release-specific setup notes](./PowerShell%20Deployment%20-%20Latest%20Release%20Setup%20Guide.md) and confirm that they apply to the version you are installing.

## Next steps

For HTTP or HTTPS deployments, configure IIS by following the [IIS Configuration Guide](./PowerShell%20Deployment%20-%20IIS%20Configuration%20Guide.md). IIS is not required for SMB-only deployments.

BranchCache (P2P) is optional and requires HTTP or HTTPS. Follow these guides **in order**:
 1. [PowerShell Deployment - IIS Configuration Guide](./PowerShell%20Deployment%20-%20IIS%20Configuration%20Guide.md)
 2. [PowerShell Deployment - BranchCache Installation Guide](./PowerShell%20Deployment%20-%20BranchCache%20Installation%20Guide.md)