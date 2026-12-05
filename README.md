# 8031 Computer

8031 Kit Computer - VCF Southwest 

### All the components are available from

https://www.arcadecomponents.com/index.html

### All the Firmware available from

https://github.com/channelmaniac/VCF_8031

### BASIC-52 Version 1.2a  
Version 1.2a is very interesting because if allows MCS BASIC-52 to run on an 8031/8051 processor. The 8031/8051 processor is the smaller version of the 8032/8052 pair; the 8031/8051 only has 128 bytes of internal RAM memory and has two 16-bit timers instead of three. So why bother to put so much effort in making a special 8031/8051 version, when a standard 80(C)32 processor costs less than 2 Euro? Well, that was not always the case. I remember from when I studied that it was much easier to lay my hands on a surplus 8031 processor then on an 8032. Anyway, I do not know what Dan Karmann’s motivation was to create version 1.2a, but he sure did a great job!

https://www.dos4ever.com/8031board/8031board.html#version1p2a

### CamelForth/8051  
http://www.camelforth.com/page.php?4

Assembler A51 also downloaded from the Camelforth site  

A51 runs on DOSBox 0.74-3 on Windows 11 machine  without any issues.  

### FIRMWARE

BASIC-52 extension command "CAMEL" located at 2000H. So offset required for loading the firmware before programming the EPROM.

CamelForth located at A000H and apply offset for programming.

