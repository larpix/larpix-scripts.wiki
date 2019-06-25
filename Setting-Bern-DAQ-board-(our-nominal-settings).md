## To copy from an existing drive (if you can plug both in simultaneously):
Plug in both SD cards.

Look up which drive is associated with each (using disk utility is easiest with mac OS). It should be something like `/dev/diskX`.

Unmount any drives associated with the destination drive that may have been auto-mounted.

Then run
```
dd if=/dev/disk<source> of=/dev/disk<destination>
```
This command may need to be run with root privileges.

This will take ~30min or so to complete.

On a mac, you can consider running
```
pv -s 15G /dev/rdisk<source> | sudo dd bs=1m of=/dev/rdisk<destination>
```
for improved performance and an ETA.

## To copy from an existing drive (if you can't plug both in simultaneously):
Insert the source SD card and create an image of the drive using disk utility (mac).

Eject source SD card and insert destination SD card.

Unmount any drives associated with the destination drive that may have been auto-mounted.
Mount the image that you created earlier.

Look up which drive is associated with each (using disk utility is easiest with mac OS). It should be something like `/dev/diskX`.

Then run
```
dd if=/dev/disk<image mount> of=/dev/disk<destination>
```
This command may need to be run with root privileges.

This will take ~30min or so to complete.

On a mac, you can consider running
```
pv -s 15G /dev/disk<image mount> | sudo dd bs=1m of=/dev/rdisk<destination>
```
for improved performance and an ETA.

## To modify settings:
To set up the board with the basic settings that we typically use, modify the following files:
- `sudo nano /etc/hostname` -> set unique hostname to be associated with that DAQ server (`daq-srv#` is our naming convention)
- `sudo nano /etc/hosts` -> update with new hostname
- `sudo nano /etc/network/interfaces` -> modify MAC address of eth0 connection to a unique value (must be unique across network) (I have been just incrementing the least significant digits according to the hostname)
- `sudo crontab -e` -> add a `@reboot` item so that the system runs `/home/ubuntu/setup` whenever the system is brought up. This is just for convenience so that the DAQ server automatically starts running.

## Handy network tools:
I recommend installing `arp-scan` which allows you to scan the network for responding IP addresses.

To scan the local network for all devices, run
```
sudo arp-scan -l -x
```
To view with the hostnames, run
```
arp -a
```

