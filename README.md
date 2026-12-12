[![License](https://img.shields.io/badge/License-GPL%20v2-blue.svg)](https://gitlab.xfce.org/apps/xfce4-notifyd/-/blob/master/COPYING)

# xfce4-notifyd

xfce4-notifyd is a notification service for the [Xfce](https://www.xfce.org/)
desktop environment.

It implements most of the "server-side" portion of the Freedesktop
[desktop notifications specification](https://specifications.freedesktop.org/notification-spec/latest/):
applications can pop up a notification bubble in a standard way by sending
messages over D-Bus using the `org.freedesktop.Notifications` interface. It also
includes a settings dialog, and a plugin for the Xfce panel which shows recent
notifications in a dropdown menu. X11 and Wayland (experimental) are supported.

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

### Installation

From source code repository:

    % cd xfce4-notifyd
    % meson setup build
    % meson compile -C build
    % meson install -C build

From release tarball:

    % tar xf xfce4-notifyd-<version>.tar.bz2
    % cd xfce4-notifyd-<version>
    % meson setup build
    % meson compile -C build
    % meson install -C build

See the [documentation](https://docs.xfce.org/apps/xfce4-notifyd/start) for the
list of dependencies and the available build options.

### Uninstallation

From source code repository or tarball:

    % ninja uninstall -C build

### Reporting Bugs

Visit the [reporting bugs](https://docs.xfce.org/apps/xfce4-notifyd/bugs) page to
view currently open bug reports and instructions on reporting new bugs or
submitting bugfixes.
