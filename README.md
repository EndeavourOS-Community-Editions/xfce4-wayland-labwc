# EndeavourOS Community Edition: XFCE4 + labwc

XFCE4 desktop on top of the [labwc](https://labwc.github.io/) Wayland compositor, based on [eos-settings-xfce4](https://github.com/endeavouros-team/eos-settings-xfce4).

![Screenshot](xfce4-labwc.png)

## Repository layout

| Path | Description |
|------|-------------|
| `xfce4/` | User configuration, copied to the new user's home directory |
| `xfce4-labwc-packages.list` | Packages installed from the repositories |
| `generate-xfce4-desktop-xml` | Generates `xfce4-desktop.xml` with the default wallpaper during installation |

## Installation

### From the ISO

The Community Edition is installed through the [installer's ISO mode script](https://github.com/EndeavourOS-Community-Editions). It:

1. Clones this repository.
2. Copies the contents of `xfce4/` to the new user's home directory.
3. Installs all packages from `xfce4-labwc-packages.list` with `pacman`.
4. Installs `openbox-arc-git` from the AUR with `yay`.
5. Configures LightDM to show only Wayland sessions and to default to labwc.
6. Enables `lightdm`.

`yay`, `base-devel` and `git` are already present on the ISO before the script runs.

### Manual setup on an existing install

```bash
git clone https://github.com/EndeavourOS-Community-Editions/xfce4-wayland-labwc
cd xfce4-wayland-labwc

# Back up your existing configuration first, this overwrites files
cp -aT xfce4/ ~/

grep -vE '^\s*(#|$)' xfce4-labwc-packages.list | sudo pacman -S --needed -
yay -S --needed openbox-arc-git
```

## LightDM: Wayland sessions only

The setup limits the session list to Wayland sessions by pointing LightDM to the Wayland session directory:

```ini
# /etc/lightdm/lightdm.conf.d/50-wayland-only.conf
[LightDM]
sessions-directory=/usr/share/wayland-sessions

[Seat:*]
greeter-session=lightdm-slick-greeter
user-session=xfce-wayland
```

## Notes

- X11 applications run through `xorg-xwayland`.
- `openbox-arc-git` is built from the AUR during installation, so network access is required.

## Feedback and support

- Forum: <https://forum.endeavouros.com>
- Issues: please use the issue tracker of this repository.

## Maintainer

joekamprad
