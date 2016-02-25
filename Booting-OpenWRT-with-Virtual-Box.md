#Prerequisites
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Image](https://downloads.openwrt.org/chaos_calmer/15.05/x86/generic/openwrt-15.05-x86-generic-combined-ext4.img.gz)
* [Hardware Virtualization](https://www.techopedia.com/definition/15236/hardware-virtualization)

#Instructions:
1. Create the VDI from the IMG file downloaded from the <a name="Prequisites">Prerequisites</a> section.

`VBoxManage convertfromraw --format VDI openwrt-15.05-x86-generic-combined-ext4.img 
openwrt-15.05-x86-generic-combined-ext4.vdi`

1.
```VBoxManage createvm --name $VMNAME --register && \\nVBoxManage modifyvm $VMNAME \\n    --desc                  ription "A VM to build an OpenWRT Vagrant box." \\n    --ostype "Linux26" \\n    --memory "512" \\n                      --cpus "1" \\n    --nic1 "intnet" \\n    --intnet1 "port1" \\n    --nic2 "intnet" \\n    --intnet                  2 "port2" \\n    --nic3 "intnet" \\n    --intnet3 "port3" \\n    --nic4 "nat" \\n    --natpf4 "ssh,t                  cp,,2222,,22" \\n    --natpf4 "luci,tcp,,8080,,80" \\n    --uart1 "0x3F8" "4" \\n    --uartmode1 "di                  sconnected" && \\nVBoxManage storagectl $VMNAME \\n    --name "SATA Controller" \\n    --add "sata"                   \\n    --portcount "4" \\n    --hostiocache "on" \\n    --bootable "on" && \\nVBoxManage storageatta                  ch $VMNAME \\n    --storagectl "SATA Controller" \\n    --port "1" \\n    --type "hdd" \\n    --nonr                  otational "on" \\n    --medium $VDI 
```