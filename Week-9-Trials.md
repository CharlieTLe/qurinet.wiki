Backup of Site 102

dd if=/dev/sda conv=sync,noerror bs=64K | gzip -c | ssh user@local dd of=backup.img.gz

OR

dd if=/dev/sda conv=sync,noerror bs=64K | gzip -c  > /path/to/backup102.img.gz'


For nl80211, one needs:


libnl-tiny - 0.1-3, kmod-cfg80211 - 2.6.39.4+2012-04-13-1, kmod-mac80211 - 2.6.39.4+2012-04-13-1


Old Device Drivers:


kmod-ath - 2.6.39.4+2012-04-13-1


kmod-ath5k - 2.6.39.4+2012-04-13-1


kmod-ath9k - 2.6.39.4+2012-04-13-1


kmod-ath9k-common - 2.6.39.4+2012-04-13-1


kmod-ath9k-htc - 2.6.39.4+2012-04-13-1

