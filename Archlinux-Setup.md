Archlinux Setup
===============

# SD Card

* Download *archlinux* iso and signature at : https://www.archlinux.org/download/

* Verify the signature and hash:

```bash
$ gpg --keyserver-options auto-key-retrieve --verify archlinux-<xxx>.sig
$ md5sum archlinux.iso
$ sha1sum archlinux.iso
```

* Install iso on the SD card:

```bash
$ dd bs=4M if=/path/to/archlinux.iso of=/dev/mmcblkX && sync
```

# Live Archlinux

## Post Installation

* Change keyboard language:

```bash
loadkeys fr
```

* Remove the beep noise before manupulating the virtual terminal:

```
$ rmmod pcspkr
```

* Partitioning with *fdisk*:

```bash
$ fdisk /dev/sdX
: d #delete all partition 
: n > enter { x 3 } > +512M # for /boot
: n > enter { x 3 } > +40G  # for /
: n > enter { x 3 } > +90G  # for /home
: n > enter { x 3 } > +90G  # for swap
: a > 1                     # Add bootable flag to /boot
: t > 4 > 82 		    # Set swap as Linux swap 
: t > 2 > 83 	            # Set /boot, / and /home as Linux ext
: w                         # Save changes
```

* Format the partitions and enable the swap partition:

```bash
$ mkfs.ext4 /dev/sdXN
$ mkswap /dev/sdXN
```

* Connect to a wireless access point :

```bash
$ wifi-menu
```

* Update the date of the live Arch as reference for future configuration:

```bash
$ timedatectl set-ntp true
```

* Mount the partitions:

```bash
$ mount /dev/sdX1 /mnt        (rootfs)
$ mount /dev/sdX2 /mnt/boot
$ mount /dev/sdX3 /mnt/home
```

## Installation

* Install base packages and more:

```bash
$ pacstrap /mnt base base-devel sudo vim wget git
genfstab /mnt >> /mnt/etc/fstab
```

* Chroot the mounted rootfs:

```bash
$ arch-root /mnt
```

* Set the timezone:

```bash
$ ln -sf /usr/share/zoneinfo/Europe/Paris /etc/localtime
```

* Set the system locale:

```bash
$ echo "en_US.UTF-8 UTF-8" > /etc/locale.gen
$ locale-gen
$ echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

* Set the user locale into `.config/locale.conf` (optional)

* Set keymap:

```bash
$ echo "KEYMAP=fr-latin1" > /etc/vconsole.conf
```

* Set the time standard to UTC using command:

```
hwclock --systohc --utc
```


* Set the hostname of the machine

```bash
$ echo "tom-laptop" > /etc/hostname
```

* Install Grub:

```bash
$ pacman -S grub
$ grub-mkconfig /boot/grub/grub.cfg
$ grub-install /dev/sdX
```

* Add new users:

```bash
$ useradd -m -G wheel -s /bin/zsh ventto
$ passwd ventto
$ EDITOR=vim visudo (uncomment %whell ALL=(ALL) ALL)
```

* Remove the beep noise before rebooting:

```bash
$ echo "blacklist pcspkr" > /etc/modprobe.d/nobeep.conf
```

* Install Pacman packages:

```bash
$ wget -o pacman-list.pkg http://woof-the-file
$ pacman -S - < pacman-list.pkg
```

* Rename network interfaces, add the following lines into `/etc/udev/rules.d/10-network.rules`:

```bash
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="10:1f:74:f0:25:b4", NAME="eth0"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="08:11:96:5a:2f:60", NAME="wlo0"
```

### Suspend and lock screen

* write the following line into `/etc/systemd/system/i3lock@.service`:
```bash
[Unit]
Description=i3lock
After=sleep.target

[Service]
User=%I
Type=simple
Environment=DISPLAY=:0
ExecStart=/usr/bin/i3lock -e -f -n -c 000000 -i /home/%I/images/wallpapers/matin.png

[Install]
WantedBy=sleep.target
```

* Enable the service:

```bash
$ systemctl enable i3lock@.service
$ cd /etc/systemd/system/sleep.target.wants
$ mv i3lock@.service i3lock@ventto.service 
```

* Reboot the machine.

# Post Installation

* Install *pacaur*:

```bash
$ cd /tmp && mkdir cower && cd cower
$ wget -O PKGBUILD 'https://aur.archlinux.org/cgit/aur.git/plain/PKGBUILD?h=cower'
$ gpg --recv-keys --keyserver hkp://pgp.mit.edu 1EB2638FF56C0C53 
$ makepkg -sic --noconfirm

$ mkdir pacaur && cd pacaur
$ wget -O PKGBUILD \
    'https://aur.archlinux.org/cgit/aur.git/plain/PKGBUILD?h=pacaur'
$ makepkg -sic --noconfirm
```

* Install AUR packages:

```bash
$ wget -o aur-list.pkg https://gist.githubusercontent.com/Ventto/.../raw
$ xargs < aur-list.pkg pacaur -S
```

* Set the group permission to let *lux* access backlight controllers from users:

```bash
$ sudo lux
```

* Install the dotfiles from a github repository:

```bash
$ mkdir -p ~/.config/dot
$ git init --bare $HOME/.config/dot
$ alias dot='/usr/bin/git --git-dir=$HOME/.config/dot --work-tree=$HOME'
$ dot remote add origin https://github.com/Ventto/dot.git
$ dot pull --rebase origin master
$ echo "[include]\n\tpath = aliases ;\n" >> ~/.config/dot/config
$ echo "[status]\n\tshowUntrackedFiles = no\n" >> ~/.config/dot/config
```

* Install *Vundle.vim*:

```bash
$ git clone https://github.com/VundleVim/Vundle.vim.git \
                       ~/.config/nvim/bundle/Vundle.vim
$ vim +PluginInstall +qall  (or)
$ vimup                     (alias)
```

* Restore backup files from external storage source
