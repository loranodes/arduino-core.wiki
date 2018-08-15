### Power gating for ultra low power sleep state.

All of the components on the node are behind a TPL5111 chip.
This chip turns on the whole system on a set interval programmed by a set resistor on the node.
Once the task is complete this chip will cut power to the whole system again.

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
Choosing this micro allowed us to make it fully compatible with existing arduino libraries and for it to be programmable via the existing Arduino ide. 

### Low power Non-volatile FRAM storage
### Low power coin cell powered RTC
### RGB led for debugging
### HopeRF RFM96 long range LoRa radio
### Power gating for ultra low power sleep state.