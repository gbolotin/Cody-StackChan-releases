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
**Find computers** lists the computers it finds: at its start the app lists the hosts in
`%USERPROFILE%\.ssh\config` and the computers on this PC's networks that answer on SSH port 22, and
**Find** looks again. Each computer you add puts an entry such as `COM3 on lenovo720` in the link
list in the status bar.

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

## How the pages work

![Cody Hub](images/window.png)

### Reading Cody

- **The pages read Cody again** after the pause in Settings -> **Read Cody every**, over one
  connection per round, so the status bar and the pages stay current. Photos and Agent profiles read
  only when the link changes. With **Off** the pages read only when the link changes or on **Read**.
- **Hardware and Robot settings.** A slider on Hardware sends its value to Cody when it rests; volume
  and brightness there last until Cody restarts. The settings Cody keeps after a restart are on
  Robot settings, and Cody saves each change there as soon as you make it.
- **Sensors, Radar and Vision.** **Start reading** reads the sensors every second (the radar twice a
  second). Leaving the page stops it, so the other pages can use the link.

### Motion

The **Emotions** card shows the face expression and head gesture while the agent is running. The
pictures show Cody's screen; Thinking shows the doubtful face, as the firmware does.

### Hardware: clap melody

When Cody hears 4 claps, it plays the special melody instead of the next generated dance track. Pick
any melody from the server catalog, upload a JSON chiptune, or import a standard MIDI file (`.mid`).

### Robot settings

- **Head following with the ToF.** When the distance changes and something is 0.2 to 1.8 m away,
  Cody measures the left and the right half of the beam and turns its head to the nearer side until
  the halves match, up to 80° from the centre. The halves reach about 13° to each side, so this keeps
  the head on someone who is almost in front of Cody; it does not find a person at the side, and it
  cannot tell a person from a thing. Cody follows while idle and during a conversation: music, sleep
  and the other reactions go first. A beam under 8 SPADs wide has no halves, so nothing is followed.
- **Greeting after an absence.** When the radar sees a person come back after a longer absence, Cody
  greets them aloud and looks at them with its camera for up to 25 seconds; when it knows the face, it
  greets the person by name. After a shorter absence of at least 30 seconds Cody only blinks.
- **"Whoa!" on a lift.** Cody says "Whoa!" when the motion sensor in its head feels a lift. With the
  head still, a knock on the table or a loud thump can shake Cody too: such jolts reached 0.9 to
  1.4 m/s², and real lifts started at 2.0. While the head turns, Cody uses its own fixed threshold.
- **Dance.** Each time Cody plays a new song that the server composed in advance; when it has none,
  it plays its built-in Lambada. 4 claps play the special melody from the Hardware page instead.
  Cody keeps the clap settings after a restart.
- **Grove 5 V bus.** The bus powers the Grove ports: the ENV III, the ToF and the Grove Vision module.
  Without it Cody finds people with its own camera, light and sound. Cody turns the bus back on only
  when the USB cable is in, because turning it on from the battery can power Cody off. Home Assistant
  shows the state and has the same button.

### Sensors

- **Reactions.** An indicator lights for 3 seconds when Cody starts that reaction. Curious: something
  comes within 40 cm from farther away. Flinched: something comes within 10 cm.
- **ToF beam.** A smaller beam ignores the table and things at the side, but reaches less far and is
  noisier (16 × 16 is about 27°, 8 × 8 about 20°, 4 × 4 about 15°). Tilt and turn move the beam by
  about 1.7° for each SPAD, as far as the beam still fits in the 16 × 16 grid: a 16 × 16 beam cannot
  move, an 8 × 8 beam moves 3 to 5 SPADs, depending on the direction, because the sensor's optical
  centre is not the grid's centre. The line above the beam shows what Cody applied. Beams under 6 × 6
  lose a target at 1 m. Only **Connector down** is measured on a robot: after a change of Mounting,
  tilt the beam up and check that it loses the table, not the ceiling.

### Radar

![The radar map](images/radar-map.png)

- The HLK-LD2450 tracking radar on Port.B sees up to three people with their direction.
- **The map** is seen from above: Cody sits at the bottom centre and looks up the map, so Cody's right
  is the map's right. Rings are every metre. A filled dot counts as a person, the outlined one is the
  nearest; a grey dot is outside the dashed limits. Solid outlines are the radar module's zones.
- **Wiring.** Cody listens on G9, then on G8, until the radar's frames arrive, so its TX and RX wires
  may go either way; it sends the radar's commands on the other pin. Broken frames or signal losses
  point to a loose contact.

### Vision

- The Grove Vision AI V2 camera module runs a person model by itself and tells Cody where a person
  is. Each reading runs the model once.
- **The picture** is the frame the model looked at, as you see it from behind Cody: the picture's
  right is Cody's right. A box shows how sure the model is and the direction from Cody's face. The
  model works with the camera resolution chosen on the page.
- **Finding the module.** Cody finds the module by itself when it starts: on Port.B over UART, or on
  Port.A over I2C (address 0x62). No module is a normal case: Cody then follows people with its other
  sensors.
- **Head following from the camera.** The counters run since Cody started. Cody checks the module's
  frames on its own and offers a head turn when a person is off centre; read errors point to a loose
  cable.

### Agent profiles

- **On Cody.** Each profile is an icon in Cody's launcher. Tapping it makes Cody use that server and
  agent, also after a restart.
- **Console agents not on Cody.** Agents made in the console (**Add agent** there copies another
  agent's settings). Adding one here binds a new Device-Id to it and adds its icon to Cody's launcher.

### Wi-Fi

The console keeps each robot's Wi-Fi list. The robot gets changes after it connects and every
10 minutes. It joins the main network when its signal is -75 dBm or better, otherwise the strongest
known network.

### Connections: Home Assistant MQTT

Cody sends its readings to the Home Assistant MQTT broker every minute: temperature, humidity and
pressure (ENV III), light, noise and presence. It sends its state, such as Wi-Fi signal and volume,
within a second of a change. Home Assistant can make Cody talk, set its volume and brightness, switch
head following and restart it.
