Note: This document is far from complete. 

For the purpose of this document, "physical address" will refer to the address of the data / information in the game's executable, and the logical address will refer to where the information resides from the perspective of the Playstation2, a Playstation2 emulator, and many reverse engineering tools like IDA Pro, Ghidra, and PS2DIS.

The difference between physical and logical addresses is 0xFFF80

IMPORTANT NOTE:
Any function or data structure with an asterisk (*) next to a given name (function name, struct name, struct member name, etc.) 
is not using the actual developer-given name, but instead  a descriptive name for the purpose of making its purposes/uses clear.  
(AS OPPOSED to names found in debugging data and the like being applied appropriately)

<pre>
Physical Address(es):       Logical Address(es):        Description: 
0x000C0260 - 0x000C03A8     0x001C01E0 - 0x001C0328     Function: 
                                                        LZ77 Decompression Routine
</pre>
