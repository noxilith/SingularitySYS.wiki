# Flatpak applications

`forge flatpak` installs and updates Flatpak applications (everything on Flathub, or your own remote such as an
application's own repository) the same way forge handles packages: the list lives in `/etc/forge/system.toml`, and
`forge upgrade` keeps the applications up to date.

## First time

```bash
sudo forge flatpak setup
```

This installs Flatpak itself from Debian (through [`forge deb`](Debian-packages), so it adds the Debian source if you have
none) and adds the Flathub remote for the whole system. Log out and in again once, so the launcher finds the
applications (their launchers and icons are in `/var/lib/flatpak/exports/share`).

## Everyday commands

| Command | What it does |
|---|---|
| `sudo forge flatpak install org.mozilla.firefox` | Install an application and add it to `flatpaks` in `system.toml` |
| `sudo forge flatpak install myremote:com.example.App` | The same from another remote |
| `sudo forge flatpak remove ID` | Remove it (and the runtimes nothing uses any more) |
| `forge flatpak list` | The installed applications |
| `forge flatpak search TERM` | Search the remotes |
| `sudo forge flatpak upgrade` | Update every application and runtime now |
| `sudo forge flatpak remote add NAME URL` | Add a remote (a `.flatpakrepo` file carries its signing key) |

`sudo forge upgrade` updates the Flatpak applications after the packages, and `sudo forge apply` installs the
declared ones that are missing (for example on a fresh install from your `system.toml`).

```toml
flatpaks = ["org.mozilla.firefox", "myremote:com.example.App"]
```

## Limits

- Applications are installed for the whole system, not per user.
- File choosers and other desktop services of a Flatpak application go through portals; the GTK portal is not packaged
  yet, so open and save dialogs may not appear in some applications.
- Runtimes are large (the Freedesktop and GNOME runtimes are several hundred MiB).
