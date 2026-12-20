1. Format: spool.bin holds 4 strips of 256 encrypted 24-byte turns, the initial keys and chooser, and the final wheels, keys, chooser and alphabets. Each turn is decrypted with the acting clock's current key and checked against a seal.

2. Machine: the chooser picks a clock, which runs one of nine small register programs on three wheels (the program is picked through that clock's alphabet). It then swaps two alphabet entries, rewinds its key and updates the chooser, all of it depending on the wheels.

3. Verification: I rebuilt the forward machine in Python from the disassembly, and it matched all three bench cards exactly.

4. Inversion: I wrote the inverse of each of the nine movements. From the stored final state I undid the turns one by one, and the seal check identifies which clock acted at each step.

5. Result: the initial wheels are the verdict, 

[---------sherlockdgdg{4_cl0cks_1_sp00l__1cc7fb5f5684f3ffff7dd76efa178044}----]

the real binary prints accepted for it.