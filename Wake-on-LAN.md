Official documentation : https://help.ubuntu.com/community/WakeOnLan

To test if the machine is compatible with Wake on LAN, first execute the following command :

`sudo ethtool <NIC>` the **Network Interface Controller** can be found with `ifconfig`

And you need to find the letter **g** in _Supports Wake-on_ and _Wake-on_ lines.

![This machine supports WakeOnLAN](https://user-images.githubusercontent.com/24734349/208635669-ce38047a-2b2e-49ef-a5a8-fe6f6b556d9d.png)


If the machine supports wake-on but there is a **d** in wake-on, execute the command :

`sudo ethtool -s <NIC> wol g`

Finally, you can shut down the machine whenever you want, and from another computer, you can use the wakeonlan ubuntu package to restart the computer :

`wakeonlan -i <IP> <MAC>`