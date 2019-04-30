This is a simple and very brief guide to help you get started using Igor's v2 DAQ board with the larpix-control `ZMQ_IO` io protocol. For more details on the DAQ see the documentation at https://github.com/kreslo/liblarpix_V4.1.
## Power up
On our network, the DAQ board is assigned to an IP address of `10.0.1.6`. To login,
```
ssh ubuntu@10.0.1.6
```
The super/user password is written on the board. In the `ubuntu` home directory, there are a collection of executables. For more information read the documentation at https://github.com/kreslo/liblarpix_V4.1. Check To run the data server (for reading packets on MOSI) and command server (for issuing command packets on MISO), run
```
sudo ./setup
```
This will start the servers and issue basic commands to mask off the chips on the board. You can check to see if the servers are running with
```
top
```
Use `q` to exit.
Typically, I recommend adding a reboot cron command to the super user to automatically start up the servers.
## Power down
To kill the daq servers (or shutdown safely), ssh into the DAQ board and issue
```
sudo halt
```
Be sure to wait ~10-20s before powering down to insure that the CPU has had adequate time to clean up and power off.
## Known issues
Currently the DAQ is configured to read from both the MISO pins. Depending on the daisy chain configuration of the PCB, you can end up with a scenario in which one of the MISO pins is left floating. 