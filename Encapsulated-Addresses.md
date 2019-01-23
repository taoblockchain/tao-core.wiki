An encapsulated address is a smart contract which is designed to obscure the recipient of a transaction until such time as that output is spent.

An encapsulated address consists of a scan key and optional spend keys. A single spend key is useful for wallets that don’t wish to decrypt constantly to check for received payments which can compromise security. The scan key allows wallets to check for received payments but not redeem the secret key.

`1. Generate two private random numbers with a lenght of 32 bytes (aka. secure random numbers)`

`2. One will be declared as spend secret and the other as scan secret`

`SCAN_PUBKEY (Q) = SCAN_SECRET (d) * G`

`SPEND_PUBKEY (R) = SPEND_SECRET (f) * G`

`3. each, scan and spend secret, will be used to generate a public key by utilizing SECP256k1 (length should be 33 bytes). Make sure to not overflow the SECP256k1 algorithm. `

`EPHEM_PUBKEY (P) = EPHEM_SECRET (e) * G`

`4. Now putting everything together into a single buffer in the abovementioned order. `

`5. Generate a hashsum of the current address buffer by double hashing this buffer with SHA256 and append the first 4 bytes of the checksum to the address buffer.`

`SHARED_SECRET = sha256(EPHEM_SECRET * SCAN_PUBKEY)`

`6. finally base58 encode your address`

`PAY_PUBKEY = SPEND_PUBKEY + SHARED_SECRET * G`

A resulting Tao encapsulated address then would then be generated as: smYkC58TVfL4zY7WjcpdEhe9CDfVNEpR6fmo7SZTuruoetQcA6DDCeTPqzoq3CW9yJrcVQSwfe4GVZmHk3jkPa18rb4Q7fbhYxjRZL

The shared secret required (or "narration") is entered into the blockchain as an OP_RETURN transaction by the sender.