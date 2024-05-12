# Windows 10/11 Optimization
## Windows 11 Pro installation
### PC can't run Windows 11
- https://www.trickyways.com/2021/11/install-windows-11-as-a-virtual-machine-using-virtualbox-fix-error-this-pc-cant-run-windows-11/
- TPM is required for Windows 11 but the check can't be overridden
  - Shift+F10 to bring up `Command Prompt` and run `regedit` to launch `Registry Editor`
  - Navigate to `Computer\HKEY_LOCAL_MACHINE\SYSTEM\Setup`
    - Create a new Key: `LabConfig`
    - Add new 2 DWORDS with value 0x0000001 (just `1` hexvalue)
      - BypassSecureBootCheck
      - BypassTPMCheck
    - Close all windows and install again
### Install without MS Account
- https://www.tomshardware.com/how-to/install-windows-11-without-microsoft-account

## Disable Windows Update
- https://answers.microsoft.com/en-us/windows/forum/all/how-to-stop-windows-11-updates-forever/a78da428-b90c-4779-aab7-297c254a8ef8
- run "services.msc"
- right-click on “Windows Update” and then go to “Properties”
- under “Startup type”, choose the `Disabled` option and click “Apply”
- restart your computer to complete the procedure

and

1. Open Start.
2. Search for gpedit.msc and launch the Local Group Policy Editor.
3. Navigate to the following path: Computer Configuration > Administrative Templates > Windows Components > Windows Update > Manage end user experience
4. Double-click "Configure Automatic Updates" and configure as `Disabled`.

## Disable Transparency and Animation
- Settings > Accessibility > Turn off both `Transparency effects` and `Animation effects`

## Disable Widgets completely (Win11 only)
- Run this command as Administrator
  ~~~
  Get-AppxPackage -AllUsers | Where-Object {$_.Name -like "*WebExperience*"} | Remove-AppxPackage -AllUsers -ErrorAction SilentlyContinue
  ~~~
- https://lazyadmin.nl/win-11/disable-widgets-windows-11/

## Disable Search Box Suggestions
- By default, windows search will reach out internet and does a lot of background loading/parsing which causes severe slow down (UX)
- From https://www.tomshardware.com/how-to/disable-windows-web-search
 1. Press Win + S to open Windows Search and type `Regedit`. Click on the Run as administrator button.
 2. In the Registry Editor windows, go to the address bar and paste the following path: `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Microsoft Defender`
 3. Right-click and select New > DWORD (32-bit) Value. Click on the newly created DWORD (32-bit) Value and name it `DisableAntiSpyware`.
 4. Double-click on the `DisableAntiSpyware` value and set the Value Data to 1. Keep the Base as Hexadecimal.

## Disable Windows Defender
- Windows Defender is a large collection of programs and no single configuration can fully disable it. The main target is Malware scaner which often gets woken and use a lot CPU cycles in the background.
- https://www.makeuseof.com/permanently-disable-microsoft-defender-windows-11/
- right click on `Windows Update` and then go to `Properties`
- under `Startup type`, choose `Disabled` and apply