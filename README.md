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

## Cody over Wi-Fi

![The link list in the status bar](images/link-list.png)

The link list at the left of the status bar names every way to Cody: `COM3` is the cable in this PC,
`COM3 on <computer>` the cable in another computer (see below), and `Wi-Fi <address> · <agent>` a robot
on the network.

- **Wi-Fi works while Cody runs the agent.** The launcher has no Wi-Fi. Cody's control channel is TCP
  port 7020; the commands are the same as over USB, except the live log and a few USB-only commands.
  The channel takes one client at a time.
- **Which link the app uses.** At its start the app chooses Wi-Fi when Cody answers there within
  2 seconds (Settings -> **Use Wi-Fi when Cody answers there**), else the cable here or in another
  computer. When the chosen link fails, the **Check** button next to the list tries the other one.
- **Robots on the network.** At its start and every minute the app looks for robots in this PC's
  networks and adds each to the list with its agent's name. A robot marked `· no key` did not take
  this PC's device key: choose it, and the app asks for its key.

![Settings, Cody over Wi-Fi](images/wifi-settings.png)

Settings -> **Cody over Wi-Fi** shows the same robots in the **Find Cody** table. **Find Cody** looks
again now, **Use** chooses the selected robot in the link list, and **Add key** asks for its key.
In the key dialog, **Open key file** reads a key file (`.cody-device-key`, `.cody-device-key.<name>`),
and **Make new key** gives the robot a new key over its USB cable; the robot's old key then stops
working on every PC.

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
