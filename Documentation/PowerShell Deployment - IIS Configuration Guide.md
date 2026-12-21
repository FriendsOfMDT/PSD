# IIS Configuration Guide

## Introduction

To deploy operating systems over HTTP or HTTPS, configure IIS as described in this guide. It also covers server-side log uploads using BITS, supported in PSD 0.2.2.8 and later.

> **Note:** Your security requirements may require additional settings or restrictions.

## Operating System Requirements for imaging via HTTP/HTTPS

The documented IIS test baseline includes these Windows Server versions:

     - Windows Server 2016
     - Windows Server 2019
     - Windows Server 2022

## Install IIS and configure WebDAV

To install IIS and configure WebDAV for OS deployment, run two scripts with a server reboot between them.

To run the IIS Setup, run the first script (New-PSDWebInstance.ps1) without any parameters, and after completion, reboot the server. The New-PSDWebInstance.ps1 script is found in the Tools folder of PSD.

```powershell
.\New-PSDWebInstance.ps1
```

> **Warning:** `New-PSDWebInstance.ps1` is documented for a clean Windows Server installation. Do not run it on a server with an existing IIS configuration without first reviewing the script and backing up the server.

Then, to run the configuration, you run the second script (Set-PSDWebInstance.ps1), specifying your deployment folder, and the name of the virtual directory to create. The Set-PSDWebInstance.ps1 script is also located in the Tools folder of PSD. Sample syntax:

```powershell
.\Set-PSDWebInstance.ps1 -psDeploymentFolder "E:\PSDProduction" -psVirtualDirectory "PSDProduction"
```

## HTTPS and Certificates

To enable HTTPS, install a suitable web-server certificate and make sure WinPE trusts its issuing root CA. Export the root CA certificate to `PSDResources\Certificates`; PSD adds certificates from this folder to WinPE when you update the deployment share.

For lab environments, PSD provides two certificate scripts. `New-PSDRootCACert.ps1` creates a local root CA and exports its certificate to `PSDResources\Certificates`. `New-PSDServerCert.ps1` creates a server certificate and binds it to IIS's _Default Web Site_.

**Note:** These two scripts have replaced the `New-PSDSelfSignedCert.ps1` script available in the original release of PSD.

Sample syntax for New-PSDRootCACert.ps1 script:

```powershell
.\New-PSDRootCACert.ps1 -RootCAName PSDRootCA -ValidityPeriod 20 -psDeploymentFolder "E:\PSDProduction"
```

Sample syntax for the New-PSDServerCert.ps1 script:

```powershell
.\New-PSDServerCert.ps1 -DNSName mdt01.corp.viamonstra.com -FriendlyName mdt01.corp.viamonstra.com -ValidityPeriod 5 -RootCACertFriendlyName PSDRootCA
```

## Server Side logging via BITS Upload

To enable server-side log uploads using BITS, configure IIS to accept the uploads. Run `Set-PSDLogInstance.ps1` to create the log folder and virtual directory. Example:

```powershell
.\Set-PSDLogInstance.ps1 -psLogFolder "E:\PSDProductionLogs" -psVirtualDirectory "PSDProductionLogs"
```

Add the following settings to `CustomSettings.ini`. Create the specified account locally on the server or in Active Directory, as appropriate. Use a dedicated account with only the permissions needed to write to the log folder. These values are examples; do not commit real passwords to source control.

```ini
LogUserDomain=ServernameOrDomain
LogUserID=AccountName
LogUserPassword=Password
SLShare=https://mdt01.corp.viamonstra.com/PSDProductionLogs
```

## Firewall Ports

Allow only the firewall ports required by your configuration:

* TCP port 80 if you use HTTP.
* TCP port 443 if you use HTTPS.
* The port or ports configured for MDT Event Monitoring, if you enable it (optional and disabled by default).

## IIS Setup Reference

This section lists the IIS components installed by the setup script and summarizes the changes made by the configuration script.

> The following IIS components are required for PSD imaging over HTTP/HTTPS. They are available through the Windows Server Web Server (IIS) role.

* **IIS Components**
  * Common HTTP Features

    * Default Document
    * Directory Browsing
    * HTTP Errors
    * Static Content
    * HTTP Redirection
    * WebDav Publishing

  * Health and Diagnostics

    * HTTP Logging
    * Custom Logging
    * Logging Tools
    * Request Monitor
    * Tracing

  * Performance

    * Static Content Compression

  * Security

    * Request Filtering
    * Basic Authentication
    * Digest Authentication
    * URL Authorization
    * Windows Authentication

  * Management Tools
    * IIS Management Compatibility
    * IIS 6 Management Compatibility
      * IIS 6 Metabase Compatibility

> PSD requires several IIS settings, mainly for WebDAV. The configuration script applies these settings automatically. In summary:

* **Configure IIS**
  * Create New Virtual Directory
  * Enable Directory Browsing
  * Disable Anonymous Authentication
  * Enable Windows Authentication
  * Create and add new MIME type

> The configuration script also applies the following WebDAV settings:

* **Configure WebDAV**
  * Enable WebDAV
  * Create new WebDav Authoring Rule
  * Modify WebDAV Settings
    * Allow File Extension Filtering
    * Allow Hidden Segment Filtering
    * Allow Verb Filtering
  * Modify Default MIME type

## Next steps

To enable optional BranchCache (P2P) support, continue to the [BranchCache Installation Guide](./PowerShell%20Deployment%20-%20BranchCache%20Installation%20Guide.md).