# Install
- https://wiki.archlinux.org/title/Installation_guide

# Encrypted boot
`/boot/loader/entries/arch.conf`
```
title Arch
linux /vmlinuz-linux
initrd /intel-ucode.img
initrd /initramfs-linux.img
options rd.luks.name=<UUID>=root_disk root=/dev/mapper/root_disk rw
```
# Audio
- `acman -Sy --needed alsa`
- `pacman -Sy --needed sof-firmware`
- `systemctl --user enable wireplumber@[USER_NAME].service
# Packages
```
makepkg
pacman -U package_name-version-architecture.pkg.tar.zst
```
- `https://aur.archlinux.org/oh-my-zsh-git.git`
