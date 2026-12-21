
# Beginner's Guide to Installing ADK and MDT

This guide walks you through installing the Windows Assessment and Deployment Kit (ADK), its Windows PE add-on, and Microsoft Deployment Toolkit (MDT). You do not need prior deployment experience to follow along.

## Prerequisites

- A Windows Server that meets the tested configurations listed in the [PSD Installation Guide](./PowerShell%20Deployment%20-%20Installation%20Guide.md).
- Administrative privileges on the server.
- Internet connection for downloading the necessary files.

## Step 1: Download and Install Windows ADK

1. **Download Windows ADK:**
   - Go to the Microsoft ADK download page here: [Download and install the Windows ADK](https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install)
   - Choose an ADK version compatible with the MDT and PSD versions you plan to use. Do not assume the newest ADK is compatible; see the [PSD Installation Guide](./PowerShell%20Deployment%20-%20Installation%20Guide.md) for the documented test baseline.
   > HINT: Look for a link like: _Download the Windows ADK \<version\> (\<Date\>)_

2. **Run the ADK Installer:**
   - Launch the downloaded `adksetup.exe`.
   - Choose the installation path and click **Next**.
   - Select the features required for your deployment:
     - **Deployment Tools**
     - **User State Migration Tool (USMT)**, if you will migrate user state
   - Click **Install** and wait for the installation to complete.

## Step 2: Download and Install WinPE Add-on

1. **Download WinPE Add-on:**
   - Go to the WinPE Add-on download page here: [Download and install the Windows ADK](https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install)
   - Download the WinPE add-on installer.
   - Use the WinPE add-on that matches the ADK version you installed.
   > HINT: Look for a link like: _Download the Windows PE add-on for the Windows ADK \<version\> (\<Date\>)_

2. **Run the WinPE Add-on Installer:**
   - Launch the downloaded `adkwinpesetup.exe`.
   - Choose the installation path and click **Next**.
   - Click **Install** and wait for the installation to complete.

## Step 3: Install Microsoft Deployment Toolkit (MDT)

1. **Obtain MDT:**
   - MDT 8456 has been removed from the Microsoft Download Center. Use an organization-approved copy and verify its integrity.
   - Avoid untrusted third-party download sites.

2. **Run the MDT Installer:**
   - Launch the downloaded `MDT_x64.msi`.
   - Follow the on-screen instructions to complete the installation.

## Step 4: Configure MDT

Do not configure a deployment share in the Deployment Workbench yet. Install PSD first; the PSD installer creates a new share or extends an existing MDT share.

> **Note:** MDT 8456 is no longer supported by Microsoft. PSD supports Windows 11 deployment workflows, but this does not restore Microsoft's support for MDT or guarantee compatibility with every current Windows or ADK release. Use the tested configurations in the PSD Installation Guide and validate your environment before production use.

Before installing PSD:

- Obtain the network and storage drivers required by your target computers and WinPE.
- Obtain installation media for the Windows version you plan to deploy. For example, [download a Windows 11 disk image](https://www.microsoft.com/en-us/software-download/windows11).
- Obtain the installers or source files for the applications you plan to deploy.

## Links

- https://www.deploymentresearch.com/building-a-windows-11-24h2-reference-image-using-microsoft-deployment-toolkit-mdt/

## Conclusion

You have installed the ADK, WinPE add-on, and MDT. Continue with the [PSD Installation Guide](./PowerShell%20Deployment%20-%20Installation%20Guide.md) to create or extend a deployment share.

