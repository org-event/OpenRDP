# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.7.2-beta.4] - 2026-12-07

### Changed

- OpenRDP Client: FreeRDP 3.34.1 (was 3.32.2), with the security fixes of 3.33.0 and 3.33.1; also OpenSSL 4.1.1, FFmpeg 9.1 and SDL 3.4.22.
- OpenRDP Client: the graphics card decodes the picture, through FreeRDP's new VideoToolbox decoder, instead of the processor. A large session, such as 4096x2272 on an Intel MacBook, kept about three cores busy; the processor now only converts the changed parts of the screen.

### Fixed

- OpenRDP Client: built from a release tag, it no longer calls its FreeRDP "1.7.2" instead of 3.32.2.

## [1.7.2-beta.3] - 2026-11-24

### Fixed

- The keyboard layout could stop switching for good: a server started while the Mac showed its lock screen, which forces ABC, kept ABC as the current layout, because the notification that it changed back never reaches a process whose main thread runs tokio. Each ⌘Space then selected the layout that was already on. The switch now happens in a short-lived `openrdp --select-input-source` process, which always reads the real layout; it takes about 50 ms.

## [1.7.2-beta.2] - 2026-11-24

### Added

- **Camera**: the client's camera reaches the Mac over the video capture channel (MS-RDPECAM), for calls in a browser, Zoom or FaceTime. macOS lets a camera into apps only through a Camera Extension, which needs an Apple Developer ID to install, so OpenRDP feeds OBS Studio's: apps pick "OBS Virtual Camera". Install OBS Studio 30 or later on the Mac, click "Start Virtual Camera" there once and allow the extension in System Settings; OBS need not run after that. The server asks the client for MJPEG up to 1280x720 at 30 fps (a few MB/s) and starts the client's camera only while an app uses OBS Virtual Camera. "Check the server" shows whether the camera is there. `--no-camera` turns it off; the login window has none. Turn it on in the client: OpenRDP Client has a Camera checkbox, off by default; FreeRDP 3 takes `/vc:rdpecam` on Linux, and on macOS only with this project's patch. Not yet tried with OBS and two Macs: whether the server's own feed counts as "in use" decides whether the client's camera turns off when the call ends or when the session does.
- OpenRDP Client: a Camera section with a checkbox for this Mac's camera. FreeRDP gets a macOS camera back end (`client/patches/freerdp-camera-mac.patch`): AVFoundation capture, JPEG from VideoToolbox.

### Security

- `dav-server` 0.12 (shared client drives): deeply nested XML in a WebDAV request could overflow a stack and stop the server (GHSA-jj29-x8v4-w733). Replaces Dependabot's #32, which did not build.
- `url` 2.5.9 for RUSTSEC-2026-0592.

## [1.7.2-beta.1] - 2026-11-19

### Fixed

