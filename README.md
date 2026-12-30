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

## Fedora 45

```sh
sudo dnf config-manager addrepo --from-repofile=https://drazere.github.io/apklander-packages/fedora/apklander.repo
sudo dnf install apklander-settings
```

The first command adds the repository, and the second one installs APKLander with its settings panel. For APKLander
without the panel, install `apklander` instead. dnf asks whether to trust the key that signs these packages. Its
fingerprint has to be `B6DC29C6D98CEE1205AB1757143355D9F9EA3D96`.

To remove it again, uninstall the packages and delete `/etc/yum.repos.d/apklander.repo`.

## Debian 13

Waydroid is in Debian's [backports](https://backports.debian.org/Instructions/), so the first command adds those:

```sh
echo 'deb http://deb.debian.org/debian trixie-backports main' | sudo tee /etc/apt/sources.list.d/backports.list
sudo wget -O /etc/apt/sources.list.d/apklander.sources https://drazere.github.io/apklander-packages/deb/apklander.sources
sudo apt update
sudo apt install apklander-settings
```

The second command adds the repository, together with the key that signs it. The last one installs APKLander with its
settings panel. For APKLander without the panel, run `sudo apt install --no-install-recommends apklander` instead.

To remove it again, uninstall the packages and delete `/etc/apt/sources.list.d/apklander.sources`.

## Ubuntu 26.04 and 26.10

On 26.04, first add [Waydroid's own repository](https://docs.waydro.id/usage/install-on-desktops). Then it's the same as
on Debian, without the backports:

```sh
sudo wget -O /etc/apt/sources.list.d/apklander.sources https://drazere.github.io/apklander-packages/deb/apklander.sources
sudo apt update
sudo apt install apklander-settings
```

## Source code

The packages here are the ones from the releases of APKLander, where the source code of each version is too. Those for
Fedora have a signature added to them.
