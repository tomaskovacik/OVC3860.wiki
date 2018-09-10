# Required HW

Arduino compatible board, capable of running example from this repository.

# How to connect

In case of 5V arduino, power module from 5V pin on arduino via silicone diode (1nXXXX) to battery pin of module, this will provide 0.7V drop so module is powered with 4.3V. Connect pin Rx,Tx pins via 3k3 resistor (to provide over voltage protection) specified in serial port used to communicate with module.

# SW part

Upload sketch from example directory to arduino.

If debug mode is not implemented in OVC3860.h some command did not output anything, so have DEBUG defined in OVC3860.h is recomanded if using PSKey configuration mode with example from this repository.

Run serial monitor and wait while automatic communication stop, at the start of sketch basic module information are requested. After while type . (dot) and hit enter this will run function to enter PSKey configuration mode, repeat this until "Config Mode!" is writen on serial console, like this:


**press h for help<br>**
**sending AT#MF**

**sending AT#CY**

**sending AT#MV**

**BT Disconnected<br>**
**Music stoped/paused.<br>**
**Auto connect Off<br>**
**AutoConnect Off<br>**
**Auto answer Off<br>**
**HFP Disconnected<br>**
**reseting module<br>**
**sending raw data: c5c7c7c9d0d7c9d1cd<br>**
**Config mode!<br>**


now you can hit 'h' to show help menu, which tell you this:


**read name               n<br>**
**write name              N<br>**
**read pin                p<br>**
**read all PSKeys         A<br>**
**quit config mode        q<br>**
**read baudrate           b<br>**
**setBaudrate:<br>**
         **use B0 for 1200b<br>**
         **use B1 for 2400b<br>**
         **use B2 for 4800b<br>**
         **use B3 for 9600b<br>**
         **use B4 for 14400b<br>**
         **use B5 for 19200b<br>**
         **use B6 for 38400b<br>**
         **use B7 for 57600b<br>**
         **use B8 for 115200b<br>**
         **use B9 for 230400b<br>**
         **use BA for 460800b<br>**
         **use BB for 921600b<br>**
**read mode               m<br>**
**read class of device    c<br>**
**write class of device   C<br>**


typing Nnewname and hiting enter will write new name to module eeprom:


**Writing name:newname<br>**
**sending raw data: 31c70106e65776e616d65000000000<br>**
**received raw data: 41c7010<br>**


hiting n will read currently writen name:


**Reading name<br>**
**sending raw data: 11c7010<br>**
**received raw data: 21c70106e65776e616d65000000000<br>**
**21 !<br>**
**C7 ⸮<br>**
**0 <br>**
**10<br>**
**6E n<br>**
**65 e<br>**
**77 w<br>**
**6E n<br>**
**61 a<br>**
**6D m<br>**
**65 e<br>**
**0 <br>**
**0 <br>**
**0 <br>**
**0 <br>**
**0 <br>**
**0 <br>**
**0 <br>**
**0 <br>**
**0 <br>**


same works for pin: p for reading pin ad P12345678 for seting PIN to 12345678:


**Writing pin: 12345678<br>**
**sending raw data: 31bf083132333435363738<br>**
**received raw data: 41bf08<br>**

**Reading Pin<br>**
**sending raw data: 11bf08<br>**
**received raw data: 21bf083132333435363738<br>**
**21 !<br>**
**BF ⸮<br>**
**0 <br>**
**8<br>**
**31 1<br>**
**32 2<br>**
**33 3<br>**
**34 4<br>**
**35 5<br>**
**36 6<br>**
**37 7<br>**
**38 8<br>**


read baudrate did not work for me, but writing it works: B8 set baudrate to 115200 as help stated.

q will end configuration mode and module will return to standard mode.