# Security Guide

This guide covers security considerations for a PSD deployment environment. It is not a substitute for your organization's security standards or a full security assessment.

## Protect credentials and configuration

`Bootstrap.ini`, `CustomSettings.ini`, boot media, and deployment logs may contain credentials or other sensitive configuration. Restrict access to these files and to any generated ISO or USB media. Do not commit real passwords, tokens, or private keys to source control.

Use dedicated accounts with the minimum permissions required:

- Give deployment accounts read access to deployment content.
- Give a separate log-upload account only the write access it needs on the log destination.
- Use a delegated domain-join account with permissions limited to the required organizational units. Do not use a Domain Admin account for routine deployments.
- Use an administrator account only when installing or configuring PSD on the server.

Treat credentials placed in configuration files as exposed to systems and users who can read those files. Password masking in a wizard or log does not protect a credential stored in a file or transmitted over an unencrypted connection.

## Protect network traffic

- Prefer HTTPS for deployment content and log uploads. Use a certificate trusted by the WinPE environment and protect its private key.
- HTTP does not encrypt traffic. Use it only when the network and data are appropriately protected.
- If using SMB, follow your organization's SMB security requirements and restrict access to the deployment share.

## Restrict network access

Open only the ports required by the deployment design:

- TCP 80 when using HTTP.
- TCP 443 when using HTTPS.
- The port or ports configured for MDT Event Monitoring, only if you enable it.

Keep deployment servers, IIS, MDT, and any optional services patched according to your organization's support and maintenance policies. Test configuration changes in a non-production environment before deploying them broadly.

For IIS, certificate, and log-upload setup, see the [IIS Configuration Guide](./PowerShell%20Deployment%20-%20IIS%20Configuration%20Guide.md).
