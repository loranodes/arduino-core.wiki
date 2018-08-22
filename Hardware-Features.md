### Power gating for ultra low power sleep state.

All of the components on the node are behind a TPL5111 chip.
This chip turns on power to the whole system on a set interval programmed by a set resistor on the node.
Once the task is complete by the node this chip will cut power to the whole system again.

This method has two main advantages.
The first is that it acts as a watchdog timer.
If the micro were to hang on code execution the timer would eventually time-out and reset the micro.
The second is that it also drastically reduces power consumption.
The idle consumption of each individual component is irrelevant due to these componants not having power when in sleep.

For more information on the boards power consumption please see the page on 
[Power](https://github.com/loranodes/arduino-core/wiki/Power).

On the Micronode the done line is connected to digital pin 2.
When the micro-controller drives this done line high the TPL5111 will cut the power to the system.
The power will be restored after the interval has passed.
For information on the resistors to set this interval see page 13 on the [TPL5111 datasheet](http://www.ti.com/lit/ds/symlink/tpl5111.pdf).

### ATSAMD21G18 micro processor

This ARM based micro-controller is the same one that is found on the new Arduino Zero.
Choosing this micro allowed us to make it fully compatible with existing arduino libraries and for it to be programmable via the existing Arduino IDE. 

##TODO add more info about why this chip was choosen

### Low power Non-volatile FRAM storage
As the node would be power cycled between each reading some non-volatile storage would be required.
Ferroelectric RAM is much faster than EEPROM while using less power to read and write to it.

The FRAM contains 2048 bytes of storage.
This is useful for storing readings to make up a larger data packet.
Which saves power if transmitting less often. 

For a guide on a library to store and retrieve data please see the [FRAM library](https://github.com/loranodes/arduino-core/wiki/FRAM).

### Low power coin cell powered RTC

### RGB led for debugging
There is a RGB LED on the node that can be very useful for debugging.
The LED can be set to different colours to indicate the current state of the module.

The pins of the RGB LED are connected to pins 11,12 and 13 for RGB respectively.

For library to easily set the colour of the LED please see the [RGB LED Library](https://github.com/loranodes/arduino-core/wiki/LED)

### HopeRF RFM96 long range LoRa radio