### Ethernet Issues
We have occasionally had problems where the odroid stops setting up ethernet connections correctly, meaning we can't directly ssh into it through an ethernet cable. We found that the odroid occasionally auto-assigns udev rules to the ethernet and wifi devices which cause them to be read as eth# or wlan# instead of eth0 and wlan0. To fix this, you can go into:
```
/etc/udev/rules.d/70-persistent-net.rules
```
and delete all the entries which don't include eth0 and wlan0
(we have mostly seen this effecting the ethernet connection, however it could also effect wifi)