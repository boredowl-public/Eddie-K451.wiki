# Welcome to the Eddie-K451 wiki!

K4 runs on the EDDIE CPU51 card. It communicates via the serial port on a EDDIE_proto card. Open PUTTY and attach to you serial port (or USB-Serial dongle). Settings for PUTTY need to include:

Speed: 19200 baud, N, 8, 1.   
Terminal-> "Answerback to ^E" must be blank.   
Terminal-> "Implicit CR in every LF" checked.   
Terminal-> "Implicit LF in every CR" checked.   

K4-51 System Words:

| Word | Function | Form |
|------|----------|------|
|`iicr`| I2C Read | `<addr> <n> iicr -> <buffer>` : reads n bytes from i2c at addr into buffer. Address of buffer is pushed |  
|`iicw`| I2C Write | `<addr> <send> <n> iicw -> <bool>` : writes n bytes (0..4) to i2c at addr using send in big-endian order. Result of write is true if ok, false if fault. |128  
|`delay`|   
|`spir`|   
|`spi` |  
|`rdio`| Local Input Read | `rdio -> x`, puts 6 bits on stack, active high 
|`wrio`|   