- OpenRDP Client: in a call on the remote Mac, the others no longer hear themselves echo. The call's sound played from this Mac's speakers went back into its microphone. The microphone now records through macOS voice processing (FaceTime's echo cancellation and noise suppression). If that can't start, it records as before.

## [1.7.1] - 2026-11-18

The betas 1.7.1-beta.1 to beta.6 below, for the stable channel. In short:

### Added

- **Microphone**: the client's microphone reaches the Mac as "OpenRDP Microphone", an audio input for calls in a browser or Zoom. An update installs its driver without an administrator password. In OpenRDP Client it is on by default.
- OpenRDP Client: a Sound section with checkboxes for the remote Mac's sound and this Mac's microphone.
- OpenRDP Client runs on macOS 11 Big Sur and 12 Monterey.

### Changed

- OpenRDP Client: with "Pass system shortcuts to the session" on, ⌃-only shortcuts (⌃←, ⌃→, ⌃↑) stay with the client Mac, behind a new setting.

### Fixed

- Sound no longer crackles in OpenRDP Client.
- OpenRDP Client stretches the picture to the whole window on screens larger than a session can be, such as a 5K iMac.
- Size matching no longer stops for good after a failed display configuration.
- OpenRDP Client: system shortcuts could stay off after the session window lost focus.
- Building the server's disk image retries when the volume is still busy.

## [1.7.1-beta.6] - 2026-11-18

### Fixed

- **Microphone crackled** badly: each time Core Audio took sound for "OpenRDP Microphone", the server's jitter buffer handed over one buffer and threw away the rest of what it held, so about 40% of the client's microphone was lost in gaps of 10 to 50 ms. It now keeps what it does not hand over. A test, `cargo test live_tone -- --ignored`, plays a tone through the same path to record and listen to.

## [1.7.1-beta.5] - 2026-11-18

### Fixed

- **Sound crackled** in OpenRDP Client, still after 1.7.1-beta.4: FreeRDP keeps at most two sound packets in reserve by default and drops the rest, so packets that arrived together after a hold-up behind a video frame were thrown away, and so was most of the silence the server sends ahead. OpenRDP Client now passes `/sound:sys:mac,latency:300`, which lets FreeRDP keep up to 300 ms. It adds no delay of its own. With another FreeRDP, add `,latency:300` to `/sound` the same way.

## [1.7.1-beta.4] - 2026-11-18

### Fixed

- **Microphone**: the server now asks the client for stereo. FreeRDP's macOS recorder (OpenRDP Client, `sdl-freerdp`) records only in stereo and, asked for mono, closed the channel without a word, so no sound ever reached "OpenRDP Microphone". Core Audio mixes the stereo down to the mono input.
- **Sound crackled** in OpenRDP Client and FreeRDP: they play each sound packet the moment it arrives and keep nothing in reserve, so a packet held up behind a large video frame left a gap. The server now sends 150 ms of silence ahead whenever the sound starts or resumes after a pause, so a late packet still arrives in time. The sound is that much later than the picture.
- OpenRDP Client: on a screen larger than a session can be (a 5K iMac: 5120x2880, while the server caps a session at 4096 pixels a side, the H.264 encoder's limit), the picture filled only part of the window and the rest stayed black. The bundled FreeRDP now stretches a session smaller than its window to the window, mouse included. It carries this as a patch, `client/patches/freerdp-fit-session.patch`.
- The server's hint for a missing microphone driver now names the command that restarts the login-window service, `sudo launchctl kickstart -k system/com.openrdp.broker`, which installs it.

## [1.7.1-beta.3] - 2026-11-18

### Added

- **Microphone**: the client's microphone reaches the Mac as "OpenRDP Microphone", an audio input apps can pick, for calls in a browser or Zoom on the Mac. It comes over the `AUDIO_INPUT` channel (MS-RDPEAI) as 16-bit PCM, at the client's best rate. The client is asked to record only once an app on the Mac records from OpenRDP Microphone, and then records until the session ends. The device comes from a Core Audio driver in `/Library/Audio/Plug-Ins/HAL/OpenRDPAudio.driver`. The login-window service, which runs as root, puts it there when it starts and restarts itself when the app is updated, so an update brings the microphone without an administrator password; Core Audio restarts once for it, and sound on the Mac stops for a moment. `uninstall` removes it. "Check the server" shows whether macOS lists the input. `--no-microphone` turns it off; the login window has none. Turn the microphone on in the client: in OpenRDP Client it is on by default; in Windows App, "Microphone" under the PC's Devices & Audio; in FreeRDP, `/microphone:sys:mac`.
- OpenRDP Client: a Sound section in a Mac's settings with two checkboxes, "Hear the remote Mac's sound here" and "Send this Mac's microphone", both on by default. They pass `/sound:sys:mac` and `/microphone:sys:mac` to FreeRDP. The app asks for the microphone permission before the first such session, since FreeRDP checks it only once, when it starts. Before, the app passed neither option.

## [1.7.1-beta.2] - 2026-11-13

### Added

- OpenRDP Client runs on macOS 11 Big Sur and 12 Monterey, so older Intel Macs such as a 2014 iMac can connect. On macOS 13 and later the app looks and works as before; on 11 and 12 the list of Macs and the forms use the SwiftUI of those systems, and a double click on a Mac connects to it.

### Changed

- OpenRDP Client: with "Pass system shortcuts to the session" on, shortcuts where ⌃ is the only modifier held now stay with the client Mac, so ⌃← and ⌃→ switch its Spaces and ⌃↑ opens Mission Control, also from a session in full screen. A new setting, on by default, decides this; turned off, they go to the remote Mac as before.

### Fixed

- OpenRDP Client: with the bundled SDL, a keyboard grab that SDL itself set could leave the client Mac's system shortcuts off after the session window lost focus.

## [1.7.1-beta.1] - 2026-11-11

### Fixed

- Size matching could stop for good, across restarts: macOS remembers each display set's arrangement by the displays' identity, and once a failed configuration left it remembering the virtual display beside the Mac's monitor instead of mirrored, it put every later virtual display back that way and refused every reconfiguration (CoreGraphics 1001). When a reconfiguration fails, the server now gives the next virtual display a new identity, which macOS has no arrangement for.

## [1.7.0] - 2026-11-10

### Added

- Update channels for the server and OpenRDP Client: **Stable**, the default, gets only stable releases; **Beta** also gets betas, tagged `v1.7.0-beta.1` and published as GitHub pre-releases. The server's channel is chosen in the OpenRDP window or with `--update-channel`, the client's in its Settings. A beta back on Stable moves on with the next stable release instead of going back.

## [1.6.9] - 2026-11-10

### Fixed

- The Mac's display went dark ten seconds after a connecting client woke it, although the server held off display sleep: that assertion only stops the idle timer, which had long run out on a Mac left alone. When it happened during the server's display configuration, WindowServer was left believing the displays slept and refused every reconfiguration, so sessions lost their size matching until the displays slept and woke again. A connected session now keeps declaring user activity, as a remote user is.

## [1.6.8] - 2026-11-10

### Fixed

- "Reverse scrolling" turns the horizontal scroll too, as macOS's natural scrolling does. Turning only the vertical one left sideways scrolling against it.
- A connection could fail for a minute or two after the client's resize was refused (CoreGraphics error 1014, as when the Mac's monitor wakes at that moment): the server removed its virtual display and then captured it anyway, since macOS still named it the main display, and the session ended. The server now waits for macOS to settle on a live main display, and a session whose display vanishes streams the main one instead of ending.

## [1.6.7] - 2026-11-06

### Added

- OpenRDP Client: "Wait 5 minutes for a reconnect" per server, on by default. On, the server keeps the session's virtual display five minutes after a disconnect, as before, so windows stay where they were; off, it removes it as soon as the client leaves. The client sends `nokeep` in the alternate shell, and any client can: `/shell:nokeep` in FreeRDP.
- OpenRDP Client: "Reverse scrolling" in Settings turns the vertical scroll of the trackpad and the mouse the other way in the session. The server does it for clients that send `reversescroll` in the alternate shell.

### Fixed

- A server whose display pipeline failed stopped listening but never exited: it waited for the update checker, which sleeps for hours, so launchd did not restart it and RDP stayed down until someone killed the process. It now gives background work two seconds and exits.

## [1.6.6] - 2026-11-04

### Changed

- AVC420 is the default again for every client; AVC444 only with `--avc444`. FreeRDP needs both AVC444 views as one stream, since it decodes them with one decoder, and the Mac's hardware encoder refers each frame only to the one before, which is the other view: on a 4096×2560 session AVC444 took 66 ms a frame and came out softer than AVC420. The encoder offers no way to refer a view to its own previous picture.

## [1.6.5] - 2026-11-04

### Added

- "Check for updates" in the installed OpenRDP's window: it says whether a newer release is out and installs it on the spot, as the six-hourly check would, then opens the window of the new build.
- OpenRDP Client updates itself: it checks for a newer client at launch and from "Check for updates" in Settings, and "Update" downloads the release's disk image, checks it against the release's SHA-256, puts the new app in place of the running one and starts it. With a session open it asks to close it first.

### Changed

- AVC444 to FreeRDP clients at any size again: the 3072×1920 limit of 1.6.4 was put in for what turned out to be the two-stream bug below.

### Fixed

- A screenshot copied on the client Mac would not paste on the server: FreeRDP offered it as a bitmap but could not produce one, since the Mac pasteboard holds PNG and WinPR was built without PNG support. The client's FreeRDP is now built with libpng 1.6.59 and `WINPR_UTILS_IMAGE_PNG`. The server also takes FreeRDP's `image/png` format as it is, not only Windows' `PNG`.
- OpenRDP Client and its session showed two identical icons in the Dock. While a session is open the client now leaves the Dock to the session window; opening the client again brings it back.
- AVC444 to FreeRDP fell apart between keyframes, at any size: grey and smeared blocks that a window resize cleared for a moment. The server encoded the main and auxiliary views as two H.264 streams, which suits clients that decode each view on its own, but FreeRDP runs both through one decoder, so each view's P-frames referred to the other view's last picture. FreeRDP clients now get both views from one encoder, main then auxiliary; others keep two streams.

## [1.6.4] - 2026-11-04

### Changed

- The installed OpenRDP shows one window, after the install and whenever it is opened again, instead of a string of small dialogs: the server's state, the RDP accounts (add, change a password, rename, remove), the checks, and removal from the Mac. It is a WebKit page in an AppKit window inside the server binary, so it updates with the server.

- AVC444 by default stops at 3072×1920; a larger session, such as FreeRDP in full screen on a Retina MacBook (4096×2560), gets AVC420 and goes back to AVC444 when it shrinks. At 4096×2560 the client decodes two H.264 streams a frame and rebuilds full chroma in software: an Intel MacBook fell a minute behind (acknowledgements after 30 to 60 s), dropped frames and showed a garbled picture. `--avc444` still sends AVC444 at any size.

## [1.6.3] - 2026-11-04

### Added

- Opening the installed OpenRDP shows the RDP accounts, with buttons to add one, change a password, rename or remove one, instead of only saying that it is installed.
- "Check the server" in the installed app, and `openrdp check` in a terminal: the server, the port, the permissions, the accounts, the login-window service and the Mac's settings for remote access, each marked as fine or not.
- "Remove OpenRDP from this Mac" in the installed app: the services, the app, the accounts, the certificate, the logs, the permissions and the copy in Applications, with the files moved to the Trash. Uninstalling the login-window service now also removes its log and its empty directory.
- OpenRDP Client in full screen: the pointer at the top edge brings down the menu bar and the session window's title bar, with the close button and the green one to leave full screen, as in any Mac app. FreeRDP enters full screen itself, and SDL then hid them for good.

### Fixed

- The install's Screen Recording step kept saying the switch was off after it was turned on: macOS answers a running app from what it saw at launch. The check now runs in a new process, and the step says to accept Quit & Reopen, after which the install carries on.

- A large AVC444 session (FreeRDP full screen at 4096×2560) could fall to under one frame a second with a garbled picture once the adaptive bitrate had come down. The low-latency encoder drops a forced keyframe that does not fit the bitrate, an AVC444 view without its keyframe makes the server ask for another, and at the floor the next one is dropped too. Keyframes now go out at the full bitrate, and the adaptive rate returns after them. The log says once that encoding failed and how many frames it took to recover, instead of a line per frame.
- A Retina session could come up at half the resolution, a picture the client did not scale, when the virtual display changed mode during the connection: macOS reports the old mode's pixel width for a moment after the change. The server now describes the virtual display from the mode it set.

## [1.6.2] - 2026-11-04

### Fixed

- The graphical install granted Screen Recording and Accessibility to the copy dragged out of the disk image, not to the installed app, so a clean install said "Done" and the server still had no picture or input. The copy ran the installed app as its child, and macOS holds a parent responsible for its child; it now starts it through Launch Services.
- The server no longer logs an error for each status check from OpenRDP Client, a connection that closes before its first frame.

## [1.6.1] - 2026-11-04

### Added

- The install readies the Mac for being reached only over the network, in the administrator step it already had: start up after a power failure, wake for network access, Remote Login (SSH) and Screen Sharing on, and a firewall rule that lets OpenRDP accept connections instead of asking at the Mac on the first one. `uninstall` removes the firewall rule.
- The graphical install asks for the Desktop, Documents and Downloads after Accessibility, so copying files through the clipboard does not bring up a macOS prompt in the middle of a remote session.

## [1.6.0] - 2026-11-04

### Added

- OpenRDP Client shows which saved Macs are up: a green dot when RDP answers, yellow when only SSH does (FileVault waiting after a power cut, or a Mac still starting), red when nothing does. Checked every few seconds.
- OpenRDP Client unlocks FileVault after a power cut: "Unlock" signs in over SSH with the Mac's own account, kept in the Keychain, which macOS 26 and later take as the disk password. "Screen Sharing" opens `vnc://` with the same account when the login window does not come up over RDP, and "Wake" sends a Wake-on-LAN packet to a Mac that does not answer, to the hardware address learnt from the ARP table or typed in.

## [1.5.2] - 2026-11-04

### Fixed

- Client drives: the first `cp` of a file could come out padded with zeros or with a later MiB repeating an earlier one. When webdavfs dropped a GET while a read was waiting for the client, that read's reply answered the next request, and every request after it got the data of the one before. Each request to the client now runs to its own reply. Closes #22.

## [1.5.1] - 2026-11-04

### Changed

- New icons: a purple O for the server and a blue one for OpenRDP Client, so the two apps are told apart in Finder, the Dock and Privacy & Security.
- The client's disk image is laid out like the server's: the same window and background, with the client's own name and quarantine command.
- CodeQL scans the Rust code and the workflows on every push and pull request, and weekly.

## [1.5.0] - 2026-11-03

### Added

- Client drives: folders the client redirects (FreeRDP `/drive:name,path`) are mounted at `~/RDP Drives/<name>` while it is connected, through a WebDAV server on 127.0.0.1 and `mount_webdav`. Read, write, list, rename, delete and new folders go to the client over RDPDR. `--no-drives` turns it off. The IronRDP fork now sends the Server User Logged On PDU, without which clients never announce their drives.
- Files through the clipboard, both ways. Files copied in Finder are offered to the client and read from disk as it pastes. Files copied on the client are downloaded into `~/Library/Caches/OpenRDP/Clipboard` and put on the pasteboard for Finder. Copies over 16 GB are refused, and names that would leave the download folder are dropped.
- Curtain: the Mac's own displays go dark while a client is connected, when the client asks for it with `curtain` as its alternate shell (FreeRDP `/shell:curtain`). The server sets their gamma to black, so the capture is unaffected. Brightness returns when the client leaves or the server stops, crashes included. `--curtain always|never` overrides the client. IronRDP (fork) now passes the client's alternate shell and working directory to the server.
- Sound: what the Mac plays goes to the client over `rdpsnd`, as 16-bit PCM at 48 or 44.1 kHz, captured by ScreenCaptureKit without the server's own sound. `--no-sound` turns it off. Closes #4.
- OpenRDP Client, a Mac app in `client/` that connects to OpenRDP servers with FreeRDP inside it, for Apple Silicon and Intel Macs:
  - saved Macs, with passwords in the Keychain, passed to FreeRDP on stdin so they never show in `ps`;
  - one-click AVC444 sessions;
  - FreeRDP's own shortcuts on right ⌘ + ⌥ instead of right Shift, which broke capital П, К, В and Ь;
  - ⌘Space, ⌘Tab and ⌘Q go to the remote Mac, so the layout switches there.
- Releases carry the client as `openrdp-client-<version>-universal.dmg` next to the server. CI builds it on every pull request and checks that every binary in it is universal and loads nothing from outside the app or macOS.
- OpenRDP Client: each saved Mac has a "Darken the Mac's screen during the session" checkbox, off by default. When it is on, the client asks for the curtain with `/shell:curtain`.

## [1.4.0] - 2026-11-03

### Added

- The bitrate follows the link. When frames are acknowledged well later than the best time seen on the connection, the server cuts it by a quarter, down to a quarter of `--bitrate`, and raises it back slowly while acknowledgements stay quick. Closes #3.
- AVC444 by default for FreeRDP-based clients, which the server knows by the advanced input channel (`FreeRDP::Advanced::Input`) they open. Windows App for Mac does not open it and keeps AVC420, since it drops the connection on AVC444. `--avc444` forces AVC444 for every client that negotiates it, `--no-avc444` turns it off. Closes #2.
- Several RDP accounts, and `openrdp user list|set|remove|rename` to manage them without reinstalling. They live in `~/Library/Application Support/openrdp/users` (mode 600), shared by the user agent and the login-window server, and changes apply from the next connection without a restart. NLA checks each client against the account with its name: IronRDP comes from the `org-event/IronRDP` fork until upstream takes the change.

- `--avc444`: AVC444 for clients that take it, as Windows servers send: each frame goes out as two 4:2:0 views, each its own H.264 stream, and the client rebuilds full-resolution colour, so text and coloured edges no longer smear. Off by default: Windows App for Mac drops the connection on it.
- The keyboard layout switches over RDP. macOS ignores its input-source shortcuts for injected keys, so the server reads them from the user's settings (Keyboard Shortcuts, Input Sources) and selects the previous or next layout itself when the client sends one.
- The log shows the first remote key and click, and whether macOS lets the server post events.

### Changed

- IronRDP moves to current upstream (59 commits newer), still through the `org-event/IronRDP` fork, which also drops `rustls-pemfile`. The RUSTSEC-2025-0134 ignore goes; RUSTSEC-2023-0071 (`rsa`) stays, as no `rsa` release fixes it. Closes #5.

- `install` no longer writes the password into the agent plist. An older agent copies it into the account file on its first start.

### Fixed

- FreeRDP left black margins: it resizes the session to its window and draws the picture 1:1, and windows past 3072×1920 got a smaller display. Clients that resize the session now get the size they ask for, past H.264 level 5.2 since they decode in software, up to the 4096 pixels a side the VideoToolbox encoder takes; `--max-size` and level 5.2 still apply to clients that stretch the picture, like Windows App.
- A client wider or taller than 4096 pixels got a display the encoder refused every frame of. It is scaled down whole now.
- Scrolling from FreeRDP flew to the top or bottom of the page: its ainput channel sends wheel units in 16.16 fixed point, which the server took as whole units, 65536 times too far. A horizontal step that FreeRDP's SDL client flags as vertical too no longer scrolls up and down.
- The login window showed a black screen: a server started with `launchctl bsexec` saw no display and could not wake a sleeping one. `install` now adds `com.openrdp.loginwindow`, a LaunchAgent limited to the LoginWindow session, which launchd starts as root while the login window is up. The server exits when somebody logs in.
- A session without a virtual display looks up the main display when the client connects, instead of the one seen at startup, which may be gone.
- At the login window input events come from the HID system state, so loginwindow takes remote clicks and keys, not only pointer moves.
- Physical displays get their own mode back when the virtual display goes away. Left to itself macOS could pick another refresh rate, such as a 50 Hz TV timing on a 75 Hz monitor, which made text grainy.
- `install` retries starting the login-window service while the old one is still being removed.

## [1.3.10] - 2026-11-01

### Changed

- The graphical install explains the administrator password, Screen Recording, and Accessibility one window at a time, and starts the server only after both permissions are on.

## [1.3.9] - 2026-10-31

### Fixed

- `command.txt` on the disk image sits directly under the arrow.

## [1.3.8] - 2026-10-31

### Fixed

- The disk-image window shows the quarantine instructions again. `command.txt` under the arrow holds the same line, so it can be opened and copied.

## [1.3.7] - 2026-10-31

### Fixed

- The disk image includes `Paste in Terminal.txt` with the quarantine command, so the line can be copied. It is no longer only painted on the window.

## [1.3.6] - 2026-10-31

### Fixed

- The disk-image arrow crosses the middle of the icons, and Applications sits to the right of the instruction text.

## [1.3.5] - 2026-10-31

### Fixed

- The disk image uses one 8-point grid. OpenRDP and Applications share a row through the middle of the window, and the arrow crosses the center of both icons.

## [1.3.4] - 2026-10-31

### Fixed

- The disk-image window shows only OpenRDP and Applications, on one line. The background picture is no longer a folder in that window.

## [1.3.3] - 2026-10-31

### Added

- The disk-image window shows how to leave quarantine: drag OpenRDP to Applications, then run `xattr -dr com.apple.quarantine /Applications/OpenRDP.app`. The app does not open until that attribute is gone.

## [1.3.2] - 2026-10-31

### Added

- The release includes a disk image. Opening it shows OpenRDP and Applications; drag the app across. The first launch then asks for the RDP account and the administrator password.

## [1.3.1] - 2026-10-31

### Added

- The graphical install starts with a reminder to unlock the downloaded file: open Terminal, paste `xattr -d com.apple.quarantine openrdp`, and enter the password.

## [1.3.0] - 2026-10-31

### Added

- Opening OpenRDP with no terminal asks for the RDP name and password, then shows the system administrator prompt, so a clean install does not have to be typed in a console.

## [1.2.0] - 2026-10-31

### Added

- The login window is served by a root LaunchDaemon. `openrdp install` asks for an administrator password once and starts the server in that window's session as the installing user, so the existing Screen Recording and Accessibility grants apply. Logging in hands the port to the LaunchAgent; the client connects again.

### Security

- `libz-sys` is updated so its build script no longer writes the build environment into `target/`.
- The unused QOI+zstd codec is off, so the vulnerable `zstd-safe` decompression code is not linked.

## [1.1.0] - 2026-10-31

### Added

- The running server checks GitHub for a newer release, asks with a dialog, and installs it after confirmation. `--update auto` installs without asking.

### Changed

- The binary, app and agent are now `openrdp`, `~/Applications/OpenRDP.app` and `com.openrdp.server`. `install` deletes a previous install (agent, app, log and support directory) instead of keeping it, and macOS asks for Screen Recording and Accessibility again.

## [1.0.0] - 2026-10-31

First release.

### Changed

- The project is now called OpenRDP (github.com/org-event/OpenRDP). The binary, app bundle and agent label keep the macrdp names for now.

### Added

- RDP server on IronRDP: ScreenCaptureKit capture, VideoToolbox H.264, EGFX AVC420, NLA.
- A virtual display sized to the client, kept for a reconnect.
- Keyboard, mouse, scrolling; the cursor sent as RDP pointer updates.
- Clipboard: text and images, both ways.
- Power assertions; a connecting client wakes a sleeping display.
- `macrdp install` / `uninstall`: a LaunchAgent with a locally signed `macRDP.app`, so updates keep the macOS permissions.
- `scripts/macrdp-doctor`: checks the session, agent, port, permissions, signing, power settings and network, and can wake the display, restart the agent, bring up WireGuard or send Wake-on-LAN.
- The server logs the state of both macOS permissions on every start.
- CI on Apple Silicon runners, release builds, Dependabot and cargo-deny.
- Licenses (MIT OR Apache-2.0), English README, contributing guide, security policy.

[Unreleased]: https://github.com/org-event/OpenRDP/compare/v1.7.2-beta.3...HEAD
[1.7.2-beta.3]: https://github.com/org-event/OpenRDP/compare/v1.7.2-beta.2...v1.7.2-beta.3
[1.7.2-beta.2]: https://github.com/org-event/OpenRDP/compare/v1.7.2-beta.1...v1.7.2-beta.2
[1.7.2-beta.1]: https://github.com/org-event/OpenRDP/compare/v1.7.1...v1.7.2-beta.1
[1.7.1]: https://github.com/org-event/OpenRDP/compare/v1.7.0...v1.7.1
[1.7.1-beta.6]: https://github.com/org-event/OpenRDP/compare/v1.7.1-beta.5...v1.7.1-beta.6
[1.7.1-beta.5]: https://github.com/org-event/OpenRDP/compare/v1.7.1-beta.4...v1.7.1-beta.5
[1.7.1-beta.4]: https://github.com/org-event/OpenRDP/compare/v1.7.1-beta.3...v1.7.1-beta.4
[1.7.1-beta.3]: https://github.com/org-event/OpenRDP/compare/v1.7.1-beta.2...v1.7.1-beta.3
[1.7.1-beta.2]: https://github.com/org-event/OpenRDP/compare/v1.7.1-beta.1...v1.7.1-beta.2
[1.7.1-beta.1]: https://github.com/org-event/OpenRDP/compare/v1.7.0...v1.7.1-beta.1
[1.7.0]: https://github.com/org-event/OpenRDP/compare/v1.6.9...v1.7.0
[1.6.9]: https://github.com/org-event/OpenRDP/compare/v1.6.8...v1.6.9
[1.6.8]: https://github.com/org-event/OpenRDP/compare/v1.6.7...v1.6.8
[1.6.7]: https://github.com/org-event/OpenRDP/compare/v1.6.6...v1.6.7
[1.6.6]: https://github.com/org-event/OpenRDP/compare/v1.6.5...v1.6.6
[1.6.5]: https://github.com/org-event/OpenRDP/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/org-event/OpenRDP/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/org-event/OpenRDP/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/org-event/OpenRDP/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/org-event/OpenRDP/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/org-event/OpenRDP/compare/v1.5.2...v1.6.0
[1.5.2]: https://github.com/org-event/OpenRDP/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/org-event/OpenRDP/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/org-event/OpenRDP/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/org-event/OpenRDP/compare/v1.3.10...v1.4.0
[1.3.10]: https://github.com/org-event/OpenRDP/compare/v1.3.9...v1.3.10
[1.3.9]: https://github.com/org-event/OpenRDP/compare/v1.3.8...v1.3.9
[1.3.8]: https://github.com/org-event/OpenRDP/compare/v1.3.7...v1.3.8
[1.3.7]: https://github.com/org-event/OpenRDP/compare/v1.3.6...v1.3.7
[1.3.6]: https://github.com/org-event/OpenRDP/compare/v1.3.5...v1.3.6
[1.3.5]: https://github.com/org-event/OpenRDP/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/org-event/OpenRDP/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/org-event/OpenRDP/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/org-event/OpenRDP/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/org-event/OpenRDP/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/org-event/OpenRDP/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/org-event/OpenRDP/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/org-event/OpenRDP/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/org-event/OpenRDP/releases/tag/v1.0.0
