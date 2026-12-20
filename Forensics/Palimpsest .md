Merge the captures. Only port 8080 mattered, because it carried the editor's WebSocket. Each laptop lost different packets, so I combined the four copies of the server's stream into one complete stream.
Decode the messages. I inflated the compressed frames. I also deobfuscated the editor's JavaScript, which showed a CRDT with insert, delete and undo, where each insert is encrypted. Midway the server sends a second codec with a different key scheme, so I switched to it from that point.
Replay the edits. I rebuilt the document operation by operation and hashed it after each one. The server's checkpoint hash matched the state after message 1715, so that is the document to read.
Find the passphrase. At that state the vault memo says the key is the SHA-256 of "the passphrase erased last". The passphrase deleted, restored by undo, then deleted again just before the checkpoint was tundra-harbor-quarry-nickel-30.
Decrypt the vault. I used the first 16 bytes of that SHA-256 as the AES-GCM key and the first 12 bytes of the blob as the nonce. The blob decrypted and authenticated, which gave 


[----------------sherlockd{p4l1mps3st_7d64313d0c2ff3302f051967}gdg.-------]