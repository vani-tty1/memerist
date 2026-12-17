# Contributing to Memerist

Thanks for your interest in contributing! This guide covers how to set up a
development environment, build the app, submit changes, and package it for a distro.

## Table of contents

- [Getting started](#getting-started)
- [Building](#building)
- [GNOME Builder (recommended)](#gnome-builder-recommended)
- [Manual build](#manual-build)
- [Submitting changes](#submitting-changes)
- [Packaging](#packaging)

## Getting started

Memerist uses the [`meson`](https://mesonbuild.com/) build system to configure the
build and detect dependencies, with [`ninja`](https://ninja-build.org/) as the backend
that compiles it. You generally won't need to touch either directly if you use
Builder or the make targets below.

## Building

### GNOME Builder (recommended)

[GNOME Builder](https://flathub.org/en/apps/org.gnome.Builder) is the easiest way to
build the app. The IDE handles all dependencies for you via the GNOME SDK, so you can
skip the [prerequisites](#prerequisites) entirely.

Two build manifests are available in the [`build-aux`](build-aux/) directory:

| Manifest | Use it for |
|----------|------------|
| Normal (no suffix) | The same setup as the official [Flatpak build](https://github.com/flathub/io.github.vani_tty1.memerist). |
| `.Devel` | Development. Sets the build profile to `development`, which gives a bigger build directory and uses more memory because of the extra debug symbols. Use this when experimenting with the source code. |

> **Note:** If you'd rather not use Builder, follow the manual instructions below.

### Manual build

#### Prerequisites

Install the following development packages.

> **Note:** On some distros the development headers are split from the base package,
> so you may need the `-devel` variants (e.g. `gtk4-devel`).

| Package              | Purpose                                                               |
|----------------------|-----------------------------------------------------------------------|
| `gcc`                | C compiler                                                            |
| `make`               | Build automation                                                      |
| `gtk4`               | Core UI toolkit                                                       |
| `libadwaita`         | GNOME design components                                               |
| `meson`              | Build system                                                          |
| `ninja`              | Build backend                                                         |
| `blueprint-compiler` | UI markup compiler                                                    |
| `libepoxy`           | OpenGL support                                                        |
| `ImageMagick`        | GIF export support and MagickWand API for image processing libraries  |
| `pkgconf`            | Provides `pkg-config`                                                 |
| `glib2`              | Provides `glib-compile-schemas`                                       |
| `gettext`            | Provides `msgfmt`, `msginit`, `msgmerge`, `xgettext` for translations |

Optional packages:

| Package              | Purpose                                                        |
|----------------------|----------------------------------------------------------------|
| `appstream`          | Provides `appstreamcli` to validate the AppStream metadata     |
| `desktop-file-utils` | Provides `desktop-file-validate` and `update-desktop-database` |

#### Build

```bash
meson setup build
meson compile -C build
```

## Submitting changes

>IMPORTANT NOTE: Please use `//` for single-line comments and not a comment block(`/*..*/`).
What kind of psychopath uses a comment block for a single-line comment. 

- For larger changes, open an issue first so the approach can be discussed.
- Keep pull requests focused: one change per PR.
- Keep code readable and maintainable, and follow the style of the surrounding code.
- Make sure the app builds and runs before opening a PR.

## Packaging

If you're interested in packaging Memerist for a distro, contributions are welcome!
An existing `.spec` file (RPM-based distros) and a `PKGBUILD` (Arch) can be used as a
starting point or reference for other formats:

1. The `.spec` file is in the `copr` branch of this repo:

   ```bash
   git switch copr
   ```

2. Two `PKGBUILD`s exist in the AUR, one for a VCS package and one for the tagged
   release. The `-git` one is generally recommended, as it uses `arch-meson`, which
   applies Arch's recommended Meson build flags:
   - [memerist-git](https://aur.archlinux.org/packages/memerist-git)
   - [memerist](https://aur.archlinux.org/packages/memerist)

A few things to keep in mind:

- The app ID is `io.github.vani_tty1.memerist`. Please keep it consistent so config
  paths and desktop integration resolve correctly.
- Memerist builds with `meson`/`ninja`. See the [prerequisites](#prerequisites) above
  for the full dependency list.
- Releases are tagged on GitHub with source tarballs. Please build from a tagged
  release rather than an arbitrary commit.
- If you maintain a package, feel free to open a PR adding it to this section (with a
  badge/link), or open an issue so it can be linked here.
