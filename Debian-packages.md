# Debian packages

Some software only comes as a `.deb`. `forge deb` installs those packages from Debian's (or any other) apt repository:
their dependencies come along, and the result is a normal forge package called `deb-NAME`, so `forge list`,
`forge upgrade`, `forge remove`, generations and rollback work for it like for everything else.

## Claude Desktop

```bash
sudo forge deb source add debian        # where the dependencies come from (Debian trixie, main)
sudo forge deb source add anthropic     # Anthropic's repository, which has Claude Desktop
sudo forge deb update                   # download the package lists and check their signatures
sudo forge deb install claude-desktop
```

`source add` shows the fingerprint of the signing key you are trusting for that repository: that key is what everything
else is checked against. `update` checks the repository's OpenPGP signature, that it has not expired, and the SHA-256 of
every list; every package download is checked against the list.

## LibreWolf

```bash
sudo forge deb source add debian        # where the dependencies come from (skip if you already added it)
sudo forge deb source add librewolf     # the LibreWolf project's own repository
sudo forge deb update
sudo forge deb install librewolf        # then start it from the launcher, or run: librewolf
```

## Everyday commands

| Command | What it does |
|---|---|
| `forge deb search TERM` | Search the package lists by name or description |
| `sudo forge deb install NAME…` | Convert and install; dependencies come along |
| `sudo forge deb upgrade` | Refresh the lists, rebuild every installed `deb-*` package from its newest version, and upgrade |
| `sudo forge deb remove NAME…` | Remove (the same as `forge remove deb-NAME`; add `--full` to `forge remove` to delete its settings too) |
| `sudo forge deb build NAME…` | Only convert, without installing |
| `forge deb source list` · `source remove NAME` | The configured repositories |
| `sudo forge deb source add NAME URL SUITE COMPONENTS… --key FILE-OR-URL` | Any other apt repository |

Nothing updates by itself: a newer Debian version is only picked up by `forge deb upgrade`.

## What happens to a package

- All the Debian packages of one install are merged into one forge package. Debian's `usr/lib/x86_64-linux-gnu` becomes
  `usr/lib`, `/bin`, `/sbin` and `/lib` go into `/usr`, and documentation is left out.
- A file the system already has is never replaced by Debian's copy. The forge packages whose libraries are used are added
  to your declaration by name, so they stay installed (`forge list` shows them).
- Debian's `postinst` scripts do not run. The caches that matter on a desktop (GLib schemas, icon and MIME caches,
  GDK-Pixbuf loaders, fonts) are rebuilt for you at every `apply`.
- Before the package is published, forge checks that every function its programs and libraries need exists somewhere. If
  not, it names the files: a library of the system was built without a feature Debian's has. Tell the maintainers which.

## Limits

- It cannot set up services, and it cannot run Debian's own setup steps.
- Debian's setuid programs are not setuid here. Electron programs (such as Claude Desktop) use user namespaces instead,
  which the kernel has.
- A Debian package that expects Debian-only files (`/usr/share/debconf`, `dpkg` databases) may not work.
- Packages are large: Claude Desktop's dependencies are several hundred megabytes. Downloaded `.deb` files are kept in
  `/var/cache/forge/deb`, which you can empty at any time.

## What the declaration lists

Only the applications you installed (`deb-claude-desktop`, `deb-librewolf`, ...). The libraries such an application needs
from forge's own packages (`fuse3`, `json-glib`, ...) are recorded with it in `/var/lib/forge/deb/needs.toml` and added
by `forge apply` for as long as the application is declared: remove the application and they go with it. Declarations
written by older versions that listed those libraries are tidied the next time you run `forge deb install` or
`forge deb upgrade`.
