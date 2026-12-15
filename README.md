# TigerVNC (Pike Aerospace fork)

[![Build](https://github.com/pikeaerospace-source/tigervnc/actions/workflows/build.yml/badge.svg)](https://github.com/pikeaerospace-source/tigervnc/actions/workflows/build.yml)
[![macOS](https://github.com/pikeaerospace-source/tigervnc/actions/workflows/macos.yml/badge.svg)](https://github.com/pikeaerospace-source/tigervnc/actions/workflows/macos.yml)
[![Release](https://img.shields.io/github/v/release/pikeaerospace-source/tigervnc)](https://github.com/pikeaerospace-source/tigervnc/releases/latest)
[![WinVNC installer](https://github.com/pikeaerospace-source/tigervnc/actions/workflows/winvnc.yml/badge.svg)](https://github.com/pikeaerospace-source/tigervnc/actions/workflows/winvnc.yml)
[![Licence: GPL v2+](https://img.shields.io/badge/licence-GPL%20v2%2B-blue.svg)](LICENCE.TXT)

A fork of [TigerVNC](https://github.com/TigerVNC/tigervnc) that adds
**client-side scaling** and **one window per remote monitor** to the viewer,
and makes the Windows server (WinVNC) **report its monitor layout** so the
viewer can split it automatically.

- [What's different in this fork](#whats-different-in-this-fork)
- [Usage](#usage)
- [Windows server (WinVNC)](#windows-server-winvnc)
- [Releases](#releases)
- [Building](#building)
- [About TigerVNC](#about-tigervnc)
- [Programs](#programs)
- [Legal](#legal)
- [Acknowledgements](#acknowledgements)

## What's different in this fork

| Feature | Where | Summary |
| --- | --- | --- |
| Scaling | Viewer | Shrinks a remote desktop that is larger than the window (or fits it either way), keeping the aspect ratio. Smooth filtering on X11, Windows and macOS. |
| Window per screen | Viewer | When the server reports several monitors, each one gets its own window that can be moved, resized, maximized or made full screen independently. |
| Keep session awake | Viewer | When you haven't touched the mouse or keyboard for a set time, nudges the remote mouse a few pixels and back at random intervals, so the remote session isn't locked or logged out for being idle. |
| Local pointer reporting | WinVNC | Tells viewers when someone moves the mouse at the Windows computer, without echoing back the viewers' own movements. |
| Monitor layout | WinVNC | The Windows server reports every monitor's position and size, including portrait monitors and mixed resolutions, and updates it when the monitors are rearranged. |
| Self-contained installer | CI | The `WinVNC installer` workflow builds an installer and a portable folder with every required DLL bundled. |

All other behaviour matches upstream TigerVNC.

## Usage

### Scaling

Scale the remote desktop to the viewer window:

```sh
vncviewer -Scaling=Shrink host:display
```

| `-Scaling` | Effect |
| --- | --- |
| `None` (default) | No scaling. Larger desktops get scroll bars, as upstream. |
| `Shrink` | Scale down only when the remote desktop is larger than the window. |
| `Fit` | Scale up or down to fill the window. |

In the options dialog this is **Display → Remote desktop → Scaling**
("Never", "Shrink to fit window", "Fit to window").

When `-RemoteResize` is in effect and the server honours it, the server
resizes its desktop to match the window, so there is nothing to scale. Use
`-RemoteResize=0` if you want the remote desktop left at its own size.

### One window per remote monitor

```sh
vncviewer -WindowPerScreen -Scaling=Shrink host:display
```

- The leftmost remote monitor is shown in the main window; the others open in
  windows titled `<name> (screen N) - TigerVNC`, numbered left to right, then
  top to bottom.
- Each window scales on its own, so a portrait 4K monitor and a landscape
  1080p monitor can sit side by side at sensible sizes.
- The mouse is kept inside the monitor whose window it is in.
- Closing any of the windows ends the session.
- `-RemoteResize` is not used while the monitors are in separate windows.
- The server must report its monitor layout. TigerVNC servers do (including
  the WinVNC build from this fork); TightVNC does not, and shows up as a
  single wide window.

In the options dialog this is **Display → Remote desktop → Show each remote
screen in a separate window**, and it can be switched during a session.

### Keeping the remote session awake

```sh
vncviewer -KeepAwake -KeepAwakeIdleTime=120 host:display
```

- After `-KeepAwakeIdleTime` seconds (default 60) with no mouse or keyboard
  input in the viewer, the remote mouse pointer is moved a few pixels in a
  random direction and straight back.
- This repeats at random intervals of half to the whole idle time, until you
  use the mouse or keyboard again.
- Mouse movement by someone at the remote computer also counts as activity,
  and later nudges start from wherever they left the pointer. This needs a
  server that reports local pointer movement, such as the WinVNC build from
  this fork. Typing at the remote computer can't be seen by the viewer.
- Set the idle time below the remote session's own inactivity timeout.
- Nothing is sent in view-only mode.

In the options dialog this is **Miscellaneous → Keep remote session awake**,
and it can be switched on or off during a session.

> [!NOTE]
> This works around inactivity locking on the remote computer. Make sure that
> is allowed by whoever manages that computer.

### Keyboard shortcuts

| Keys | Action |
| --- | --- |
| Ctrl+Alt+M | Open the viewer menu (options, full screen, disconnect…) |
| Ctrl+Alt+Enter | Toggle full screen for the focused window |
| Ctrl+Alt+G | Grab the keyboard so system keys go to the remote session |
| Ctrl+Alt | Release the keyboard grab |
| Ctrl+Alt+Space | Send the next Ctrl+Alt combination to the remote session |

The modifier keys can be changed with `-ShortcutModifiers`. See
`man vncviewer` for every option.

## Windows server (WinVNC)

### Download

From the [latest release](https://github.com/pikeaerospace-source/tigervnc/releases/latest),
download either:

- `tigervnc64-winvnc-<version>.exe`: installs the server as a Windows service.
- `tigervnc-winvnc-<version>-portable.zip`: the same files in a folder; run
  `winvnc4.exe` directly.

Builds of every change are also available from the
[WinVNC installer workflow](https://github.com/pikeaerospace-source/tigervnc/actions/workflows/winvnc.yml)
runs, under **Artifacts** (you need to be signed in to GitHub).

### Setup

1. Uninstall any other VNC server (for example TightVNC) and make sure none
   of its processes are still running, since they hold port 5900.
2. Install, then set a password in **Configure VNC server**.
3. Allow the server through Windows Firewall. The installer does not add a
   rule. In an Administrator PowerShell:

   ```powershell
   New-NetFirewallRule -DisplayName "TigerVNC Server" -Direction Inbound `
     -Protocol TCP -LocalPort 5900 -Action Allow -Profile Any
   ```

### Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| Viewer hangs while connecting, then times out | Port 5900 blocked by Windows Firewall. Add the rule above. |
| Connection opens but the viewer waits forever | A stale server process is holding the port. Stop every `winvnc4` (and old VNC server) process, then restart the **TigerVNC** service. |
| One wide window instead of one per monitor | The server isn't reporting monitors (e.g. TightVNC), or `-WindowPerScreen` is off. Run the viewer with `-Log '*:stderr:100'` and look for the screen layout lines. |

Upstream considers WinVNC unmaintained. It may not work with Fast User
Switching or while a Remote Desktop session is active.

## Releases

Pushing a tag such as `v2.1.0` runs the
[Release workflow](.github/workflows/release.yml), which builds the Windows
server and the Ubuntu 22.04 and 24.04 packages and publishes them as a GitHub
release. The tag must match the version set in `CMakeLists.txt`:

```sh
git tag -a v2.1.0 -m "TigerVNC 2.1.0"
git push fork v2.1.0
```

## Building

See [BUILDING.txt](BUILDING.txt) for the full list of dependencies and
options. A Linux build of the viewer only:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
./build/vncviewer/vncviewer
```

The Windows server is built in CI by
[`.github/workflows/winvnc.yml`](.github/workflows/winvnc.yml) using MSYS2
UCRT64. Run it from the Actions tab, or push a change under `common/`, `win/`
or `release/`.

## About TigerVNC

Virtual Network Computing (VNC) is a remote display system which allows you to
view and interact with a virtual desktop environment that is running on another
computer on the network. Using VNC, you can run graphical applications on a
remote machine and send only the display from these applications to your local
machine. VNC is platform-independent and supports a wide variety of operating
systems and architectures as both servers and clients.

TigerVNC is a high-speed version of VNC based on the RealVNC 4 and X.org code
bases. TigerVNC started as a next-generation development effort for TightVNC
on Unix and Linux platforms, but it split from its parent project in early 2009
so that TightVNC could focus on Windows platforms. TigerVNC supports a variant
of Tight encoding that is greatly accelerated by the use of the libjpeg-turbo
JPEG codec.

## Programs

### All platforms

- **vncviewer**: the cross-platform TigerVNC Viewer, written using FLTK. It
  connects to a VNC server, on Windows or Unix/Linux, and lets you interact
  with the remote desktop.

### Windows

- **winvnc**: the TigerVNC server for Windows, which allows a Windows desktop
  to be accessed remotely using a VNC viewer.

> [!WARNING]
> winvnc is currently unmaintained upstream and may not function correctly.
> It may not work if the Fast User Switching or Remote Desktop features are in
> use.

### Unix/Linux (not macOS)

- **Xvnc**: the TigerVNC server for Unix. Xvnc is both a VNC server and an X
  server with a "virtual" framebuffer. You should normally use the
  `vncserver` service to start Xvnc.
- **vncpasswd**: changes the VNC password used to access your VNC server
  sessions (assuming VNC authentication is used). It must be run to set a
  password before using VNC authentication with any of the servers or
  services.
- **vncconfig**: configures and controls a running instance of Xvnc.
- **x0vncserver**: an inefficient VNC server which continuously polls any X
  display, allowing it to be controlled via VNC. It is intended mainly as a
  demonstration of a simple VNC server.
- **w0vncserver**: a VNC server for Wayland compositors which gives control
  over your local Wayland session.
- **vncserver@.service**: a systemd service that starts a user session with
  Xvnc and one of the desktop environments available on the system.

## Legal

Incomplete and generally out of date copyright list:

```
Copyright (C) 1999 AT&T Laboratories Cambridge
Copyright (C) 2002-2005 RealVNC Ltd.
Copyright (C) 2000-2006 TightVNC Group
Copyright (C) 2005-2006 Martin Koegler
Copyright (C) 2005-2006 Sun Microsystems, Inc.
Copyright (C) 2006 OCCAM Financial Technology
Copyright (C) 2000-2008 Constantin Kaplinsky
Copyright (C) 2004-2017 Peter Astrand for Cendio AB
Copyright (C) 2010 Antoine Martin
Copyright (C) 2010 m-privacy GmbH
Copyright (C) 2009-2011 D. R. Commander
Copyright (C) 2009-2011 Pierre Ossman for Cendio AB
Copyright (C) 2004, 2009-2011 Red Hat, Inc.
Copyright (C) 2009-2026 TigerVNC team
Copyright (C) 2026 Pike Aerospace Research Corp.
All Rights Reserved.
```

This software is distributed under the GNU General Public Licence as published
by the Free Software Foundation. See [LICENCE.TXT](LICENCE.TXT) for the
conditions under which this software is made available. TigerVNC also contains
code from other sources. See [Acknowledgements](#acknowledgements) below, and
the individual source files, for details of the conditions under which they
are made available.

## Acknowledgements

This distribution contains public domain DES software by Richard Outerbridge.
This is:

```
Copyright (c) 1988,1989,1990,1991,1992 by Richard Outerbridge.
(GEnie : OUTER; CIS : [71755,204]) Graven Imagery, 1992.
```

This distribution contains software from the X Window System. This is:

```
Copyright 1987, 1988, 1998  The Open Group

Permission to use, copy, modify, distribute, and sell this software and its
documentation for any purpose is hereby granted without fee, provided that
the above copyright notice appear in all copies and that both that
copyright notice and this permission notice appear in supporting
documentation.

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL THE
OPEN GROUP BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN
AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN
CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

Except as contained in this notice, the name of The Open Group shall not be
used in advertising or otherwise to promote the sale, use or other dealings
in this Software without prior written authorization from The Open Group.


Copyright 1987, 1988 by Digital Equipment Corporation, Maynard, Massachusetts.

                        All Rights Reserved

Permission to use, copy, modify, and distribute this software and its
documentation for any purpose and without fee is hereby granted,
provided that the above copyright notice appear in all copies and that
both that copyright notice and this permission notice appear in
supporting documentation, and that the name of Digital not be
used in advertising or publicity pertaining to distribution of the
software without specific, written prior permission.

DIGITAL DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE, INCLUDING
ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS, IN NO EVENT SHALL
DIGITAL BE LIABLE FOR ANY SPECIAL, INDIRECT OR CONSEQUENTIAL DAMAGES OR
ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS,
WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION,
ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS
SOFTWARE.
```
