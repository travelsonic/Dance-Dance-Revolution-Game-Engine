Note: This document is far from complete. 

For the purpose of this document, "physical address" will refer to the address of the data / information physically within 
the game's physical RAM and / or flash memory, and the logical address will refer to where the information resides from the perspective of the 
Bemani System573, an emulator that supports the Bemani System573, and many reverse engineering tools like IDA Pro, and Ghidra.

In this game, the difference between the physical, and logical addresses, is 0x80000000.

IMPORTANT NOTE: Any function or data structure with an asterisk (*) next to a given name (function name, struct name, struct member name, etc.) is not using the actual developer-given name, but instead a descriptive name for the purpose of making its purposes/uses clear.
(AS OPPOSED to names found in debugging data and the like being applied appropriately)

<pre>
Physical Address(es):      Logical Address(es):       Description:                                                                  Size:
0x0002B808 - 0x0002B82C    0x8002B808 - 0x8002B82C    Function: int get_input_triggered_bit_start(int pid)*                            36 bytes
                                                       Purpose: Returns the bit for the start button trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B850 - 0x0002B874    0x8002B850 - 0x8002B874    Function: int get_input_triggered_bit_select_l(int pid)*                         36 bytes
                                                       Purpose: Returns the bit for the left select button trigger state 
                                                                from the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B874 - 0x0002B898    0x8002B874 - 0x8002B898    Function: int get_input_triggered_bit_select_r(int pid)*                         36 bytes
                                                       Purpose: Returns the bit for the right select button trigger state 
                                                                from the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B898 - 0x0002B8BC    0x8002B898 - 0x8002B8BC    Function: int get_input_held_bit_start(int pid)*                                 36 bytes
                                                       Purpose: Returns the bit for the start button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B8E0 - 0x0002B904    0x8002B8E0 - 0x8002B904    Function: int get_input_held_bit_select_l(int pid)*                              36 bytes
                                                       Purpose: Returns the bit for the left select button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B904 - 0x0002B928    0x8002B904 - 0x8002B928    Function: int get_input_held_bit_select_r(int pid)*                              36 bytes
                                                       Purpose: Returns the bit for the right select button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B928 - 0x0002B944    0x8002B928 - 0x8002B944    Function: int get_input_triggered_bit_arrow_l(int pid)*                          28 bytes
                                                       Purpose: Returns the bit for the left arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B944 - 0x0002B968    0x8002B944 - 0x8002B968    Function: int get_input_triggered_bit_arrow_r(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the right arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B968 - 0x0002B98C    0x8002B968 - 0x8002B98C    Function: int get_input_triggered_bit_arrow_u(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the up arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.		
0x0002B98C - 0x0002B9B0    0x8002B98C - 0x8002B9B0    Function: int get_input_triggered_bit_arrow_d(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the down arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B9E8 - 0x0002BA04    0x8002B9E8 - 0x8002BA04    Function: int get_input_held_bit_arrow_l(int pid)*                               28 bytes
                                                       Purpose: Returns the bit for the left arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	
0x0002BA04 - 0x0002BA28    0x8002BA04 - 0x8002BA28    Function: int get_input_held_bit_arrow_r(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the right arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  								
0x0002BA28 - 0x0002BA4C    0x8002BA28 - 0x8002BA4C    Function: int get_input_held_bit_arrow_u(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the up arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  
0x0002BA4C - 0x0002BA70    0x8002BA4C - 0x8002BA70    Function: int get_input_held_bit_arrow_d(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the down arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  
0x000D8C88 -               0x800D8C88 -               g_game_w - global game work structure (g_game_w g_game_w)  
             0x000D8C88                 0x800D8C88    g_game_w.state                                                                    2 bytes 
</pre>
