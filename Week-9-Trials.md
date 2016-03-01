Backup of Site 102

dd if=/dev/sda conv=sync,noerror bs=64K | gzip -c | ssh user@local dd of=backup.img.gz

OR

dd if=/dev/sda conv=sync,noerror bs=64K | gzip -c  > /path/to/backup102.img.gz