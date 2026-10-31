# Fresh windows installaion (OOBE)
- Choose Personal Use over "Work/School"
- Bypass the Forced Microsoft Account Sign-In
  - When you are stuck on the screen asking you to sign in or create a Microsoft account
    - skip it with: press Shift + F10 (on some Dell laptops, you may need to press Fn + Shift + F10).
    - A black Command Prompt window will pop up on top of the setup screen.
    - Click inside the black window, type the following command exactly, and press Enter:cmd
      ~~~
      start ms-cxh:localonly
      ~~~
    - create a local account (e.g. Parent_Admin) and it will skip the sign-in setup
# [Optional] Dell Command Update
- Right click on Window Start Button and launch terminal (Powershell)
  ~~~
  winget install --id Dell.CommandUpdate
  ~~~
  - it will install the Dell Management Service and resolves all missing dependencies
- Run `Dell Command | Update` App to install official driver updates

# Disable Windows Recovery Environment (WinRE via Shift Restart) and System reset configuration
- Powershell commands
  ~~~
  reagentc /disable
  reagentc /info
  ~~~
