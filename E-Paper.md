The e-Paper display used on the node is the [Waveshare 2.9 inch Module](https://www.waveshare.com/wiki/2.9inch_e-Paper_Module).

There is 2 libraries that can be used to to draw images to this display.

### Waveshare library
This library is available in the Demo Code on the [wiki page](https://www.waveshare.com/wiki/2.9inch_e-Paper_Module#Resources) for the display.

This library is more complex to use but allows for partial or full screen updates.
The partial updates are faster and allows for previously displayed information to remain when adding data to the display.

### GxEPD
This library can be viewed [here](https://github.com/ZinggJM/GxEPD).
It can be installed via the arduino library manager.

This library is based on a LCD graphics library by adafruit.
A guide on how to use the drawing functions can be viewed [here](https://learn.adafruit.com/adafruit-gfx-graphics-library?view=all).

The below example shows the required libraries and the pin connections for micronode display.

```c++
// libs required for the 2.9" e-Paper display
#include <GxEPD.h>
#include <GxGDEH029A1/GxGDEH029A1.cpp>      // 2.9" b/w

#include <GxIO/GxIO_SPI/GxIO_SPI.cpp>
#include <GxIO/GxIO.cpp>

GxIO_Class io(SPI, /*CS=*/ 3, /*DC=*/ 4, /*RST=*/ 5);
GxEPD_Class display(io, /*RST=*/ 5, /*BUSY=*/ 6);

void setup(){
    display.init();
}

void loop(){

}
```