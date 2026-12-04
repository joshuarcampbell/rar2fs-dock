# rar2fs-dock

Browse the contents of RAR archives on Windows as if they were already extracted - no
unpacking, no extra disk space.

[rar2fs](https://github.com/hasse69/rar2fs) runs inside a Docker container and reads
your local folders and network shares. The extracted view is served to Windows and
mounted as a normal drive letter (e.g. `Y:`). Other machines on your network - a Linux
Plex server, for instance - can mount the same view. The container can also run on a
Linux machine instead of a Windows PC: see [Running it on Linux](#running-it-on-linux).

```
 D:\Downloads ─┐                    ┌──────── Docker ────────┐
 \\nas\media ─┼─► /sources/<name> ─► rar2fs ─► WebDAV :8765 ─┼─► rclone + WinFsp ─► Y:\
               │                    └────────────────────────┘
```

**Contents:** [What you need](#what-you-need) · [Setup](#setup) ·
[Other machines](#using-it-from-other-machines) ·
[Plex on this PC](#plex-on-the-same-windows-pc) ·
[Plex on another Windows PC](#plex-on-another-windows-pc) · [Plex on Linux](#plex-on-linux) ·
[Running it on Linux](#running-it-on-linux) ·
[Everyday use](#everyday-use) · [Extras](#extras) · [Settings](#settings) ·
[Slow during scans](#if-the-pc-slows-down-during-scans) ·
[This PC only](#keeping-it-to-this-pc-only) · [Troubleshooting](#troubleshooting) ·
[Security](#security) · [Why this design](#why-this-design)

## What you need

| Tool | Install |
|---|---|
| Docker Desktop | <https://www.docker.com/products/docker-desktop/> |
| WinFsp (Windows FUSE driver) | `winget install WinFsp.WinFsp` |
| rclone | `winget install Rclone.Rclone` |

After installing rclone, open a **new** PowerShell window so it's on your PATH.

## Setup

### Quick way: the setup wizard

Install Docker Desktop and start it, then open PowerShell in this folder and run:

```powershell
.\rar2fs.ps1 setup
```

It does the rest:

1. Installs WinFsp and rclone if they're missing.
2. Asks which folders hold your media and what each should be called on the drive.
   Folders on a NAS drive letter work too - it sets those up as network shares and
   asks for the NAS login.
3. Asks whether other devices will connect, and whether to shorten over-long folder
   names.
4. Writes `.env` (with a random password) and `docker-compose.override.yml` (your
   folders).
5. Builds and starts the container. The first build takes several minutes.
6. Mounts the drive and makes it come back at every login.
7. Offers to add the [tray icon](#tray-icon).
8. Asks whether Plex runs on another Windows PC, and if so sets that PC up too (see
   [Plex on another Windows PC](#plex-on-another-windows-pc)).

It's safe to run again: it never overwrites an existing `.env`, and keeps your folder
list unless you add `-Force`. Everything can also be given up front, with no
questions:

```powershell
.\rar2fs.ps1 setup -Yes -Folder "D:\Movies=movies","E:\TV=tv" -Drive R:
```

If PowerShell refuses to run the script, either use `rar2fs.cmd` instead
(`.\rar2fs.cmd setup` - it works the same from PowerShell or a Command Prompt), or
allow scripts once with `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

**One command for everything.** `rar2fs.ps1` is the only command you need on this PC.
Run it with no words after it to see what it can do, and `.\rar2fs.ps1 help <command>`
for the details of one:

| Command | What it does |
|---|---|
| `setup` | Set everything up, or finish or repair a setup |
| `update` | Get the newest version, rebuild and restart |
| `doctor` | Check the setup and say what is wrong and how to fix it |
| `status` | Say in one line whether it is healthy |
| `in-use` | Show what is being read from the drive right now |
| `limit 4` \| `half` \| `none` | Show or change how much processor it may use |
| `mount [X:]` | Mount the drive in this window, until the window closes |
| `autostart [X:]`, `autostart list`, `autostart off [X:]` | Drives that appear at every login: set one up, list them, or stop one |
| `tray on` \| `off` | The tray icon |
| `folders`, `add-folder <path> [name]`, `remove-folder <name>` | Folders added without a restart |
| `add-user <name> <password>` | Give another person or device its own login |
| `connect-plex [address]` | Set up Plex on another Windows PC |
| `backup [folder]`, `restore <zip>` | Save your setup to a zip, or put one back |

Anything starting with `-` is passed on as an option (`.\rar2fs.ps1 setup -Yes`). The
work is done by scripts in the `windows\` folder, which you don't need to run yourself.
Coming from an earlier version? The old script names
(`windows\install-autostart.ps1` and the rest) still work for now and pass straight
on to the new ones.

The numbered steps below do the same thing by hand, and explain each part.

### 1. Choose your source folders

Your folders go in a file of your own, `docker-compose.override.yml`. Docker merges
it with `docker-compose.yml` automatically, and it's gitignored, so pulling updates
never touches it. Copy `docker-compose.override.example.yml` to that name and edit
it. Every volume mounted at `/sources/<name>` shows up as `Y:\<name>`.

**Local folder or drive:**

```yaml
volumes:
  - "D:/Downloads:/sources/downloads:ro"
  - "E:/tv:/sources/tv:ro"
```

Use forward slashes in Windows paths. Docker Desktop must be allowed to access that
drive (Settings → Resources → File sharing, if it asks).

**Several folders as subfolders of one:** mount them one level deeper:

```yaml
volumes:
  - "D:/Movies:/sources/films/films-1:ro"    # -> Y:\films\films-1
  - "E:/Movies:/sources/films/films-2:ro"    # -> Y:\films\films-2
```

**Several folders merged into one:** give them the same name followed by `@` and any
label. Their contents appear together in one folder:

```yaml
volumes:
  - "E:/tv:/sources/tv@e:ro"
  - "F:/tv:/sources/tv@f:ro"     # E:\tv + F:\tv -> Y:\tv
```

This works with network shares too (`- nas-tv:/sources/tv@nas:ro`). If the same file or
folder exists in more than one source, the folders' contents are combined, and for a
file, the first source alphabetically by label wins.

**Network share (SMB/CIFS):** Docker can't see drive letters that Windows has mapped
to a NAS, so a share is connected by its network address instead. In
`docker-compose.override.yml`:

1. At the bottom, remove the `#` from the `x-nas-options` lines and from the
   `volumes:` block under them, and set `device` to the folder you want. One entry
   per NAS folder:
   ```yaml
   x-nas-options: &nas-options
     type: cifs
     o: "username=${NAS_USER:?set NAS_USER in .env},password=${NAS_PASS:?set NAS_PASS in .env},vers=3.0,iocharset=utf8,ro,uid=1000,gid=1000"

   volumes:
     nas-tv:
       driver_opts:
         <<: *nas-options
         device: "//nas.example.com/share/TV"  # point straight at the folder you want
   ```
   These start at the left margin, not indented under `services:`.
2. Mount it with your other folders, like any other source. It can go anywhere,
   including inside a subfolder group:
   ```yaml
         - nas-tv:/sources/tv/tv-3:ro          # -> Y:\tv\tv-3
   ```

The login comes from `NAS_USER` / `NAS_PASS` in `.env`.

**After changing a share's `device` or the NAS login,** Docker keeps using the old one
until that share's volume is removed - restarting isn't enough. For the `nas-tv` entry
above:

```powershell
docker compose down
docker volume rm rar2fs-dock_nas-tv
docker compose up -d
```

The first part of the volume's name is this folder's name; `docker volume ls` lists
them. `.\rar2fs.ps1 doctor` notices a share in this state and prints the exact
commands. Don't use `docker compose down -v` for this: it also deletes the container's
saved history (events, health report, library index).

### 2. Set a password

Copy `.env.example` to `.env` and change `WEBDAV_PASS`. The container won't start
without it. `.env` is gitignored, so the password never gets committed.

**Long folder or file names?** If any of your paths come close to Windows' 260-character
limit - release folders nested inside each other get there quickly - also add this
line to `.env`:

```ini
SHORT_PATHS=1
```

The drive then shows shortened folder names where needed, so every file can be
opened. See [Short names for Windows](#short-names-for-windows) for how it works.

### 3. Start the container

From this folder:

```powershell
docker compose up -d --build
```

Check that it's working by opening <https://localhost:8765> in a browser and logging in
with the user and password from `.env` - you should see a folder for each source. The
browser will warn that the certificate isn't trusted. That's expected: the container
made the certificate itself (see [HTTPS](#https)). Choose *Advanced* → *Proceed*.

### 4. Mount the drive

**Try it once (stays mounted while the window is open):**

```powershell
.\rar2fs.ps1 mount
```

**Mount automatically at every login (recommended):**

```powershell
.\rar2fs.ps1 autostart
```

Both take a drive letter to use a different one (`.\rar2fs.ps1 autostart X:`). `Y:` is
the default. They log in with the user and password from `.env` automatically.

**More than one drive.** You can have several drives that start at login - `Y:` with
shortened names and `K:` with the full ones (`.\rar2fs.ps1 autostart K: -Original`),
for instance. Each is looked after on its own, and nothing else is ever unmounted:

```powershell
.\rar2fs.ps1 autostart list       # the drives, and whether each is mounted
.\rar2fs.ps1 autostart            # one drive: sets it up again. Several: asks which
.\rar2fs.ps1 autostart K:         # a new letter: asks whether to add it or move to it
.\rar2fs.ps1 autostart off K:     # stop one (without a letter it asks; -All: every one)
```

Setting a drive up again replaces only that drive. A drive you mounted by hand with
`mount` shows in the list too, and is left alone. `-Add` and `-Replace` answer the
"add it or move to it" question in advance.

The drive letter only appears once the container is answering. After a restart Windows
logs in before Docker is ready, and this way programs that start at login - Plex, for
one - never find an empty drive. If the drive doesn't appear, run `.\rar2fs.ps1 mount`
in a window to see what it's waiting for.

If PowerShell refuses to run the scripts, use `rar2fs.cmd` in place of `rar2fs.ps1`, or
run this first: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

That's it - open `Y:\` in Explorer.

## Using it from other machines

Two machines are involved here:

- **The server PC** has the archives and runs the container. Everything in
  [Setup](#setup) happens there.
- **The other machine** has no Docker and no archives. It connects to the server PC
  over your network and shows the same unpacked folders.

```
        SERVER PC (192.168.1.10)                         OTHER MACHINE
 archives ─► Docker container ─► port 8765  ◄── network ──  rclone ─► Y:\
```

Do [the server PC part](#on-the-server-pc-once) once, then follow the part for the
kind of machine you're connecting.

### On the server PC (once)

**1. Find the server PC's address.** In PowerShell run `ipconfig` and note the *IPv4
Address* of your network adapter, for example `192.168.1.10`. The examples below use
that one - put yours in its place. If your router lets you reserve an address for a
device, do that for this PC, so the address never changes.

**2. Make sure the container accepts other devices.** Open `.env`. If it has a line
`BIND=127.0.0.1`, delete it - the setup wizard adds that line when you answer that only
this PC should connect.

**3. Put the address in the certificate.** Other devices check that the certificate
matches the address they connect to. Still in `.env`, list every address or name they
will use, separated by commas:

```ini
TLS_HOSTS=192.168.1.10
```

**4. Apply both changes:**

```powershell
docker compose up -d
```

**5. Allow the ports through Windows Firewall.** In a PowerShell window opened with
*Run as administrator*:

```powershell
New-NetFirewallRule -DisplayName "rar2fs-dock" -Direction Inbound -Protocol TCP -LocalPort 8765-8767 -Action Allow -Profile Private
```

8765 is the drive, 8766 the status page and 8767 the
[short-names view](#short-names-for-windows). The rule only applies while Windows
treats your network as *Private* (Settings → Network & Internet → your connection →
*Network profile*).

**6. Check it from the other machine.** In a browser there, open
`https://192.168.1.10:8766/status.html`. Accept the certificate warning and log in with
the user and password from the server PC's `.env`. If the status page appears, the
network side is done. If it doesn't, see
[When the other machine can't connect](#when-the-other-machine-cant-connect).

### Connecting another Windows PC

If that PC runs Plex, `.\rar2fs.ps1 connect-plex` on the server PC does these steps
for you - see [Plex on another Windows PC](#plex-on-another-windows-pc).

To do it by hand, work on the other PC. It doesn't need Docker or a copy of your
archives.

**1. Install WinFsp and rclone,** then open a **new** PowerShell window:

```powershell
winget install WinFsp.WinFsp
winget install Rclone.Rclone
```

**2. Make a folder for the scripts,** for example `C:\rar2fs-dock`, and copy two
things into it from the server PC (a USB stick or a shared folder will do):

| Copy from the server PC | To the other PC |
|---|---|
| the whole `windows` folder | `C:\rar2fs-dock\windows\` |
| `tls\cert.pem` (only this file - never `key.pem`) | `C:\rar2fs-dock\tls\cert.pem` |

**3. Save the login.** Create `C:\rar2fs-dock\.env` in Notepad with these two lines,
using a login the server accepts - the one from the server PC's `.env`, or better a
separate one made for this PC (see [More logins](#more-logins)):

```ini
WEBDAV_USER=yourname
WEBDAV_PASS=yourpassword
```

Don't copy the server PC's whole `.env`; these two lines are all this PC needs.

**4. Try it.** The address is the server PC's, not `localhost`:

```powershell
cd C:\rar2fs-dock
.\windows\mount.ps1 -Url https://192.168.1.10:8765
```

`Y:` appears in Explorer with the same folders as on the server PC. It stays while the
window is open; close the window to disconnect. Add `-Drive X:` for another letter.

**5. Make it permanent.** Once that works, close the window and run:

```powershell
.\windows\autostart.ps1 -Url https://192.168.1.10:8765
```

The drive now comes back at every login. Remove it with
`.\windows\autostart.ps1 -Remove`.

Things to know:

- **Long names:** if the server PC has `SHORT_PATHS=1`, use port `8767` in the address
  instead of `8765` to get the view with shortened names.
- **The server PC has to be on,** with Docker Desktop running. While it's off, the drive
  letter waits and appears by itself once the server answers again.
- **If the certificate on the server PC is ever recreated** (after changing
  `TLS_HOSTS`, for example), copy the new `tls\cert.pem` over again.
- **The `rar2fs.ps1` command is for the server PC only,** as is everything it does
  (doctor, update, the tray icon, backups and the rest). The other PC has just the
  `windows` folder, and in it only needs `mount.ps1` and `autostart.ps1`, run directly
  as shown above.
- **If PowerShell refuses to run the scripts,** run this first:
  `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

### Connecting Linux, a Mac or a media player

- **Plex (or anything else) on Linux:** see [Plex on Linux](#plex-on-linux) below.
- **Mac, and media players** (Kodi, VLC, Infuse): add a WebDAV source at
  `https://192.168.1.10:8765` with the same login. Many of these refuse a
  self-signed certificate or make it awkward to accept one. If yours does, either
  install `tls\cert.pem` as a trusted certificate on that device, or turn HTTPS off
  (see [HTTPS](#https)).

### When the other machine can't connect

| What you see | What it means and what to do |
|---|---|
| The status page doesn't open in the browser at all (it times out) | The other machine can't reach the server PC. Check the address with `ipconfig` on the server PC, that `.env` there has no `BIND=127.0.0.1`, that the firewall rule exists and the network is *Private*, and that both machines are on the same network (a guest Wi-Fi is usually kept apart). |
| The status page opens, but `mount.ps1` keeps saying *Waiting for the rar2fs container to answer* with a `certificate` error | The address you used isn't in the certificate, or `tls\cert.pem` on the other PC is an old copy. Add the address to `TLS_HOSTS` on the server PC, run `docker compose up -d`, and copy `tls\cert.pem` over again. |
| *The server ... rejected the login* | The user or password in the other PC's `.env` isn't one the server accepts. Compare it with the server PC's `.env`, or with the login you made for this PC. |
| *rclone not found* | Open a new PowerShell window after installing rclone. |
| *Y: is already in use* | Pick another letter: add `-Drive X:`. |
| It worked, then stopped after a change on the server PC | Changing `TLS`, `TLS_HOSTS` or `SHORT_PATHS` there changes the address or the certificate. Copy the new `tls\cert.pem`, then run `.\windows\autostart.ps1 -Url <address>` again with the right address. |

On the server PC, `.\rar2fs.ps1 doctor` checks the container side for you (see
[Setup check](#setup-check)).

## Plex on the same Windows PC

If Plex Media Server runs on the PC that runs rar2fs-dock, it can read the drive
directly. No firewall rule is needed for that, and you can limit the server to this PC
(see [Keeping it to this PC only](#keeping-it-to-this-pc-only)).

1. **Finish [Setup](#setup)** so the drive (e.g. `Y:`) mounts at login. If your
   folder or file names are long, set `SHORT_PATHS=1` in `.env` first, so no path
   goes over Windows' 260-character limit.
2. **In Plex, turn off automatic trash emptying:** Settings → Library → *Empty trash
   automatically after every scan*. After a restart, Plex can start before Docker
   has the drive ready. With this setting on, a scan in that gap would remove your
   items and their watch history; with it off, they're only marked unavailable until
   the drive is back.
3. **Add the drive's folders to your libraries:** *Manage Library → Edit → Add
   folders*, e.g. `Y:\movies`. If the drive isn't listed in the folder browser, type
   the path in.
4. **Scan the library.** The first scan is slower than on a normal disk, because Plex
   reads inside every archive.

Things to know:

- **Plex must run as the same Windows user** that mounts the drive - the normal
  installation does. If you've set Plex up to run as a Windows service under another
  account, it won't see the drive letter.
- **Docker Desktop has to be running.** Turn on Docker Desktop → Settings → General →
  *Start Docker Desktop when you sign in*. The drive letter only appears once the
  container is answering, so Plex never scans an empty drive at start-up.
- **New files appear at Plex's next scan.** Plex can't detect changes on this drive
  by itself. Either use *Scan Library Files* / Settings → Library → *Scan my library
  periodically*, or let the container tell Plex the moment something changes - see
  [Telling Plex about new files straight away](#telling-your-media-server-about-new-files).
- **Video inside RARs is new to Plex.** Files Plex already knew keep their metadata;
  video it couldn't read before is added as new items.

## Plex on another Windows PC

If Plex runs on a different Windows PC than the one with the container, one script on
the server PC does nearly all of it. The setup wizard offers to run it at the end, or
run it yourself any time:

```powershell
.\rar2fs.ps1 connect-plex
```

It asks for the Plex PC's IP address or name, then:

1. **Opens this PC to your network:** removes `BIND=127.0.0.1` from `.env` if it's
   there, adds this PC's address to `TLS_HOSTS`, and adds the Windows Firewall rule
   (Windows asks for permission once).
2. **Makes a login just for the Plex PC,** called `plex`, with a random password.
3. **Gets a Plex token:** it shows a four-character code that you enter at
   <https://plex.tv/link> while signed in to your Plex account. With the token it turns
   off Plex's *Empty trash automatically after every scan* and writes `PLEX_URL`,
   `PLEX_TOKEN` and `PLEX_PATH_MAP` to `.env`, so Plex is told about new files
   [straight away](#telling-your-media-server-about-new-files). You can paste a token
   instead, or skip this part.
4. **Restarts the container** once with the new settings.
5. **Copies a ready-made folder to the Plex PC** and tells you where it put it. The
   folder holds the mount scripts, the certificate, the login and a `Setup.cmd`.

**What's left for you, on the Plex PC:**

1. Log in as the Windows user Plex runs as and open the folder the script named
   (normally `C:\rar2fs-dock`).
2. Double-click `Setup.cmd`. It installs WinFsp and rclone if they're missing, mounts
   the drive as `Y:` and brings it back at every login.
3. In Plex, add the drive's folders to your libraries (*Manage Library → Edit → Add
   folders*). The script and `READ-ME.txt` in the folder list them, e.g. `Y:\films`.

That last part can't be done from the server PC: Windows doesn't let one PC install
things on another.

**About the copy.** The script first tries the Plex PC's own `C:` drive over the
network. Windows often refuses that on home PCs, so it then offers three ways on:

- sign in with an administrator account of the Plex PC
- copy to a shared folder on the Plex PC instead - on that PC, right-click any folder →
  *Properties → Sharing → Share*, and allow changes
- skip the copy: the folder is left in your Documents as `rar2fs-dock-plex`, to carry
  over yourself. It holds a password, so delete that copy afterwards.

Options: `-PlexHost 192.168.1.20` skips the question, `-Drive P:` uses another letter
on the Plex PC, `-CopyTo \\192.168.1.20\Shared` names the shared folder up front,
`-Token <token>` supplies a Plex token, `-Login <name>` names the login it makes,
`-NoPlex` sets up the drive only, `-NoCopy` leaves the folder on this PC, and `-DryRun`
shows what it would do without changing anything. Running it again is safe; it makes a new password for the `plex` login and a
fresh folder each time.

The "things to know" under [Plex on the same Windows PC](#plex-on-the-same-windows-pc)
apply here too, and
[When the other machine can't connect](#when-the-other-machine-cant-connect) covers
the network side.

## Plex on Linux

Plex can't read RAR archives. This guide mounts the rar2fs-dock server's folders on
your Linux Plex server, so Plex sees the files inside the archives as normal video
and audio files.

```
Windows PC                         Linux Plex server
rar2fs ─► WebDAV :8765  ─network─►  rclone mount ─► /mnt/media/tv    ─► Plex
                                    rclone mount ─► /mnt/media/films ─► Plex
```

Each folder from the server is mounted at a path you choose, so you can keep the
paths your Plex libraries already use.

### Before you start

You'll need:

- rar2fs-dock running on the Windows PC (see [Setup](#setup) above), with
  a password set in `.env`.
- The Windows PC's IP address. Run `ipconfig` on it and look for the IPv4 address,
  e.g. `192.168.1.10`. Put it in `.env` as `TLS_HOSTS` (see
  [Using it from other machines](#using-it-from-other-machines)), so the certificate
  covers it.
- A Linux server with Plex and systemd, and `sudo` access. The commands below are for
  Debian/Ubuntu; on other distros, install `rclone` and `fuse3` with your package
  manager.

**In Plex, turn off automatic trash emptying first:** Settings → Library → *Empty
trash automatically after every scan*. If the Windows PC is off or restarting while
Plex scans, Plex sees empty folders. With this setting on, it would remove those items
and their watch history.

### Quick way: the installer

Copy this repo's `linux/` folder to the server (or clone the repo there), do
[step 1](#1-open-the-server-to-your-network-windows-pc) on the Windows PC, then run:

```bash
cd linux
sudo sh install.sh
```

It installs rclone if needed and asks for the server's address
(`https://<windows-pc-ip>:8765`) and login. It then downloads the server's certificate
and shows its fingerprint, which you compare with the `tls:` line in
`docker logs rar2fs` on the Windows PC. After that it lists the server's folders
with numbers:

```
Which folders should this machine mount?
  1) films
  2) music
  3) tv   (already mounted at /mnt/media/tv)

Folders: 1 3
Mount them under [/mnt/media]:
```

Type the numbers you want (`1 3`), or `a` for all of them. Each one is mounted in a
folder of the same name, under `/mnt/media` unless you type another place, or `c` to
pick a path for each. You can also type a sub-folder's name, such as `tv/tv-1`. It
won't mount over a folder that's in use - it tells you what to unmount first - and it
never edits `/etc/fstab`. Run it again any time to add more folders. Then skip to
[step 7](#7-point-plex-at-the-folders).

Without questions, for example from a script: add `--all` (and `--base /some/path`
for a place other than `/mnt/media`), or `--add tv=/mnt/media/tv` once per folder,
after `--url`, `--user` and `--pass`.

**To start fresh,** run `sudo sh install.sh --reset`. It lists the mounts it set up
and, once you say yes, stops and removes them all. Then it lists any other rclone
mounts on the machine (an older setup done by hand, say) and offers to unmount those
too. A mount that's in use, by a Plex scan for example, is detached and disappears
as soon as that finishes. It keeps the server address and login, and then goes on to
the folder list as usual - leave it empty to stop there. `--reset --yes --all`
removes everything and mounts every folder again in one go, without questions.

The other rclone mounts are only unmounted for now: whatever set them up (a systemd
service, a line in `/etc/fstab`, a script) may mount them again at the next restart,
and `--reset` doesn't change those.

The steps below do the same thing by hand.

### 1. Open the server to your network (Windows PC)

Make sure `.env` has no `BIND=127.0.0.1` line - the setup wizard adds one if you said
no other devices would connect. Then allow the ports through Windows Firewall from an
**admin** PowerShell (8765 is the drive, 8766 the status page, 8767 the short-names view):

```powershell
New-NetFirewallRule -DisplayName "rar2fs-dock" -Direction Inbound -Protocol TCP -LocalPort 8765-8767 -Action Allow -Profile Private
```

Test from the Linux server. It should print `401`, which means it reached the server
and was asked for a password (`-k` skips the certificate check for this one test):

```bash
curl -sk -o /dev/null -w '%{http_code}\n' https://<windows-pc-ip>:8765/
```

If it hangs or says `000`, the firewall rule isn't working or the IP is wrong.

### 2. Install rclone (Linux server)

```bash
sudo apt install rclone fuse3
```

### 3. Install the mount service

Copy this repo's `linux/` folder to the server (or clone the repo there), then:

```bash
cd linux
sudo mkdir -p /etc/rar2fs/mounts
sudo cp rar2fs@.service /etc/systemd/system/
sudo systemctl daemon-reload
```

`rar2fs@.service` is a template. One copy runs per folder you mount, each reading its
own small config file.

### 4. Add the server's address and login

Create `/etc/rar2fs/common.conf`:

```bash
sudo cp common.conf.example /etc/rar2fs/common.conf
sudo chmod 600 /etc/rar2fs/common.conf
sudo nano /etc/rar2fs/common.conf
```

Fill it in with the Windows PC's IP and the `WEBDAV_USER` / `WEBDAV_PASS` from its
`.env` file:

```ini
RCLONE_WEBDAV_URL=https://192.168.1.10:8765
RCLONE_WEBDAV_USER=rar2fs
RCLONE_WEBDAV_PASS=<see below>
RCLONE_CA_CERT=/etc/rar2fs/cert.pem
```

`cert.pem` is the server's certificate: copy `tls\cert.pem` from the Windows PC to
`/etc/rar2fs/cert.pem`. (The installer fetches it for you.)

rclone needs the password in its own "obscured" form. Generate it with:

```bash
rclone obscure 'your-password-here'
```

and paste the output as `RCLONE_WEBDAV_PASS`. (Obscured isn't encrypted - it just
keeps the password from being readable at a glance. That's why the file is
`chmod 600`.)

### 5. Choose where each folder goes

Create one file per folder in `/etc/rar2fs/mounts/`. The file name (without `.conf`)
is the mount's name.

- `REMOTE` is the folder on the server - the same name you see in the Windows drive,
  e.g. `tv` or `films/films-1`.
- `MOUNTPOINT` is where it appears on this server.

For example:

```bash
printf 'REMOTE=tv\nMOUNTPOINT=/mnt/media/tv\n'       | sudo tee /etc/rar2fs/mounts/tv.conf
printf 'REMOTE=films\nMOUNTPOINT=/mnt/media/films\n' | sudo tee /etc/rar2fs/mounts/films.conf
```

(`linux/mounts/` in this repo has these two files as examples you can copy instead.)

To see which folders the server has:

```bash
sudo bash -c 'set -a; . /etc/rar2fs/common.conf; rclone lsd :webdav:'
```

The mount point must be an empty folder (it's created if it doesn't exist).

#### Replacing an existing SMB/NFS mount

If Plex already reads these files from a network share, you can mount rar2fs at the
same path so Plex's library settings don't change. Remove the old mount first:

```bash
sudo umount /mnt/media/tv
sudo nano /etc/fstab        # put a # in front of that share's line
```

Otherwise both will try to use the same folder at boot.

### 6. Start the mounts

```bash
sudo systemctl enable --now rar2fs@tv rar2fs@films
```

`enable` makes them start at every boot. A mount only starts once the Windows PC's
server answers, and keeps retrying until it does, so Plex never sees an empty folder
just because the PC was slower to boot.

Check them:

```bash
findmnt -t fuse.rclone        # each mount should be listed
ls /mnt/media/tv | head
```

Folders that held RAR sets should now show the video file (e.g. `.mkv`) instead of
`.rar` / `.r00` files.

### 7. Point Plex at the folders

- **New paths:** edit the library in Plex (*Manage Library → Edit → Add folders*) and
  add the mount points.
- **Same paths as before:** nothing to change.

Then scan the library. The first scan takes longer than on a normal share, because
Plex reads inside every archive.

Files that Plex already knew keep their metadata and watch history. Video that was
inside RARs is new to Plex, so it's added as new items.

### Everyday use on Linux

| To... | Run on the Linux server |
|---|---|
| See a mount's status | `systemctl status rar2fs@tv` |
| See its logs | `journalctl -u rar2fs@tv -e` |
| Pick up changes right away | `sudo systemctl restart rar2fs@tv` |
| Add a folder | Add a `.conf` file, then `sudo systemctl enable --now rar2fs@<name>` |
| Remove a folder | `sudo systemctl disable --now rar2fs@<name>`, then delete its `.conf` |

**New or changed folders take up to a minute to show up.** The mounts cache folder
listings for a minute. Restart the mount to see changes immediately. To change the
cache time, edit `--dir-cache-time` in `/etc/systemd/system/rar2fs@.service` and run
`sudo systemctl daemon-reload`.

**The Windows PC must stay on.** Docker Desktop only starts after someone logs in to
Windows, so set the PC to log in automatically, or keep it logged in.

### Troubleshooting on Linux

Start with the check script. From the repo's `linux/` folder on the Linux server:

```bash
sudo sh doctor.sh
```

It changes nothing. It checks rclone and FUSE, the saved address and login, whether
the server answers and its certificate still matches, and every mount: enabled,
running, really mounted, not empty, and not also listed in `/etc/fstab`. If Plex runs
on that machine it also checks Plex's trash setting and that a library uses each
mount. Each line is `ok`, `CHECK` or `PROBLEM`, with the command that fixes it.

| Problem | Fix |
|---|---|
| `systemctl status` shows `401` or `Unauthorized` | Wrong user/password in `common.conf`. The password must be the `rclone obscure` output, not the plain password. |
| `connection refused` or timeouts | The Windows PC is off, the container isn't running (`docker ps` on Windows), or the firewall rule is missing. Re-run the `curl` test from step 1. |
| `directory is not empty` | Something is already in the mount point, often an old share that's still mounted. Check with `findmnt <path>`, unmount it, then restart the mount. |
| `x509: certificate ...` errors | The server's certificate doesn't match. Either this PC's address isn't in `TLS_HOSTS` on the Windows PC, or the certificate changed since `/etc/rar2fs/cert.pem` was copied. Fix `TLS_HOSTS` if needed, then run the installer again with `--url https://<windows-pc-ip>:8765` to fetch the current one. |
| `429 Too Many Requests` | Several wrong passwords were tried in a row, so new logins are refused for a short while. Fix the password in `common.conf`, wait a minute, restart the mount. |
| Plex can't see the files | Make sure the service file still has `--allow-other`. Without it, only root can read the mount. |
| Old folder layout still showing | Cached listing - `sudo systemctl restart rar2fs@<name>`. |
| Items marked *unavailable* in Plex | The Windows PC was off during a scan. Once it's back, scan again and they return - as long as trash emptying is off. |

## Running it on Linux

Everything above runs the container on a Windows PC. It runs on Linux just as well -
useful when the archives are on a Linux server or a NAS, and often the media server is
on that same machine. One script sets it all up. Clone the repo on the Linux machine,
then from its folder:

```bash
sudo sh linux/setup.sh
```

1. Checks Docker, the Docker Compose plugin and FUSE, and tells you what to install if
   one is missing. (Docker Engine: <https://docs.docker.com/engine/install/>.)
2. Asks which folders hold your media and what each should be called. A NAS share
   that is mounted on the machine is just another folder. Folders given the same name
   are merged, or kept side by side as subfolders - it asks.
3. Writes `.env` with a random password, and `docker-compose.override.yml` with your
   folders.
4. Builds and starts the container and waits until it is healthy.
5. If a firewall (ufw or firewalld) is on and other devices will connect, offers to
   open ports 8765-8767.
6. Offers to mount the unpacked folders on the same machine, under `/mnt/rar2fs` unless
   you choose elsewhere - so a media server running there reads them as ordinary
   folders. This uses the [installer](#quick-way-the-installer) described above,
   pointed at the machine itself.

It's safe to run again: it keeps an existing `.env`, and your folder list unless you
add `--force`. Without questions:

```bash
sudo sh linux/setup.sh --yes --folder /srv/media/films=films --folder /srv/media/tv=tv \
     --network --mount-at /mnt/rar2fs
```

`--network` lets other devices connect (the default is this machine only),
`--subfolders` keeps same-named folders side by side, `--no-mount` skips step 6,
`--user 1000:1000` picks the user the container runs as yourself, and `--no-start`
only writes the files. Shortened names are a Windows matter and aren't asked about;
if Windows PCs will open the drive from this server, add `--short-paths` (or
`SHORT_PATHS=1` in `.env`) for the [short-names view](#short-names-for-windows).

**What's different on Linux:**

- **The container runs as a user who can read your folders - the script works out
  who.** On Linux your folders keep their real permissions, and the container never
  runs as root. So instead of changing permissions on your media, the script picks an
  ordinary user who can already read all of it - you, or the folders' owner - and
  writes that to `.env` as `PUID` and `PGID`. Nothing about your files is touched.
  - If the owner of your folders changes later, run `sudo sh linux/setup.sh --force`
    again and it follows; `--user 1000:1000` chooses yourself.
  - If no single user can read every folder (two folders, each private to a different
    person), it picks whoever can read the most and tells you which folders are left
    out. Those appear on the drive but can't be opened; the status page marks them
    *no access*, and the setup check gives the fix.
  - Changing `PUID` on a setup that has already run also needs the saved history
    handed over or removed - the container says so, with the command, if it can't
    use it.
- **No drive letter, no tray icon.** Those are for Windows. On the machine itself use
  the mounted folders from step 6; other machines connect exactly as described under
  [Using it from other machines](#using-it-from-other-machines) - including Windows
  PCs, with the scripts in `windows\`.
- **A media server on the same machine** is reached from the container as
  `http://host.docker.internal:<port>` - for example
  `PLEX_URL=http://host.docker.internal:32400` or
  `JELLYFIN_URL=http://host.docker.internal:8096` - and its path map uses the mounted
  folders (`films=/mnt/rar2fs/films`). See
  [Telling your media server about new files](#telling-your-media-server-about-new-files).
- **SELinux** (Fedora, RHEL and relatives): if the container can't read your folders
  although the permissions are right, add `,z` to the end of their lines in
  `docker-compose.override.yml` (`:ro,z`) and run `sudo docker compose up -d`.

The Windows helper scripts have plain equivalents:

| To... | On Linux |
|---|---|
| Check the setup | `sudo docker exec rar2fs doctor --full`, and `sudo sh linux/doctor.sh` for the mounts |
| Update | `git pull && sudo docker compose up -d --build` |
| See whether anyone is watching | *In use now* on the status page |
| Change the processor limit while it runs | `sudo docker update --cpus 4 rar2fs` (and `CPU_LIMIT=4` in `.env` to keep it) |
| Add a login | `printf '%s' 'the-password' \| sudo docker exec -i rar2fs htpasswd -niB plex >> config/users.htpasswd`, then `sudo docker compose restart` |
| Change the folders | edit `docker-compose.override.yml`, then `sudo docker compose up -d` |
| Back up your setup | keep copies of `.env`, `docker-compose.override.yml`, `config/` and `tls/` |

The setup script has been tested on Docker's own Linux machine, from a fresh copy
through to a healthy container. Step 6 (mounting through systemd) and the firewall
step were not part of that run.

## Everyday use

| To... | Run |
|---|---|
| Add or remove a source | Edit `docker-compose.override.yml`, then `docker compose up -d` |
| Change a setting | Edit `.env` (see [Settings](#settings)), then `docker compose up -d` |
| See what it's doing | Open <https://localhost:8766/status.html> |
| Check your folders for problems | The **Run health report** button on that page |
| See container logs | `docker logs rar2fs` |
| Stop everything | `docker compose down` |
| Remove the auto-mount | `.\rar2fs.ps1 autostart off` |
| Change the drive letter | `.\rar2fs.ps1 autostart X: -Replace` |
| Have a second drive letter as well | `.\rar2fs.ps1 autostart K: -Add` |
| Find something, see what's new, spot duplicates | The [status page](#the-library-search-recently-added-duplicates-sizes) |
| Add a folder without a restart | `.\rar2fs.ps1 add-folder E:\Concerts` - see [Adding folders without a restart](#adding-folders-without-a-restart) |
| Update to a newer version | `.\rar2fs.ps1 update` - see [Updating](#updating) |
| Connect Plex on another Windows PC | `.\rar2fs.ps1 connect-plex` - see [Plex on another Windows PC](#plex-on-another-windows-pc) |
| Find out why something isn't working | `.\rar2fs.ps1 doctor` - see [Setup check](#setup-check) |
| See whether anyone is watching right now | `.\rar2fs.ps1 in-use`, or *In use now* on the status page - see [What's in use](#whats-in-use-and-restart-warnings) |
| Stop a scan from slowing the PC down | `.\rar2fs.ps1 limit half`, or *Processor limit* on the tray icon - see [If the PC slows down during scans](#if-the-pc-slows-down-during-scans) |
| Give an encrypted archive its password | `config\passwords.conf` - see [Password-protected archives](#password-protected-archives) |
| Save your setup, or move it to another PC | `.\rar2fs.ps1 backup` - see [Backup and restore](#backup-and-restore) |
| See at a glance whether it's healthy | The [tray icon](#tray-icon) |

The container answers on three ports, all with the same logins:

| Port | What | Address on this PC |
|---|---|---|
| 8765 | The drive | <https://localhost:8765> |
| 8766 | The status page | <https://localhost:8766/status.html> |
| 8767 | The drive with [shortened names](#short-names-for-windows), when `SHORT_PATHS=1` | <https://localhost:8767> |

From another device, use this PC's address in place of `localhost`. With `TLS=0` the
addresses start with `http://`.

The container restarts on its own with Docker Desktop. For a fully hands-off setup,
enable Docker Desktop → Settings → General → *Start Docker Desktop when you sign in*.

## Extras

### Status page

<https://localhost:8766/status.html> (or `https://<this-PC's-IP>:8766/status.html` from
another device), with the same login as the drive. Your browser will warn about the
self-signed certificate the first time; accept it once. It shows each folder, where it
comes from and whether it's mounted or has stopped,
[what is being read right now](#whats-in-use-and-restart-warnings), the result of the
[setup check](#setup-check), [what's on the drive](#the-library-search-recently-added-duplicates-sizes),
the unrar/rar2fs/rclone versions and whether newer ones exist, the last health report, recent
events (restarts, media-server scans, alerts) and [every setting](#settings) with its
current value.

The page is live: while you have it open it updates itself every few seconds, without
reloading, so a folder that stops or a report that finishes shows up straight away. A
red bar appears at the top if the container stops answering. When nobody is looking the
container only rebuilds the page once a minute, so a forgotten tab costs nothing - a tab
in the background pauses too.

**After a start or restart,** rar2fs reads the header of every archive once (the
*warm-up*, `-o warmup` in `RAR2FS_OPTS`), so later listings and media-server scans are
fast. While it runs, the page says *warming up*, with how many folders are ready and
which are still going; reading from the drive can be slow until then. Each folder that
finishes is noted under *Recent events*, with how long it took. A folder whose drive is
disconnected (nothing to read anywhere on it) is shown as *drive missing* instead of being
counted as finished. A folder that is simply empty, while other folders on the same drive
still have files, counts as finished. `status.json` has the same as `warmup` (`ready`, `total`, `warming`,
`missing`). rar2fs's own messages for each folder
are kept in `/tmp/rar2fs-log/` in the container, for troubleshooting.

The **Run health report** button starts a [health report](#health-report) without
opening a terminal. Choose *Everything* or a single folder first - one folder is much
quicker. The page shows *running* while it works and updates by itself when the result
is in. Only one report runs at a time.

**A page without a login.** By default every page needs the login. If you'd like
people on your network to see how things are without one - a tablet on the wall, the
rest of the household - set `STATUS_PUBLIC` in `.env` and run `docker compose up -d`.
The public page is at `https://<this-PC's-IP>:8766/public.html`, and the bare address
(`https://<this-PC's-IP>:8766/`) takes anyone who isn't logged in straight to it.

| `STATUS_PUBLIC=` | What anyone on your network can see |
|---|---|
| `off` (the default) | Nothing. Every page asks for the login. |
| `minimal` | One line: healthy or not, and how many folders are up. No names of any kind. |
| `full` | The status page, read-only: folders, what is being read and by which login, the library, recently added, duplicates, versions, the health report and recent events. |
| `everything` | All of the status page's information: what `full` shows, plus where each folder comes from, the details of the setup check, every setting, and the search box. `status.json` and `/metrics` open without a login too. |

Whichever you choose, the public page can't do anything: there are no buttons on it,
and starting a report or a scan, ignoring a problem and the logged-in status page all
still need the login. All of them update by themselves like the logged-in page.

How to choose:

- **`minimal`** gives away nothing but that the drive exists and whether it's well.
- **`full`** shows the household what's on the drive and who is watching what. It
  leaves out the settings (which name your logins and your media server), where each
  folder comes from, the details of the setup check (it says only how many there are)
  and search - things that describe your setup rather than your library.
- **`everything`** holds nothing back except the buttons. It is meant for a network you
  trust, or one that is kept apart from the rest (its own VLAN, say). Passwords, tokens
  and addresses that contain one are still never shown, on any page.

### What's in use, and restart warnings

**In use now** on the status page lists every file being read from the drive at this
moment: which file, which login, how far through it is and how fast it's being read.
Under it, *Browsing or scanning* shows who is listing folders and how busily - a media
server in the middle of a library scan shows up there with hundreds of listings a
minute. Together they answer "is someone watching, or is Plex just scanning?".

The same list protects you from cutting off a film. Before anything restarts the
container - `rar2fs.ps1 update`, `rar2fs.ps1 add-user`, `rar2fs.ps1 connect-plex`, making a drive visible
in `rar2fs.ps1 add-folder`, or *Restart container* on the tray icon - it checks, shows who is
reading what, and asks first. To look yourself:

```powershell
.\rar2fs.ps1 in-use
```

Things to know:

- **Give each device its own login** ([More logins](#more-logins)) and the list says
  who is who. On Docker Desktop every device can appear to come from the same
  address, so the login is what tells them apart.
- **Progress runs a little ahead** of what has actually been watched, because the
  drive reads ahead. On a small file it can show 100% almost at once.
- **A restart you start by hand** (`docker compose restart`, `docker compose up -d`)
  doesn't ask. Neither does the [automatic restart](#automatic-restart), which only
  happens when the drive has already stopped working.
- It's also in `status.json` (`reading_now`, `activity`) and as the
  `rar2fs_dock_reading_now` metric.

### Setup check

When something isn't right - a folder is missing from the drive, a network share is
empty, the container won't start - run:

```powershell
.\rar2fs.ps1 doctor
```

It changes nothing. It reads `.env` and the compose files, looks at every folder and
network share they name, asks the container what it sees, and prints one line per
check: `ok`, `CHECK` (worth a look) or `PROBLEM`, with what to do about it. Among the
things it catches:

- a Windows folder that doesn't exist or is misspelled (Docker quietly creates it, empty)
- a drive letter that Windows mapped to a NAS, which Docker can't see
- a network share that is defined at the bottom of the file but that no line under the
  service's `volumes:` uses, so it never appears on the drive
- a network share entry with no `device:`, or one Docker can't reach
- a network share whose address or login you changed after Docker first connected it -
  Docker keeps using the old one until the volume is removed, and the check gives you
  the exact commands
- folders you added to the file but haven't applied yet with `docker compose up -d`
- source folders that are empty or unreadable from inside the container
- an HTTPS certificate that is about to run out, the example password still in use,
  and Plex refresh settings that don't match your folders or that Plex turns down

The checks the container can do by itself also run all the time and show on the status
page under **Setup check**, in `status.json` (`setup_problems`, `setup_check`) and as
the `rar2fs_dock_setup_problems` metric.

### Automatic restart

If the [health check](#health-check) fails three times in a row, the container
restarts itself, which remounts everything. If that happens three times within an hour
it stops trying, so a problem a restart can't fix doesn't turn into a restart loop.
Set `AUTO_RESTART=0` in `.env` to turn it off.

It doesn't restart when the problem is a source drive that has gone away (unplugged,
or its power failed). A restart can't fix that, and on Docker Desktop the container
then can't start at all until the drive is back. Instead you get a "Drive disconnected"
message and the other folders keep working. When the drive is back, the tray icon
reconnects it within a couple of minutes. Without the tray, run `.\rar2fs.ps1 recover`.
It restarts Docker Desktop, which reconnects the drive, and the container comes back with it.

The status page is looked after separately: if it stops answering, only its own small
server is restarted, so the drive carries on undisturbed.

### Notifications

The container can message you when something needs attention, so you don't have to
check the status page. You get a message when:

- the container goes unhealthy, restarts itself, recovers, or gives up restarting
- the status page had to be restarted
- a newer unrar, rar2fs or rclone release is out (checked daily)
- the scheduled health report finds **new** problems (every `HEALTH_REPORT_DAYS` days,
  7 by default; problems it has already told you about aren't repeated)

Pick one of the services below, put its address in `.env` as `NOTIFY_URL`, and run
`docker compose up -d`. Without `NOTIFY_URL`, the same events still appear on the
status page.

**ntfy - notifications on your phone (simplest)**

1. Install the free **ntfy** app (iOS or Android). No account is needed.
2. In the app, tap **+** and subscribe to a topic name you make up. Make it long and
   random, e.g. `rar2fs-8f3k2x9q7` - anyone who knows the name can read the messages.
3. In `.env`:
   ```ini
   NOTIFY_URL=https://ntfy.sh/rar2fs-8f3k2x9q7
   ```

You can also read the messages in a browser at `https://ntfy.sh/<your-topic>`.

**Discord - messages in a channel**

1. In a server you manage, open the channel's settings → *Integrations* → *Webhooks* →
   *New Webhook* → *Copy Webhook URL*.
2. In `.env`:
   ```ini
   NOTIFY_URL=https://discord.com/api/webhooks/...
   ```

**Slack - messages in a channel**

1. Create an *Incoming Webhook* for the channel (Slack → *Apps* → *Incoming Webhooks*)
   and copy its URL.
2. In `.env`:
   ```ini
   NOTIFY_URL=https://hooks.slack.com/services/...
   ```

**Test it**

After `docker compose up -d`, send yourself a message:

```powershell
docker exec rar2fs notify "Test" "Hello from rar2fs-dock"
```

If the address is wrong or unreachable, the command prints
`notify: could not deliver to NOTIFY_URL`.

### The library: search, recently added, duplicates, sizes

The status page also knows what is on the drive.

- **Search.** The box at the top finds anything by name across every folder and drive,
  and tells you which folder it's in. It looks at the top two levels of each folder
  (a film or show, and the seasons or albums inside it).
- **Recently added.** The newest items, wherever they landed. The newest 20 are also
  an RSS feed at `https://<pc>:8766/recent.xml`, for a feed reader.
- **Duplicates.** Two lists: items with the *same name in more than one place* (the
  same release on two drives), and *different releases of the same title* (a 720p and
  a 1080p of one film, or one episode twice). The full list is linked from the page
  as `duplicates.txt`. In a merged folder it also finds copies that the merged view
  hides. Parts of one set (Disc1, Disc2) aren't counted as duplicates.
- **Sizes.** Press **Scan sizes** to measure everything: the total, the size of each
  folder, how much is in RAR archives, the largest items, and how much space the
  duplicates take. It also shows what unpacking everything would cost in disk space -
  which is what this project saves you.

The index of names is rebuilt every 10 minutes and takes a few seconds. The size scan
reads the size of every file, so it takes minutes on a large library (about five for
nine terabytes in 140,000 files, in testing); it runs when you press the button and
after each scheduled health report. Nothing here changes any file.

### Adding folders without a restart

Changing the folder list in `docker-compose.override.yml` restarts the container,
which pauses the drive - and Plex - for a minute. To add a folder while it keeps
running:

```powershell
.\rar2fs.ps1 add-folder E:\Concerts            # -> Y:\concerts
.\rar2fs.ps1 add-folder E:\More-TV -Name tv    # joins the existing tv folder
.\rar2fs.ps1 remove-folder concerts
.\rar2fs.ps1 folders
```

Docker can't attach a new Windows folder to a container that is already running, so
this works through whole drives. Once a drive is visible to the container (read-only,
at `/drives/<letter>`), any folder on it can be added or removed in seconds, and the
other folders aren't touched. The first time you add a folder from a drive, the script
offers to make that drive visible; that needs one restart, and none after it.

Two things to know. Making a drive visible lets the container read all of it, although
only the folders you add are ever served. And folders on a NAS can't be added this way;
they go in `docker-compose.override.yml` as network shares.

Folders added like this are listed in `config\folders.conf`, one per line
(`concerts = /drives/e/Concerts`). You can edit that file by hand and then run
`docker exec rar2fs mount-folders reload`.

A folder added this way is treated like any other: it's in the search, duplicates and
sizes, the [health report](#health-report) and the setup check cover it, and
[instant Plex refresh](#telling-your-media-server-about-new-files) watches it - give
it an entry in `PLEX_PATH_MAP` like the rest (`concerts=/mnt/media/concerts`).

### Tray icon

A coloured dot next to the clock shows the state at a glance: green for healthy, red
for unhealthy, amber while starting, grey when the container isn't answering (Docker
Desktop not running, usually). A notification pops up when the state changes.

```powershell
.\rar2fs.ps1 tray on       # start it now and at every login
.\rar2fs.ps1 tray off
```

Right-click it for: the current state, *Open status page*, *Open drive*, *Remount
drive*, *Restart container* (which asks first if something is being read) and
*Processor limit*, which caps how much of the processor the container may use,
[without a restart](#if-the-pc-slows-down-during-scans).
Double-click opens the status page. The menu follows
Windows' light or dark app mode. The setup wizard
offers to install it. Windows may tuck new icons behind the **^** arrow; drag it out
next to the clock to keep it in view.

### Updating

```powershell
.\rar2fs.ps1 update
```

One command: it pulls the latest version, rebuilds and restarts the container, waits
until it's healthy, remounts the drive if that's needed, and tells you if other
devices need anything (new files for a Linux machine, or a new certificate). If
something is being read from the drive it says so and asks before going on; `-Force`
skips the question.

You don't have to watch for new versions: once a day the container compares its own
version (the `VERSION` file) with the one on GitHub. When yours is behind, the
status page's *Versions* table says *update available* on the *rar2fs-dock (this
setup)* row, and you get a notification if `NOTIFY_URL` is set. On Linux, update with
`git pull` and then `docker compose up -d --build`.

**From the status page:** when an update is available, the *Versions* section has an
**Update now** button (on the logged-in page only). The container can't rebuild
itself - that would mean giving it control of Docker, and with it of the whole PC - so
the button only leaves a request, and the [tray icon](#tray-icon) on the Windows PC
carries it out within a minute with `rar2fs.ps1 update`. The drive goes away for a
minute or two meanwhile. If something is being read from the drive, nothing is changed
and you get an *Update postponed* message instead; press it again later. The outcome
(*Updated*, or *Update failed* with the reason) appears under *Recent events* and is
sent to `NOTIFY_URL`; the full output is in `update.log` next to `rar2fs.ps1`. Without
the tray, or on Linux, the button does nothing - update by hand as above.

If you're coming from a version that kept your folders in `docker-compose.yml`, it
first moves them into `docker-compose.override.yml` - your network shares too - so
the update can't overwrite them. Your old file is kept as
`docker-compose.yml.before-update`.

### Backup and restore

```powershell
.\rar2fs.ps1 backup                        # a zip in your Documents folder
.\rar2fs.ps1 backup -To D:\Backups
.\rar2fs.ps1 restore <the zip>
```

The backup holds everything that is yours: `.env`, your folder list, extra logins,
folders added without a restart, and the HTTPS certificate. It contains passwords and
a private key, so keep it somewhere private.

To move to another PC: clone the repo there, run `rar2fs.ps1 restore`, then
`.\rar2fs.ps1 setup`, which keeps the restored files and does the rest. Because the
certificate comes along, other devices keep working without being set up again -
provided the new PC has the same address.

### Dashboards and monitoring

The status page's information is also available in forms other programs can read, on
the same port and with the same login:

| Address | What | For |
|---|---|---|
| `https://<pc>:8766/status.json` | Everything on the status page, as JSON | Homepage, Home Assistant, Uptime Kuma, any dashboard with a JSON widget |
| `https://<pc>:8766/metrics` | The numbers, in Prometheus format | Prometheus and Grafana |

**Logging in.** Both accept the usual user name and password. For apps that can't send
those, set a token in `.env` and add it to the address:

```ini
STATUS_TOKEN=pick-a-long-random-string
```

`https://<pc>:8766/status.json?token=pick-a-long-random-string`

The token can only read those two addresses and the RSS feed (`/recent.xml`).

**The certificate.** With HTTPS on, the app has to accept the container's self-signed
certificate. Most have a switch for it ("ignore TLS errors", `verify_ssl: false`), or
can be given `tls\cert.pem` to trust.

**A heartbeat, for when the whole PC is down.** Everything above stops answering if
this PC is off or Docker isn't running, and nothing inside the container can tell you
that. A heartbeat turns it around: the container pings an outside service every minute
while it's healthy, and that service alerts you when the pings stop.

```ini
HEARTBEAT_URL=https://uptime.example.com/api/push/abc123?status=up&msg=OK
```

- **Uptime Kuma:** add a monitor of type *Push*, set its heartbeat interval to 60
  seconds, and copy the push URL it shows.
- **Healthchecks.io:** create a check with a 1-minute period and copy its ping URL
  (`https://hc-ping.com/...`).

With either of those, an unhealthy container also reports "down" straight away, with
the reason. Any other URL is simply fetched once a minute while healthy.

**Examples.** Replace the address and token with your own.

*Homepage* (`services.yaml`) - up to four fields:

```yaml
- rar2fs-dock:
    href: https://192.168.1.10:8766/status.html
    widget:
      type: customapi
      url: https://192.168.1.10:8766/status.json?token=YOUR_TOKEN
      refreshInterval: 60000
      mappings:
        - field: health
          label: Status
        - field: folders_mounted
          label: Folders up
        - field: updates_available
          label: Updates
        - field: report_problems
          label: Problems
```

Homepage checks certificates; give it the container's by setting
`NODE_EXTRA_CA_CERTS` to a copy of `cert.pem` in Homepage's own container.

*Uptime Kuma* - besides the push monitor above, an *HTTP(s) - Keyword* monitor on
`https://192.168.1.10:8766/status.json?token=YOUR_TOKEN` with the keyword
`"healthy": true` and *Ignore TLS/SSL errors* switched on.

*Prometheus* (`prometheus.yml`):

```yaml
scrape_configs:
  - job_name: rar2fs-dock
    scheme: https
    metrics_path: /metrics
    params:
      token: [YOUR_TOKEN]
    tls_config:
      ca_file: /etc/prometheus/rar2fs-cert.pem   # a copy of tls\cert.pem
    static_configs:
      - targets: ["192.168.1.10:8766"]
```

*Home Assistant* (`configuration.yaml`):

```yaml
sensor:
  - platform: rest
    name: rar2fs-dock
    resource: https://192.168.1.10:8766/status.json?token=YOUR_TOKEN
    value_template: "{{ value_json.health }}"
    json_attributes:
      - folders_mounted
      - folders_total
      - updates_available
      - report_problems
    verify_ssl: false
    scan_interval: 60
```

Fields in `status.json`: `health` (`healthy`, `unhealthy` or `starting`), `healthy`
(true/false), `detail` (which check failed), `folders_total`, `folders_mounted`,
`updates_available`, `reading_now`, `setup_problems`, `report_problems` (without the
ones you [ignored](#health-report)), `restarts_last_hour`,
`library_items`, `library_bytes`, `duplicates`, `started` and `generated` (times, in
seconds since 1970), and the full lists under `folders`, `activity`, `setup_check`,
`versions`, `report`, `settings` and `events`.

### Updates for unrar, rar2fs and rclone

Two parts are worth keeping current: unrar, which reads untrusted archives, and
rclone, the server your other devices talk to. When the status page (or a
notification) says a newer version of one is out:

1. In the `Dockerfile`, change `UNRAR_VERSION`, `RAR2FS_VERSION` or `RCLONE_VERSION`
   at the top.
2. Update the matching `..._SHA256` line. For unrar, get the new value with:
   ```powershell
   curl.exe -sL https://www.rarlab.com/rar/unrarsrc-<version>.tar.gz | docker run --rm -i debian:trixie-slim sha256sum
   ```
   For rclone there are two lines, one per kind of processor. Both values are listed
   at `https://downloads.rclone.org/v<version>/SHA256SUMS`, next to
   `rclone-v<version>-linux-amd64.zip` and `...-linux-arm64.zip`.
3. `docker compose up -d --build`

The build fails if a hash doesn't match the download, so a typo can't slip through.

**The rest of the image** is Debian packages, which get their fixes when the image is
rebuilt: `docker compose build --pull` and then `docker compose up -d`. If a scanner
such as Docker Scout still lists findings afterwards, see
[Security](#security) for what remains and why.

### HTTPS

The drive and the status page use HTTPS by default, so the password and your file
names can't be read by other devices on the network.

- **The certificate is made by the container** the first time it starts, and kept in
  `tls\` (gitignored). Its fingerprint is printed at every start - see
  `docker logs rar2fs`.
- **It's self-signed,** so nothing trusts it automatically. The scripts in this repo
  handle that: the Windows scripts trust `tls\cert.pem`, and the Linux installer
  downloads it and shows you the fingerprint to compare. Browsers show a warning you
  accept once.
- **`TLS_HOSTS` in `.env` lists the addresses in the certificate.** It always covers
  `localhost`. Add this PC's IP address or name for other devices
  (`TLS_HOSTS=192.168.1.10,mypc.lan`). Changing it creates a new certificate, and
  other devices then need the new `cert.pem`.
- **To use your own certificate,** put it in `tls\cert.pem` and `tls\key.pem`.

**Turning it off.** Some players and devices can't work with a self-signed
certificate. For plain HTTP, put this in `.env` and run `docker compose up -d`:

```ini
TLS=0
```

Addresses then start with `http://`. Run `.\rar2fs.ps1 autostart` again on this PC,
and the Linux installer with the `http://`
address on Linux machines. On a home network you trust this is a reasonable choice;
anywhere else, keep HTTPS on.

**Upgrading from a version where HTTPS was off by default:** every device has to
switch at the same time. Set `TLS_HOSTS`, run `docker compose up -d`, then:

1. **This PC:** `.\rar2fs.ps1 autostart`.
2. **Linux machines:** `sudo sh install.sh --url https://<this-PC's-IP>:8765 --user
   <user> --pass '<password>'`, then `sudo systemctl restart 'rar2fs@*'`.
3. **Other Windows PCs:** copy the new `tls\cert.pem` over and use the `https://`
   address.

To put that off, set `TLS=0` for now.

### Short names for Windows

Many Windows programs fail on paths longer than 260 characters ("path too long", "file
not found", or the file simply won't open). Release folders nested inside each other
get there quickly. Turn this on and the container offers a second view of the same
files, on port 8767, in which no path is too long:

```ini
SHORT_PATHS=1
```

Put that in `.env`, then run `docker compose up -d`.

- **Only names that need it change.** A path that already fits is shown exactly as it
  is. Nothing on disk is renamed.
- **Folders are shortened, not files.** The file name is what players and Plex go by,
  so it stays whole. The folder it sits in gives up the room instead:

  ```
  before  ...Sailing.League.2026\Northern.Lakes.Sailing.League.2026.Round.3.Pine.Harbor.Highlights.1080p.WEB.H264-GRP\<file>
  after   ...Sailing.League.2026\Round.3.Pine.Harbor.Highlights.1080p~aa37\<file, unchanged>
  ```

  The part of a folder's name that just repeats its parent folder goes first, then the
  end is cut. The 4-character tag after `~` keeps every name unique.
- **A file is only shortened as a last resort,** when its folders can't make enough
  room - typically a very long name several folders deep. It keeps its extension, and
  files that belong together (`movie.mkv`, `movie.srt`, `movie.nfo`) keep matching names.
- **The normal view on port 8765 is unchanged.** Keep using it for anything on Linux
  or Mac: they have no such limit.

**Using it:**

- **This PC:** once `SHORT_PATHS=1` is in `.env`, the mount scripts use the short view
  by themselves. Run `.\rar2fs.ps1 autostart` again to switch the drive over. Add
  `-Original` to keep the full names on this PC.
- **Other Windows PCs:** use port 8767 in the address, e.g.
  `.\windows\mount.ps1 -Url https://<this-PC's-IP>:8767` (see
  [Connecting another Windows PC](#connecting-another-windows-pc)). It uses the same
  certificate, login and guess-throttling as the normal drive. `rar2fs.ps1 connect-plex`
  picks this port by itself when `SHORT_PATHS=1`.

The limit is `MAX_PATH` in `.env`: 230 characters by default, counted from the
drive's root, which leaves room for the drive letter or a network name in front.
Lower it if programs still complain. Reading through this view is as fast as the normal one.

### Health report

Lists problems in your source folders: empty folders, RAR sets with parts missing,
RAR parts with no main `.rar`, and folders whose archives couldn't be opened (broken,
incomplete or password-protected). It only reads; nothing is changed.

```powershell
docker exec rar2fs health-report              # everything (can take a while)
docker exec rar2fs health-report tv/tv-1      # one folder
```

You can also start it from the **Run health report** button on the
[status page](#status-page).

A full report also runs by itself every `HEALTH_REPORT_DAYS` days (7 by default;
`HEALTH_REPORT_DAYS=0` in `.env` turns that off), starting about an hour after the container is
first created. A full report you start yourself counts, so the schedule runs from the
most recent one. The latest result is on the status page, and new problems found by a
scheduled report are sent as a notification if you've set that up.

A set that is only missing its *last* parts can't be spotted from file names, so it
won't be listed.

**Reviewing and ignoring problems.** *Review the problems* on the status page opens a
list of everything the last report found, grouped by kind and by folder. Each line has
an **Ignore** button for the ones you know about and don't intend to fix - a sample
folder that is meant to be empty, an archive you don't have the password for. An
ignored problem is no longer counted on the status page, in `status.json` or in the
metrics, and is never sent as a notification. *Stop ignoring* at the bottom of the list
undoes it. If an ignored problem gets fixed it is forgotten, so it is reported afresh
should it ever come back.

### Health check

Every minute the container checks that every mount it made still answers - each
folder, each layer underneath it, and the short-names view if that's on - and that the
drive's server responds. `docker ps` shows `(healthy)` or `(unhealthy)` next to it,
and the status page shows which check failed and marks that folder *stopped*. See
[Automatic restart](#automatic-restart) for what happens next. An empty folder is fine,
and so is a source folder that was deleted or renamed while the container runs: the page
marks it *source gone* and the setup check says so, but it doesn't make the container
unhealthy (put the folder back and restart to pick it up again).

### Archives inside archives (subtitles)

Scene releases often pack subtitles as a RAR inside a RAR
(`Subs/x.subs.rar` → `x.idx` + `x.rar` → `x.sub`). With `NESTED_RAR=1` (the default)
both levels are opened, so `Subs/` shows the `.idx` and `.sub` files. It costs roughly
15% of read speed; set `NESTED_RAR=0` in `.env` to turn it off.

### Hiding clutter

`HIDE` in `.env` is a `;`-separated list of files and folders to leave out of the
drive. By default it hides `.sfv` files, `Sample` and `Proof` folders,
Windows/Mac thumbnail files and NAS recycle bins. Names match in any folder and ignore
upper/lower case; `Sample/**` means "a folder called Sample and everything in it".
Put `HIDE=` (with nothing after it) in `.env` to show everything.

### More logins

The login in `.env` always works. To give another person or device its own login:

```powershell
.\rar2fs.ps1 add-user plex 'some-password'
```

Logins are stored (hashed) in `config\users.htpasswd`, which is gitignored. To revoke
one, delete its line and run `docker compose restart`.

### Telling your media server about new files

A media server can't detect changes on a network mount by itself, so new files normally
wait for its next scheduled scan. Set this up in `.env` and the container will watch
your source folders and tell the server to scan just the folder that changed. It works
with **Plex**, **Jellyfin** and **Emby** - any one, or several at once.

Each needs three things: where it answers, a token or key, and where each of your
folders is on that machine.

**Plex on Linux** (another machine):

```ini
PLEX_URL=http://192.168.1.20:32400
PLEX_TOKEN=xxxxxxxxxxxxxxxxxxxx
PLEX_PATH_MAP=tv=/mnt/media/tv;films=/mnt/media/films
```

**Plex on this Windows PC** (`Y:` being the rar2fs drive):

```ini
PLEX_URL=http://host.docker.internal:32400
PLEX_TOKEN=xxxxxxxxxxxxxxxxxxxx
PLEX_PATH_MAP=tv=Y:\tv;films=Y:\films
```

**Jellyfin:**

```ini
JELLYFIN_URL=http://192.168.1.20:8096
JELLYFIN_API_KEY=xxxxxxxxxxxxxxxxxxxx
JELLYFIN_PATH_MAP=tv=/mnt/media/tv;films=/mnt/media/films
```

**Emby:**

```ini
EMBY_URL=http://192.168.1.20:8096
EMBY_API_KEY=xxxxxxxxxxxxxxxxxxxx
EMBY_PATH_MAP=tv=/mnt/media/tv;films=/mnt/media/films
```

Then run `docker compose up -d`.

- **The address** (`..._URL`): where the server answers. For a server on the same PC as
  the container use `host.docker.internal`, not `localhost`.
- **`PLEX_TOKEN`:** in Plex Web, open any item → **⋯** → *Get Info* → *View XML*. The
  token is the `X-Plex-Token=...` value at the end of the address bar.
  (`rar2fs.ps1 connect-plex` fetches one for you.)
- **`JELLYFIN_API_KEY`:** Jellyfin → *Dashboard* → *API Keys* → **+**.
- **`EMBY_API_KEY`:** Emby → *Settings* → *API Keys* → *New API Key*.
- **The path map** (`..._PATH_MAP`): where each folder is on that server, as
  `<folder on the drive>=<path on the server>`, separated by `;`. Use the same paths
  the server's libraries use. **Don't put quotes around it** - inside quotes, `\t` in
  `Y:\tv` is read as a tab. `Y:/tv` works too.
- **With `SHORT_PATHS=1`,** a server on Windows sees shortened folder names, and the
  container asks for those automatically. If you mounted that drive with `-Original`,
  add `PLEX_SHORT_NAMES=0` (or `JELLYFIN_SHORT_NAMES=0`, `EMBY_SHORT_NAMES=0`) to
  `.env` so it asks for the full names instead.

It checks once a minute and waits until a folder has stopped changing, so a new
download reaches the server about 2-3 minutes after it finishes. `docker logs rar2fs`
shows a `media-refresh:` line for every request, and each one appears under *Recent
events* on the status page. If a server is switched off, it is told when it's back.
Leave a server's token or key empty to turn it off.

Plex is asked to scan one folder of one library. Jellyfin and Emby are told "this path
changed" and work out the library themselves. The Jellyfin and Emby support has been
tested against stand-in servers that record what they are sent, not yet against real
ones - `.\rar2fs.ps1 doctor` checks that yours accepts the address and key.

### Password-protected archives

rar2fs can open encrypted archives if it is given the password. Put them in a file
called `config\passwords.conf`, one per line:

```
# <archive file name> = <password>
Secret.Film.rar = open-sesame
Some.Show.S01*.rar = another password
```

- **The name is the archive's first file,** without its folder: `name.rar`, or
  `name.part01.rar` for a set split that way.
- **`*` stands for anything,** so one line can cover a whole season, or `*.rar` every
  archive you have. Names with `*` are looked up when the container starts, which
  takes a while on a very large library.
- **Then restart:** `docker compose restart`. Passwords are read when the folders are
  mounted.

The status page shows how many archives have a password, and the
[setup check](#setup-check) points out lines it couldn't use and names that match
nothing. Archives whose password is missing or wrong stay listed in the
[health report](#health-report) under *could not be opened*.

The passwords are kept in plain text, in that file and in a copy inside the container
that only the container's own user can read - rar2fs has no other way. The file is
gitignored and is included in [backups](#backup-and-restore). An archive whose name
contains `]` can't be given a password this way; put the password in a file next to
it instead, with the same name and the extension `.pwd`, which rar2fs also reads.

## Settings

Every setting lives in one file: `.env`. It is yours alone and never committed. Copy
`.env.example` to start - it lists all of these with their defaults. After a change,
run `docker compose up -d`.

The status page shows every setting with its current value and whether you changed
it, under **Every setting** (passwords and tokens are hidden).

| Setting | What it does | Default |
|---|---|---|
| `WEBDAV_USER`, `WEBDAV_PASS` | The login for the drive and the status page. Required. | - |
| `NAS_USER`, `NAS_PASS` | Login for network shares, if you use any | - |
| `TLS_HOSTS` | Addresses or names other devices use to reach this PC, for the [HTTPS](#https) certificate | this PC only |
| `TLS` | `0` turns [HTTPS](#https) off | `1` (on) |
| `BIND` | `127.0.0.1` lets [only this PC](#keeping-it-to-this-pc-only) connect | all of your network |
| `LOGIN_GUESS_LIMIT` | Wrong logins allowed in 10 seconds before new logins are refused for a while | `5` |
| `SHORT_PATHS` | `1` turns on the [short-names view](#short-names-for-windows) | `0` (off) |
| `MAX_PATH` | Longest path in the short-names view | `230` |
| `NESTED_RAR` | Open [archives inside archives](#archives-inside-archives-subtitles) | `1` (on) |
| `HIDE` | Files and folders to [leave out of the drive](#hiding-clutter) | `.sfv`, samples, recycle bins... |
| `PLEX_URL`, `PLEX_TOKEN`, `PLEX_PATH_MAP` | [Tell Plex about new files](#telling-your-media-server-about-new-files) | off |
| `JELLYFIN_URL`, `JELLYFIN_API_KEY`, `JELLYFIN_PATH_MAP` | The same for Jellyfin | off |
| `EMBY_URL`, `EMBY_API_KEY`, `EMBY_PATH_MAP` | The same for Emby | off |
| `PLEX_SHORT_NAMES`, `JELLYFIN_SHORT_NAMES`, `EMBY_SHORT_NAMES` | Whether that server reads the short-names view: `auto`, `1` or `0` | `auto` |
| `PLEX_POLL_SECONDS`, `PLEX_SETTLE_SECONDS`, `PLEX_WATCH_DEPTH` | Timing for all three media servers: how often to look, how long to wait after the last change, how many folder levels to watch | `60`, `90`, `4` |
| `NOTIFY_URL` | Where to send [notifications](#notifications) | none |
| `HEARTBEAT_URL` | A URL to ping every minute while healthy - see [Dashboards and monitoring](#dashboards-and-monitoring) | none |
| `STATUS_TOKEN` | A read-only token for `status.json`, `/metrics` and the RSS feed | none |
| `STATUS_PUBLIC` | A [status page without a login](#status-page): `off`, `minimal`, `full` or `everything` | `off` |
| `AUTO_RESTART` | [Restart](#automatic-restart) after three failed health checks | `1` (on) |
| `HEALTH_REPORT_DAYS` | Days between scheduled [health reports](#health-report); `0` = never | `7` |
| `LIBRARY_INDEX_MINUTES` | Minutes between rebuilds of the [library](#the-library-search-recently-added-duplicates-sizes) index | `10` |
| `PUID`, `PGID` | Linux hosts: the user and group the container runs as, so it can read your folders - see [Running it on Linux](#running-it-on-linux). Never root. | `1000`, `1000` |
| `CPU_LIMIT`, `MEMORY_LIMIT` | Ceilings for the container - see [If the PC slows down during scans](#if-the-pc-slows-down-during-scans) | none |
| `RAR2FS_OPTS` | Options passed to rar2fs. The defaults speed up large multi-part sets and pre-read archives at start-up. | `--seek-length=1 -o warmup` |
| `SLOW_DRIVES` | Windows drive letters (`H,I`) of slow single disks, such as USB portables. Folders on them warm up one archive at a time, so the warm-up doesn't make everything else on that drive crawl. A folder with parts on such a drive counts as a whole. | (none) |
| `NO_WARMUP` | Folders (`mp3,flac`) to leave out of the start-up warm-up, for big folders with few or no archives: walking every file costs a long time and buys almost nothing there. Archives in them still open as normal, the first one just takes a moment longer. | (none) |
| `DIR_CACHE_TIME` | How long the drive remembers a folder's listing before looking again | `15s` |
| `RCLONE_OPTS` | Extra options for the WebDAV server, for the rare case you need one | none |
| `APPARMOR_PROFILE` | Linux hosts only - see [Security](#security) | `unconfined` |

Three things have files of their own, all gitignored:

- **Your folders:** `docker-compose.override.yml` - see
  [Setup, step 1](#1-choose-your-source-folders).
- **Extra logins:** `config\users.htpasswd` - see [More logins](#more-logins).
- **Archive passwords:** `config\passwords.conf` - see
  [Password-protected archives](#password-protected-archives).

**Coming from an older version?** Some of these used to be set by editing
`docker-compose.yml`. If you changed that file, `rar2fs.ps1 update` will stop and say so:
move your values into `.env` (the names are the same), then run
`git checkout -- docker-compose.yml` and update again.

## If the PC slows down during scans

A media server's first scan of a large library reads inside every archive, and that can
use every processor core the PC has for a long time. Three things share the work, and
each has its own remedy. Start with the first.

**1. Give the container a ceiling.** In `.env`:

```ini
CPU_LIMIT=4
MEMORY_LIMIT=4g
```

then `docker compose up -d`. Or change the processor limit **while it runs**, with no
restart and nothing interrupted - useful in the middle of a scan:

```powershell
.\rar2fs.ps1 limit            # show the limit now
.\rar2fs.ps1 limit 4          # at most 4 cores
.\rar2fs.ps1 limit half       # half of what Docker has (also: quarter)
.\rar2fs.ps1 limit none       # no limit
```

It takes effect at once and is saved to `.env` as `CPU_LIMIT`, so it's still there
after a restart (add `-NoSave` for a change that only lasts until then). The
[tray icon](#tray-icon)'s *Processor limit* menu does the same with one click: it lists
"No limit" and then every number of cores the PC has, with a tick on the one in force. The
memory limit can't be changed this way; Docker only applies it at a restart.

`CPU_LIMIT` is a number of processor cores (halves work:
`1.5`). About half of what the PC has leaves it comfortable to use; Task Manager →
*Performance* → *CPU* shows the count as *Logical processors*. Scans take longer in
exchange - the work is spread out, not reduced. `MEMORY_LIMIT` is rarely needed; if
you set it, don't go below `2g`, or the container may be stopped when it runs out.

**2. Give Docker itself a ceiling.** On Windows the container lives inside Docker's
own small virtual machine, which Task Manager shows as *Vmmem*. If that is what's
busy, limit the whole machine: create a file called `.wslconfig` in your user folder
(`C:\Users\<you>\.wslconfig`) containing

```ini
[wsl2]
processors=4
memory=8GB
```

then quit Docker Desktop, run `wsl --shutdown` in PowerShell and start Docker Desktop
again. This applies to everything Docker runs, not only rar2fs-dock.

**3. Slow the scan down at its source.** The ceilings above don't cover the media
server itself or the drive on its side, and both work hard during a scan. In Plex:
*Settings → Library*, turn off *Generate video preview thumbnails*, *Generate intro
video markers* and *Generate chapter thumbnails* for now (or set them to run *as a
scheduled task* at night), and scan one library at a time instead of all at once.
Those extras read every file from start to finish, which through archives is far
more work than the scan itself.

To see who is doing what while it's slow: *In use now* on the
[status page](#whats-in-use-and-restart-warnings) shows what the media server is
reading and how busily it is listing folders, and `docker stats rar2fs` shows how much
processor and memory the container is using against its ceiling.

## Keeping it to this PC only

If no other device needs it, put this in `.env` and run `docker compose up -d`:

```ini
BIND=127.0.0.1
```

Other machines can't connect at all after that, and no firewall rule is needed. A
password in `.env` is still required. The setup wizard sets this for you unless you
say other devices will connect.

## Troubleshooting

Start with `.\rar2fs.ps1 doctor` - see [Setup check](#setup-check). It finds most of
the mistakes below by itself and says how to fix them.

- **The PC becomes sluggish or locks up while a media server scans** - see
  [If the PC slows down during scans](#if-the-pc-slows-down-during-scans).
- **The drive letter doesn't appear after logging in** - it waits for the container.
  Check that Docker Desktop is running (`docker ps`). Running
  `.\rar2fs.ps1 mount` in a window shows what it's waiting for.
- **The drive is empty or shows an error** - the container stopped after the drive was
  mounted. Check `docker ps`; the drive recovers on its own once the container is up.
- **The container won't start: "error while creating mount source path ... file exists"** -
  a drive it uses was disconnected. Reconnect the drive, then run `.ar2fs.ps1 recover`.
- **A newly added folder is empty on the drive** - the drive caches folder listings for
  1 minute. Wait a minute and refresh.
- **"Sorry, there was a problem mounting the file" when opening an ISO** - Windows'
  built-in ISO mounting only works on local disks and normal Windows shares, not on
  this drive. Use [WinCDEmu](https://wincdemu.sysprogs.org/) (free) instead: right-click
  the ISO → *Select drive letter & mount*. 7-Zip and WinRAR can also open ISOs directly.
- **"Path too long", or a file with a long name won't open** - see
  [Short names for Windows](#short-names-for-windows).
- **A source folder is missing** - check `docker logs rar2fs` for its `rar2fs:` line,
  and make sure the path in `docker-compose.override.yml` exists. If the status page shows the
  folder as *stopped*, the container will restart itself within a few minutes to bring
  it back; `docker compose restart` does it straight away.
- **The drive stopped working after changing `TLS`, `TLS_HOSTS` or `SHORT_PATHS`** -
  the login task remembers how it was set up. Run `.\rar2fs.ps1 autostart` again so
  it picks up the new setting.
- **The browser warns that the connection isn't private** - expected: the container
  made its own certificate. Choose *Advanced* → *Proceed*. A new warning appears
  whenever the certificate is recreated, for example after changing `TLS_HOSTS`.
- **Another device says the certificate is invalid or doesn't match** - the address it
  connects to isn't in the certificate. Add it to `TLS_HOSTS` in `.env`, run
  `docker compose up -d`, and give that device the new `tls\cert.pem`.
- **"429 Too Many Requests"** - several wrong passwords were tried in a short time, so
  logins that haven't worked before are refused for a while. Devices already
  connected aren't affected. Check the password and try again after a minute.
- **The status page times out or won't load** - make sure the address starts with
  `https://` (or `http://` if you set `TLS=0`) and ends in `/status.html`. If it
  stops answering, the container restarts it by itself within a couple of minutes.
- **Drive letter already in use** - `mount.ps1` stops with an error; pick another with `-Drive`.
- **Port 8765 already in use** - change the left side of `8765:8080` in
  `docker-compose.yml` and pass the new address with `-Url https://localhost:<port>`.

## Security

- **Your drives are read-only, and stay that way.** FUSE requires the container to have
  the `SYS_ADMIN` capability, which would normally let root inside it remount `:ro`
  folders as writable. To prevent that, nothing in the container runs as root:
  rar2fs, mergerfs and rclone run as an unprivileged user with no capabilities. Only
  the small setuid `fusermount` helpers use `SYS_ADMIN`, and only to create the mounts.
  Every other program in the image that could raise its own privileges (`su`,
  `passwd`, `mount` and so on) has that ability removed. `PUID` can choose which
  ordinary user that is; the container refuses to start as root. (To let it run as
  a user it has never heard of, the container may add a line to its own list of user
  names. With those programs disarmed, nothing can use that list to gain anything.)
- **Password required.** The server is open to your local network, so it always
  needs the login from `.env`. Compose refuses to start without one. Traffic is
  encrypted with [HTTPS](#https) unless you turn that off. Either way, don't expose
  the ports to the internet - for access away from home, use a VPN such as Tailscale.
  To shut out other machines entirely, see
  [Keeping it to this PC only](#keeping-it-to-this-pc-only).
- **The status page uses the same logins** as the drive, on port 8766. It shows your
  folder names and source paths, so it's password-protected too. Wrong passwords are
  slowed to about two guesses a second, its three actions (starting a health report,
  starting a size scan, ignoring a problem) are only accepted from the page itself,
  and it can't be embedded in another site. Anyone with a login can see who is reading
  what under *In use now*; if that matters, keep the logins to people you'd tell anyway.
- **The public page is off unless you turn it on,** and can only be looked at. With
  `STATUS_PUBLIC=minimal` anyone on your network can learn that the drive exists and
  whether it is healthy. With `full` they can also see your folder names, what is on
  the drive and which login is reading what - but not your settings or your source
  paths. With `everything` they see those too: login names, source paths, your media
  server's address and the rest of the settings, which is useful to someone trying to
  get in - so keep it to a network you trust or one kept apart from the rest. No
  setting lets anyone start an action without the login, and passwords and tokens are
  never shown. See [Status page](#status-page).
- **The status token is read-only.** If you set `STATUS_TOKEN`, it can fetch
  `status.json`, `/metrics` and the RSS feed and nothing else: not the page, not the
  report, and it can't start anything. It travels in the address, so treat it like a password and
  keep HTTPS on.
- **Password guessing is slowed down** on the drive as well. A login that has worked
  is remembered and always let through. After more than five wrong logins in ten
  seconds, logins that haven't worked before are refused for a while, so devices
  already connected never notice and nobody can be locked out. Still use a long,
  random password: `change-me` in `.env.example` is only a placeholder.
- **Where the secrets are.** `.env` holds the drive's password in plain text, plus the
  NAS login and any media-server token or key you use. `config\passwords.conf` holds
  archive passwords in plain text. Extra logins in `config\users.htpasswd` are stored
  only as hashes, and `tls\key.pem` is the certificate's private key. All of these are
  gitignored and are left out of the image
  when it is built (`.dockerignore`), but anyone who can read this folder can read
  them - as can anyone who gets hold of a [backup](#backup-and-restore) zip.
- **A Plex token is powerful.** The one `rar2fs.ps1 connect-plex` fetches (or you paste) is
  your Plex account's token, not a limited one. It is only sent to your own Plex
  server, over your local network, to ask for scans. Plex's address in `PLEX_URL` is
  plain `http://`, so use it on a network you trust.
- **The folder made for another PC** by `rar2fs.ps1 connect-plex` contains a login (its own,
  separate from yours) in a small `.env`. `Setup.cmd` restricts that file to the user
  who runs it. To cut that PC off, delete the `plex:` line from
  `config\users.htpasswd` and run `docker compose restart`.
- **AppArmor (Linux hosts).** Docker's default AppArmor profile blocks the FUSE mounts
  this container needs, so it runs with AppArmor "unconfined". If you run it on a
  Linux host that uses AppArmor, you can load the narrower profile in
  `linux/apparmor/rar2fs-dock` instead - it allows FUSE mounts and nothing else that
  Docker's default profile forbids:
  ```bash
  sudo cp linux/apparmor/rar2fs-dock /etc/apparmor.d/rar2fs-dock
  sudo apparmor_parser -r /etc/apparmor.d/rar2fs-dock
  echo 'APPARMOR_PROFILE=rar2fs-dock' >> .env
  docker compose up -d
  ```
  That profile has **not been tested on a real AppArmor host yet**; if the container
  then fails to mount its folders, remove the line from `.env` to go back. Docker
  Desktop on Windows and Mac doesn't use AppArmor at all, so there is nothing to do
  there.
- **Pinned downloads.** The unrar and rar2fs sources and the rclone program are
  checked against SHA-256 hashes in the `Dockerfile`. Update the hash whenever you
  change a version.
- **A small image, and what a scanner still finds in it.** The image holds only what
  the container uses, on the current Debian release. A vulnerability scanner will
  still list some findings in Debian's own libraries for which Debian has published
  no fix. The ones rated highest are in libraries that Debian's `curl` loads for old
  protocols (LDAP, RTMP); the container's `curl` is held to http and https, so that
  code is never run. They disappear by themselves when Debian fixes them and the
  image is rebuilt.
- **Keep it updated.** rar2fs uses unrar to read archives, and unrar has had security
  bugs before; rclone is what answers on the network. The container checks daily for
  newer releases of both and tells you on the
  status page (and by notification, if set up); see
  [Updates for unrar, rar2fs and rclone](#updates-for-unrar-rar2fs-and-rclone). Rebuilding now and
  then with `docker compose build --pull` also picks up Debian's own fixes.

## Why this design

- Windows can't see FUSE mounts made inside Docker Desktop containers, so the view has
  to be served over the network.
- Windows already uses SMB's port 445, so the container can't share it over SMB to
  this machine.
- Windows' built-in WebDAV client limits files to 4 GB and handles large folders
  poorly, so rclone + WinFsp mounts the drive instead. It has no size limit and
  supports seeking within large files.
- rclone serves the files but can't slow down password guessing, so a small HAProxy
  sits in front of it. It also handles HTTPS for the drive.
- The source folders are stacked in layers inside the container (merge → unpack →
  unpack again for archives inside archives → optionally shorten names). Each layer is
  a separate small program, which is why the health check looks at every one.
