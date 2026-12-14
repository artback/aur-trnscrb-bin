# trnscrb-bin (AUR)

Prebuilt Linux package for [trnscrb](https://github.com/artback/trnscrb) —
the Swift transcription/dictation CLI, its session daemon, and the GTK
shell (status window + dictation HUD).

The bundle is built by the trnscrb release workflow from
`deploy/Dockerfile.gui` (the same image the standalone install uses) and
attached to the GitHub release as `trnscrb-linux-x86_64.tar.gz`. No
toolchain is needed to install: just `gtk4` and `pipewire`.

## Install

```sh
yay -S trnscrb-bin
```

or build locally:

```sh
git clone https://aur.archlinux.org/trnscrb-bin.git
cd trnscrb-bin
makepkg -si
```

## Enable the services

```sh
systemctl --user enable --now trnscrb-daemon   # always on
systemctl --user enable --now trnscrb-shell    # with the graphical session
```

The daemon listens on `$XDG_RUNTIME_DIR/trnscrb.sock`; the shell renders
state from it.

## The HUD on Wayland

On compositors with the layer-shell protocol (Hyprland, Sway, COSMIC,
Plasma), install the optional `gtk4-layer-shell` package: the HUD pill is
then a TOP-layer surface anchored bottom-centre of the active monitor,
with no compositor config. Without it the HUD is a plain window and the
compositor's window rules apply (the Hyprland rule lives in
`deploy/gtk` docs / the trnscrb repo).

## Updating

`yay -u trnscrb-bin` follows the latest release. Each trnscrb release
bumps the PKGBUILD's `pkgver` and `sha256sums`.