Note: This document is far from complete. 

For the purpose of this document, "physical address" will refer to the address of the data / information physically within 
the game's physical RAM and / or flash memory, and the logical address will refer to where the information resides from the perspective of the 
Bemani System573, an emulator that supports the Bemani System573, and many reverse engineering tools like IDA Pro, and Ghidra.

The difference between the physical, and logical addresses, is 0x80000000.

<pre>
Game:                                                   Physical Address(es):  Logical Address(es):  Entry Count:    Table Total Byte Size:                              
G*A27 VER. JAA - DanceDanceRevolution 5thMIX            0x0011C4C0             0x8011C4C0              974 entries   15,584 bytes
G*A33 VER. AAA - DanceDanceRevolution 4thMIX            0x0011B7A8             0x8011B7A8              974 entries   15,584 bytes
G*B19 VER. JAA - DDRMAX -DanceDanceRevolution 6thMIX-   0x0012C248             0x8012C248              732 entries   11,712 bytes
G*B20 VER. JAA - DDRMAX2 -DanceDanceRevolution 7thMIX-  0x003848E0             0x803848E0              830 entries   13,280 bytes
G*C23 VER. EAA - DancingStage EuroMIX 2                 0x0012D7B8             0x8012D7B8              830 entries   13,280 bytes
G*C36 VER. JAA - DanceDanceRevolution EXTREME           0x003848E0             0x803848E0            1,661 entries   26,576 bytes   
</pre>
