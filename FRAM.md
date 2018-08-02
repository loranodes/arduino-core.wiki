## Overview

The FRAM library is used to communicate with the FRAM in order to permanently store and read data from it.
The data stored in the FRAM is non volatile so will remain in the FRAM even when the board is power cycled.

The FRAM has 2048 bytes of storage, so addresses 0-2047 can be used.

## Library reference 

### FRAMinit
```c++
void FRAMinit();
```
Takes no inputs and returns nothing. This function must be called first to setup the chip for I2C so it can communicate with the FRAM.

***

### FRAMwrite
```c++
void FRAMwrite(uint16_t address, uint8_t data);
```
Used to write a single uint8 to an address in memory.

##### Args
- address = The address of where to store the data (0-2047)
- data = The byte of data to be stored at that address 

##### Example
```c++
uint8_t data = 7;
FRAMwrite(0, data);
```
This code writes the variable 'data' to the first address in the FRAM

***

### FRAMwriteblock
```c++
void FRAMwriteblock(uint16_t startAddress, uint8_t data[], uint16_t length);
```
Used to write an array of bytes to sequential addresses in memory

##### Args
- startAddress = The address where the first piece of data should be written. The rest of the data will be written to addresses sequential to this one
- data = An array containing the data to be stored
- length = The length of the array containing the data to be stored

##### Example
```c++
uint8_t data[4] = {1, 2, 3, 4};
FRAMwriteblock(0, data, 4);
```
The values in the data array will be stored in addresses 0->3

***

### FRAMread
```c++
uint8_t FRAMread(uint16_t address);
```
Used to read a single value from an address in FRAM. The function will return the value stored.

##### Args
- address = The address that you want to read the value of.

##### Example
```c++
uint8_t val = FRAMread(10);
```
val will now contain the the value that is stored at address 10 in memory.

***

### FRAMreadblock
```c++
void FRAMreadblock(uint16_t startAddress, uint8_t buffer[], uint16_t number);
```
Used to read sequential addresses in FRAM and return them to the user.

##### Args
- startAddress = The first address that you want to read
- buffer = A buffer provided by the user for the data from the FRAM to be stored in
- number = The number of addresses to be read

##### Example
```c++
uint8_t buf[10];
FRAMreadblock(0, buf, 10);
```
buf now contains the data stored in the first 10 addresses of FRAM

***

### FRAMpack
```c++
void FRAMpack(uint16_t address, void* data, uint8_t len);
```
Used to store any data type into the FRAM. This can be used to store larger variables, uint16/32/64 or structs.

##### Args
- address = The first address of where you want to store the data
- data = A pointer to a variable that you want to store
- len = The size of the datatype

##### Example
```c++
struct data{
    uint8_t x;
    uint8_t y;
} vals;

vals.x = 5;
vals.y = 8;

uint8_t size = sizeof(vals);

FRAMpack(0, &vals, size);
```
This stores the struct containing x and y at the start of the FRAM memory.

***

### FRAMunpack
```c++
uint8_t FRAMunpack(uint16_t address, void* data, uint8_t len);
```
Performs the opposite to the ```FRAMpack``` function. As it reads the data out of the FRAM and converts it back into the same datatype as which was stored.

##### Args
- address = The first address of where you want to retrieve the data type
- data = A pointer to a variable of the same type that you are trying to read
- len = The size of the datatype

##### Example
```c++
struct data{
    uint8_t x;
    uint8_t y;
} vals;

uint8_t size = sizeof(vals);

FRAMunpack(0, &vals, size);
```
This reads the data stored in the first bytes on memory to recreate the val variable that was stored.

***
