Note: This document is far from complete. 

For the purpose of this document, "physical address" will refer to the address of the data / information physically within 
system RAM and / or flash memory, and the logical address will refer to where the information resides from the perspective of the 
Bemani System573, an emulator that supports the Bemani System573, and many reverse engineering tools like IDA Pro, and Ghidra.

In this game, the difference between the physical, and logical addresses, is 0x80000000.

IMPORTANT NOTE:
Any function or data structure with an asterisk (*) next to a given name (function name, struct name, struct member name, etc.) 
is not using the actual developer-given name, but instead  a descriptive name for the purpose of making its purposes/uses clear.  
(AS OPPOSED to names found in debugging data and the like being applied appropriately)

<pre>
Physical Address(es):      Logical Address(es):       Description:                                                                  Size:
0x0002F23C - 0x0002F260    0x8002F23C - 0x8002F260    Function: int get_input_triggered_bit_start(int pid)*                            36 bytes
                                                       Purpose: Returns the bit for the start button trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002F284 - 0x0002F2A8    0x8002F284 - 0x8002F2A8    Function: int get_input_triggered_bit_select_l(int pid)*                         36 bytes
                                                       Purpose: Returns the bit for the left select button trigger state 
                                                                from the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002F2A8 - 0x0002F2CC    0x8002F2A8 - 0x8002F2CC    Function: int get_input_triggered_bit_select_r(int pid)*                         36 bytes
                                                       Purpose: Returns the bit for the right select button trigger state 
                                                                from the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002F2CC - 0x0002F2F0    0x8002F2CC - 0x8002F2F0    Function: int get_input_held_bit_start(int pid)*                                 36 bytes
                                                       Purpose: Returns the bit for the start button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002F314 - 0x0002F338    0x8002F314 - 0x8002F338    Function: int get_input_held_bit_select_l(int pid)*                              36 bytes
                                                       Purpose: Returns the bit for the left select button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002F338 - 0x0002F35C    0x8002F338 - 0x8002F35C    Function: int get_input_held_bit_select_r(int pid)*                              36 bytes
                                                       Purpose: Returns the bit for the right select button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002F35C - 0x0002F378    0x8002F35C - 0x8002F378    Function: int get_input_triggered_bit_arrow_l(int pid)*                          28 bytes
                                                       Purpose: Returns the bit for the left arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002F378 - 0x0002F39C    0x8002F378 - 0x8002F39C    Function: int get_input_triggered_bit_arrow_r(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the right arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002F39C - 0x0002F3C0    0x8002F39C - 0x8002F3C0    Function: int get_input_triggered_bit_arrow_u(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the up arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.		
0x0002F3C0 - 0x0002F3E4    0x8002F3C0 - 0x8002F3E4    Function: int get_input_triggered_bit_arrow_d(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the down arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002F41C - 0x0002F438	   0x8002F41C - 0x8002F438    Function: int get_input_held_bit_arrow_l(int pid)*                               28 bytes
                                                       Purpose: Returns the bit for the left arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	
0x0002F438 - 0x0002F45C    0x8002F438 - 0x8002F45C    Function: int get_input_held_bit_arrow_r(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the right arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  								
0x0002F45C - 0x0002F480    0x8002F45C - 0x8002F480    Function: int get_input_held_bit_arrow_u(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the up arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  
0x0002F480 - 0x0002F4A4    0x8002F480 - 0x8002F4A4    Function: int get_input_held_bit_arrow_d(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the down arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  
0x000D9758 -               0x800D9758 -               g_game_w - global game work structure (g_game_w g_game_w)  
             0x000D9758                 0x800D9758    g_game_w.state                                                                    2 bytes
</pre>
