# Change log for PSDWizardNew

## 3.0.1 - Nov 23, 2026

### Fixed

- The Summary page listed every value in the task sequence environment (skip flags, the numbered `DomainOUs` and `IntuneGroup` lists the dropdowns are built from, device information, `PSDDebug`, settings from `CustomSettings.ini`), not what the user selected. It now lists the values of the wizard's own fields on the pages that are shown (a skipped page and the read-only Readiness page are left out) and the chosen applications, with passwords masked. One function, `Get-PSDWizardSummaryRow`, builds it for both places that fill the list. The debug console still shows everything.
- Changes in the wizard's text fields (for example the computer name) did not reach the wizard's settings or `TSEnv:` as they were typed. The handler that does this looked the controls up with `Get-Member` on the window, which does not list named controls, so it was never attached; it now uses the wizard's control list and skips values that did not change. The debug console's Wizard snapshot column now follows what is typed.
- The debug console only refreshed when a tab was selected or Refresh was pressed. **Auto refresh** (on by default, every 2 seconds) keeps the open tab current as the user makes selections; a grid or log is only redrawn when it changed, so a selection or reading position is kept.
- Upgrades now overwrite `PSDWizardNew.psm1` explicitly, so the wizard module is current after upgrading and regenerating boot media.
- Application page **Select All** and **Select None** now update visible selections and exported `Applications###` values, while retaining mandatory applications.
- Local `AdminPassword` values supplied by CustomSettings or TSEnv are now mirrored into the local administrator confirmation box, matching existing domain-password behavior.
- Org Unit, Intune Group and Device Role dropdowns were empty in WinPE. The task sequence environment returns property names in upper case (`DOMAINOUS001`) and `FindName` is case sensitive, so the `TSEnvList_*` controls were never found. Controls are now found ignoring case, on first display and after every Task Sequence selection.
- Settings of one Task Sequence carried over to the next. Properties applied before the wizard opened (for example by a `DefaultGateway` rule that maps to a Task Sequence section) were never cleared, so mandatory applications, lists and skip properties stayed behind (for example Windows 11 mandatory apps on a server). The settings of every Task Sequence section are now cleared when the selection changes, and only the cleared values the selected section does not set are restored from `[Default]` (processed by PSDGather, so first value wins and lists are not added twice).
- Reprocessing a Task Sequence silently did nothing when PSDGather was imported into the caller's scope, while the old lists were still cleared. The rules are now run through the loaded PSDGather module, and nothing is cleared when they cannot be run.
- Domain join password confirmation is prefilled when `DomainAdminPassword` comes from the task sequence environment, so the wizard no longer asks to confirm a password that CustomSettings already supplied.
- Org Unit page no longer fails when a theme has no Org Unit dropdown, and a missing list is no longer counted as one empty value.
- Dark theme: a selected Task Sequence was blue on blue. The tree text is now light (folders blue) and the selected item is white on a dark blue highlight.
- Dark theme: the Roles and Features list showed blank rows. The check boxes kept their data in `Tag`, which the Dark check box style uses as its high contrast flag, so they had no template and drew nothing; the data moved to `DataContext`. The Dark check box now also shows a partly selected state (a short bar).
- The language and time zone dropdowns only showed the built-in sample lists (10 languages, 12 time zones) in WinPE. `PSDListOfLanguages.xml` and `PSDListOfTimeZoneIndex.xml` are in the deployment share's `Scripts` folder, but the wizard looked in `Scripts\PSDWizardNew`. The folder is now found from the resource folder, its parent, `ScriptRoot` or the share's `Scripts` folder, and a missing index is logged as a warning.

### Added

