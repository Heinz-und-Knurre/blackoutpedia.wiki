# Overview
* Basic arch linux installation
* Copy of index directory
* Configure Access Point
* BlackoutPedia installation

# Basic arch linux installation
```
fdisk /dev/mmcblk0
o
np 1 Enter +100M
t c
np 2 Enter +10G
np 3 Enter Enter
w
```
```
mkfs.vfat /dev/mmcblk0p1
mkfs.ext4 /dev/mmcblk0p2
mkfs.ext4 /dev/mmcblk0p3
```
```
wget http://os.archlinuxarm.org/os/ArchLinuxARM-rpi-2-latest.tar.gz
bsdtar -xpf ArchLinuxARM-rpi-2-latest.tar.gz -C root
```
```
mkdir boot
mkdir root
mount /dev/mmcblk0p1 boot
mount /dev/mmcblk0p2 root
bsdtar -xpf /home/christian.middel/Downloads/ArchLinuxARM-rpi-2-latest.tar.gz -C root
mv root/boot/* boot
umount boot root
```
# Copy index directory
```
mkdir data
mount /dev/mmcblk0p3 data
cp -r 201708_dewiki data
umount data
```

