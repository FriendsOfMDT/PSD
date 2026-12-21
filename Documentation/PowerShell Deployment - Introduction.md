# Introduction to PowerShell Deployment (PSD)

## PSD Background

PSD extends MDT with PowerShell-based deployment scripts and support for accessing deployment content over HTTP or HTTPS. When configured with the 2Pint OSD Toolkit, PSD can also support BranchCache peer-to-peer content delivery.

## PSD Workflow Changes

Standard MDT uses VBScript to start task sequences and run many deployment actions. It normally accesses network content through UNC paths over SMB.

When a deployment share is extended with PSD, PSD scripts replace the corresponding MDT scripts. PSD uses PowerShell and a mapped PowerShell drive to access the deployment share. PSD can access content over SMB, HTTP, or HTTPS, depending on how the share is configured. PSD task sequences use PSD-specific templates; standard MDT task sequences do not work from a share after it has been extended with PSD.

Driver handling is also different. For web-based deployments, PSD uses driver packages in WIM or ZIP format. You can create packages from drivers already imported into Deployment Workbench or provide your own packages. See the [Operations Guide](./PowerShell%20Deployment%20-%20Operations%20Guide.md) for details.

> **Fun fact:** MDT task sequences have roots in the OSD Feature Pack for SMS 2003. PSD modernizes parts of that workflow with PowerShell.

## The Team

The team behind PSD is:

* Mikael Nystrom (@mikael_nystrom)
* Johan Arwidmark (@jarwidmark)
* Michael Niehaus (@mniehaus)
* Steve Campbell (@SoupAtWork)
* Jordan Benzing (@JordanTheItGuy)
* Andreas Hammarskjold (@AndHammarskjold)
* Richard "Dick" Tracy (@PowerShellCrack)
* George Simos (@GSimos)
* Elias Markelius (@emarkelis)