- Debug console, available with `PSDDebug=YES` (set it in `Bootstrap.ini`), `-Debug` or `-DevelopmentMode`. The Debug Console button (`_wizDebugConsole` in the theme template, Classic and Dark) opens a window with tabs for:
  - the live `TSEnv:` variables next to the wizard's snapshot of them, flagging changed, new, removed and differing values (passwords are masked),
  - the lists the wizard built next to what `TSEnvList:` returns,
  - the wizard state (Task Sequence, applied keys, visible pages),
  - the log files of the PSD log folder (`PSDStart.log`, `PSDWizardNew.log`, ...), picked by file name and shown in full with a filter,
  - a console that runs commands in the wizard's own session, with `$SyncHash` and `$Window` available.
  The tabs refresh after every Task Sequence selection. **Export logs...** copies all the deployment logs (the PSD log folder with the PSD, wizard and transcript logs, the task sequence logs, DISM, Panther and the Windows temp logs, from every fixed drive) and a debug snapshot to a network share (`\\server\share[\folder]`, with an optional user name and password) or a local folder, into a new `<computer name>_<date>_<time>` folder. Each source gets its own sub folder, and an `ExportManifest.txt` lists what was copied and what could not be read. The logs are on the WinPE RAM drive and are lost on restart, so they need to go to a share to be read. The files are staged locally first and the copy is checked, so an export that loses files fails instead of reporting success. The share is connected for the copy only and then disconnected, and is used by its UNC path (a PowerShell drive path was translated wrongly on WinPE, which produced empty folders). The path and user name are remembered for the next export, the password is not.
