# Zero-Touch Deployment with PSD

Zero-touch deployment runs a task sequence without requiring a technician to answer wizard prompts. Start by completing the [PSD Installation Guide](./PowerShell%20Deployment%20-%20Installation%20Guide.md) and confirming that an interactive deployment works.

## Configure CustomSettings.ini

Set the wizard skip properties required by your workflow. For example:

```ini
SkipBDDWelcome=YES
SkipPSDWelcome=YES
SkipPSDWizardSplashScreen=YES
SkipDeployReadiness=YES
SkipReadinessCheck=YES
SkipTaskSequence=YES
SkipDiskSelection=YES
SkipDomainMembership=YES
SkipComputerName=YES
SkipRoleSelection=YES
SkipIntuneGroup=YES
SkipAdminPassword=YES
SkipLocaleSelection=YES
SkipTimeZone=YES
SkipApplications=YES
SkipSummary=YES
```

These settings suppress wizard screens; they do not supply the values those screens would collect. Define the values required by your task sequence in `CustomSettings.ini`, such as:

- `TaskSequenceID`
- `OSDComputerName`
- `JoinDomain` or `JoinWorkgroup`
- `DomainAdmin` and `DomainAdminPassword` if joining a domain
- `AdminPassword` if setting a local administrator password
- `UILanguage`, `UserLocale`, `KeyboardLocale`, and `TimeZoneName` if your deployment requires specific locale settings

Set only the skip properties that match your deployment. For example, do not skip disk selection unless the task sequence can safely identify the target disk. The splash-screen setting hides the splash screen; wizard-page skip properties control the pages themselves.

## Test before production

Test in a disposable virtual machine or lab environment. Confirm that the intended task sequence, computer name, disk, domain or workgroup, applications, locale, and time zone are selected without prompts.

> **Warning:** `diskpart clean` removes partition information and makes existing data inaccessible. Do not run it on a machine or disk containing data you need. Use a disposable test disk or VM and verify the target disk before cleaning it.

## Troubleshooting

If a prompt still appears, check the relevant `Skip*` property and whether the value is defined in `CustomSettings.ini`. Review the [PSD Wizard Guide](./PowerShell%20Deployment%20-%20PSD%20Wizard%20Guide.md), [Operations Guide](./PowerShell%20Deployment%20-%20Operations%20Guide.md), and the [release-specific setup notes](./PowerShell%20Deployment%20-%20Latest%20Release%20Setup%20Guide.md).
