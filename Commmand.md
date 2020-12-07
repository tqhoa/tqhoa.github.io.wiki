### 1. Closed phpstorm
kill -9 $(pgrep -f phpstorm)


### 2. Inotify Watches Limit
```
For Arch Linux users, this solution won't work after version 207 according to this news. But the news also give a work around.
Following for the lazy people:

# vi /etc/sysctl.d/99-sysctl.conf

Then add the line mentioned above:

fs.inotify.max_user_watches = 524288

Or you can just:

# echo "fs.inotify.max_user_watches = 524288" >> /etc/sysctl.d/99-sysctl.conf

Don't forget:

# sysctl -p
```
