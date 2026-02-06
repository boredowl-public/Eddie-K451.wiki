# Welcome to the Eddie-K451 wiki!
## Meet Eddie

Eddie is our concept for an embedded computer system that can be used to create and test small volume, high value technical products. These are typically found in scientific, industrial and some commercial settings. 

Our background is in systems that use novel sensing techniques to analyse mined material in on-line processing settings. These systems require control and measurement computers and in some cases the processing power to compute results in real time. When developing such systems, we found that carrying the hardware and software used in initial laboratory settings through to systems with high technical readiness saved significant effort and cost.

There are microcontroller systems that many students and early career researchers and engineers are familiar with. These are often not robust enough to take from the initial prototype to final products. Much effort is usually needed to transform the basic parts into a robust product. There are robust industrial control systems (e.g. Programmable Logic Controllers) that have a high cost of entry and use programming techniques unfamiliar to these types of users.

Our idea is to provide a robust, modular system where the computer power, input and outputs and communications interfaces can be selected and scaled all the way through the process. The system should have a realistic cost of entry and the robustness to endure use in a final product.

Our Eddie [blog](https://www.boredowl.com.au/eddie-blog) will gradually take you through the process of developing the hardware.

## Hardware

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
|`delay`| Millisecond delay | <milliseconds> delay : suspend execution for milliseconds. Resolution is 10mS.  
|`spir`|   
|`spi` | SPI IO Write | The SPI output requires three bytes supplied as a 24 bit (six hexadecimal digits) number. This number is formed as 0xQQ80ZZ. 'QQ' is the OP1-OP8 bit vector (with OP1 being LSB). The second byte 0x80 is a command to the IO chip. Use the value 0x80 to change the IO, and 0x00 to bypass the IO chip. The last byte is the seven segment status display code. See notes below describing these codes in detail. For example: `0x3e8001 spi` turns on output 1 and displays 'E' on the seven segment display. 
|`rdio`| Local Input Read | `rdio -> x`, puts 6 bits on stack, active high 
|`wrio`| Local Output Write | `true 1 wrio`, turns the SW output off; `false 1 wrio`, turns the SW output on  


  
<img width="149" height="200" alt="image" src="https://github.com/user-attachments/assets/f4e5a4dd-a2a4-4068-a80f-9e071fd3dfa8" />A seven segment display is made of seven LED segments labelled 'a' to 'g' as in the sketch above.    

The codes for each segment are:    

| Segment | Code/Bit |  
|---------|----------|  
| a | 0x02 |   
| b | 0x01 |   
| c | 0x40 |   
| d | 0x20 |   
| e | 0x10 |   
| f | 0x04 |   
| g | 0x08 |   
| (dp) | 0x80 |   

Common Digit Combinations (Segment On/Off)    
0: a, b, c, d, e, f   
1: b, c   
2: a, b, d, e, g   
3: a, b, c, d, g   
4: b, c, f, g   
5: a, c, d, f, g   
6: a, c, d, e, f, g   
7: a, b, c   
8: a, b, c, d, e, f, g   
9: a, b, c, d, f, g   
   
Add each of the segment codes together to get the required display code.      

So for example to display 0, a(0x02)+b(0x01)+c(0x40)+d(0x20)+e(0x10)+f(0x04) => 0x77