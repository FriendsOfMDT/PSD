# PSD vs. MDT

PowerShell Deployment (PSD) is an extension for Microsoft Deployment Toolkit (MDT), not a drop-in replacement for every MDT feature. PSD keeps using MDT components such as Deployment Workbench, while adding PowerShell-based scripts and deployment workflows.

## Key differences

| Area | PSD | Standard MDT |
| --- | --- | --- |
| Deployment scripts | PowerShell scripts replace the corresponding MDT scripts in a PSD-enabled share. | Uses MDT's standard scripts, including VBScript-based workflow components. |
| Content access | Can access deployment content over SMB, HTTP, or HTTPS. | Typically accesses network content through UNC paths over SMB. |
| Task sequences | Use PSD task-sequence templates. Standard MDT task sequences do not work from a share after it has been extended with PSD. | Use standard MDT task-sequence templates. |
| Management | Continues to use MDT Deployment Workbench to manage deployment content. | Uses MDT Deployment Workbench. |
| Driver delivery | Supports driver packages in ZIP or WIM format for web-based delivery. | Commonly manages drivers through MDT's Out-of-Box Drivers. |
| Peer-to-peer delivery | Optional BranchCache support is available with the 2Pint OSD Toolkit. | BranchCache support depends on the MDT deployment configuration. |

## What this means for an existing MDT environment

The PSD installer replaces scripts in a share that it extends. Standard MDT task sequences in that share will no longer work. For a safer migration, create a separate PSD share and copy or re-import the resources you need.

PSD does not implement every MDT feature. Check the relevant guide and test the features your organization depends on before deploying to production. The contents of this repository do not imply a Microsoft support commitment for MDT or PSD.

## Related guides

- [PSD Installation Guide](./PowerShell%20Deployment%20-%20Installation%20Guide.md)
- [Operations Guide](./PowerShell%20Deployment%20-%20Operations%20Guide.md)
- [BranchCache Installation Guide](./PowerShell%20Deployment%20-%20BranchCache%20Installation%20Guide.md)
