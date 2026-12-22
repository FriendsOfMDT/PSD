# Change log for PSDStartLoader

## 3.0.1 - Nov 23, 2026

- Version aligned with the PSD 3.0.1 release (PSDWizardNew 3.0.1).
- The prestart PowerShell button now opens a window with the task sequence modules loaded, so the `TSEnv:` and `TSEnvList:` drives are available.
- The prestart menu's **Open PSD log** button (CMTrace, hidden when CMTrace was missing) is now **Debug Console**, shown only when `PSDDebug=YES` (Bootstrap.ini or CustomSettings.ini): TSEnv: variables, TSEnvList: lists, the PSD log files by file name, a PowerShell console and **Export logs...** (all the deployment logs, copied to a network share or folder with a manifest). It is the same console as the PSDWizardNew one without the wizard tabs. It opens in its own window and does not hold up the menu: the button is greyed out while it is open (one at a time), **Continue** still continues the deployment, and the console stays open while the task sequence runs. **Auto refresh** (every 3 seconds, on by default) keeps the open tab current, so the log follows the deployment. Prestart runs before `CustomSettings.ini` is processed, so only the `Bootstrap.ini` values are in TSEnv: at that point.
- Prestart menu buttons reordered: Debug Console, PowerShell, Show Disks, Wipe Disks, then the rest. The drag handle now lies across the menu: a tall narrow bar beside the buttons in a horizontal menu, a short wide bar above them in a vertical one, and it changes when the position changes.
- New `PSDPrestartTimeout` (Bootstrap.ini): seconds the prestart menu stays open before it continues by itself, with a countdown on the Continue button. Using any other button cancels the countdown; not set waits for Continue.
- Dragging the prestart menu no longer stops the arrow keys from changing its position.

## 1.1.2 - Sept 28, 2026

- Fixed prestart child-window buttons remaining disabled after Wipe Disks, Show Disks, Static IP, DaRT, or Shutdown actions complete.

## 1.1.1 - June 19, 2024

- Fixed font size for asset information; no longer cuts off hyper-v serial number
- Fixed progress text; auto sizes and wraps text if needed

## 1.1.0 - March 4, 2024

- (PC) - Beta to full release
- (PC) - Added Cmtrace logger check

## 1.0.8b - June 15,2022

- (PC) - Added TS progress sync capabiltiies; still in preview. 
- (PC) - Added logo and org name control; still in preview. 
- (PC) - Exposed calls to all UI's in module; provides external use case

## 1.0.7b - June 13,2022

- (PC) - Changed Debug button to Prestart menu; added prestart launch button to support value of SkipBDDWelcome 
- (PC) - Added cmdlet Invoke-PSDStartPrestartButton to show button
- (PC) - Fixed UI from locking; Removed runspace from prestart menu button actions and removed wait command
- (PC) - Added shadows to menu buttons; shows depth and clarifies screens
- (PC) - Fixed Countdown formatting; Position in centered and allow different calls

## 1.0.6b - May 31,2022

- (PC) - Added Cmtrace button and function to find it location; open PSD log if found
- (PC) - Added F9 to control loader UI; press ones will make it normal, press again to make it full screen again. 
- (PC) - Changed all cmdlets to have a prefix noun of PSDStartLoader; follows module standards and eliminates conflict 
- (PC) - changed all UI cmdlets to store data in respective has table; can be retrieved for debugging
- (PC) - Added basic logging to loader; open and close logging

## 1.0.5b - May 22,2022

- (PC) - Separated menu from Loader; provides asynchronous control over menu and allows loader to continue
- (PC) - Added UI for diskmgr, diskclean, and network settings; all running in separate runspace
- (PC) - Updated PSDGather to support Loader; Provides the capability to grab systeminfo when TSenv isn't loaded yet. 
- (PC) - Changed all functions prefix to reflect module name (PSDStart); ensures no clobber with other modules
- (PC) - Added Device detail check as loader is launched; speed up process and simulates bginfo
- (PC) - Fixed Disk check in PE; single disk as are now an array

## 1.0.4b - Apr 29, 2022

- (PC) - Reorder progress bar updates to reflect actual runs. 
- (PC) - Changed all popup windows to use hashtables instead variables

## 1.0.4b - Apr 23, 2022

- (PC) - Added functionality to DartPE and Open Powershell buttons

## 1.0.3b - Apr 20, 2022

- (PC) - Added all logic from PSDstart.ps1; replacing Write-PSDBootInfo with Powershell UI
- (PC) - Added Debug regular check with script.
- (PC) - Removed Prestart check during load; not needed with new UI  

## 1.0.2b - Apr 21, 2022

- Converted Script into module simplified cmdlets to reflect new changes

## 1.0.1b - Mar 2, 2022

- Major revamp. Build runspace in a cmdlet. Allows control from a command on the fly. 

## 1.0.0b - Feb 21, 2022

- Initial build