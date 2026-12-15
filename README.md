[![License](https://img.shields.io/badge/License-GPL$20v2-blue.svg)](https://gitlab.xfce.org/apps/xfce4-notifyd/-/blob/master/COPYING)

# xfce4-notifyd

xfce4-notifyd is a notification service for the [Xfce](https://www.xfce.org/)
desktop environment.

It implements the "server-side" portion of the Freedesktop [desktop
notifications
specification](https://specifications.freedesktop.org/notification-spec/latest/):
applications can pop up a notification bubble in a standard way by sending
messages over D-Bus using the `org.freedesktop.Notifications` interface. It
also includes a settings dialog, and a plugin for the Xfce panel which shows
recent notifications in a dropdown menu. X11 and Wayland (experimental) are
supported.

----

### Homepage

[xfce4-notifyd documentation](https://docs.xfce.org/apps/xfce4-notifyd/start)

### Changelog

See [NEWS](https://gitlab.xfce.org/apps/xfce4-notifyd/-/blob/master/NEWS) for
details on changes and fixes made in the current release.

### Source Code Repository

[xfce4-notifyd source code](https://gitlab.xfce.org/apps/xfce4-notifyd)

### Download a Release Tarball

[xfce4-notifyd archive](https://archive.xfce.org/src/apps/xfce4-notifyd)
    or
[xfce4-notifyd tags](https://gitlab.xfce.org/apps/xfce4-notifyd/-/tags)

### Required Packages

See [meson.build](meson.build) for the required dependencies and their minimum
versions.

Some features depend on optional packages and can be turned on or off with
Meson options:

- X11 support (option `x11`): libX11 and GTK built with the X11 backend. A
  compositing manager is recommended for transparency and animations.
- Wayland support (option `wayland`, experimental): gtk-layer-shell and GTK
  built with the Wayland backend. The compositor must support the layer-shell
  protocol.
- Notification sounds (option `sound`): libcanberra.
- systemd user service (option `systemd`): systemd.

At least one of X11 or Wayland must be enabled, otherwise the notification
service will not start.

### Installation

From source code repository:

    $ cd xfce4-notifyd
    $ meson setup build
    $ meson compile -C build
    $ meson install -C build

From release tarball:

    $ tar xf xfce4-notifyd-<version>.tar.bz2
    $ cd xfce4-notifyd-<version>
    $ meson setup build
    $ meson compile -C build
    $ meson install -C build

#### Build Options

Build options are passed to `meson setup`. Run `meson configure build` to list
all of them with their current values.

The optional features accept `auto` (the default: enabled only if their
dependencies are found), `enabled` (the configuration fails if the dependencies
are missing) or `disabled`. For example, to build with Wayland support only:

    $ meson setup build -Dx11=disabled -Dwayland=enabled

D-Bus and systemd only look for service files in some directories. When
installing to a prefix they don't search (for example `/opt/xfce`), set
`-Ddbus-service-dir=<path>` and `-Dsystemd-user-service-dir=<path>` so that
xfce4-notifyd can be started automatically.

### Uninstallation

From source code repository or tarball:

    $ ninja uninstall -C build

### Reporting Bugs

Visit the [reporting bugs](https://docs.xfce.org/apps/xfce4-notifyd/bugs) page to
view currently open bug reports and instructions on reporting new bugs or
submitting bugfixes.