- Busy overlay with a spinning ring while a Task Sequence selection is processed. The ring is drawn by a small window on its own thread so it keeps turning while the wizard is busy; the overlay falls back to a static ring if that window cannot start.
- Keep the last wizard log entries in memory for the debug console.
- Roles and Features page rebuilt on the native MDT `ServerManager.xml` (the format the Deployment Workbench and `ZTIOSRole.wsf` use), replacing the separate `Windows11Roles.xml` (removed):
  - The page is a tree of check boxes (`_rolesFeatureTree`, Classic and Dark). Selecting a role selects everything below it, and any of those can then be cleared; a role with only some of its services shows as partly selected. A role is only written to the selection when all of it is checked: a role service brings the role it needs, and a role on its own would bring its default services back.
  - `Get-PSDWizardRoleContext` works out what the Task Sequence installs, because Windows 11 and Windows Server share build numbers. It reads the operating system in `OperatingSystems.xml`: `Flags` (`Server*`), the name and image name for server or client, the image name for Server Core (`CORE`, `Desktop Experience`, or plain official Server 2016+ media names, which are Core) and `Build` for the version. The Task Sequence template (`PSDServer.xml` or `PSDClient.xml`) is used when the operating system is not in `OperatingSystems.xml`. An `OSRoleIndex` (TSEnv or the Task Sequence's Install Roles and Features step) picks the catalog directly, as in MDT.
  - `Select-PSDWizardRoleCatalog` picks the `<Roles>` entry by `Server`, `Core` and the new `MinBuild` / `MaxBuild` attributes. A build newer than every entry (Windows 11 26H2, Windows Server 2028) uses the newest catalog of its kind.
  - What the Task Sequence installs anyway (`OSRoles`, `OSRoleServices`, `OSFeatures`, or its Install Roles and Features step) shows checked and locked.
  - Earlier selections the catalog does not have (for instance from another Task Sequence's operating system) are dropped when the page is loaded.

### Changed

- `ServerManager.xml` keeps only the supported operating systems: Windows 11 (24H2, 25H2, 26H2 and LTSC, one entry because the features are the same; `MinBuild` 26100, so earlier releases such as 22H2 and 23H2 get no role list), Windows Server 2019, 2022 and 2025, each with a Core entry. IDs are now unique (16 to 22; the stock file used 15 three times). Other releases are added as new `<Roles>` entries with their own `MinBuild`.
- The Roles and Features pane has a `TreeView` named `_rolesFeatureTree` instead of the `ListBox` `_rolesFeatureList`; a custom theme needs the same change (the wizard logs a warning when it still finds the list).
- Lists for the dropdowns come from one function, `Get-PSDWizardTSEnvLists`, built from the numbered properties (`DomainOUs001`, ...) in the `TSEnv:` snapshot. `TSEnvList:` is a view over those numbered variables, so this gives the same lists in WinPE and in development mode. The helper that was nested inside `Show-PSDWizard` was removed.
- Clearing a Task Sequence's properties is done once per list instead of once per numbered property, so a selection is processed faster.

### Related changes in other PSD scripts

- `PSDRoleInstall.ps1` (0.0.2): installs the wizard's `OptionalOSRoles`, `OptionalOSRoleServices` and `OptionalOSFeatures` together with `OSRoles`, `OSRoleServices` and `OSFeatures` (it only read the second group before, so wizard selections were never installed), each item once. Items that do not exist on the operating system and failed installs are logged instead of ignored, and the features are looked up once instead of once per item.
- `PSDClient.xml` and `PSDServer.xml`: new Task Sequences get an Install Roles and Features step (run by `PSDRoleInstall.ps1`) after Tattoo. Existing Task Sequences need the step added for the wizard's selections to be installed.
- `LiteTouchPE.xml`: no longer copies `ServerManager.xml` into the boot image. The wizard reads it from the deployment share's `Scripts` folder with the other wizard files, so a catalog change does not need a new boot image.
- `ZTIGather.xml`: declared `OSRoleIndex` and `SkipDeviceRole`. `SkipDeviceRole` is used by the Device Role page but PSDGather ignored it from CustomSettings.ini.
- `PSDStartLoader.psm1`: the PowerShell button opens a window with the task sequence modules loaded, so the `TSEnv:` and `TSEnvList:` drives exist.
- `PSDGather.psm1` (issue 319): `IsServerCoreOS` uses the `InstallationType` registry value instead of the missing `Explorer.exe`, and server hardware in a tower chassis (`PCSystemType` 4, 5 or 7) is detected as a server.
- `PSDDeploymentShare.psm1` and `PSDApplications.ps1` (issue 318): BITS failures are logged and fall back to WebClient, downloads are verified and incomplete downloads removed, and application content and installer start-up errors are logged.

## 3.0.0 - Sept 27, 2026

- PSDWizardNew is now a runspace; making it more responsive.
- Filter selectable applications using `WizardSelectionProfile` and build custom wizard option lists from processed numbered task-sequence variables.
- Complete without opening a blank wizard when processed TSEnv settings skip every pane.
- Validate `TaskSequenceID` and its `ts.xml` before starting the task-sequence engine.
- Detect an active task sequence from the `TSEnv:` PSDrive when the SMS TSEnvironment COM object is unavailable.
- Use PSD's `TSEnv:` PSDrive for all production TSEnv reads, writes, and clears without COM fallback.
- Require explicit `-DevelopmentMode` for local simulation; fail clearly if a normal wizard launch has no PSD `TSEnv:` drive.
- Bind Classic and Dark `TSEnv_*` XAML controls from a synchronized, case-insensitive snapshot of PSD's processed `TSEnv:` values.
- Reprocess the selected Task Sequence's `CustomSettings.ini` section and refresh dependent fields, OU presentation, domain/workgroup mode, applications, and role pages.
- Restore inherited numbered choice lists and role-skip defaults when a selected Task Sequence omits its own values.
- Validate each active page before allowing Next; enforce computer-name and administrator-password confirmation rules, and resolve wildcard `Properties()` pane validations.
- Run readiness checks from zero-padded `PSDReadinessCheck###` entries, show results, and honor skip/bypass only on the Readiness page.
- Add Classic and Dark Roles and Features panes using `SkipRoleSelection` and the selected OS's Windows 11 or ServerManager catalog.
- Navigate only visible panes so Task Sequence-specific Role visibility does not break Next, Back, or Finish.
- Resolve Readiness scripts from PSD's deployment-root `PSDResources` folder.
- Derive the DevelopmentMode `Control` folder from `ResourcePath` instead of probing machine-specific drive paths.
- Normalize DevelopmentMode and production inputs before one shared `SyncHash`/Control-data/locale initialization path.
- Write Wizard messages to a dedicated `PSDWizardNew.log` alongside the standard PSD log.
- Preselect locale dropdowns from culture aliases and normalize valid `KeyboardLocale` values to the catalog keyboard layout.
- Display applications as checkboxes in Classic and Dark themes, with preselected and mandatory applications checked.
- Evaluate Device Role, Roles and Features, and Applications visibility from the selected Task Sequence's skip properties, then navigate only visible panes.
- Discover panes after Task Sequence from the language definitions, retain collapsed shells during interactive selection, and reevaluate each pane's XML conditions after selection. Applications visibility also follows the selected Task Sequence and available catalog; navigation skips hidden panes.
- Allow checkbox-templated application lists to initialize without aborting the remaining wizard setup, including readiness and locale controls.
- Refresh dependent list, locale, time-zone, and target-disk selections after Task Sequence rules change.
- Document additional PSDWizardNew helpers and register domain-account validation before focus so valid preloaded accounts are not flagged until the field is revisited.
- Add dependency-backed application bundle selection from Applications.xml, including preselected locked rows for hidden dependencies.
- Add bundle diagnostics for discovery, dependency resolution, hidden dependency rows, and exported application GUIDs.
- Hide dependency-bearing bundle parents from the application checklist while preserving the parent and dependencies in Applications### exports and Summary.
- Synchronize selected application GUIDs to TSEnvList:Applications as well as Applications### properties consumed by Summary.
- Mask password and credential properties in Summary and export-preview fallback data.
- Bind Roles and Features selections to TSEnv_OptionalOSRoles, TSEnv_OptionalOSRoleServices, and TSEnv_OptionalOSFeatures fields in both themes.

# 2.3.6 - Dec 29, 2024

- Fixed issue with trimming off serial (https://github.com/FriendsOfMDT/PSD/issues/196)
- Added native MACADDRESS and ASSETTAG support in computername (https://github.com/FriendsOfMDT/PSD/issues/167)

## 2.3.3 - May 1, 2024

- (PC) Fixed null TSenv properties; cause PSDWizard to not load
- (PC) Removed unused themes: Modern, Tabular and Refresh
- (PC) Updates PSD Wizard guide
- (PC) Optimized keydown handlers and add debug console option

## 2.3.2 - April 27, 2024

- (PC) Added Dark theme
- (PC) Updated PSDWizard Documentation
- (PC) Fixed OS language selection; support multilanguage

## 2.3.1 - April 19, 2024

- (PC) Added additional pages to classic theme: roles, intunegroup, target disk
- (PC) Added additional PSDDebug logging for selection
- (PC) Added Slashscreen loader to show wizard starting

## 2.3.0 - April 6, 2024

- (PC) Added custom pane control by external scripts. Allows dynamic pages
- (PC) Cleaned up theme fonts and readiness fonts.
- (PC) Renamed PSDWizard.Initialize.ps1 to PSDWizard.Helper.ps1
- (PC) Add PSDWizardCollapseTSList to collapse large TS list (https://github.com/FriendsOfMDT/PSD/issues/127)
- (PC) Fixed change log version check n PSDWizard

## 2.2.9 - Feb 24, 2024

- (PC) Fixed issue with workgroup and domain join value conflict (https://github.com/FriendsOfMDT/PSD/issues/117)
- (PC) Fixed issue with language not showing up in ui (https://github.com/FriendsOfMDT/PSD/issues/123)
- (PC) Fixed issue with Domain Join OU not working; used wrong variable DomainJoinOU instead of MachineObjectOU
- (PC) Added DomainOUs1 list option (https://github.com/FriendsOfMDT/PSD/issues/135)
- (PC) Moved all PSDWizard functions from PSDWizard.Initialize.ps1 to module
- (PC) Added troubleshooting function in PSDWizard.Initialize.ps1

## 2.2.8 - Jan 21, 2024

- (PC) Fixed miss-spelled Where-Object-Object. (Thanks @Tenster)
- (PC) Expanded all alias to cmdlets (eg % --> Foreach-Object)
- (PC) Fixed pre-selected Task sequence
- (PC) Moved PSDWizard functions from Initializer script to PSDWizardNew module.

## 2.2.7 - Aug 27, 2023

- (PC) - Changed test functions to reflect module for PSDWizard; ensure no conflict
- (PC) - Added more PSD debug logging; fixed cmdlet entry.
- (PC) - Updated PSDWizard details page
- (PC) - Resolved majority of PSScriptAnalyzer checks
- (PC) - Fixed App list when only one item exists; declared app list as an array; if array not defined, single item has 0 count
- (PC) - Fixed issue where apps that have not been accessed or set to enabled or not hidden won't show in UI without using * to search for them
- (PC) - Fixed issue if one app exists the UI does not list it. THis is because a single item in an array is considered count 0. Fixed this by defining array first and adding the single app to list
- (PC) - Fixed Computer name while processing variable %; it always appended %% to non-variable based computer names.

## 2.2.6 - Aug 20, 2023

- Changed Application count from -GT 1 -GE 1, to show applications when the count is 1

## 2.2.5 - Oct 8, 2022

- (PC) - Added more descriptive Welcome page response when conditions are checked
- (PC) - Added TS folder check to error appropriately when selected
- (PC) - Added F5 refresh help context.

## 2.2.4 - Oct 7, 2022

- (PC) - Fixed default locale output if not set in CustomSettings.ini
- (PC) - Optimized PSDWizard by moving handlers out of page selection; fixed issue with dual WPF selectionChange events
- (PC) - Fixed Serial number variable for ComputerName; supports RAND, SERIAL, SERIALNUMBER
- (PC) - Changed debug logs for element change to be more clear
- (PC) - Fixed Definition xml condition query for PSDWizard; change from _or_ to _and_; fixes PSDWizard toggle
- (PC) - Add more synopsis to PSDWizard functions; removing majority of test code.

## 2.2.3 - Sept 30, 2022

- (PC) - Removed beta from version; released to public
- (PC) - Added character check during xml conversion
- (PC) - Fix logo not showing when using web URL
- (PC) - Filter language based on TS selected
- (PC) - Check TS for valid OS; added invalid message to wizard

## 2.2.2b - Apr 20, 2022

- (PC) - Updated computer name validation to accept 1 character instead of minimum of 5
- (PC) - Hid features still in testing: OSDAddAdmin, Profile Selection, App bundle selection
- (PC) - Updated keyboard locale to check for culture value as well as keyboard layout; ensure all locale are defaulted to English if not found
- (PC) - Removed Time zone from UI export; not needed after Windows XP
- (PC) - Fixed theme control from CS.ini

## 2.2.1b - Mar 03, 2022

- (PC) - Fixed Tabular template; missing grid tag
- (PC) - Change Set-PSDWizardComputerName to Get-PSDWizardComputerName;it get the proper computer name using variables
- (PC) - Optimized the PSWDWizard engine; fixed computer name process and made only validate name when pan is open

## 2.2.0b - Mar 02, 2022

- (PC) - Revamped wizard xml structure to support themes; now includes language and theme definition file
- (PC) - Cleaned up PSDWizardNew module's log output; more consistent during debugging
- (PC) - Added more debugging logs and outputs
- (PC) - Added Modern theme; can be selected in CustomerSettings.ini now
- (PC) - Fixed script path for initializer; using older path that does not exist.
- (PC) - Changed Tabular theme to classic; add new Tabular theme and refresh theme
- (PC) - Fixed paths for language and index xml; path is now using copied location instead of deployroot; breaks http deployments
- (PC) - Fixed locale conversion to culture and keyboard layout; variables need to be global for it to work in PE
- (PC) - Added keyboard button event for F5 to refresh Task sequences and applications; tab also has event added

## 2.1.9b - Feb 21, 2022

- (PC) - Updates to UI; colored icons to make the page more recognizable; removed start buttons for static IP and cmd.

## 2.1.8b - Feb 20, 2022

- (PC) - Optimized PSDWizard load time; preload variables instead of loping through all variables for comparison
- (PC) - Added ability to launch PS from start wizard; same as debug window
- (PC) - Added ability to parse TS value with %deployroot% and %scriptroot%; Updates value with actual paths.
- (PC) - Added logo control using CustomSettings.ini; add PSDLogoImg and a valid path to display in Wizard
- (PC) - Added try/catch and checks for null values; Fixed errors and null values with verbose output;

## 2.1.7b - Feb 18, 2022

- (PC) - Further removed un-needed cmdlets from initializer; simplified the locale query in wizard module
- (PC) - Fixed summary page output; changed to only show TS variables set by wizard
- (PC) - Added debug console button when in debug mode; hides textbox when not
- (PC) - Added version label to UI; changed Title parameter to Version in Invoke-PSDWizard cmdlet
- (PC) - Generalize definition for them control; can be changed by either CustomSettings.ini or parameter

## 2.1.6b - Feb 17, 2022

- (PC) - Built index and Language XML as external data; changes initializer to use those
- (PC) - Fixed summary page output; filter only needed variables
- (PC) - Removed unused functions from initialize script

## 2.1.5b - Feb 10, 2022

- (PC) - Replaced Definition file parameter with language parameter for Show-PSDWizard; enforce naming standard while support future languages
- (PC) - Added -AsSynJob to call in PSDstart; if PE is running set this option to false; provides better UI experience
- (PC) - Added summary page to Wizard and function to output TS variables
- (PC) - Cleaned UI; aligned lines and buttons and removed window frame with drag ability

## 2.1.4b - Feb 4, 2022

- (PC) - Changed all Functions to \<Verb\>-PSDWizard\<Noun\>
- (PC) - Changed module name to PSDWizardNew; removed conflict with original PSDWizard

## 2.1.3b - Feb 14, 2021

- (PC) Fixed Search for Task sequence and applications; added auto search during typing
- (PC) Added Domain Join Section; fixed valid checks for each field
- (PC) Moved events to case select; speed up UI slightly while providing less errors when tabs as not loaded; organized events
- (PC) Added live update event handlers for text fields.

## 2.1.2b - Jan 12, 2021

- (PC) Added hashtables for locale info; provided quicker UI load.
- (PC) Added Get/Set-UIElements functions to debug issues with UI.
- (PC) Fixed UI issues with invalid TS selection unable to continue if navigate back

## 2.1.1b - Jan 11, 2021

- (PC) Cleaned up logging and added script source; moved all variables in messages to format tag
- (PC) Fixed computername detection; added Autopilot like variables (eg. %RAND:4%, %4:SERIAL% and %SERIAL:4%)

## 2.1.0b - Dec 27, 2020

- (PC) Fixed Locale check and update; using function convert TS to Object and back
- (PC) Removed TSVariable parameter; uses Get-TSValue Function for each check
- (PC) Add title parameter to Invoke-PSDWizard; dynamically updates version based on CHANGELOG.MD

## 2.0.9b - Dec 09, 2020

- (PC) Fixed Working path for XAML

## 2.0.8b - Dec 08, 2020

- (PC) Convert PSDWizard.psq to module
- (PC) Build function for entire module

## 2.0.7b - Dec 07, 2020

- (PC) Added Admin credential page; added functionality to check password
- (PC) Added TaskSequence tree Objects to check if item has been selected; enabls next if selected
- (PC) disable navigation via tabs. only use back and next buttons

## 2.0.6b - Dec 06, 2020

- (PC) Changed get culture function to use getcultures .net command; speed up collection by 20sec
- (PC) Moved all style settings to resources directory; allows for easier theme and styling management

## 2.0.5b - Dec 05, 2020

- (PC) Renamed PSDWizard_Tabular.ps1 to PDSWizard.ps1
- (PC) Added locale selection for keyboard, user and timezone

## 2.0.4b - Nov 29, 2020

- (PC) Added check for welcome canvas in xaml generator function - does not add welcome wizard if SkipWizard=YES

## 2.0.3b - Nov 28, 2020

- (PC) Added Tabcontrol event to control button configurations at each screen
- (PC) Added search function for Taskseqeunce page
- (PC) Fixed TSEnv to process deploymentshare customsettings.ini
- (PC) Added Lists function with search function. Populates applications
- (PC) Added Dropdown list function. Populates timezone
- (PC) Add SkipWizard to Set-PSDWizardXAML code using condition function

## 2.0.2b - Nov 27, 2020

- (PC) Added systeminfo page
- (PC) Built handler for task sequence tree viewer - displays full tree view for all folders and files
- (PC) Moved all PSD functions to PSDWizardInitialize.ps1

## 2.0.1b - Nov 22, 2020

- (PC) Built handler condition function - Parses definition XSL format and determine if a page should be displayed.
- (PC) Built welcome wizard as canvas in front of menu.

## 2.0.0b - Nov 22, 2020

- (PC) built XAML generate functions - dynamically builds XAML based on definition file and existing pages
