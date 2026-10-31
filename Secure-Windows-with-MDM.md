# Fresh windows installaion (OOBE)
- Choose Personal Use over "Work/School"
- Bypass the Forced Microsoft Account Sign-In
  - When you are stuck on the screen asking you to sign in or create a Microsoft account
    - skip it with: press Shift + F10 (on some Dell laptops, you may need to press Fn + Shift + F10).
    - A black Command Prompt window will pop up on top of the setup screen.
    - Click inside the black window, type the following command exactly, and press Enter:cmd
      ~~~
      OOBE\BYPASSNRO
      ~~~