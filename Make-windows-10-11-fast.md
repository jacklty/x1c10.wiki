# Disable Search Box Suggestions
- By default, windows search will reach out internet and does a lot of background loading/parsing which causes severe slow down (UX)
- From https://www.tomshardware.com/how-to/disable-windows-web-search
 1. Press Win + S to open Windows Search and type `Regedit`. Click on the Run as administrator button.
 2. In the Registry Editor windows, go to the address bar and paste the following path: `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Microsoft Defender`
 3. Right-click and select New > DWORD (32-bit) Value. Click on the newly created DWORD (32-bit) Value and name it `DisableAntiSpyware`.
 4. Double-click on the `DisableAntiSpyware` value and set the Value Data to 1. Keep the Base as Hexadecimal.

# Disable Windows Defender
- Windows Defender is a large collection of programs and no single configuration can fully disable it. The main target is Malware scaner which often gets woken and use a lot CPU cycles in the background.
- https://www.makeuseof.com/permanently-disable-microsoft-defender-windows-11/
- 