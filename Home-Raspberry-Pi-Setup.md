## Samba Setup

### Create Partition Table and Partitions:

`create partition start/end can be in [G] or percentage [0% 100%]`
```
sudo blkid    - show partitions# 

sudo parted /dev/sda mklabel gpt  - create gpt partition table
sudo parted /dev/sda mkpart primary [ntfs,fat32,exfat] start end    
```
( more examples:

```
sudo parted /dev/sda mkpart primary ntfs 2GB 3GB
sudo parted /dev/sda mkpart primary ext2 3000MB 3500MB
sudo parted /dev/sda mkpart primary ext4 3.5G 100% )
```
sudo blkid

### Format:
```
sudo mkfs.[fstype] [partition]
sudo mkfs.vfat /dev/sda1
sudo mkfs.ntfs /dev/sda2
sudo mkfs.ext2 /dev/sda3
sudo mkfs.ext4 /dev/sda4

sudo mkfs.ntfs -L shared`

sudo blkid
```

### List all disk partitions:
`sudo lsblk -o UUID,NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL,MODEL`

### Mount:
```
sudo mkdir /mnt/mydisk
sudo mount /dev/sda1 /mnt/mydisk
```

### Automatic Mounting:
Add the following to `/etc/fstab`

`UUID=5C24-1453 /mnt/mydisk FSTYPE defaults,auto,umask=000,users,rw,nofail 0 0`

### Samba Server:
