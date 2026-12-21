# New PSD Wizard Guide

The PSD Wizard provides an MDT-style deployment interface with additional themes and configurable pages.

## About the wizard

The new wizard uses XAML and Windows Presentation Foundation (WPF), rather than the older HTML Application (HTA) format. See Microsoft's [XAML overview](https://learn.microsoft.com/en-us/windows/uwp/xaml-platform/xaml-overview).

## Themes

This new wizard includes two primary themes, both reminiscent of the MDT interface. Themes can be changed via the CustomSettings.ini.

- Native --> Original theme for PSD (Set _PSDWizard=**Native**_ or leave blank)
![nativeui](.images/nativeui.png)

- Classic --> Default theme. Looks and feels like MDT original menu (Set _PSDWizard=**PSDWizardNew**_ and _PSDWizardTheme=**Classic**_)
![psdwizardnewclassic](.images/psdwizardnew_classic.png)

- Dark --> Looks and feels like MDT original menu but dark theme (Set _PSDWizard=**PSDWizardNew**_ and _PSDWizardTheme=**Dark**_)
![psdwizardnewdark](.images/psdwizardnew_dark.png)

> Additional themes are available from the [PSDWizardNew custom themes repository](https://github.com/PowerShellCrack/PSDWizardNew_CustomThemes).

## The underlying structure

The wizard is modular and provides controls similar to the original MDT wizard. XML definition files configure its pages and themes, while XAML files define the user interface.

```txt
DeploymentShare
    |-Tools
        |-Modules
            |-PSDWizardNew
                |--PSDWizardNew.psm1
    |-Scripts
        |--PSDListOfLanguages.xml
        |--PSDListOfTimeZoneIndex.xml
        |-PSDWizardNew
            |--PSDWizard.Helper.ps1
            |--PSDWizard_Definitions_<Language>.xml
            |-Resources
                |--<buttons, icons, colors, and other UI resources> in XAML format
            |-Themes
                |--Classic_Theme_Definitions_<Language>.xml
                |--Dark_Theme_Definitions_<Language>.xml
                |-Classic
                    |--Classic-<paneid>-<Language>.xaml
                |-Dark
                    |--Dark-<paneid>-<Language>.xaml

```

> **Note:** The wizard files in this repository are for **en-US**. Other languages are not documented as supported here.

## File explanations

- **PSDWizardNew.psm1**: Loads and displays the wizard. It reads skip, language, and theme settings from `CustomSettings.ini` and uses the wizard definition and theme files to build the pages.
- **PSDWizard.xaml.Initialize.ps1**: A separate script that can provide additional functions during the wizard process.
- **PSDListOfLanguages.xml**: Used in the UI to display the locale dropdown.
- **PSDListOfTimeZoneIndex.xml**: Used in the UI to display the time zone dropdown.
- **Resource XAML files**: These define shared UI elements such as buttons, icons, and other visual components.
- **\<Theme\>_Theme_Definitions_\<Language\>.xml**: Contains a list of pages (_aka Panes_) each theme can use and their IDs.
- **Theme page XAML files**: These define each page for each theme. For example, `PSDWizard_Applications_en-US.xaml` defines the applications page in English.

## Supported variable in `Bootstrap.ini`

- **SkipBDDWelcome**: Set to `YES` to skip the BDD Welcome screen.
- **PSDDebug**: Set to `YES` to enable PSD and wizard debug output.

## Supported variables in `CustomSettings.ini`

- **OSDComputerName**: Even though this is a standard MDT variable, the PSD wizard supports some dynamic values:
  - **_%SERIALNUMBER%_**: Replaced with the device's serial number.
  - **_%SERIAL%_**: Replaced with the device's serial number.
  - **_%SERIAL:\<NUM\>%_**: Replaced with the last _NUM_ characters of the serial number (for example, `%SERIAL:7%`).
  - **_%\<NUM\>:SERIAL%_**: Replaced with the first _NUM_ characters of the serial number (for example, `%7:SERIAL%`).
  - **_%RAND:\<NUM\>%_**: Replaced with _NUM_ random alphanumeric characters (for example, `%RAND:7%`).

### Skip properties

- **SkipTaskSequence**: Set to `YES` to skip the task-sequence selection page.
- **SkipDiskSelection**: Set to `YES` to skip the target-disk page.
- **SkipDomainMembership**: Set to `YES` to skip the domain or workgroup section.
- **SkipComputerName**: Set to `YES` to skip the computer-name section.
- **SkipRoleSelection**: Set to `YES` to skip the device-role page.
- **SkipIntuneGroup**: Set to `YES` to skip the Intune-group page.
- **SkipAdminPassword**: Set to `YES` to skip the local administrator password page.
- **SkipLocaleSelection**: Set to `YES` to skip the language and locale page.
- **SkipTimeZone**: Set to `YES` to skip the time-zone page.
- **SkipApplications**: Set to `YES` to skip the application page.
- **SkipSummary**: Set to `YES` to skip the final summary page.
- **DeploymentType**: This wizard documents support for `NEWDEPLOYMENT`.

### PSD Wizard properties

- **PSDWizard**: Native or PSDWizardNew. Native is the original wizard (not new).
- **PSDWizardTheme**: Set to `Classic` or `Dark`. See the theme section for examples or the [custom themes repository](https://github.com/PowerShellCrack/PSDWizardNew_CustomThemes).
- **PSDWizardLogo**: Adds a logo to the top left corner of the wizard and the Welcome page (e.g., PSDWizardLogo=%SCRIPTROOT%\powershell.png).
- **SkipPSDWelcome**: Set to `YES` to skip the PSD Wizard welcome page.
- **SkipDeployReadiness**: Set to `YES` to skip the deployment-readiness page.
- **SkipReadinessCheck**: Set to `YES` to skip running configured readiness checks. The page itself is controlled separately by `SkipDeployReadiness`.
- **SkipPSDWizardSplashScreen**: Set to `YES` to hide the splash screen before the wizard. This does not skip the wizard pages; use the relevant `Skip*` settings for those.
- **PSDReadinessAllowBypass**: Set to `YES` to allow the wizard to continue when a readiness check returns `False`.
- **PSDReadinessScript**: Path to the readiness script under `%DEPLOYROOT%\PSDResources\Readiness`.
- **PSDReadinessCheck001** through **PSDReadinessCheck004**: Names of the functions to invoke from the readiness script.
- **PSDWizardCustomPaneAllowBypass**: Set to `YES` to allow users to continue past a custom page when its script is missing. By default, the Next button is disabled.
- **PSDWizardCollapseTSList**: Set to `YES` to collapse the task-sequence folder list. The folders are expanded by default.

### Other properties

- **DomainOUs**: List. If more than one value is provided, the wizard displays a drop-down list. Start with `DomainOUs001` and use each OU's distinguished name.

EXAMPLE:
```ini
DomainOUs001=OU=Workstations,OU=MYOU,DC=MYDOMAIN,DC=LOCAL
DomainOUs002=OU=Servers,OU=MYOU,DC=MYDOMAIN,DC=LOCAL
```

> **Note:** If `MachineObjectOU` matches an entry in `DomainOUs`, the wizard preselects that entry and still allows the user to choose another.

- **PSDReadinessCheck**: List of readiness functions. See [Readiness Additional Requirements](#readiness-additional-requirements) for details.
![screenshot9](.images/image9.png)

## Readiness Additional requirements

The Deployment Readiness page can run a script to check whether a device is ready to deploy. Each check must:

- Be defined as a PowerShell function.
- Return an object with these two properties:
  - **Message**: 'Message to display' (keep the message short for UI display; recommended 60 characters or less).
  - **Ready**: True|False.

You can define multiple functions, but the wizard can invoke up to four checks on the Deployment Readiness page.

An example of a readiness function could look like:

```powershell
Function Test-IsUEFI{
    # Create an object with two properties.
    $Obj = "" | Select Ready,Message
    Try{
        $Null = Get-SecureBootUEFI -Name SetupMode -ErrorAction Stop
        $Obj.Message = "Running in UEFI Mode"
        $Obj.Ready = $True
    }Catch{
        $Obj.Message = "Not in UEFI Mode"
        $Obj.Ready = $False
    }
    Return $Obj
}
```

The output would look like this:
![screenshot9](.images/image10.png)

## Keyboard shortcuts

- **Escape:** Sends the menu behind other windows.
- **Spacebar:** Closes the PSD Welcome Wizard, if it is enabled.
- **Tab:** Moves forward through the menu.
- **Shift+Tab:** Moves backward through the menu.
- **F5:** Refreshes the task-sequence list.
- **F9:** Minimizes the wizard.
- **F11:** Opens the PSD Wizard debug window (still under testing).
> **Warning:** Closing the wizard window also closes the PSD Wizard.
- **Arrow keys:** Move the prestart menu. Its default position is on the right.

# Custom Pages

You can add or remove pages in the PSD Wizard. This requires manual changes and familiarity with XAML.

> **Note:** See the [custom pages guide and samples](https://github.com/PowerShellCrack/PSDWizardNew_CustomPages).

## Prestart menu

`PSDStartLoader` provides a graphical prestart menu instead of the command-line prestart menu. Configure it in `Bootstrap.ini`.

- **PSDPrestartMode**: `Native`, `PrestartMenu`, or `FullScreen`. The prestart menu runs during boot and provides tools such as disk information, disk wipe, and static IP configuration. It can also detect DaRT and CMTrace in WinPE and display buttons for them.

> **Important:** `FullScreen` is experimental. It replaces the BGInfo background with a UI backdrop and also displays the prestart menu. `Native` uses the command-line prestart experience.

While the menu is open, use the arrow keys to move it. By default, it appears on the right side of the screen. Set `PSDPrestartPosition` to `VerticalLeft`, `VerticalRight`, `HorizontalTop`, or `HorizontalBottom` to choose another initial position.

![menuonly](.images/prestartmenuloader_menuonly.png)

### Hidden Features

- **CMTrace support:** If CMTrace is in the WinPE `System32` folder, the menu adds a button to open PSD logs in CMTrace.
- **DaRT support:** If DaRT is included in WinPE, the menu adds a button to launch it.

## Wizard changelog

See the [PSD Wizard changelog](../Scripts/PSDWizardNew/CHANGELOG.md).

## Version-specific notes

- Application-selection behavior has changed between PSD releases. Check the current changelog before using historical workarounds such as adding a dummy application to `CustomSettings.ini`.
