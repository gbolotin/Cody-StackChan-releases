# Cody Hub downloads

This repository holds only the installers and update packages of the Cody Hub desktop app
(formerly StackChan Desktop). The source code is private.

| Channel | Which release | Install |
|---|---|---|
| Release | The release marked **Latest** | `CodyHub-stable-Setup.exe` |
| Dev | The newest **Pre-release** (`…-dev.N`) | `CodyHub-dev-Setup.exe` |

Run the Setup file once. The app installs for the current user, appears in the Start menu
and then updates itself: it checks for a new version at start and every 6 hours, downloads it
in the background and offers **Restart** in the sidebar. The sidebar's **Updates** list
switches between the Release and Dev channels.

## Cody's cable in another computer

Cody Hub can reach Cody over the USB cable of another Windows PC, over SSH. Settings ->
**Find computers** lists the computers it finds; each one adds an entry such as
`COM3 on lenovo720` to the link list in the status bar.

What the other computer needs:

1. Windows 10 or 11 with OpenSSH Server: Settings -> System -> Optional features ->
   Add an optional feature -> **OpenSSH Server**. Then, in Services, start **OpenSSH SSH Server**
   and set its Startup type to **Automatic**.
2. The public key of the PC that runs Cody Hub (`%USERPROFILE%\.ssh\id_ed25519.pub` there) in the
   authorized keys of the account you sign in with:
   - a standard account: `%USERPROFILE%\.ssh\authorized_keys` of that account;
   - an administrator account: `C:\ProgramData\ssh\administrators_authorized_keys`.

   Cody Hub never asks for a password: it signs in with the key only.
3. Cody's USB cable in that PC.

Nothing else is installed there: for each session Cody Hub sends a small bridge to the built-in
Windows PowerShell, and the bridge ends with the session.

The PC that runs Cody Hub needs the Windows OpenSSH Client (`ssh`), which Windows has by default,
and a key pair: `ssh-keygen -t ed25519` makes one when `%USERPROFILE%\.ssh\id_ed25519` is missing.
