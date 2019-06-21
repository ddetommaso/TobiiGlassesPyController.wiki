## TobiiGlassesController
The TobiiGlassesController class implements the methods for connecting to the device and for streaming and recording data. Once the TobiiClassesPyController is installed you can start using with Python. 


# Import the controller

```
python
>>> from tobiiglassesctrl import TobiiGlassesController
```

# Connecting to the device (general case)
A discovery method is implemented in the controller in such a way, whenever the constructor is called without parameters, it automatically starts searching the device among all the network interfaces available in the host PC. Please be aware that the discovery process is slower than connecting knowing the address of the device, as explained later.
 
```
python
>>> from tobiiglassesctrl import TobiiGlassesController
>>> TobiiGlassesController()
[DEBUG]: Looking for a Tobii Pro Glasses 2 device ...
[DEBUG]: Discover request sent to ('ff02::1', 13006) on interface```


# Connecting to the device (IPv4)
A discovery method is implemented in the controller in such a way, whenever the constructor is called without parameters, it automatically starts searching the device among all the network interfaces available in the host PC. Please be aware that the discovery process is slower than connecting knowing the address of the device, as explained later.
 
```
python
>>> from tobiiglassesctrl import TobiiGlassesController
>>> TobiiGlassesController()
[DEBUG]: Looking for a Tobii Pro Glasses 2 device ...
[DEBUG]: Discover request sent to ('ff02::1', 13006) on interface```