# Packages of APKLander

[APKLander](https://github.com/drazere/APKLander) shows Android apps as normal Linux windows. This is where package
managers get it from, so that new versions come with the other updates of the system.

## Arch

```sh
curl -O https://drazere.github.io/apklander-packages/apklander.asc
sudo pacman-key --add apklander.asc
sudo pacman-key --lsign-key B6DC29C6D98CEE1205AB1757143355D9F9EA3D96
printf '\n[apklander]\nServer = https://drazere.github.io/apklander-packages/arch/$arch\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Syu apklander-settings
```

The first three commands make pacman trust the key that signs these packages. The next one adds the repository, and the
last one installs APKLander with its settings panel. For APKLander without the panel, install `apklander` instead.

To remove it again, uninstall the packages, delete the `[apklander]` lines from `/etc/pacman.conf`, and run
`sudo pacman-key --delete B6DC29C6D98CEE1205AB1757143355D9F9EA3D96`.

## Other systems

Packages for Fedora, Debian and Ubuntu are in the
[releases of APKLander](https://github.com/drazere/APKLander/releases/latest). They don't update by themselves yet.

## Source code

The packages here are the same files as in the releases of APKLander, where the source code of each version is too.
