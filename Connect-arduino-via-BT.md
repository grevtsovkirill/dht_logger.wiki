## Pair RPi and arduino

From RPi start bluetooth service with ```sudo service bluetooth start```.
Launch control ```sudo bluetoothctl ``` and configure following settings:
```
discoverable on
pairable on
agent on
default-agent
scan on
```
Select from the list address corresponding to signal from Arduino, in my case it is ```HC-05``` module. Pair devices:
```pair 98:D3:31:B1:E0:B9
Attempting to pair with 98:D3:31:B1:E0:B9
[CHG] Device 98:D3:31:B1:E0:B9 Connected: yes
Request PIN code
[agent] Enter PIN code
[CHG] Device 98:D3:31:B1:E0:B9 UUIDs: 00001101-0000-1000-8000-00805f9b34fb
[CHG] Device 98:D3:31:B1:E0:B9 ServicesResolved: yes
[CHG] Device 98:D3:31:B1:E0:B9 Paired: yes
Pairing successful
```

## Readings from arduino
Create serial port reading from BT:
```
sudo rfcomm bind 0 98:D3:31:B1:E0:B9
```

Now, test read information:
```
cat /dev/rfcomm0
     Temperature = 18.00 Humidity = 21.00
```

## Read serial port with python
install PySerial: ```pip install pyserial```
