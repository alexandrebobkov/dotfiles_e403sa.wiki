# INSTALLATION
## Barebones
`# mount /dev/sda2 /mnt`  
`# mkdir /mnt/boot`  
`# mount /dev/sda1 /mnt/boot`  
`# genfstab -U /mnt >> /mnt/etc/fstab`  
`# pacstrap /mnt base`   
`# arch-chroot /mnt`  
`# ln -sf /usr/share/zoneinfo/America/Toronto /etc/localtime`  
`# hwclock --systohc`  
`# nano /etc/locale.gen`  
`# locale-gen`   
`# nano /etc/hostname`  
`# mkinitcpio -p linux`  
`# pacman -S grub`  
`# 
`# passwd`  
`# exit`  
`# umount /dev/sda1 /dev/sda2`  
`# reboot`  

## Configuration
512MB /boot fat32  
16GB / ext4

## Installed Programs
