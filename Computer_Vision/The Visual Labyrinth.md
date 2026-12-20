1. Unscramble Stage 1 (Arnold's Cat Map): The gateway image (stage1_gate.png) was scrambled across \(256 \times 256\) pixels using 21 iterations of \((r, c) \mapsto \big((2r+c) \bmod 256,\ (r+c) \bmod 256\big)\). Reversing the coordinate lookup 21 times revealed the gateway key: m0r14rty_2fyy14.
2. Unlock the Evidence Vault: Submitting m0r14rty_2fyy14 at /visual-labyrinth/ unlocked Evidence_Vault.zip, containing 20 candidate PNG images (evidence_00.png through evidence_19.png).
3. Unmask Sampled Pixels: For each image index \(i \in [0, 19]\) and sample index \(j \in [0, 11]\), we computed the target pixel coordinates \((x, y)\), stripped the spatial mask \(\big((73x) \oplus (137y)\big) \bmod 256\) from the blue channel, and XORed with \((x + y) \bmod 256\) to recover 12 character bytes per image.
4. Filter Out Decoys: Genuine records were distinguished from decoys by checking whether the sum of their 12 recovered character codes was divisible by 13 (\(\text{sum} \equiv 0 \pmod{13}\)), assembling all valid 12-byte chunks into a single pool in filename order.
5. Reconstruct the Flag: Using the modular permutation \(\text{pool}[(41k + 7) \bmod L]\) for \(k = 0 \dots L-1\) unshuffled the pool and revealed the flag (after stripping trailing gdg padding): sherlockd{v1su4l_l4byr1nth_cf0ee8c13633649cee02}.

https://sherlockd.gdgrvce.club/visual-labyrinth/

![alt text](image.png)