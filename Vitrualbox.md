1. Mount folder

`sudo mount -t vboxsf -o uid=1000,gid=1000 shared ~/shared`

2. share folder at ubuntu

`VBoxManage setextradata MACHINE_NAME VBoxInternal2/SharedFoldersEnableSymlinksCreate/SHARE_NAME 1`