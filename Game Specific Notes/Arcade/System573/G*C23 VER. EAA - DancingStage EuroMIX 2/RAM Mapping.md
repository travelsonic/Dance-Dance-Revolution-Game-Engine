Note: This document is far from complete. 

For the purpose of this document, "physical address" will refer to the address of the data / information physically within 
system RAM and / or flash memory, and the logical address will refer to where the information resides from the perspective of the 
Bemani System573, an emulator that supports the Bemani System573, and many reverse engineering tools like IDA Pro, and Ghidra.

In this game, the difference between the physical, and logical addresses, is 0x80000000.

IMPORTANT NOTE: Any function or data structure with an asterisk (*) next to a given name (function name, struct name, struct member name, etc.) is not using the actual developer-given name, but instead a descriptive name for the purpose of making its purposes/uses clear.
(AS OPPOSED to names found in debugging data and the like being applied appropriately)

<pre>
Physical Address(es):      Logical Address(es):       Description:                                                                  Size:
0x0002B398 - 0x0002B3BC    0x8002B398 - 0x8002B3BC    Function: int get_input_triggered_bit_start(int pid)*                            36 bytes
                                                       Purpose: Returns the bit for the start button trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B3E0 - 0x0002B404    0x8002B3E0 - 0x8002B404    Function: int get_input_triggered_bit_select_l(int pid)*                         36 bytes
                                                       Purpose: Returns the bit for the left select button trigger state 
                                                                from the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B404 - 0x0002B428    0x8002B404 - 0x8002B428    Function: int get_input_triggered_bit_select_r(int pid)*                         36 bytes
                                                       Purpose: Returns the bit for the right select button trigger state 
                                                                from the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B428 - 0x0002B44C    0x8002B428 - 0x8002B44C    Function: int get_input_held_bit_start(int pid)*                                 36 bytes
                                                       Purpose: Returns the bit for the start button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B470 - 0x0002B494    0x8002B470 - 0x8002B494    Function: int get_input_held_bit_select_l(int pid)*                              36 bytes
                                                       Purpose: Returns the bit for the left select button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B494 - 0x0002B4B8    0x8002B494 - 0x8002B4B8    Function: int get_input_held_bit_select_r(int pid)*                              36 bytes
                                                       Purpose: Returns the bit for the right select button held state 
                                                                from the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B4B8 - 0x0002B4D4    0x8002B4B8 - 0x8002B4D4    Function: int get_input_triggered_bit_arrow_l(int pid)*                          28 bytes
                                                       Purpose: Returns the bit for the left arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B4D4 - 0x0002B4F8    0x8002B4D4 - 0x8002B4F8    Function: int get_input_triggered_bit_arrow_r(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the right arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B4F8 - 0x0002B51C    0x8002B4F8 - 0x8002B51C    Function: int get_input_triggered_bit_arrow_u(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the up arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.		
0x0002B51C - 0x0002B540    0x8002B51C - 0x8002B540    Function: int get_input_triggered_bit_arrow_d(int pid)*                          36 bytes
                                                       Purpose: Returns the bit for the down arrow trigger state from
                                                                the current input buffer; the specific trigger buffer 
                                                                the bit is pulled from determined by the value of pid.
0x0002B578 - 0x0002B594    0x8002B578 - 0x8002B594    Function: int get_input_held_bit_arrow_l(int pid)*                               28 bytes
                                                       Purpose: Returns the bit for the left arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	
0x0002B594 - 0x0002B5B8    0x8002B594 - 0x8002B5B8    Function: int get_input_held_bit_arrow_r(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the right arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  								
0x0002B5B8 - 0x0002B5DC    0x8002B5B8 - 0x8002B5DC    Function: int get_input_held_bit_arrow_u(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the up arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  
0x0002B5DC - 0x0002B600    0x8002B5DC - 0x8002B600    Function: int get_input_held_bit_arrow_d(int pid)*                               36 bytes
                                                       Purpose: Returns the bit for the down arrow held state from
                                                                the current input buffer; the specific held buffer 
                                                                the bit is pulled from determined by the value of pid.	  
0x000DAC98 -               0x800DAC98 -               g_game_w - global game work structure (g_game_w g_game_w)                                                                            
             0x000DAC98                 0x800DAC98    g_game_w.state                                                                    2 bytes
             0x000DAC9A                 0x800DAC9A    g_game_w.genre                                                                    2 bytes
             0x000DAC9C                 0x800DAC9C    g_game_w.mip                                                                      4 bytes
             0x000DACA0                 0x800DACA0    g_game_w.start_chip                                                               1 byte
             0x000DACA1                 0x800DACA1    g_game_w.extra_chip                                                               1 byte
             0x000DACA2                 0x800DACA2    g_game_w.use_chip                                                                 1 byte
             0x000DACA3                 0x800DACA3    g_game_w.lost_chip                                                                1 byte
             0x000DACA4                 0x800DACA4    g_game_w.stage                                                                    2 bytes
             0x000DACA6                 0x800DACA6    g_game_w.next_stage                                                               2 bytes
             0x000DACA8                 0x800DACA8    g_game_w.failed                                                                   2 bytes
             0x000DACAA                 0x800DACAA    g_game_w.level                                                                    2 bytes
0x000DADC8 - 0x000DAE33    0x800DADC8 - 0x800DAE33    g_game_w.player[0].stage_evaluation - tracks player 1's stepping & scoring      108 bytes
0x800DADC8 - 0x000DADE3    0x800DADC8 - 0x800DADE3    g_game_w.player[0].stage_evaluation.value_ct[6] - tracks step timing vals.       24 bytes
             0x000DADC8                 0x800DADC8    g_game_w.player[0].stage_evaluation.value_ct[0] - tracks PERFECT!! step ct.       4 bytes
             0x000DADCC                 0x800DADCC    g_game_w.player[0].stage_evaluation.value_ct[1] - tracks GREAT! step ct.          4 bytes
             0x000DADD0                 0x800DADD0    g_game_w.player[0].stage_evaluation.value_ct[2] - tracks GOOD step ct.            4 bytes
             0x000DADD4                 0x800DADD4    g_game_w.player[0].stage_evaluation.value_ct[3] - tracks ALMOST step ct.          4 bytes
             0x000DADD8                 0x800DADD8    g_game_w.player[0].stage_evaluation.value_ct[4] - tracks Boo step ct.             4 bytes
0x00197BE8 - 0x00199C60    0x80197BE8 - 0x80199C60    minfo_tab - global song metadata table (music_info minfo_tab[77])             8,316 bytes 
             0x00197BE8                 0x80197BE8    minfo_tab entry for "20, November"                                              108 bytes
</pre>

