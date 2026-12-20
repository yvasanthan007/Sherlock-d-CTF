1. Recon: testament is a non-stripped x86-64 ELF that asks for a 16-character "testimony" and prints a WATSON:7:3:19:4 hint, but never prints a flag.

2. Stage 1: the password goes through a rotate/XOR/add hash that must equal 0x486e007b, and many passwords satisfy it, so it can't be used to identify the original.

3. Stage 2: the password's checksum gives one key byte, which is mixed with four bytes of the rotated key table (positions 7, 3, 19, 4 from the hint) to build the decryption key for a 31-byte ciphertext embedded in .rodata.

4. Key recovery: I tried all 256 starting key bytes, and only 102 (0x66) gave readable leetspeak, namely the tail s0ns_l@st_clu3}.

5. Result: decoding all 31 bytes with that key (keystream 0x10 + 0x11·k) gives 

[--------------sherlockdgdg{w@ts0ns_l@st_clu3}-------]