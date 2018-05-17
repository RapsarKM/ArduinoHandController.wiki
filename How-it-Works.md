## How the Flex Sensor Glove Works
The flex sensors each detect the change in resistance from bending. The arduino continuously checks the values until one of the sensors goes above a 60‎° bend. Once that is detected it then reads each of the other sensors and assigns them a 1 or 0 if they are bent passed 60‎° or not. For example, the first three fingers bent would result in 11100. This is then printed to the serial port followed by a '.'. 

## How Proccessing Works
Proccessing reads the serial port until it reads a '.'. After a '.' is read it checks to see if any fingers are bent, if they are the corresponding key is pressed, if not the key is released. This loops as long as serial input exisits.