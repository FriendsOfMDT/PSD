# Toolkit Reference

This guide introduces common PSD scripts, modules, and logging conventions. It is intended for administrators and developers who need to understand or customize a deployment.

## Debugging

Set `PSDDebug=YES` in `Bootstrap.ini` to enable PSD debug logging. The `-Debug` parameter to `PSDStart.ps1` is also available for interactive troubleshooting in WinPE or Windows.

## Logging with `Write-PSDLog`

Use `Write-PSDLog` for messages from PSD scripts and modules:

```powershell
Write-PSDLog -Message "$($MyInvocation.MyCommand.Name): <message or output>"
```

PSD adds the message and calling component to its log. Example:

```text
<![LOG[Get-PSDLocalDataPath: Return the cached local data path if possible]LOG]!><time="20:31:39.462+000" date="03-26-2019" component="PSDUtility.psm1:27" context="" type="1" thread="" file="">
```

## Main scripts

| Script | Purpose |
| --- | --- |
| `PSDApplications.ps1` | Installs applications selected for the task sequence. |
| `PSDApplyOS.ps1` | Applies the operating-system image. |
| `PSDConfigure.ps1` | Applies operating-system configuration settings. |
| `PSDDrivers.ps1` | Applies driver packages to the target computer. |
| `PSDGather.ps1` | Gathers deployment properties for the task sequence. |
| `PSDPartition.ps1` | Prepares the target disk for deployment. Review the task sequence and disk layout before changing its behavior. |
| `PSDStart.ps1` | Starts the PSD deployment workflow and task sequence. |
| `PSDSetVariable.ps1` | Sets task-sequence variables. |
| `PSDValidate.ps1` | Checks deployment requirements. |
| `PSDWindowsUpdate.ps1` | Runs the Windows Update task-sequence action. |

Other scripts support tasks such as updating boot images, copying logs, and managing deployment roles. See the `Scripts` folder for the files included in this repository.

## PowerShell modules

| Module | Purpose |
| --- | --- |
| `PSDGather.psm1` | Reads environment and configuration data, including rules from `Bootstrap.ini` and `CustomSettings.ini`. |
| `PSDUtility.psm1` | Provides common functions used by PSD scripts. |
| `PSDDeploymentShare.psm1` | Connects to deployment shares and retrieves content over SMB or HTTP/HTTPS. |
| `PSDWizard.psm1` | Supports the legacy PSD Wizard. |
| `PSDWizardNew.psm1` | Implements the newer PSD Wizard. |

## Wizard files

The wizard uses XAML layouts, XML definitions, language data, and theme files. See the [PSD Wizard Guide](./PowerShell%20Deployment%20-%20PSD%20Wizard%20Guide.md) before changing these files.

## MDT integration

PSD continues to use MDT components such as `ZTIGather.xml`, `ZTIConfigure.xml`, and task-sequence utilities. Do not remove MDT files from a deployment share unless you have checked their use and tested the resulting boot image and task sequence.
