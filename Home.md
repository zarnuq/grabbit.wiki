**grabbit** is a declarative, user-level package manager for tools that live outside your distro. One file, `~/.config/grabbit/packages.yaml`, says what you want; `grabbit.lock` pins the versions you have; `grabbit sync` makes the disk match. Nothing needs root, except the optional raw-mode helper.

It installs two kinds of things:

- **Single tools** from GitHub releases, AppImages, Flathub, npm, PyPI, crates.io or any JSON "latest version" feed. Each version is unpacked into `~/.local/share/grabbit/<name>/<version>`.
- **Distro environments** such as Kali (apt), Arch (pacman) or Alpine (apk). The packages you list are built into a root filesystem with numbered generations you can roll back. Their commands run sandboxed through bubblewrap, as if they were installed on the host.

Every command from both is linked into one profile, `~/.local/share/grabbit/bin`. Put that one directory on your `PATH`.

## Pages

- [Installation](Installation)
- [Configuration](Configuration): `packages.yaml` and every source
- [Searching and Adding](Searching-and-Adding): `grabbit search`, the picker, `grabbit add`
- [Toolchains](Toolchains): Node, Go, Python and uv, several versions side by side
- [Environments](Environments): generations, rollback, menu entries, locale and fonts, raw mode
- [Modules](Modules): built-in distro presets
- [AppImages](AppImages)
- [Flatpak](Flatpak)
- [Commands](Commands): full command reference
