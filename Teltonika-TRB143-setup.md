### Install dependancies
1. Install Python from the web ui
2. Update opkg
``` 
opkg update
```
3. Install opkg packages:
``` 
opkg install python3-pip
opkg install python3-gobject
opkg install python3-psutil
opkg install bash
opkg install python3-ubus
```
4. Install pip packages:
``` 
pip install asyncio
pip install signalrcore
pip install packaging
pip install azure-iot-device
pip install microservicebus-py
```
## Set up boot process (daemon)
1. Create a new file called `/etc/init.d/microservicebus-py` and paste the content below
```
#!/bin/sh /etc/rc.common

START=10
STOP=15

start() {
        echo starting microbervicebus-py
        HOME=/storage/ \
        microservicebus-py
}

stop() {
        echo stopping microservicebus-py
        kill -9 $(ps | grep microservicebus-py | awk '{ print $1 }')
}
```

2. Create a symlink using the following command:
```
ln -s /etc/init.d/microservicebus-py /etc/rc.d/S99microservicebus-py
chmod +x /etc/rc.d/S99microservicebus-py
```
3. Reboot

## Logging
You can view the log using command:
```
tail /tmp/log/microservicebus-py.log -n 100 -f
```

## Reading MBUS telegram
Use the Teltonika MBus Reader to read off any of the connected meters. 

## Update firmware
The Teltonika Firmware Handler can be triggered using the UpdateFirmware API. The service will download, verify and install the latest update



