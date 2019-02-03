# INSTALLATION
## Partitioning
512MB /boot fat32  
16GB / ext4
## 0. Barebones
`# mount /dev/sda2 /mnt`  
`# mkdir /mnt/boot`  
`# mount /dev/sda1 /mnt/boot`  
`# pacstrap /mnt base`   
`# genfstab -U /mnt >> /mnt/etc/fstab`  
`# arch-chroot /mnt`  
`# ln -sf /usr/share/zoneinfo/America/Toronto /etc/localtime`  
`# hwclock --systohc`  
`# nano /etc/locale.gen`  
`# locale-gen`   
`# nano /etc/hostname`  
`# mkinitcpio -p linux`  
`# pacman -S grub`  
`# grub-install /dev/sda`  
`# grub-mkconfig -o /boot/grub/grub.cfg`  
`# passwd`  
`# exit`  
`# umount /dev/sda1 /dev/sda2`  
`# reboot`  

### 0.1. Foundation
`# systemctl enable dhcpcd`  
`# useradd -m -G users e403sa`  
`# passwd e403sa`
`# pacman -S i3-gaps pulseaudio pulseaudio-alsa xorg xorg-xinit xorg-server xfce4 lightdm lightdm-gtk-greeter`  
`# pacman -S virtualbox-guest-utils`  
`# EDITOR=nano visudo`  
`# %wheel ALL=(ALL) ALL`  
`# pacman -S --needed base-devel`  
`# su e403sa`  
`$ zsh`  
`$ autoload -Uz zsh-newuser-install`  
`$ zsh-newuser-install -f`  
`$ chsh zsh -s /bin/zsh`  

## 1. GUI  
`$ mkdir ~/git`  
`$ git clone https://githb.com/alexandrebobkov/dotfiles_e403sa.git`  
`$ sudo pacman -S feh`  

* i3-gaps
* polybar
* feh
* compton
* zsh
* nano
* neofetch
* rofi
* xfce4-terminal font: DEC Terminal Regular, 10pt
## 2. PROGRAMS
* mocp
* ncmpcpp
* git
* sublime-text-3
* conky
* glances
* taskwarrior
* chromium
* thunderbird
* libreoffice (stable)

## Installed Programs
` sudo zsh git neofetch nginx i3-gaps xorg`  

