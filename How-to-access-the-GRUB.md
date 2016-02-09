```
root@site101:/# reboot
root@site101:/# [ 1468.973589] br0: port 3(wifi1) entering forwarding state
[ 1469.043761] br0: port 3(wifi1) entering disabled state


root@site101:/# [ 1469.354297] br0: port 2(wifi0) entering forwarding state
[ 1470.592862] sd 0:0:0:0: [sda] Synchronizing SCSI cache
[ 1470.655050] Restarting system.
[ 1470.664487] machine restart


POST: 012345689bcefghipsajklnopqr,,,tvwxy























comBIOS ver. 1.31  20070408  Copyright (C) 2000-2007 Soekris Engineering.

net4801

0128 Mbyte Memory                        CPU Geode SC1100 267 Mhz

Pri Mas    256MB  ATA Flash Disk         LBA 980-16-32  251 Mbyte

Slot   Vend Dev  ClassRev Cmd  Stat CL LT HT  Base1    Base2   Int
-------------------------------------------------------------------
0:00:0 1078 0001 06000000 0107 0280 00 00 00 00000000 00000000
0:06:0 100B 0020 02000000 0107 0290 00 3F 00 0000E101 A0000000 10
0:14:0 168C 0029 02800001 0116 02B0 08 3C 00 A0010000 00000000 11
0:15:0 168C 0029 02800001 0116 02B0 08 3C 00 A0020000 00000000 05
0:18:2 100B 0502 01018001 0005 0280 00 00 00 00000000 00000000
0:19:0 0E11 A0F8 0C031008 0117 0280 08 38 00 A0030000 00000000 09

 2 Seconds to automatic boot.   Press Ctrl-P for entering Monitor.
GRUB Loading stage1.5.


GRUB loading, please wait...


    GNU GRUB  version 0.97  (639K lower / 130048K upper memory)

 +-------------------------------------------------------------------------+
 | OpenWrt                                                                 |
 | OpenWrt (failsafe)                                                      |
 |                                                                         |
 |                                                                         |
 |                                                                         |
 |                                                                         |
 |                                                                         |
 |                                                                         |
 |                                                                         |
 |                                                                         |
 |                                                                         |
 |                                                                         |
 +-------------------------------------------------------------------------+
    Use the ^ and v keys to select which entry is highlighted.
    Press enter to boot the selected OS, 'e' to edit the
    commands before booting, or 'c' for a command-line.




    GNU GRUB  version 0.97  (639K lower / 130048K upper memory)

       [ Minimal BASH-like line editing is supported.   For
         the   first   word,  TAB  lists  possible  command
         completions.  Anywhere else TAB lists the possible
         completions of a device/filename.  ESC at any time
         exits. ]

grub> ls

Error 27: Unrecognized command

grub> /h

Error 27: Unrecognized command

grub> help
blocklist FILE                         boot
cat FILE                               chainloader [--force] FILE
clear                                  color NORMAL [HIGHLIGHT]
configfile FILE                        displayapm
displaymem                             find FILENAME
geometry DRIVE [CYLINDER HEAD SECTOR [ halt [--no-apm]
help [--all] [PATTERN ...]             hide PARTITION
initrd FILE [ARG ...]                  kernel [--no-mem-option] [--type=TYPE]
makeactive                             map TO_DRIVE FROM_DRIVE
md5crypt                               module FILE [ARG ...]
modulenounzip FILE [ARG ...]           pager [FLAG]
partnew PART TYPE START LEN            parttype PART TYPE
reboot                                 root [DEVICE [HDBIAS]]
rootnoverify [DEVICE [HDBIAS]]         serial [--unit=UNIT] [--port=PORT] [--
setkey [TO_KEY FROM_KEY]               setup [--prefix=DIR] [--stage2=STAGE2_
terminal [--dumb] [--no-echo] [--no-ed terminfo [--name=NAME --cursor-address
testvbe MODE                           unhide PARTITION
uppermem KBYTES                        vbeprobe [MODE]

grub>
```