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
```
5. Copy /src directory to local directory E.g. `/storage/msb/microservicebus-py/`
6. Open and edit `/etc/rc.local`. Add the following line:
```
/usr/bin/python /storage/msb/microservicebus-py/start.py
```