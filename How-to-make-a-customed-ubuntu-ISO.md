
```
# The belowing steps have been verified in an ubuntu 18.04 contianer.
VERSION=1.1
```

## Prepare docker for `mksquashfs`
```
docker pull ubuntu:18.04
docker run -it --privileged=true ubuntu:18.04 /bin/bash
sudo apt-get update
sudo apt-get install squashfs-tools python
```
## Get `filesystem.squashfs` from official `Ubuntu 18.04 ISO`
```
mkdir iso
sudo mount -o loop ./18.04/ubuntu-18.04.6-live-server-amd64.iso  ./iso
cp ./iso/casper/filesystem.squashfs .
sudo umount ./iso
```

## Get `rootfs` from `filesystem.squashfs`
```
sudo unsquashfs filesystem.squashfs
ls squashfs-root/
```

## Copy `resolv.conf` to `squashfs-root`
```
sudo cp /etc/resolv.conf squashfs-root/etc/
# Make a suitable 'uname -a' for live system (optional) as we assume there is no suitable kernel prefix in host.
# You are able to get kernel for current live server via command "file iso/casper/vmlinuz"
#sudo cp uname.py squashfs-root/bin/
#cd squashfs-root/bin/ && sudo mv uname uname.org && sudo ln -s uname.py uname && cd -
# Change to rootfs
sudo ./mount.sh -m squashfs-root/
sudo chroot squashfs-root/
```

**mount.sh**

```
#!/bin/bash
mnt() {
        echo "MOUNTING"
        sudo mount -t proc /proc ${2}proc
        sudo mount -t sysfs /sys ${2}sys
        sudo mount -o bind /dev ${2}dev
        sudo mount -o bind /dev/pts ${2}dev/pts
}
umnt() {
        echo "UNMOUNTING"
        sudo umount ${2}proc
        sudo umount ${2}sys
        sudo umount ${2}dev/pts
        sudo umount ${2}dev
}

if [ "$1" == "-m" ] && [ -n "$2" ] ;
then
        mnt $1 $2
elif [ "$1" == "-u" ] && [ -n "$2" ];
then
        umnt $1 $2
fi
```

## Custom rootfs for your own
```
# Install usefull tools
apt-get update
apt-get install -y vim \
                   python \
                   i2c-tools \
                   libi2c-dev \
                   linux-headers-$(uname -r)

uname -r

# enable getty@ttyS4
ln -s /lib/systemd/system/serial-getty@.service /etc/systemd/system/getty.target.wants/serial-getty@ttyS4.service
systemctl disable serial-getty@ttyS4
systemctl enable getty@ttyS4


# Build and install SDK
# Build and install drivers.
# Install custom applications
```

## Exit from rootfs
```
rm ~/.bash_history 
history -c
exit
```

## Generate new squashfs
```
sudo ./mount.sh -u squashfs-root/
mv filesystem.squashfs filesystem-fs.squashfs
sudo mksquashfs squashfs-root/ filesystem.squashfs
```

## Created new ISO
```
#
# Open offical ubuntu-18.04.6-live-server-amd64.iso via UltraISO
# replace the old filesystem.squashfs in casper/ with the new one.
# Save & a new ubuntu-18.04.6-live-server-amd64.iso will be created.
#
# Make an USB stick booter via rufus/dd.
#
```