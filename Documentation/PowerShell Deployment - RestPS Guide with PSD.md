# RestPS Guide with PSD

This guide describes a basic RestPS setup alongside PSD. RestPS is a separate PowerShell project; check its [current documentation](https://github.com/jpsider/RestPS) for supported versions and configuration.

> **Security warning:** RestPS routes can execute PowerShell commands on the server. Do not expose a test listener or default routes to untrusted networks. Restrict access, configure authentication and TLS, and review every route before using RestPS in production.

## Requirements

- Administrative access to the server where you install RestPS.
- A certificate if you configure the listener to use HTTPS.
- NSSM if you install the listener as a Windows service.

PSD includes `Tools\New-PSDRestPS.ps1`, a helper intended to install RestPS as a service. **Do not rely on this helper to configure authentication:** its current `-SecretKey` parameter is declared but is not used to write the RestPS authentication file. Review and test the script, or configure the service using the current RestPS documentation, before using it outside a lab.

## Manual test setup

The following starts a listener in the current PowerShell session. It is a local test example, not a production-ready service configuration.

Install RestPS and create its default workspace:

```powershell
Install-Module -Name RestPS
Invoke-DeployRestPS -LocalDir 'C:\RestPS'
```

Start the listener:

```powershell
$RestPSParams = @{
    RoutesFilePath = 'C:\RestPS\endpoints\RestPSRoutes.json'
    Port = 8080
}

Start-RestPSListener @RestPSParams
```

The listener remains available only while this PowerShell session is running. Do not expose the port to other systems until you have configured and tested authentication, TLS, and firewall restrictions.

## Test an example route

The default `RestPSRoutes.json` may include an example route similar to this:

```json
{
  "RequestType": "GET",
  "RequestURL": "/proc",
  "RequestCommand": "Get-Process -ProcessName PowerShell -ErrorAction SilentlyContinue | Select-Object -Property ProcessName,Id -ErrorAction SilentlyContinue"
}
```

From the same server, request that route:

```powershell
Invoke-RestMethod -Uri 'http://localhost:8080/proc' -Method Get
```

The URL path must match `RequestURL`, and the port must match the listener's `Port` setting. A route runs its configured `RequestCommand` on the server, so remove sample routes you do not need and never expose an unreviewed route.

Some routes accept query-string parameters. For example, a route that accepts `name` and `MainWindowTitle` can be called like this:

```powershell
Invoke-RestMethod -Uri 'http://localhost:8080/process?name=PowerShell&MainWindowTitle=RestPS' -Method Get
```

The parameters and response depend on the route's script. Review that script before adding it to a deployment service.

## Security checklist

- Use HTTPS with a trusted certificate for remote access.
- Configure and verify authentication before allowing network access.
- Limit firewall access to trusted clients and required ports.
- Remove default or sample routes that are not needed.
- Run the service with a dedicated account that has only the required permissions.
- Protect RestPS logs and configuration files; do not store real secrets in source control.
