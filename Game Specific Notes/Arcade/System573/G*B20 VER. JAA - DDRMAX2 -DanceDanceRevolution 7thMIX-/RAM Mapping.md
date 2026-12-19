Note: This document is far from complete. 

For the purpose of this document, "physical address" will refer to the address of the data / information physically within 
system RAM and / or flash memory, and the logical address will refer to where the information resides from the perspective of the 
Bemani System573, an emulator that supports the Bemani System573, and many reverse engineering tools like IDA Pro, and Ghidra.

In this game, the difference between the physical, and logical addresses, is 0x80000000.

IMPORTANT NOTE: Any function or data structure with an asterisk (*) next to a given name (function name, struct name, struct member name, etc.) is not using the actual developer-given name, but instead a descriptive name for the purpose of making its purposes/uses clear.
(AS OPPOSED to names found in debugging data and the like being applied appropriately)

<pre>
Physical Address(es):      Logical Address(es):       Description:                                                                  Size:
0x0002C6C0 - 0x0002C6E4    0x8002C6C0 - 0x8002C6E4    Function: int get_input_triggered_bit_start(int pid)*                            36 bytes
                                                       Purpose: Returns the bit for the start button trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002C708 - 0x0002C72C    0x8002C708 - 0x8002C72C    Function: int get_input_triggered_bit_select_l(int pid)*                         36 bytes
                                                       Purpose: Returns the bit for the left select button trigger state 
                                                                from the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002C72C - 0x0002C750    0x8002C72C - 0x8002C750    Function: int get_input_triggered_bit_select_r(int pid)*                         36 bytes
                                                       Purpose: Returns the bit for the right select button trigger state 
                                                                from the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002C750 - 0x0002C774    0x8002C750 - 0x8002C774    Function: int get_input_held_bit_start(int pid)*                                 36 bytes
                                                       Purpose: Returns the bit for the start button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002C798 - 0x0002C7BC    0x8002C798 - 0x8002C7BC    Function: int get_input_held_bit_select_l(int pid)*                              36 bytes
                                                       Purpose: Returns the bit for the left select button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002C7BC - 0x0002C7E0    0x8002C7BC - 0x8002C7E0    Function: int get_input_held_bit_select_r(int pid)*                              36 bytes
                                                       Purpose: Returns the bit for the right select button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002C7E0 - 0x0002C7FC    0x8002C7E0 - 0x8002C7FC    Function: int get_input_triggered_bit_arrow_l(int pid)*                          28 bytes
                                                       Purpose: Returns the bit for the left arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002C7FC - 0x0002C820    0x8002C7FC - 0x8002C820    Function: int get_input_triggered_bit_arrow_r(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the right arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002C820 - 0x0002C844    0x8002C820 - 0x8002C844    Function: int get_input_triggered_bit_arrow_u(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the up arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.		
0x0002C844 - 0x0002C868    0x8002C844 - 0x8002C868    Function: int get_input_triggered_bit_arrow_d(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the down arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002C8A0 - 0x0002C8BC	   0x8002C8A0 - 0x8002C8BC    Function: int get_input_held_bit_arrow_l(int pid)*                               28 bytes
                                                       Purpose: Returns the bit for the left arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	
0x0002C8BC - 0x8002C8E0    0x8002C8BC - 0x8002C8E0    Function: int get_input_held_bit_arrow_r(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the right arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  								
0x0002C8E0 - 0x8002C904    0x8002C8E0 - 0x8002C904    Function: int get_input_held_bit_arrow_u(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the up arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  
0x0002C904 - 0x8002C928    0x8002C904 - 0x8002C928    Function: int get_input_held_bit_arrow_d(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the down arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  
0x000E68D8 -               0x800E68D8 -               g_game_w - global game work structure (g_game_w g_game_w)  
             0x000E68D8                 0x800E68D8    g_game_w.state                                                                    2 bytes
0x001A3B28 - 0x001A7778    0x801A3B28 - 0x801A7778    minfo_tab - global song metadata table (music_info minfo_tab[143])           15,444 bytes
</pre>

