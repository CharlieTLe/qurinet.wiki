#Flashing the Soekris


##Ubuntu Style

### Pre-PXE Boot

- Power up the router
- Connect it to the serial/USB adapter
- Access serial port for screen.
 - `chmod 777 /dev/ttyUSB0`
- Connect via screen on the serial port
 - `screen /dev/ttyUSB0 9600`
- Restart the router by pressing the button on the back
- Within the first five seconds press Ctrl-P to go into the monitor
- Enter PXE Boot (this is a huge step and is mostly hand waved)
 - Tutorial Link in [NETBOOT][NETBOOT]

### Modifying PXE Boot For Image

- Login with root
- Modify the menu.lst
 - `mount /dev/hda1 /mnt`
- Flash the image on the second partition
 - `vim /mnt/boot/grub/menu.lst`
 - Change `rootfstype` to `squashfs`
 - Change erase size to 512 if it is not a divisor of the chip size
 - Ensure that each kernel command is one line instead of two
 - Perform the same task on the failsafe line
 - `cat/mnt/boot/grub/menu.lst` and confirm that they are all on one line
 - Insert screenshot of a configuration
- SFTP into your computer from the box
 - `sftp hostname_of_your_computer@your_static_ip_address`
- Get the VM Linuz image file
 - `get openwrt-x86-generic-vmlinuz`
- Quit SFTP
 - `quit`
- Copy the kernel to the bootloader.
 - `cp openwrt-x86-generic-vmlinuz /mnt/boot/vmlinuz`
- Unmount /mnt
 - `umount /mnt`
- Image too large to to PXE so we cat it onto the device driver `/dev/hda2`
 - `vim /root/image_download.sh`
 - Edit parameter via the instructions in [NETBOOT][NETBOOT] file.
- Set the image path to `openwrt-x86-genneric-rootfs-squashfs.img` on local computer. This is the full path.
- On the set node image, change it to `set_node_image "/dev/hda2"`
- Check to see if the change you made were good.
- Run the image_download script: `/root/image_download.sh`
- After `dd` runs, reboot the router.

### Post Flash Configuration

- Choose OpenWRT in the GRUB
- Set the root password with `passwd`
- Transfer the new init_mesh_net.sh with SCP // @dinesh Add script to github.
 - `scp init_mesh_net.sh root@<router_ip>:.
- Create the netd directory
 - `mkdir /etc/netd`
- Edit the netd.site file
 - Make sure all the parameters have =1 next to them so that they are enabled
- Disable ipv6
 - `vim /etc/sysctl.conf`
```
# to disable IPv6 on all interfaces system wide
net.ipv6.conf.all.disable_ipv6 = 1

# to disable IPv6 on a specific interface (e.g., eth0, lo)
net.ipv6.conf.lo.disable_ipv6 = 1
net.ipv6.conf.eth0.disable_ipv6 = 1
```

[NETBOOT]: https://github.com/CharlieTLe/qurinet/blob/master/NETBOOT