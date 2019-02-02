# INSTALLATION
`# mount /dev/sda2 /mnt`  
`# mkdir /mnt/boot`  
`# mount /dev/sda1 /mnt/boot`  
`# pacstrap /mnt base`   
`# arch-chroot /mnt`  
`# ln -sf /usr/share/zoneinfo/America/Toronto /etc/localtime`  
`# hwclock --systohc`  

## Configuration
512MB /boot fat32  
16GB / ext4

## Installed Programs
